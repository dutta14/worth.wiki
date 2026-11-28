# Screenshots

The images in the README and on these wiki pages are generated, not hand-taken. `scripts/capture-screenshots.ts` renders the app with a fixed fake persona and writes 19 PNGs to `docs/screenshots/`.

## Why generate them

The previous screenshots went stale when the app moved from an encrypted-localStorage model to plain files in a chosen folder, and the old script kept seeding data the app no longer read. The current script seeds the same `MemoryFileStore` the e2e tests use, so it follows the real data model.

## How it works

- **Persona.** "Avery Chen": accounts, monthly balances, goals, a budget with targets, transactions and tax items, all defined in the script.
- **Seeding.** `localStorage._e2eMode` plus `window.__e2eSeedData` (path to file text) fill an in-memory store before the first render, using helpers from `e2e/fixtures/seed-filestore.ts`. Nothing touches a real folder.
- **Clock.** Pinned to 2025-06-01 with Playwright's clock, so the seeded May 2025 data is "last month" whenever you run it.
- **Network.** The feature-flag request is intercepted so captures do not depend on GitHub.
- **Viewport.** 1440 by 900 at 2x device scale. Charts get a 2 second settle time so animations finish.

## Run it

```bash
npm run dev            # terminal 1
npm run screenshots    # terminal 2: all 19 images
```

One image by name:

```bash
npx tsx scripts/capture-screenshots.ts home-light
```

If the dev server picked another port, point the script at it:

```bash
APP_URL=http://localhost:5174/worth/ npm run screenshots
```

## The 19 images

| File | Screen |
| --- | --- |
| `quickstart-1` to `quickstart-5` | Folder picker, empty Home with setup guide, Add Account, Details with a partial month, Home after the first account |
| `home-light`, `home-dark` | Home dashboard |
| `goals`, `fire-calculator` | Planning |
| `networth`, `allocation`, `growth`, `review` | Wealth |
| `budget`, `budget-targets`, `transactions` | Cashflow |
| `taxes`, `drive`, `settings` | Taxes, Drive, Settings |

## When to regenerate

After a UI change that affects a captured screen, or when a wiki or README page starts surfacing a different flow. Review each PNG before committing; the files are large on purpose and are the documentation's source of truth.

## Using them in the wiki

Wiki pages embed images that live in the wiki repository itself, under `images/`:

```markdown
![Home dashboard](https://raw.githubusercontent.com/wiki/dutta14/worth/images/home-light.png)
```

After regenerating, copy the PNGs into a clone of `https://github.com/dutta14/worth.wiki.git`, replacing the files in `images/`, then commit and push the wiki. The same PNGs stay in `docs/screenshots/` in the main repository for the README.
