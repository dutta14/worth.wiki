# CI and Deployment

All of it is in `.github/workflows/ci.yml`. It runs on every push and pull request to `main`, with `TZ=UTC`.

## Jobs

**build** (Node 20)
1. `npm ci`
2. `npm audit --audit-level=high`
3. `prettier --check 'src/**/*.{ts,tsx,css}'`
4. `eslint --max-warnings=0`
5. `tsc --noEmit`
6. `vitest run`
7. `npm run build`
8. On push to `main`: configure and upload the Pages artifact

**e2e** (Node 20)
1. `npm ci`
2. `npx playwright install --with-deps chromium`
3. `npm run build`
4. `npx playwright test` against `vite preview`
5. On failure, upload the Playwright report (kept 7 days)

**deploy**
Runs only on a push to `main` and only after **build** and **e2e** both pass. It publishes to GitHub Pages with `actions/deploy-pages`.

## Reproduce CI locally

```bash
npm ci
npm run audit
npm run format:check
npm run lint
npm run typecheck
npm run test:run
npm run build
npm run test:e2e
```

The pre-push hook covers most of this (see [Development Setup](Development-Setup#git-hooks)). One difference: CI also runs `npm audit` and `prettier --check` over CSS, which the hook does not.

## Hosting

The site is served from GitHub Pages at [anindya.dev/worth](https://anindya.dev/worth). Pages must be set to deploy from **GitHub Actions** (Settings → Pages → Source), not from a branch. Vite's `base` is `/worth/` and the app uses `HashRouter`, so deep links work without server rewrites.

## Rolling out features

Use a [feature flag](Feature-Flags). `feature-flags.json` on `main` is read by the live app, so changing it changes behaviour for users without a redeploy.
