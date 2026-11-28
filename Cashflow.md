# Cashflow

The **Cashflow** group covers money in and out: Overview, Spreadsheet, Groups and Transactions.

## Overview

![Budget overview](https://raw.githubusercontent.com/wiki/dutta14/worth/images/budget.png)

**Cashflow → Overview** shows four KPI cards (income, expenses, net income, savings rate), a cashflow chart you can switch between Combined, Income and Expenses, and a breakdown by group and category with a Sankey-style flow. Use the **M / Q / H** buttons for monthly, quarterly or half-year views and the year arrows to move between years.

## Spreadsheet

**Cashflow → Spreadsheet** is where budget numbers are viewed and edited.

- Tabs for **Income** and **Expenses**.
- **Aggregated** mode totals by category group; **Detailed** mode shows each category.
- The **⋯** menu holds upload and other actions. If you enabled the PDF to CSV lab in [Settings](Settings), it appears here.

Months are stored under `transactions/{year}/{yyyy-mm}.csv` (see [Data Folder Layout](Data-Folder-Layout)).

## Groups

**Cashflow → Groups** manages category groups. Groups are global: they are shared by every year and stored in `budget/categories.json`.

Each group is either **income** or **expense**. An income group needs the income type or its categories will not count towards income on the Overview or the [Annual Review](Wealth#review).

## Monthly targets

![Budget targets](https://raw.githubusercontent.com/wiki/dutta14/worth/images/budget-targets.png)

Set a monthly target for an expense group in **Spreadsheet → Aggregated → Expenses**. Each group then shows how it is doing:

| Label | Meaning |
| --- | --- |
| **over** | Spent more than the target |
| **left** | The period includes this month and there is budget remaining |
| **under** | A completed period that came in below the target |
| **On target** | Exactly on target |

Targets are monthly. Changing one applies from this month on; earlier months keep the target that applied then. History is kept in `budget/targets.json`. Home's **Spending** card summarises targets and links to them with **See targets →**.

## Transactions

![Transactions](https://raw.githubusercontent.com/wiki/dutta14/worth/images/transactions.png)

**Cashflow → Transactions** lists every transaction.

- Search by description, filter by **Date** or **Category**, and choose from six sort orders.
- Reassign a category inline from the list.
- The **⋯** menu offers **Import**, **Apply rules to uncategorized**, **Rules** and **Add Transaction**.
- The Summary panel has **Download CSV**.

There is no account or merchant filter. Use search to find a merchant.

### Category rules

Rules assign categories automatically: "description contains *text*" sets the category. The first matching rule wins, rules can be reordered, and a rule never overrides a category that came with the imported file. Rules are saved in `budget/category-rules.json`.

Next: [Importing Bank CSVs](Importing-Bank-CSVs).
