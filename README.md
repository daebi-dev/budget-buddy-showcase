<p align="center">
  <img src="assets/icon.png" width="120" alt="Budget Buddy app icon">
</p>

<h1 align="center">Budget Buddy</h1>

<p align="center">
  <b>A private, offline budgeting app for iPhone and iPad, built around the 50/30/20 rule.</b><br>
  Swift · SwiftUI · SwiftData · Swift Charts · Swift Testing
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Platforms-iOS%20%7C%20iPadOS%2018%2B-000000?logo=apple&logoColor=white" alt="iOS and iPadOS 18+">
  <img src="https://img.shields.io/badge/Tests-31-2EA44F" alt="31 tests">
  <img src="https://img.shields.io/badge/Status-personal%20project-F2C94C" alt="Personal project">
</p>

> **About this page.** I built Budget Buddy for my own daily life. I am considering releasing it publicly, so the source code stays private for now. This page shows what the app does and how it is built.

<p align="center">
  <img src="screenshots/dashboard.png" width="200" alt="Dashboard with budget rings">
  <img src="screenshots/breakdown.png" width="200" alt="Breakdown of income as pie chart">
  <img src="screenshots/transactions.png" width="200" alt="Transactions grouped by bucket">
  <img src="screenshots/goals.png" width="200" alt="Savings goals">
</p>
<p align="center">
  <img src="screenshots/ipad-statistics.png" width="820" alt="Statistics on iPad">
</p>

## Why I built it

Every month the same question: *where did my money go?* Spreadsheets felt like homework, and banking apps only show what has already happened.

The 50/30/20 rule finally gave me something simple to follow. I wanted to see at a glance whether I was on track, without an account, ads or sharing my finances with a server. Budget Buddy is the app I wanted for that.

## What it does

The 50/30/20 rule splits net income into **50 % needs, 30 % wants and 20 % savings and debt repayment**. Budget Buddy makes that rule visible every day.

- **Dashboard with budget rings** for each bucket, plus a detail page with a pie chart over the income and a month picker
- **Income and expenses**, grouped by bucket (needs, wants, savings)
- **Custom split:** 50/30/20 is the default, any other split works too
- **Recurring income and expenses:** future months already show them as "planned"
- **Savings goals**, monthly report, history and statistics
- **Reminders** to log expenses daily and to check the budget at the start of each month
- **Private by design:** everything stays on the device. No account, no server, no tracking.

## Engineering highlights

- **Derived, not stored.** All monthly figures (target vs. actual per bucket, spent, saved, still available) are computed from income and transactions on the fly. Nothing is cached in the database, so every value updates the moment a transaction changes and can never drift out of sync.
- **Recurring transactions as a preview.** Future months show expected recurring expenses without saving them. The real transaction is only created when the month starts, and preview and monthly rollover share the same matching rules, so the preview and the real month always match.
- **Rounding to the cent.** Amounts are rounded to the cent where it matters, so a fully planned month never shows as overspent because of floating-point leftovers.
- **Time zone safe.** Month boundaries are calculated in the user's calendar, and a dedicated test runs in a different time zone (America/New_York) to prove it, because on a German device the test would always pass.
- **Feature-based SwiftUI architecture:** Dashboard, Transactions, Income, Goals, Statistics, Summary and Settings are separate feature modules on top of shared models and pure calculation helpers.

### Testing

**31 tests** with Swift Testing cover budget math, money formatting, income plans, recurring rules, month rollover, saving and time zone behaviour.

```text
Budget Buddy/
├── Features/      Dashboard · Transactions · Income · Goals · Statistics · Summary · Settings
├── Models/        SwiftData models (income, expenses, categories, savings goals)
├── Support/       pure logic: MonthBudget, BudgetSplit, RecurringPlan, IncomePlan, ...
└── Components/    shared UI, theme, logo
```

## Tech stack

| Area | Technology |
|---|---|
| Language | Swift |
| UI | SwiftUI (iPhone and iPad layouts) |
| Persistence | SwiftData, fully local |
| Charts | Swift Charts |
| Platform APIs | UserNotifications |
| Testing | Swift Testing, Xcode test runner |

## Numbers

| | |
|---|---|
| Swift code | ~4,900 lines in 35 files |
| Automated tests | 31 |
| Minimum OS | iOS / iPadOS 18 |
| Language of the app | German |

## Status

In daily use and still growing.

## Contact

Built by **Ebenezer**, software engineer in Hamburg. The case study on my website explains the app in more detail: [budget-buddy](https://ebenezer.daebi.workers.dev/projekte/budget-buddy). For questions or feedback, use the [contact form](https://ebenezer.daebi.workers.dev/#kontakt).

<sub>© Ebenezer. All rights reserved. This repository contains no source code of the app.</sub>
