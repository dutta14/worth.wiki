# Architecture

worth is a static single-page app. There is no backend: a Vite bundle on GitHub Pages runs in your browser, and the browser reads and writes a folder on your disk.

## System design

```mermaid
flowchart LR
  user([You in Chrome or Edge])
  subgraph host["Static hosting"]
    pages["GitHub Pages<br/>anindya.dev/worth<br/>static Vite bundle, no backend"]
  end
  subgraph browser["Your browser tab"]
    direction TB
    subgraph app["React app, HashRouter"]
      direction TB
      shell["AppShell<br/>Sidebar, global search Cmd+K,<br/>undo toast, skip link"]
      pagesUI["Pages<br/>Home, Planning, Wealth,<br/>Cashflow, Taxes, Drive, Settings"]
      ctx["Context providers<br/>Goals, Data, Settings,<br/>Layout, Flags, SafetyNet"]
      shell --> pagesUI --> ctx
    end
    fs["FileStore<br/>debounced writes, navigator.locks,<br/>BroadcastChannel sync across tabs"]
    mem["MemoryFileStore<br/>demo mode and e2e tests"]
    ls[("localStorage<br/>preferences only")]
    idb[("IndexedDB<br/>remembered folder handle")]
    ctx --> fs
    ctx -.-> mem
    ctx --> ls
    fs --- idb
  end
  subgraph disk["Your computer"]
    folder[("Data folder<br/>JSON, CSV, tax PDFs<br/>+ _backups/")]
  end
  gh["GitHub public API<br/>feature-flags.json<br/>anonymous GET"]
  user --> browser
  pages -- "serves the bundle" --> browser
  fs == "File System Access API" ==> folder
  ctx -. "flag lookup only, no user data" .-> gh
```

The only outside calls are the page load, the Inter web font and the flag lookup. See [Privacy and Data](Privacy-and-Data).

## Startup: provider tree

Providers are composed outermost first. Nothing that reads user data mounts until a folder is connected.

```mermaid
flowchart TB
  EB[ErrorBoundary] --> FSP[FileStoreProvider]
  FSP --> SL["SettingsProvider + LayoutProvider"]
  SL --> GATE{"FileStoreGate<br/>folder connected?"}
  GATE -- no --> PICK["Folder picker<br/>or demo data"]
  GATE -- yes --> GP[GoalsProvider]
  GP --> DP[DataProvider]
  DP --> FP[FlagProvider]
  FP --> SN[SafetyNetProvider]
  SN --> AS[AppShell and routes]
```

`src/App.tsx` builds this with `composeProviders` (`src/utils/composeProviders.tsx`).

## Write path

```mermaid
sequenceDiagram
  participant UI as Page
  participant Ctx as Context provider
  participant FS as FileStore
  participant SN as Safety net
  participant Disk as Data folder
  UI->>Ctx: change (e.g. save balance)
  Ctx->>FS: writeJSON / writeCSV
  FS->>FS: debounce 300ms (120ms with safety net)
  FS->>SN: about to overwrite?
  SN->>Disk: copy old file to _backups/ (rate limited)
  FS->>Disk: write under navigator.locks
  FS-->>Ctx: BroadcastChannel notifies other tabs
  Disk-->>SN: on focus, check for outside changes
  SN-->>UI: banner if write failed, file corrupt or changed
```

## Stack

React 19, TypeScript, Vite, react-router-dom 7 (`HashRouter`), Recharts 3, pdf.js for the PDF lab. Vite's `base` is `/worth/` (`vite.config.js`). Tests use Vitest and Playwright.

## Source layout

```
src/
├── App.tsx            provider composition and routes
├── main.tsx           entry, HashRouter
├── types.ts           shared types (PageType, FinancialGoal, GwGoal, ...)
├── components/        shared UI: sidebar, search modal, banners, folder picker
├── contexts/          FileStore, Settings, Layout, Goals, Data, SafetyNet
├── flags/             feature flag system
├── hooks/             useProfile, useNow, useFocusTrap, ...
├── pages/             one folder per route: home, goal, data, allocation,
│                      budget, transactions, review, taxes, drive, settings, guide, tools
├── search/            search index builder
├── styles/            one CSS file per feature, plus colorThemes.css
├── test/              Vitest setup
└── utils/             fileStore, backupManager, safetyNet, memoryFileStore, csvUtils, storage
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

## Storage layer

All user data goes through `FileStore` (`src/utils/fileStore.ts`), which implements text and binary reads and writes, directory listing and deletion over a `FileSystemDirectoryHandle`.

- **Handle persistence.** The chosen folder handle is saved in IndexedDB (`filestore-handle` / `handles` / `root`) by `handlePersistence.ts`, so the app can ask the browser to re-grant permission.
- **Debounced writes.** 300 ms, or 120 ms with the safety net. `usePageHideFlush` flushes pending writes when the page hides.
- **Locks and tabs.** Writes run under `navigator.locks`. A `BroadcastChannel` named `filestore-sync` keeps tabs in step.
- **Safety net.** Backups, corrupt-file copies and stale-file detection live in `backupManager.ts`, `corruptCopy.ts` and `safetyNet.ts`. See [Data Safety Net](Data-Safety-Net).
- **MemoryFileStore.** An in-memory implementation used by demo mode and by e2e tests and the screenshot script.

Domain hooks (`useBudget`, `useTaxStore`, `useFinancialGoals`, ...) read and write through the `FileStore` and expose plain state to pages.

## Search

`src/search/searchIndex.ts` builds items of category `page`, `command`, `tool`, `settings`, `goal`, `account`, `budget`, `tax` and `allocation`. `useSearchIndexData.ts` collects your data, and `SearchModal.tsx` ranks and shows results. To make a new page searchable, add an entry in `searchIndex.ts` and a test in `searchIndex.test.ts`.

## Conventions

- **No user data in `localStorage`.** The custom ESLint rule `eslint-rules/no-direct-storage-access.js` flags legacy data keys. Preferences go through `src/utils/storage.ts`, the one file exempt from the rule.
- **Formatting.** Prettier: no semicolons, single quotes, trailing commas, 120 columns, `arrowParens: avoid`.
- **Styling.** Plain CSS, one file per feature in `src/styles/`, using CSS custom properties. Dark mode and accent themes swap variable sets (`colorThemes.css`).
- **Tests next to code.** `Foo.tsx` has `Foo.test.tsx` beside it.
- **Accessibility.** Semantic HTML, focus traps in dialogs, a skip link, live regions for status.
