# Architecture

worth is a static single-page app. There is no backend: a Vite bundle on GitHub Pages runs in your browser, and the browser reads and writes a folder on your disk.

Inside the bundle, code is split into five layers. Screens never touch files. They call a Domain API, the Domain holds the rules, and a storage layer at the bottom turns those calls into bytes in your folder. The design is in [`data-api-layers-technical-design.md`](https://github.com/dutta14/worth/blob/main/docs/specs/data-api-layers-technical-design.md); this page is the short version.

## System design

```mermaid
flowchart TB
  user([You in Chrome or Edge])
  subgraph host["Static hosting"]
    pages["GitHub Pages<br/>anindya.dev/worth<br/>static Vite bundle, no backend"]
  end
  subgraph browser["Your browser tab"]
    direction TB
    subgraph ui["5. UI (React, HashRouter)"]
      direction LR
      shell["AppShell<br/>Sidebar, search Cmd+K,<br/>undo toast, banners"]
      pagesUI["Pages<br/>Home, Planning, Wealth,<br/>Cashflow, Taxes, Drive, Settings"]
      shell --- pagesUI
    end
    subgraph apil["4. Domain API (src/api)"]
      api["useApi(), useModuleSnapshot()<br/>Result, errors, change events"]
    end
    subgraph dom["3. Domain (src/domain)"]
      rules["Rules, validation,<br/>calculations, use cases"]
    end
    subgraph ports["2. Ports (src/domain/ports)"]
      stores["AccountsStore, BalancesStore, ...<br/>ChangeFeed, HealthStore, BackupStore"]
    end
    subgraph data["1. Data (src/data)"]
      direction LR
      repos["Repositories and codecs<br/>paths, CSV and JSON"]
      mw["Safety middleware<br/>backups, corrupt copies,<br/>outside-change checks"]
      adapter["Storage port"]
      browserAd["BrowserFolderAdapter<br/>debounced writes, navigator.locks,<br/>BroadcastChannel across tabs"]
      memAd["MemoryAdapter<br/>demo mode and e2e tests"]
      repos --> mw --> adapter
      adapter --> browserAd
      adapter -.-> memAd
    end
    compose["Composition root: src/app/compose.ts<br/>builds and wires every layer at startup"]
    ls[("localStorage<br/>preferences only")]
    idb[("IndexedDB<br/>remembered folder handle")]
    ui --> apil --> dom --> ports --> data
    compose -.-> data
    ui --> ls
    browserAd --- idb
  end
  subgraph disk["Your computer"]
    folder[("Data folder<br/>JSON, CSV, tax PDFs<br/>worth.json, _backups/")]
  end
  gh["GitHub public API<br/>feature-flags.json<br/>anonymous GET"]
  user --> browser
  pages -- "serves the bundle" --> browser
  browserAd == "File System Access API" ==> folder
  ui -. "flag lookup only, no user data" .-> gh
```

The only outside calls are the page load, the Inter web font and the flag lookup. See [Privacy and Data](Privacy-and-Data).

## The five layers

```mermaid
flowchart TB
  subgraph L5["5. UI: src/pages, src/components, src/hooks, src/contexts"]
    direction LR
    P1["Screens, search, sidebar, safety banners"]
  end
  subgraph L4["4. Domain API: src/api"]
    direction LR
    A1["Contracts the UI binds to:<br/>Result, errors, subscribe(ChangeEvent)"]
  end
  subgraph L3["3. Domain: src/domain"]
    direction LR
    D1["Rules, validation, calculations,<br/>use cases (import, annual review)"]
  end
  subgraph L2["2. Ports: src/domain/ports"]
    direction LR
    S1["AccountsStore, BalancesStore, ...,<br/>ChangeFeed, HealthStore, BackupStore"]
  end
  subgraph L1["1. Data: src/data"]
    direction LR
    R1["Repositories and codecs, safety middleware,<br/>storage port and adapters"]
  end
  L5 -->|"calls"| L4
  L4 -->|"implemented by"| L3
  L3 -->|"depends on"| L2
  L2 -->|"implemented by"| L1
```

| Layer | Folder | What lives there |
| --- | --- | --- |
| 5. UI | `src/pages`, `src/components`, `src/hooks`, `src/contexts` | Screens and shared components. They call `useApi()` and never see a file name. |
| 4. Domain API | `src/api` | The contract: one section per module (`api.balances`, `api.budget`, ...), a `Result<T>` with a closed set of error codes, and `subscribe` for change events. Types only. |
| 3. Domain | `src/domain` | Business rules, validation, pure calculations, multi-module use cases. A `Clock` and an `IdGenerator` are injected, so nothing calls `Date.now()` directly. |
| 2. Ports | `src/domain/ports` | The interfaces the Domain needs from storage. The Domain owns them, so Data implements the Domain's contract and not the other way round. |
| 1. Data | `src/data` | Repositories (paths and codecs), the safety middleware, and the storage port with its adapters. The only layer that knows file names and formats. |

**The dependency rule.** Each layer calls the one below it and nothing else. The UI may not import `src/data` or `src/domain`. Data may not import Domain. The Domain depends on the ports it owns, and Data implements them. This is checked by lint and by a test (see [Enforcement](#enforcement)).

**The composition root.** `src/app/compose.ts` is the one file that knows every implementation. It builds the storage adapter, wraps it in the safety middleware, creates the repositories, hands them to the Domain modules and returns a single `DomainApi` object. `DomainApiProvider` puts that object in React context; `useApi()` reads it.

Platform pieces sit beside the stack and are supplied from outside: `VaultLocator` (pick, restore or forget the folder), `Lifecycle` (page hide, focus), `PreferenceStore` (device-local settings), `Clock` and `IdGenerator`.

```mermaid
flowchart TB
  Boot["App.tsx boots"] --> Locator["VaultLocator.restore() or pick()"]
  Locator --> Adapter["BrowserFolderAdapter  or  MemoryAdapter (demo, tests)"]
  Adapter --> MW["Safety middleware (real folder only)"]
  MW --> Repos["Repositories (one per file family)"]
  Repos --> Stores["Layer 2 stores"]
  Stores --> Domain["Domain modules"]
  Domain --> Api["DomainApi object"]
  Api --> Provider["DomainApiProvider"]
  Provider --> Screens["Screens call useApi()"]
  Domain --> Feed["ChangeFeed"]
  Feed --> Provider
```

## Startup: provider tree

Providers are composed outermost first. Nothing that reads user data mounts until a folder is connected.

```mermaid
flowchart TB
  EB[ErrorBoundary] --> VP[VaultProvider]
  VP --> SL["SettingsProvider + LayoutProvider"]
  SL --> GATE{"VaultGate<br/>folder connected?"}
  GATE -- no --> PICK["Folder picker<br/>or demo data"]
  GATE -- yes --> API[DomainApiProvider]
  API --> GP[GoalsProvider]
  GP --> DP[DataProvider]
  DP --> FP[FlagProvider]
  FP --> SN[SafetyNetProvider]
  SN --> AS[AppShell and routes]
```

`src/App.tsx` builds this with `composeProviders` (`src/utils/composeProviders.tsx`). `VaultProvider` (`src/app/VaultContext.tsx`) owns the connected folder. It turns the safety net on before it exposes the store, so the first screen to load already has it.

## Module map

Every module is a section of `DomainApi`. Each one owns its files; no module reads another module's files directly. A calculation that needs two modules is a read use case in `calculations`.

| API module | Owns | Vault files |
| --- | --- | --- |
| `profile` | Name, birthday, partner, photos | `profile.json` |
| `accounts` | Account definitions | `accounts.json` |
| `balances` | Monthly balances per account | `balances/{year}.csv` |
| `transactions` | Imported transactions, bank CSV import | `transactions/{year}/{yyyy-mm}.csv` |
| `budget` | Category groups, targets, rules, saved import formats | `budget/categories.json`, `targets.json`, `category-rules.json`, `import-formats.json`, `summary-cache.json` (derived) |
| `goals` | FI and generational-wealth goals | `goals.json` |
| `taxes` | Checklist per year, templates, attached documents | `taxes/{year}.json`, `taxes/templates.json`, `taxes/{year}/files/` |
| `tools` | Allocation ratios, FIRE simulations, leverage, paydown loans, savings overrides | `allocation.json`, `fi-simulations.json`, `leverage.json`, `paydown-loans.json`, `savings-tracker-overrides.json` |
| `calculations` | Pure math and multi-module reads (net worth, annual review, projections) | none |
| `search` | The search index inputs | none |
| `drive` | Drive page data | none |
| `backups` | List and restore copies in `_backups/` | `_backups/` |
| `health` | Save failures, corrupt files, outside changes | none (reports on the files above) |
| `compat` | Manifest, format version, what this app may write | `worth.json` |

All paths are defined once in `src/data/format/paths.ts`. See [Data Folder Layout](Data-Folder-Layout) and [`data-format.md`](https://github.com/dutta14/worth/blob/main/docs/specs/data-format.md) for the file formats.

## Reading and writing

Screens read with `useModuleSnapshot('<module>')` and write with `api.<module>.replace(...)`. A call returns a `Result<T>`: either a value or an error with one of a closed set of codes (for example `Stale`, `Corrupt`, `UnsupportedVersion`). Nothing throws across the API.

**Change notifications.** Every successful write emits a `ChangeEvent { module, scope?, cause, revision }` on the change feed. `cause` says where it came from: this tab, another tab, an `external` edit of the file, or a `restore` from a backup. `useModuleSnapshot` subscribes and refreshes, so a screen never listens to window events and never polls.

**Stale writes.** A write may carry the `expectedRevision` it was based on. If the file moved on since, the write is refused with `Stale` and nothing is written.

```mermaid
sequenceDiagram
  participant UI as Page
  participant Api as api.balances
  participant Dom as Domain rules
  participant Repo as Repository
  participant SN as Safety middleware
  participant Disk as Data folder
  UI->>Api: replace(balances)
  Api->>Dom: validate
  Dom->>Repo: save
  Repo->>SN: write(path, bytes)
  SN->>Disk: copy old file to _backups/ (rate limited)
  SN->>Disk: write under navigator.locks (debounced)
  SN-->>Repo: done (or held, with a banner)
  Repo-->>Api: ChangeEvent on the feed
  Api-->>UI: subscribers refresh
  Disk-->>SN: on focus, check for outside changes
  SN-->>UI: banner if a write failed, a file is corrupt or changed
```

## Storage and the safety net

The storage layer sits behind a small `StoragePort` (`read`, `write`, `delete`, `list`, `stat`, optional `watch`) that also declares its capabilities: atomic replace, modified time, locking, watch.

- **`BrowserFolderAdapter`** reads and writes the folder through the File System Access API. It is the only code that touches a `FileSystemDirectoryHandle`. The handle is saved in IndexedDB (`filestore-handle` / `handles` / `root`) by `VaultLocator` so the app can ask the browser to re-grant permission. Writes are debounced (300 ms), run under `navigator.locks`, and a `BroadcastChannel` named `filestore-sync` keeps tabs in step. `usePageHideFlush` flushes pending writes when the page hides.
- **`MemoryAdapter`** keeps everything in memory. Demo mode, e2e tests and the screenshot script use it. It never creates `worth.json`.
- **Safety middleware** (`src/data/middleware/safety/`) wraps the browser adapter. It backs up a file before overwriting it, keeps a `<file>.corrupt-<timestamp>` copy of a file that does not parse, refuses to overwrite a corrupt file or one that changed outside the app, and cuts the write delay to 120 ms. It provides `api.health` and `api.backups`. See [Data Safety Net](Data-Safety-Net).

Derived data (`budget/summary-cache.json`) is rebuilt on demand and is not backed up.

## The vault manifest

`worth.json` records the folder's format version and each module's schema version. The first successful data write to a real folder creates it; reading never does, and neither do demo mode or read-only sessions.

- A folder with a **newer major version** than the app opens read-only: reads work, every write answers `UnsupportedVersion`, and a banner explains why.
- A **newer module version** makes only that module read-only.
- Fields the app does not know are kept when it writes a file back, and CSV rows it cannot parse are kept too.
- A folder with no `worth.json` is format 0, which is what every folder was before the manifest. It reads and writes as before.

Migrations (`src/data/format/migrate.ts`) run in order and back up every file they touch first. None ship yet.

## Where does this code go?

| I am writing... | It goes in |
| --- | --- |
| A screen, a component, a hook that only shapes UI state | `src/pages`, `src/components`, `src/hooks` |
| A call that reads or saves data | The screen calls `useApi()`; the method belongs to a module in `src/api/modules/` |
| A business rule, validation, default, or calculation | `src/domain/modules/<module>/` or `src/domain/calculations/` |
| A calculation that needs two modules | A read use case in `calculations` |
| A new file name or file format | `src/data/format/paths.ts` plus a codec in `src/data/codecs/` and a repository in `src/data/repositories/` |
| A new way to store bytes (another disk, a server) | A new adapter in `src/data/storage/adapters/` implementing `StoragePort` |
| Something that needs the clock or a new id | Inject `Clock` or `IdGenerator`; never call `Date.now()` in a rule |
| A device-local setting | `PreferenceStore` (`src/platform/`), never the vault |

## How to add a feature

**Add a field to an entity.**
1. Add it to the type in `src/api/modules/<module>.ts`.
2. Update the codec: decode with a default, and encode it. Never rename or remove an existing field.
3. Put validation and defaults in `src/domain/modules/<module>/`.
4. If the on-disk meaning changed, raise the module version in the manifest and add a migration.
5. Add a fixture with the new field and a conformance scenario, then run the golden test.

**Add a module or a file type.** Add the API section, the Layer 2 store, a repository with its codec, a fixture, a conformance scenario, a row in the module table above and the `ModuleName` entry. It is not done until all of them exist.

**Show it in a screen.** Read with `useModuleSnapshot('<module>')`, write with `api.<module>.replace`, and handle the `Result`. Do not import from `src/data` or `src/domain`.

## Enforcement

The layering is not a convention. It fails the build:

- **Lint.** `no-restricted-imports` at `error` (`eslint.config.js`) rejects UI imports of `src/data` and `src/domain`.
- **Dependency test.** `src/enforcement/dependencies.test.ts` checks every import against the layer rules, with no allowed exceptions.
- **Path-literal test.** `src/enforcement/pathLiterals.test.ts` fails if a vault file path is spelled anywhere but `src/data/format/paths.ts`.
- **Event test.** `src/enforcement/events.test.ts` fails on data-change window events. The change feed is the only mechanism.
- **Conformance tests.** `src/api/conformance` runs one scenario set against both adapters. Golden vaults (`src/test/golden`) prove that reading then writing a folder changes no byte.

`npm run arch:progress` prints the progress counters. All are 0: components that reach into storage directly, data-change window listeners, vault path literals outside layer 1, and `src/data/legacy/` bridge files.

Specs: [technical design](https://github.com/dutta14/worth/blob/main/docs/specs/data-api-layers-technical-design.md), [milestones](https://github.com/dutta14/worth/blob/main/docs/specs/data-api-layers-milestones.md), [overview](https://github.com/dutta14/worth/blob/main/docs/specs/data-api-layers.md), [data format](https://github.com/dutta14/worth/blob/main/docs/specs/data-format.md) and [data safety net](https://github.com/dutta14/worth/blob/main/docs/specs/data-safety-net.md).

## Stack

React 19, TypeScript, Vite, react-router-dom 7 (`HashRouter`), Recharts 3, pdf.js for the PDF lab. Vite's `base` is `/worth/` (`vite.config.js`). Tests use Vitest and Playwright.

## Source layout

```
src/
├── App.tsx            provider composition and routes
├── main.tsx           entry, HashRouter
├── api/               layer 4: Domain API contracts, Result, change events, conformance tests
├── domain/            layer 3 and 2: modules, calculations, ports
├── data/              layer 1: repositories, codecs, format (paths, manifest, migrations),
│                      safety middleware, storage port and adapters
├── app/               composition root, VaultContext, DomainApiProvider, useModuleSnapshot
├── platform/          VaultLocator, Lifecycle, PreferenceStore, Clock, IdGenerator
├── enforcement/       dependency, path-literal and event tests
├── components/        shared UI: sidebar, search modal, banners, folder picker
├── contexts/          Settings, Layout, Goals, Data, SafetyNet
├── flags/             feature flag system
├── hooks/             useProfile, useNow, useFocusTrap, ...
├── pages/             one folder per route: home, goal, data, allocation,
│                      budget, transactions, review, taxes, drive, settings, guide, tools
├── search/            search index builder
├── styles/            one CSS file per feature, plus colorThemes.css
├── test/              Vitest setup, golden vaults, interop tests, fakes
└── utils/             composeProviders, csvUtils, storage (preferences), plural
```

`src/pages/tools/` holds the FIRE calculator, growth tracker and PDF to CSV components. There is no standalone Tools page; they are mounted under Planning, Wealth and the Budget upload menu.

## Routes

Navigation is defined once in `src/components/sidebarNavConfig.ts`, which the sidebar and route matching both use.

| Group | Routes |
| --- | --- |
| Planning | `/goal/plans`, `/goal/leverage`, `/goal/paydown`, `/goal/calculator`, `/taxes` |
| Wealth | `/net-worth/dashboard`, `/net-worth/allocation`, `/net-worth/growth`, `/net-worth/review` |
| Cashflow | `/budget/cashflow`, `/budget/spreadsheet`, `/budget/groups`, `/transactions` |
| Standalone | Home, `/drive`, Settings, User Guide |

Old paths redirect: `/data` to `/net-worth`, `/tools` to `/budget`, `/allocation` to `/net-worth/allocation`.

## Search

`src/search/searchIndex.ts` builds items of category `page`, `command`, `tool`, `settings`, `goal`, `account`, `budget`, `tax` and `allocation`. `useSearchIndexData.ts` collects your data through the Domain API, and `SearchModal.tsx` ranks and shows results. To make a new page searchable, add an entry in `searchIndex.ts` and a test in `searchIndex.test.ts`.

## Conventions

- **No user data in `localStorage`.** The custom ESLint rule `eslint-rules/no-direct-storage-access.js` flags legacy data keys. Preferences go through `src/utils/storage.ts`, the one file exempt from the rule.
- **Formatting.** Prettier: no semicolons, single quotes, trailing commas, 120 columns, `arrowParens: avoid`.
- **Styling.** Plain CSS, one file per feature in `src/styles/`, using CSS custom properties. Dark mode and accent themes swap variable sets (`colorThemes.css`).
- **Tests next to code.** `Foo.tsx` has `Foo.test.tsx` beside it.
- **Accessibility.** Semantic HTML, focus traps in dialogs, a skip link, live regions for status.
