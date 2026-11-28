# Troubleshooting

## The folder picker will not let me continue

- Use Chrome or Edge on desktop. Other browsers cannot pick a folder.
- Choose a folder you own. System locations such as your home directory or Downloads root may be blocked by the browser; make a subfolder like `worth-data`.
- Allow both read and write when the browser prompts.

## I am asked to reconnect every time

The browser may require you to re-grant permission after a restart. Click **Reconnect folder** on the banner. If it keeps asking, check that the folder still exists at the same place and that the browser's site settings are not set to clear data on exit.

## A banner says my change was not saved

A write failed. Common causes are lost permission, a full disk, or the folder being moved or sync-locked. Fix that, then click **Try again**. Your edit stays on screen until it saves. Do not reload before it succeeds.

## A banner says a file is unreadable

The JSON file no longer parses (for example a half-synced or hand-edited file). worth did not overwrite it and saved a copy as `<file>.corrupt-<timestamp>`.

- **Restore latest backup** replaces it with the newest good copy from `_backups/`.
- **Start fresh** continues with an empty file. The corrupt copy is kept.

Open the `.corrupt-` copy in a text editor to recover what you can.

## A banner says a file changed outside the app

Another device, a sync tool or you edited it. **Reload** takes the version on disk and discards what this tab had. **Keep my version** writes this tab's version over it, after saving the disk version to `_backups/`.

## A new year of balances does not appear

A new `balances/{year}.csv` that appears while the app is open is not noticed until you reload the page.

## My import came out wrong

Undo it from the result screen, then re-import and check, in order: the decimal mark, the sign convention (or Money out / Money in columns), the date format. See [Importing Bank CSVs](Importing-Bank-CSVs). If rows were skipped as duplicates and should not be, turn off **Skip duplicates**; if you are re-importing a corrected file, use **Replace existing months**.

## Dates look swapped (03/04 vs 04/03)

Choose the correct date format in the Columns step. For ambiguous dates worth asks rather than guesses.

## Totals on Home look too low or too high

- Check for a **Partial month** on the Details view.
- Check that every account's **Asset / Liability** setting is right. Liabilities subtract.
- Check that accounts are tagged FI or GW as intended. FI progress counts FI-tagged accounts only.
- Inactive accounts are not expected in check-ins.

## Income, savings rate or Annual Review are empty

Income categories must be in a group of type income. See [Cashflow](Cashflow#groups).

## Search finds nothing

Search is built from your loaded data. Wait for the page to finish loading, then try again. Press Cmd/Ctrl+K to open it.

## The app looks unstyled or fonts differ

The Inter font loads from Google Fonts. If that is blocked on your network, the app falls back to a system font and still works.

## Still stuck?

Open an [issue](https://github.com/dutta14/worth/issues) with your browser and version, what you did and what you saw. Do not attach your data files; use demo data to reproduce.
