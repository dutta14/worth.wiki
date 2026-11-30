# Testing

worth has two layers of tests: Vitest for units and components, and Playwright for end-to-end flows. Both must pass before a push (see the [hooks](Development-Setup#git-hooks)).

## Unit and component tests

- **Runner:** Vitest with `jsdom`, `globals: true`, CSS enabled. Setup is in `src/test/setup.ts` (Testing Library's jest-dom matchers and automatic cleanup). Config is in the `test` block of `vite.config.js`.
- **Location:** next to the code, as `Foo.test.tsx`. There are about 250 test files under `src/`.
- **Style:** Testing Library queries by role, label and text, not class names or internals. Test names are sentences describing behaviour.
- **Coverage:** `npm run test:coverage` uses v8 and enforces a **90% statement threshold**. `e2e/`, `src/test/` and config files are excluded.
- **Storage in tests:** use the in-memory adapter (`src/data/storage/adapters/memory.ts`, exported as `MemoryAdapter`, with `MemoryFileStore` as a legacy alias) rather than mocking the File System Access API. `src/test/fakeDirectoryHandle.ts` fakes a folder handle when a test needs the browser adapter itself.
- **Architecture tests:** `src/enforcement/` fails the build on a layer violation, a vault path spelled outside `src/data/format/paths.ts`, or a data-change window event. `src/api/conformance` runs one scenario set against both storage adapters, and `src/test/golden` checks that reading and writing a folder changes no byte. See [Architecture](Architecture#enforcement).

```bash
npx vitest run src/data/storage/adapters/capabilities.test.ts   # one file
npx vitest run -t "partial month"            # by name
```

## End-to-end tests

- **Runner:** Playwright, Chromium only, specs in `e2e/` and page objects in `e2e/pages/`. Timezone is forced to UTC.
- **Server:** locally `npm run dev` (reused if already running); in CI `npx vite preview --port 5173` against the production build.
- **baseURL:** `http://localhost:5173` locally and `http://localhost:5173/worth` in CI.
- **Retries:** one retry in CI, none locally. Traces are kept on first retry and screenshots on failure.

```bash
npm run test:e2e
npx playwright test e2e/budget.spec.ts
npm run test:e2e:ui
```

### Seeding data

e2e tests never touch a real folder. The shared fixtures in `e2e/fixtures/` (`seed-filestore.ts`, `fake-fsa.ts`, `filestore-helpers.ts`, `base.ts`) put the app into e2e mode:

- `localStorage._e2eMode = '1'` switches the app to an in-memory vault (`src/app/e2eVault.ts`).
- `window.__e2eSeedData = { 'accounts.json': '...', 'balances/2025.csv': '...' }` pre-loads files, injected with `page.addInitScript`.
- A snapshot is persisted in `localStorage.__e2eSeedData` so reloads keep the data. Clear it in your init script when you want a clean start.

Per-feature fixtures (`budget.fixtures.ts`, `tax.fixtures.ts`, `net-worth.fixtures.ts`, and so on) build realistic file contents.

### Known gaps

A few specs are intentionally skipped:

- `github-sync.spec.ts`: GitHub sync was removed; this spec is stale.
- `cross-page-import-export.spec.ts`: the import/export, cross-tab and dark-mode suite (#154) is skipped.

## Writing a good test

- One behaviour per test, arrange-act-assert.
- Cover empty, missing and malformed data, not only the happy path.
- Check accessibility: roles, names, keyboard operation, focus return.
- Do not modify an existing passing test unless the behaviour it covers changed on purpose.
