# Importing Bank CSVs

The import wizard turns a CSV exported from your bank into transactions, with a review step before anything is written.

## Where to start

Open the wizard from any of these:

- **Cashflow → Transactions → ⋯ → Import**
- **Import CSV** on an empty Spreadsheet year
- **Drive →** upload (CSV only)

Drag a file in or pick one. worth reads dates from the rows, not the filename, so a file that spans several months is split by month automatically.

## Step 1: Columns

worth guesses the file layout and shows a preview. Correct anything it got wrong.

| Setting | Options |
| --- | --- |
| Delimiter | Comma, Semicolon, Tab, Pipe |
| Header row | On or off |
| Decimal mark | Period or Comma |
| Date column and format | ISO (`2025-03-07`), slash, dash, dot, `YYYYMMDD`, month names |
| Description column | Which column holds the merchant or memo |
| Category column | Optional. Used if your bank provides categories |
| Amount | One signed column (choose the sign convention), or separate **Money out** and **Money in** columns |

If a date like `03/04/2025` could be read two ways, worth asks you which one you mean instead of guessing. Years before 1990 or after next year are rejected as probable mistakes.

Tick **Remember this format as** to save the mapping under a name. Next time you import from the same bank, pick it from the list. Saved formats are stored in `budget/import-formats.json`.

## Step 2: Review

Every row is shown with its status. Filter by **All**, **New**, **Duplicates** or **Skipped**.

- **Skip duplicates** is on by default. A row is a duplicate when its date, amount in cents and description all match an existing transaction.
- **Replace existing months** replaces everything already stored for the months in the file instead of merging. Use it when you are re-importing a corrected export.
- Rows without a category can be matched by your [category rules](Cashflow#category-rules).

When you are happy, confirm the import.

## Step 3: Result

The result screen shows what was added. From here you can **Undo** the whole import (a copy of each overwritten file is also kept by the [Data Safety Net](Data-Safety-Net)) or jump to **View in Transactions**.

## Tips

- Export one bank account at a time. Mixed accounts in one file import fine, but they are not tracked separately.
- If an import looks wrong, undo it, go back to Step 1 and check the decimal mark and sign convention first. Those two cause most surprises.
- Imports are written as `transactions/{year}/{yyyy-mm}.csv` with the header `Date,Category,Amount,Description`.
- PDF statements need converting first. Turn on **PDF to CSV** under [Settings → Labs](Settings), then use it from the Spreadsheet upload menu.

See also: [Troubleshooting](Troubleshooting), [Data Folder Layout](Data-Folder-Layout).
