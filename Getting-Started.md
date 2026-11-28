# Getting Started

From an empty folder to a populated dashboard in about five minutes.

## Before you begin

- Use **Chrome or Edge on a desktop**. worth stores data with the File System Access API, which Firefox, Safari and mobile browsers do not offer. The folder picker screen says so if your browser cannot do it.
- Nothing to install and no sign-up.

## 1. Choose your data folder

Open [anindya.dev/worth](https://anindya.dev/worth). The first screen asks you to choose a data folder.

![Choose your data folder](https://raw.githubusercontent.com/wiki/dutta14/worth/images/quickstart-1.png)

Click **Choose Folder**, pick (or create) an empty folder, and allow read and write access when the browser asks. worth remembers the folder and reconnects on your next visit. You can change or disconnect it any time in [Settings](Settings).

Just looking around? Click **Explore with demo data** instead. Nothing is written to disk. You can also toggle demo mode later with Cmd/Ctrl+D.

## 2. Follow the setup guide

A fresh Home page shows a four-step setup guide. Dismiss it at any time.

![Empty Home with the setup guide](https://raw.githubusercontent.com/wiki/dutta14/worth/images/quickstart-2.png)

1. Add accounts
2. Record your first balance
3. Set a goal
4. Import your first budget

## 3. Add your first account

Go to **Wealth → Dashboard → Accounts** and click **+ Add Account**. Start with an account you actually look at every month.

![Add account form](https://raw.githubusercontent.com/wiki/dutta14/worth/images/quickstart-3.png)

| Field | What it does |
| --- | --- |
| Account Name | Required. Also shown in search. |
| Institution, Group | Optional. Groups roll accounts up on the dashboard. |
| Goal Allocation | **FI** (financial independence) or **GW** (generational wealth). Decides which goal the account counts toward. |
| Type | Retirement, Non-retirement, Liquid or Illiquid. |
| Owner | You, Joint, or your partner (the partner option appears once a partner is set in Profile). |
| Status | Active or Inactive. Only active accounts are expected in a monthly check-in. |
| Asset / Liability | Liabilities (loans, mortgages) subtract from net worth. |
| Asset Allocation | Cash, US Stock, Intl Stock, Bonds, Real Estate, Others or Debt. Feeds the [Allocation](Wealth#allocation) charts. |

## 4. Enter a monthly balance

Open **Wealth → Dashboard → Details**, pick the month, and click **+ Add Entry**. Details prefills from the previous month and marks every account you have not updated.

![Details view with a partial month](https://raw.githubusercontent.com/wiki/dutta14/worth/images/quickstart-4.png)

A month where some accounts have no entry is labelled **Partial month** and is left out of the trend charts until you finish it. A balance of zero counts as an entry.

## 5. Let the rest unfold

Go back Home. Net worth, charts, goals and allocation start to take shape.

![Home with one account](https://raw.githubusercontent.com/wiki/dutta14/worth/images/quickstart-5.png)

You do not need every page. worth works as just a net worth tracker, or just a budget tool, or just a place to keep tax documents.

## Your monthly routine

The **check-in strip** at the top of Home tells you when the latest month needs attention:

| State | Meaning | Button |
| --- | --- | --- |
| Partial | An account you track has no entry for the month | Finish *Month* |
| Due | A complete month earlier than last month has not been recorded | Start *Month* check-in |
| Future only | Only months that have not ended yet are missing | Review months |

Partial and due prompts can be snoozed for 7 days. A month is also flagged as **stale** when more than 35 days have passed since it ended.

Next: [Planning](Planning), [Wealth](Wealth), [Cashflow](Cashflow).
