# Planning

The **Planning** group in the sidebar holds your goals and the tools that stress-test them: Goals, Leverage, Pay Down, FIRE Calculator and [Taxes](Taxes-and-Drive).

## Goals

![Goals page](https://raw.githubusercontent.com/wiki/dutta14/worth/images/goals.png)

Open **Planning → Goals**. Each goal is a card showing progress, target date and projected independence date. Switch between grid and list with the toggle at the top right, narrow the list with **Filters**, and click **+ New Goal** to start one.

### FI goals and GW goals

- An **FI goal** is your financial independence target: the corpus you need at retirement so that inflation-adjusted spending lasts through your planned end of life. Progress is your FI-tagged account balances divided by that target.
- A **GW goal** (generational wealth) is a withdrawal goal tied to an FI goal, for example a lump sum you want to be able to give at a certain age.

Which goal an account feeds is decided by its **Goal Allocation** (FI or GW) on the account. See [Getting Started](Getting-Started#3-add-your-first-account).

### Creating an FI goal

The goal form has five steps: **Name**, **Timeline**, **Expenses**, **Parameters** and **Review**. You can start from a template and adjust:

| Template | Idea |
| --- | --- |
| Early Retirement | Retire at 45 on $40k/yr, lean and free |
| Standard Retirement | Classic path, retire at 60 comfortably |
| Coast FI | Front-load savings, coast from 40 |
| Fat FI | Premium lifestyle, retire at 50 |
| Barista FI | Part-time work plus investments at 50 |

### Working with goals

- **Compare** puts goals side by side.
- **Mix & Match** combines goals to see how they stack.
- **Savings Plan** estimates what you need to save to reach each FI/GW target, with an adjustable growth rate.
- **Dive Deep** opens the detailed projection for one goal.
- Duplicate a goal to try a more cautious or aggressive version.

### When a goal says "FI not reachable"

The projection looks up to 100 years ahead. If your balance never reaches the target in that window at your current savings and growth assumptions, worth shows **FI not reachable** instead of a date. Raise savings, lower expected spending, or adjust growth in the goal parameters.

Projections use the growth assumptions you set (stored in your browser as `goal-growth-settings`) and your budget's savings rate when available. They are estimates, not advice.

## FIRE Calculator

![FIRE calculator](https://raw.githubusercontent.com/wiki/dutta14/worth/images/fire-calculator.png)

**Planning → FIRE Calculator** simulates your path to financial independence. Saved simulations (the "Saved Simulations" panel) are stored in `fi-simulations.json` in your data folder.

## Leverage

**Planning → Leverage** tracks your leverage ratio (total assets ÷ total liabilities) over time and plans an acquisition. Enter a target ratio below your current one and a down payment, and it shows how much you could borrow to buy something (a loan or a property) while staying at that ratio, split across the allocations you define. It needs at least one liability account, and the history chart needs two months of data. Scenarios are stored in `leverage.json`.

## Pay Down

**Planning → Pay Down** tracks loan and credit card payoff progress. Add a loan or a credit card by name and worth tracks it against your balances. Entries are stored in `paydown-loans.json`.

## Tip

Create one practical goal and one aspirational one. A near-term target and a long-term FI goal make the page useful over two different time horizons.
