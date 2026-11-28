# Settings

Open **Settings** from the sidebar.

![Settings](https://raw.githubusercontent.com/wiki/dutta14/worth/images/settings.png)

| Pane | What it holds |
| --- | --- |
| **Profile** | Your name, birthday and photo. Add a partner to unlock the Partner owner option on accounts and tax items. Stored in `profile.json`. |
| **Data Folder** | The folder worth is connected to. **Change Folder** switches to another, **Disconnect** forgets this one. Also lists backups you can restore. |
| **Appearance** | Light or Dark, and an accent colour. |
| **Advanced** | **Allow CSV imports & resets**: off by default. It guards bulk account CSV imports and resets so they cannot happen by accident. |
| **Labs** | **PDF to CSV** (shows a PDF converter in the Spreadsheet upload menu) and **Demo Mode**. |
| **Feature Flags** | Developer pane, shown only when the flag system has an admin token. The shipped app does not supply one, so you will not normally see it. See [Feature Flags](Feature-Flags). |

## Browser-only preferences

Preferences that are about this browser rather than your money are kept in `localStorage`: dark mode, accent colour, whether the sidebar groups are open, Home card order, the check-in snooze, whether the setup guide was dismissed, and goal view and growth settings. Your financial data is never kept there. See [Privacy and Data](Privacy-and-Data).

Because these are per browser, a second browser or device starts with defaults even when it opens the same data folder.

## Changing your data folder

1. Settings → Data Folder → **Change Folder**.
2. Choose the new folder.

worth does not copy data between folders. To move, copy the files yourself first (see [Data Folder Layout](Data-Folder-Layout)), or start fresh.

## Demo mode

Demo Mode (Settings → Labs, or Cmd/Ctrl+D) swaps in sample data so you can explore or take screenshots. It never writes to your folder.
