# worth

**Your money, on your own disk, and nowhere else.**

worth is a personal finance app for one person. It runs in your browser and keeps everything (accounts, balances, transactions, goals, tax documents) as plain files in a folder you choose on your own machine. There is no account to create, no server, and no analytics.

[**Open the app**](https://anindya.dev/worth) (Chrome or Edge on desktop) · [Source](https://github.com/dutta14/worth) · [Issues](https://github.com/dutta14/worth/issues)

![Home dashboard](https://raw.githubusercontent.com/wiki/dutta14/worth/images/home-light.png)

## Start here

| I want to... | Go to |
| --- | --- |
| Try it for the first time | [Getting Started](Getting-Started) |
| See what each part of the app does | [Planning](Planning), [Wealth](Wealth), [Cashflow](Cashflow) |
| Bring in a bank export | [Importing Bank CSVs](Importing-Bank-CSVs) |
| Know exactly where my data lives | [Privacy and Data](Privacy-and-Data), [Data Folder Layout](Data-Folder-Layout) |
| Fix something that looks wrong | [Troubleshooting](Troubleshooting) |
| Contribute code | [Architecture](Architecture), [Development Setup](Development-Setup) |

## Why this exists

Most finance apps want your bank login, your email and a monthly fee, and then keep your numbers on their servers. worth takes the opposite position. It runs in your browser, and your data is a folder of plain files (JSON and CSV) on your own disk, readable by any backup tool you already trust: Time Machine, Dropbox, iCloud Drive, git, rsync.

There is no account, no server run by the project, and no analytics. Outside requests are limited to a public feature-flag file and a web font, and neither carries your data. Details are in [Privacy and Data](Privacy-and-Data).

## Wiki map

**Using worth**
- [Getting Started](Getting-Started): from an empty folder to a populated dashboard
- [Planning](Planning): goals, FIRE calculator, leverage, pay down
- [Wealth](Wealth): net worth dashboard, allocation, growth, annual review
- [Cashflow](Cashflow): overview, spreadsheet, monthly targets, transactions
- [Importing Bank CSVs](Importing-Bank-CSVs): the import wizard, end to end
- [Taxes and Drive](Taxes-and-Drive): a yearly tax binder and the file browser
- [Search and Shortcuts](Search-and-Shortcuts)
- [Settings](Settings)

**Your data**
- [Privacy and Data](Privacy-and-Data)
- [Data Folder Layout](Data-Folder-Layout)
- [Data Safety Net](Data-Safety-Net)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)

**Contributing**
- [Architecture](Architecture), [Development Setup](Development-Setup), [Testing](Testing)
- [Feature Flags](Feature-Flags), [CI and Deployment](CI-and-Deployment)
- [Screenshots](Screenshots), [Specs and Roadmap](Specs-and-Roadmap)

worth is open source under the [MIT license](https://github.com/dutta14/worth/blob/main/LICENSE).
