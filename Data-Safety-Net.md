# Data Safety Net

worth stores your money as plain files, so the app takes extra care not to lose or overwrite them silently. The safety net covers four failure modes and has no network component.

## What it protects against

| Risk | What worth does |
| --- | --- |
| You close the tab with an edit still waiting to be written | Pending writes are flushed on page hide and tab switch. While the safety net is on, the write delay is 120 ms instead of 300 ms |
| A write fails (permission lost, disk full, folder moved) | A banner appears and your edit stays on screen until it is saved |
| A JSON file does not parse | The app refuses to overwrite it and keeps a copy beside it as `<file>.corrupt-<timestamp>` |
| The file changed on disk since this tab loaded it (sync, another device, hand edit) | Writes to that file are held until you choose |

## Banners

One banner shows at a time, in this priority order:

| Situation | What you see | Buttons |
| --- | --- | --- |
| Folder permission lost | The browser revoked access | **Reconnect folder** or **Choose folder again** |
| A write failed | Your latest change is not saved yet | **Try again** |
| A file is unreadable | worth will not overwrite it | **Restore latest backup** or **Start fresh** |
| A file changed outside the app | Someone or something edited it | **Reload** (take the disk version) or **Keep my version** (overwrite it) |

Failures use an alert role so screen readers announce them. If you pick **Keep my version**, the disk version it replaces is first copied to `_backups/`.

## Backups

Backups are copies of your data files in `_backups/`:

- Each file is copied the first time it is written in a session, then at most every 6 hours.
- worth keeps the 10 most recent copies per file and skips a copy identical to one it already has.
- Copies live at `_backups/<path without extension>/<timestamp>.<ext>`, for example `_backups/balances/2026/<timestamp>.csv`. A copy marked `-unsaved` holds an edit that was not yet on disk.
- `_backups/README.txt` explains the folder.
- Not included: `_backups/` itself, `budget/summary-cache.json`, tax documents, and empty files.

Restore from **Settings → Data Folder → Backups**, or just copy a file back by hand.

## Checking for outside changes

Whenever you return to the tab, worth compares what is on disk with what it last read. These checks are throttled to once every 5 seconds. Changes are detected by file size and modification time, which also covers sync tools that rewrite files in place.

## Several tabs

Writes go through the browser's Web Locks API and a `filestore-sync` BroadcastChannel so two tabs on the same folder do not interleave writes, and each tab learns about the other's saves.

## Limits

- A brand-new file that shows up in the folder while the app is open is not noticed until reload.
- Backups protect against mistakes, not against losing the whole disk. Keep a copy elsewhere.

Design history: `docs/specs/data-safety-net.md` in the repository. See also [Troubleshooting](Troubleshooting).
