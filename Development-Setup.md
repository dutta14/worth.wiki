# Development Setup

## Prerequisites

- **Node.js 22** (CI uses 22) and npm
- A Chromium-based browser (Chrome or Edge) for the File System Access API

## Run it

```bash
git clone https://github.com/<your-username>/worth.git
cd worth
npm ci
npm run dev
```

Open `http://localhost:5173/worth/`. Vite serves under the `/worth/` base path, and falls to the next free port (5174, ...) if 5173 is taken, so read the URL it prints.

On first load choose a throwaway folder, or click **Explore with demo data**.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Vite dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Serve the production build |
| `npm test` | Vitest in watch mode |
| `npm run test:run` | Vitest once |
| `npm run test:coverage` | Vitest with v8 coverage (90% statement threshold) |
| `npm run test:e2e` | Playwright end-to-end tests |
| `npm run test:e2e:ui` | Playwright UI mode |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` / `lint:fix` | ESLint |
| `npm run format` / `format:check` | Prettier |
| `npm run audit` | `npm audit --audit-level=high` |
| `npm run screenshots` | Regenerate doc images, see [Screenshots](Screenshots) |

## Git hooks

Husky installs hooks on `npm ci` (via the `prepare` script).

**pre-commit**
1. `npx prettier --write src/`
2. `git update-index --again` (re-stage the formatted files)
3. `npx eslint src/ --max-warnings=0`
4. `npx tsc --noEmit`

**pre-push**
1. `npx tsc --noEmit`
2. `npx eslint src/ --max-warnings=0`
3. `npx vitest run --coverage`
4. `npx playwright test`

The pre-push hook is thorough and takes a few minutes. Fix what it reports rather than skipping it; CI runs the same checks (see [CI and Deployment](CI-and-Deployment)).

## Commits and pull requests

- Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, and so on.
- To auto-close an issue, put `Fixes #N` in the commit **body**, not only `(#N)` in the subject.
- Keep PRs small and focused. Add or update tests with behaviour changes, and update the relevant wiki page or spec when behaviour changes.

## Working with demo data

Press Cmd/Ctrl+D to toggle demo mode. It uses the in-memory `MemoryFileStore`, so you can click around without touching a real folder.

## Next

[Architecture](Architecture), [Testing](Testing).
