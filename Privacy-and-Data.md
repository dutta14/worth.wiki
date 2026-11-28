# Privacy and Data

## The short version

- Your financial data is stored **only in the folder you chose**, as plain JSON and CSV files.
- There is no account, no server run by the project, and no analytics or tracking scripts.
- Beyond loading the page itself, the app makes **two kinds of outside requests**: an anonymous fetch of a feature-flag file from GitHub, and the Inter typeface from Google Fonts. Neither sends any of your data.
- Nothing is encrypted by worth. Protect the folder the way you protect any file of financial records (disk encryption, a locked account).

## Where your data lives

| Where | What | Notes |
| --- | --- | --- |
| Your data folder | Accounts, balances, goals, budgets, transactions, tax documents, backups | Plain files. See [Data Folder Layout](Data-Folder-Layout) |
| Browser `localStorage` | Preferences only: theme, accent, sidebar state, Home card order, snooze and dismissal flags | No financial data. An ESLint rule (`no-direct-storage-access`) fails the build if code tries to store user data there |
| Browser IndexedDB | A permission handle for your chosen folder | So the app can reconnect without asking you to re-pick. It contains no file contents |

Clearing browser data forgets the folder connection and preferences, but never touches the folder itself. Reconnect and carry on.

## Outside requests

**Feature-flag file.** On startup the app calls:

```
GET https://api.github.com/repos/dutta14/worth/contents/feature-flags.json
```

This reads a public rollout file from this repository so the project can switch features on gradually (see [Feature Flags](Feature-Flags)). The request carries no cookies, no token and none of your data. The result is cached in your browser, and if the request fails the app works normally with defaults.

**Web font.** `index.html` loads the Inter typeface from `fonts.googleapis.com` and `fonts.gstatic.com`. Google can see your IP address and user agent for that request.

**The page itself.** The app and its assets are served from GitHub Pages, so GitHub can see that you loaded the page, like any website.

No request includes your balances, transactions, goals or file names. You can verify this in your browser's network panel, or by searching the source for `fetch(` and `index.html`.

## What the app can access

The File System Access API lets the app read and write inside the single folder you picked, and nothing else. The browser asks for permission and may ask again after a restart. You can revoke access at any time from the browser or with **Settings → Data Folder → Disconnect**.

## Backups and sync

Because your data is plain files, any tool you already use works: Time Machine, iCloud Drive, Dropbox, Syncthing, git, rsync. Two cautions:

- Do not edit the same folder from two devices at the same moment. worth detects external changes and asks what to do (see [Data Safety Net](Data-Safety-Net)).
- If the folder is in git, add `_backups/` and `*.corrupt-*` to `.gitignore`, and think carefully before pushing financial records to a remote.

## Deleting everything

Delete the data folder. If you want to clear browser traces too, clear the site's data for the app in your browser settings.
