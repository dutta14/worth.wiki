# FAQ

## Which browsers work?

Chrome and Edge on desktop. worth uses the File System Access API to read and write your folder. Firefox, Safari and mobile browsers do not support picking a folder this way. You can still try the app there with demo data.

## Does worth connect to my bank?

No. You import CSV exports from your bank, or type numbers in yourself. See [Importing Bank CSVs](Importing-Bank-CSVs).

## Where is my data?

In the folder you picked, as plain JSON and CSV. See [Data Folder Layout](Data-Folder-Layout) and [Privacy and Data](Privacy-and-Data).

## Is my data encrypted?

No. The files are readable by anything that can read the folder. Use disk encryption and a locked OS account. An older encryption feature was removed; its spec is kept as superseded in the repository.

## Can I use it on two devices?

Yes, by putting the data folder in something that syncs, such as iCloud Drive, Dropbox or Syncthing, and picking the same folder on each device. Use one device at a time. If a file changes underneath an open tab, worth asks whether to **Reload** or **Keep my version**. Preferences such as theme and sidebar state are per browser and do not sync.

## Can I use it on my phone?

Not to pick a folder. The layout is responsive, so demo data works, but the data folder needs desktop Chrome or Edge.

## What happens if I clear my browser data?

Your folder is untouched. You lose the folder connection and browser-only preferences, then choose the folder again.

## How do I move to a new computer?

Copy the data folder, open the app in Chrome or Edge, and choose it.

## How do I start over?

**Settings → Data Folder → Change Folder** and pick an empty folder, or delete the files you want gone. Your old folder is not modified.

## Why does a goal say "FI not reachable"?

The projection looks up to 100 years ahead and your balance never reaches the target at the current savings and growth assumptions. See [Planning](Planning#when-a-goal-says-fi-not-reachable).

## Why is a month missing from my charts?

It is probably a **Partial month**: some active accounts have no entry. Finish it from Wealth → Dashboard → Details. A balance of zero counts as an entry.

## Why do my income or spending numbers look empty?

Income needs a category group of type income. Check **Cashflow → Groups**. See [Cashflow](Cashflow).

## Why can't I find the CSV import for accounts?

Account CSV imports and resets are off by default. Enable **Allow CSV imports & resets** under [Settings → Advanced](Settings).

## Is this financial advice?

No. Projections are estimates from the assumptions you enter.

## How do I report a bug or suggest something?

Open an issue at [github.com/dutta14/worth/issues](https://github.com/dutta14/worth/issues). Please leave your financial files out of it. Describe the problem or attach a screenshot of demo data instead.
