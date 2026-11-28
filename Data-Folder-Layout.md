# Data Folder Layout

Everything worth stores is in the folder you chose. All files are plain JSON or CSV and can be opened in any editor or spreadsheet.

```
your-data-folder/
├── profile.json                     # name, birthday, partner, photos
├── accounts.json                    # account definitions
├── balances/
│   └── 2026.csv                     # month,accountId,balance
├── goals.json                       # { financialGoals, gwGoals }
├── allocation.json                  # custom allocation ratios
├── leverage.json                    # leverage planner scenarios
├── paydown-loans.json               # loans and cards being paid down
├── fi-simulations.json              # saved FIRE calculator runs
├── savings-tracker-overrides.json   # manual overrides on the Growth page
├── transactions/
│   └── 2026/
│       └── 2026-03.csv              # Date,Category,Amount,Description
├── budget/
│   ├── categories.json              # category groups (global)
│   ├── targets.json                 # monthly targets with history
│   ├── category-rules.json          # auto-categorisation rules
│   ├── import-formats.json          # saved CSV import mappings
│   └── summary-cache.json           # derived cache, safe to delete
├── taxes/
│   ├── 2025.json                    # checklist for one tax year
│   ├── templates.json               # saved checklist templates
│   └── 2025/files/                  # attached documents
└── _backups/                        # automatic copies, see Data Safety Net
```

Files appear when you first use the feature that writes them, so a new folder starts nearly empty.

## Formats

**`balances/{year}.csv`**

```csv
month,accountId,balance
2026-01,1,152340.12
2026-01,2,18200
```

**`transactions/{year}/{yyyy-mm}.csv`**

```csv
Date,Category,Amount,Description
2026-03-07,Groceries,-82.14,WHOLE FOODS #123
```

**`goals.json`** is an object with a `financialGoals` array (FI goals) and a `gwGoals` array (generational-wealth goals).

**`budget/targets.json`** keeps each group's target history so past months keep the target that applied then:

```json
{ "version": 1, "groups": { "groceries": { "label": "Groceries", "history": [{ "from": "2026-01", "monthly": 800 }] } } }
```

**`budget/category-rules.json`** is `{ "schemaVersion": 1, "rules": [...] }`. Rules are evaluated in order and the first match wins.

## Editing files by hand

You can, with the app closed, or at least on a page you will reload. worth notices most outside changes when you return to the tab and asks whether to **Reload** or **Keep my version** (see [Data Safety Net](Data-Safety-Net)). Two limits:

- A **new** file that appears in the folder while the app is open (for example a new `balances/2027.csv`) is not noticed until you reload.
- If a JSON file stops parsing, worth refuses to overwrite it, saves a copy as `<file>.corrupt-<timestamp>`, and asks what to do.

## What is not backed up automatically

`_backups/` itself, `budget/summary-cache.json`, the tax documents under `taxes/{year}/files/`, and empty files. Back those up with your normal tool.

## Version control

If the folder is a git repository, add this to `.gitignore`:

```
_backups/
*.corrupt-*
```
