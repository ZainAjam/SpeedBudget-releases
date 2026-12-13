# Speed Budget

**A fast, simple budgeting app for Windows.** You decide what each month's money is for, type in your transactions as
they happen, and see at a glance what is left on every budget item. Your budget stays on your own PC.

> Speed Budget is a pre-release (version 0.9). It works and is in daily use, but expect rough edges, and keep backups
> of anything you care about (the app makes one for you every day).

## Download

Get it from the **[Releases page](https://github.com/ZainAjam/SpeedBudget-releases/releases)**. Each release has:

| File | What it is |
|---|---|
| `SpeedBudget-App-win-Setup.exe` | The installer. Most people want this one. |
| `SpeedBudget-App-win-Portable.zip` | The app without an installer. |
| `RELEASES`, `releases.win.json`, `.nupkg` | Update files used by the app. You do not need to download these. |

You need 64-bit Windows 10 (version 1809 or later) or Windows 11.

## Install

1. Download `SpeedBudget-App-win-Setup.exe` from the newest release.
2. Run it. It installs for your own account only, so it needs no administrator rights.
3. Windows may warn you the first time ("Windows protected your PC") because the installer is not signed with a paid
   certificate. Choose **More info**, then **Run anyway**.

To uninstall, use Settings > Apps > Installed apps in Windows. Your data is kept.

## What it does

- **Plan every month.** Give each budget item an amount and see what was spent and what is left, up to a year ahead.
- **Months you draw yourself.** A month starts where you put its line in the transaction list, such as on payday.
- **Fast transaction entry.** The app remembers the budget item and account you last used with each counterparty.
- **Split transactions and transfers** between accounts.
- **Budget accounts and tracking accounts,** for example a savings account and a retirement fund.
- **Move and cover money** between budget items, and hold income for next month.
- **Filter like in Excel,** and undo and redo on any screen.
- **Safe by default.** One file on your PC, an automatic backup every day, CSV and JSON export, and no account needed.

## A look at the app

*The pictures use made-up example data.*

![The Budget screen showing four months side by side](images/budget.png)

![A bank account's transactions](images/transactions.png)

![The setup wizard on first run](images/wizard.png)

## Your data

Everything is kept in a single file on your PC, in `%LocalAppData%\SpeedBudget-Data`. You can back up, restore and
export it from **App Settings**.

## Questions and problems

Please [open an issue](https://github.com/ZainAjam/SpeedBudget-releases/issues) and say what you did and what you
expected.

## Licence

Copyright (c) 2026 Zain Ajam. All rights reserved. You are welcome to download and use the app for your own
budgeting. This page holds downloads only; the source code is not published here.
