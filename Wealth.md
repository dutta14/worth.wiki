# Wealth

The **Wealth** group answers "how much do I have and how is it changing?": Dashboard, Allocation, Growth and Review.

## Dashboard

**Wealth → Dashboard** has four views, switched at the top of the page:

| View | Use it to |
| --- | --- |
| **Charts** | See net worth, FI vs GW progress, and assets vs liabilities over time |
| **Details** | Enter and edit balances month by month |
| **Spreadsheet** | See every account across every month in one grid |
| **Accounts** | Add, edit, group and bulk-edit accounts |

![Dashboard, Spreadsheet view](https://raw.githubusercontent.com/wiki/dutta14/worth/images/networth.png)

Balances are saved per year in `balances/{year}.csv` (`month,accountId,balance`). A month with some accounts missing is a **Partial month**: it shows a badge and is kept out of trend charts until completed.

Account CSV import and bulk reset are switched off by default. Turn on **Allow CSV imports & resets** under [Settings → Advanced](Settings) if you need them.

## Allocation

**Wealth → Allocation** has two tabs.

![Allocation](https://raw.githubusercontent.com/wiki/dutta14/worth/images/allocation.png)

- **Breakdown** shows your holdings by asset class (cash, US stock, international stock, bonds, real estate, others, debt) from each account's Asset Allocation.
- **My Allocation** lets you define your own target ratio with 2 to 6 groups, or start from a preset: Stock vs Bond, US vs International, Equity vs Fixed Income, Growth vs Defensive. The **Rebalance** panel then suggests the transfers needed to move toward your target. It only suggests; it never moves anything.

Custom ratios are saved in `allocation.json`.

## Growth

**Wealth → Growth** is a year-by-year tracker with a card per year. The **Savings** tab shows net worth, net income, expenses, savings and growth; the **Income** tab shows gross income, taxes, tax rate and net income. Year-over-year changes can be shown in dollars or percent. Figures come from your balances and budget, and some cells can be overridden by hand. Overrides live in `savings-tracker-overrides.json`. Each card links to that year's review.

![Growth](https://raw.githubusercontent.com/wiki/dutta14/worth/images/growth.png)

## Review

**Wealth → Review** is your annual review for any year. By default it opens the latest year that has December balances.

![Annual review](https://raw.githubusercontent.com/wiki/dutta14/worth/images/review.png)

Sections: **Net worth**, **Income and savings**, **Spending**, **Goals** and **Notes**, each compared with the prior year. A **Things to know** panel lists data gaps, such as missing months or accounts, so you can judge how much to trust the numbers.

Export:
- **Print / PDF** uses your browser's print dialog.
- **Download CSV** saves `worth-annual-review-{year}.csv` with the columns `section,item,label,value,unit,share_percent,note`.

Income and spending sections need a categorised budget. See [Cashflow](Cashflow). Income categories must be in a group of type income.
