# Upcoming updates

Planned improvements, roughly in priority order.

## Released

- **1.8.1**: reliability and consistency fixes from the code review: backup restore now keeps each account's funding choice (`add` vs `topup`), validates calendar dates and cleans up sample accounts/budgets properly; update notifications no longer break toasts or defer endlessly in Classic layout; invalid budget/target typing never wipes saved values; storage-full errors roll back instead of showing false success; editing a savings contribution checks available balance; Move money checks the entered date's month and supports Undo alongside skipping/stopping repeats, deleting unused accounts and goal changes; repeating income items can change their destination account; broken links, screen-reader header labels, iOS status bar contrast, dead code and outdated docs are fixed.
- **1.8.0**: from the first whole-app critique: you pick your own accounts on a new device, a Getting started list, a Dashboard that leads with To assign and what's left to spend, a funding choice per account (add the budget, or top up to it), forms that clear after Add and never preselect the wrong account, Undo for adding, funding, merging, restoring and budget changes, repeating items that spot a duplicate, inline editing on Income and Expenses, a More tab on phones and clearer form fields.
- **1.7.0**: from the third account-page critique: money can't go below zero from the move forms, expenses and income edit in place on the statement, a quieter budget bar, amounts with a decimal comma, safer removing and hiding, a statement filter, keyboard shortcuts and a short "How this account works".
- **1.6.1**: every finding from the second account-page critique: one meaning of "left", plain-language warnings and confirmations, stronger Undo, statement edits that return to the account, skip link and phone tap targets, Classic tidy-ups.
- **1.6.0**: a clearer account page (with a Classic option in Settings → Styles), Undo, editable money moves, add/move-out forms with overdraw warnings, a first-run walkthrough, and keyboard and screen-reader improvements, from the Impeccable critique of the account page.
- **1.5.0**: categories become accounts (envelope budgeting). Income lands in To assign; Fund accounts and Move money put it into accounts; expenses come out of them; balances roll over; each account has a statement. Savings goals are accounts with a target.
- **1.4.0**: your own categories. Add, rename, hide and merge income and expense categories; every category has a permanent id.
- **1.3.0**: back up and restore (with a 30-day reminder), edit entries, goals and contributions, and repeating monthly entries.

## Planned

### More insight from the same data
- **Trends over time:** income against expenses for the last 6 to 12 months, and how each category changes month to month.
- **Search and filters:** find entries by description; filter by category or amount.
- **Spreadsheet export:** a CSV file for Excel or Google Sheets.

### Sharing devices
- **PIN or passcode lock** for shared or borrowed devices.
- **Multiple profiles on one device**, so people sharing a tablet keep separate ledgers.

### Behind the scenes
- **Automated tests** that run on GitHub with every push, covering saving, budgets, goals and updates.
- **Split the single file** into separate style and script files as the app grows.
- **Accessibility pass:** screen reader labels, keyboard navigation and colour contrast.
