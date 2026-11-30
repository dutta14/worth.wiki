# Specs and Roadmap

Design documents live in `docs/specs/` in the repository. Status lines below come from each spec's own header.

## Shipped

Each of these was built in small PR-sized slices behind a temporary feature flag, which has since been removed.

| Spec | Summary | Wiki page |
| --- | --- | --- |
| `data-safety-net.md` | Flush pending writes, visible save failures, corrupt-file protection, external-change detection, `_backups/` | [Data Safety Net](Data-Safety-Net) |
| `data-api-layers.md`, `data-api-layers-technical-design.md`, `data-api-layers-milestones.md` | Five-layer architecture: UI, Domain API, Domain, ports, storage. Change feed, safety middleware as storage middleware, `worth.json` manifest, enforced by lint and architecture tests | [Architecture](Architecture) |
| `data-format.md` | Reference for every file the app writes, the manifest, and compatibility rules | [Data Folder Layout](Data-Folder-Layout) |
| `monthly-check-in.md` | Guided monthly balance update, missing and stale data detection, Partial month handling | [Getting Started](Getting-Started#your-monthly-routine) |
| `import-wizard.md` | Column mapping, category rules, duplicate guard, month splitting | [Importing Bank CSVs](Importing-Bank-CSVs) |
| `category-budget-targets.md` | Monthly targets per category group, budget vs actual | [Cashflow](Cashflow#monthly-targets) |
| `annual-review.md` | One-page printable year in review with CSV download | [Wealth](Wealth#review) |
| `navigation.md` | First-level sections moved from in-page tabs into sidebar accordions | [Architecture](Architecture#routes) |

## Describing current behaviour

`budget.md`, `goals.md`, `home.md`, `net-worth.md`, `drive-settings.md` and `tools.md` document how those areas work today. Treat the code and tests as the source of truth if they ever disagree.

## Drafts and redesigns

- `feature-flags-architecture.md`: **Draft.** The shipped system is a simplified subset; see [Feature Flags](Feature-Flags).
- `goals-page-redesign.md`, `goal-drawer.md`, `annual-review-redesign.md`, `taxes.md`: design explorations without a status line. Check them against the app before relying on them.

## Superseded

- `encryption-ui.md`: passphrase, unlock and lock screens, removed in the move to plain files in a user-chosen folder.
- `docs/ideas/github-sync-ux-audit.md`: GitHub Sync was removed in the same migration.
- Parts of `docs/planning/test-coverage-plan.md` that refer to encryption, GitHub sync or IndexedDB patterns.

## Planning and ideas

- `docs/planning/` holds sprint and test-coverage plans.
- `docs/ideas/` is informal idea capture. See `docs/ideas/README.md` for the drop-in workflow.

## Writing a new spec

Copy `docs/specs/_template.md`, fill in the status, owner and date, and keep it in step with what actually ships. Mark it **Built and shipped** when it lands, and **Superseded** rather than deleting it when direction changes.

## Suggesting something

Open an [issue](https://github.com/dutta14/worth/issues). A short description of the problem you are trying to solve is more useful than a prescribed solution.
