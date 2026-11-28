# Taxes and Drive

## Taxes

![Taxes](https://raw.githubusercontent.com/wiki/dutta14/worth/images/taxes.png)

**Planning → Taxes** is a yearly checklist of the documents you need to file, with the files themselves stored next to it.

- Pick a year. Items are grouped into **Primary**, **Partner** (if you set a partner in Profile) and **Joint** sections, plus a tax-return section.
- Each item has a category: **paystub**, **account**, **tax-return** or **custom**. Account items can be linked to accounts from the Wealth dashboard.
- Attach files to an item. The upload limit is 10 MB per file.
- Use **+ From Accounts** in an owner section to add items based on that person's accounts.
- Use **Save as Template** to reuse the checklist, and **Delete Year** to remove one.

### Templates

Save a year's checklist as a template and import it into next year. Templates carry labels, owners and categories only. Attached files and links never carry over.

### Where it is stored

| Path | Contents |
| --- | --- |
| `taxes/{year}.json` | The checklist for that year |
| `taxes/templates.json` | Saved templates |
| `taxes/{year}/files/{filename}` | The attached documents |

Attached documents are excluded from the automatic [backups](Data-Safety-Net) because they are large and are already ordinary files in your folder. Back them up with your usual tool.

## Drive

![Drive](https://raw.githubusercontent.com/wiki/dutta14/worth/images/drive.png)

**Drive** is a read-friendly file browser over the Budget and Taxes parts of your data folder.

- Switch between the **Budget** and **Taxes** trees, and navigate with breadcrumbs.
- Budget months open as tables. PDFs are embedded in the page. Other files are shown as raw text.
- **Upload** accepts CSV only and opens the [import wizard](Importing-Bank-CSVs). Dates are read from the rows, not the filename.
- **Rename** on a budget month moves it to another month.

Drive shows a constructed view of your data. It is not a general file manager, and it never touches `_backups/`.
