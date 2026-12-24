# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Members of the general public who want to manage their own monthly money: what comes in, what goes out, what is set aside, and what they are saving towards. The product must work for people its makers will never meet, without explanation or setup help.

People use it on phones and computers about equally: quick entries on a phone (often installed to the home screen and used on the go), and reviewing, planning and funding accounts on a computer. Each person uses it on their own device; there are no shared or multi-user ledgers.

## Product Purpose

Monthly Ledger is a personal budgeting app built on the envelope method. Income lands in **To assign**; the person moves it into **accounts** (Groceries, Rent, a holiday fund); expenses are paid out of an account; unspent money rolls over month to month. It also tracks income and expenses by month, monthly budgets per account, savings goals, and repeating items.

Success means a person always knows where their money is sitting and what they can still spend, and keeps using the app month after month because recording takes seconds.

## Positioning

- **Private by design, not by policy.** There is no account, no sign-in and no server. Everything stays in the browser on the person's own device, so there is nothing to breach, sell or shut down.
- **Works fully offline** as an installable web app, served free from a public link.
- **Every amount is accounted for.** Balances are calculated from the records themselves, so To assign plus every account balance always equals income minus expenses.

## Operating Context

- Opened from a shared link in a mobile or desktop browser, or installed to the home screen or desktop (Chrome, Edge, Android, and Safari via Add to Home Screen).
- Typical rhythm: record income and expenses as they happen; at the start of a month (or when income arrives) use **Fund accounts** and **Move money**; review the dashboard and account statements; add repeating items (salary, rent, subscriptions) with one tap each month.
- People keep their own backup files (download and restore) to recover or move to a new device; the app reminds them after 30 days without a backup.
- On iPhone and iPad, Safari tabs and home-screen apps keep separate data, so people should install first and then use only the installed app.

## Capabilities and Constraints

**Capabilities (shipped, version 1.8.1):** dashboard leading with To assign and left to spend, plus a Getting started checklist and plain-language insights; income and expense entry with inline edit, delete, undo and monthly repeats (with duplicate detection and editable destination account for repeating income); user-chosen accounts with balances, monthly budgets (amber at 80%, red when over), per-account funding mode (add the budget or top up to it), Fund accounts, Move money and per-account statements with a running balance and New/Classic layout options; savings goals as accounts with a target and optional date; income sources page and Manage accounts panel (add, rename, hide, merge, delete when unused); backup and restore with format conversion for older backups and a put-it-back copy; ten selectable currencies; light and dark themes; More tab on phones; automatic updates (applied straight away in a browser tab, offered with a prompt in an installed copy).

**Technical constraints:**
- A single static `index.html` (markup, styles and script), plus `sw.js`, `manifest.webmanifest` and icons. No build step, framework or backend.
- Hosted on GitHub Pages from the `main` branch of `t-ffy/Monthly-Ledger`.
- All data lives in `localStorage` under `monthly-ledger-v1`. Saved-data and backup formats are versioned, and every release must convert older data and older backups without loss.
- Releases are cut by bumping the version with `scripts/release.py`; devices only update when the version changes, and a GitHub Actions workflow creates the matching release.
- The only external resource is Google Fonts, cached for offline use.

**Terminology** (use consistently in the interface): To assign, account, income source, money move, monthly budget, Fund accounts, Move money, savings goal, repeating item, Backup & restore.

**Not decided:** support for multiple currencies in one ledger; multiple profiles or ledgers on one device; any optional sync between devices (it must never compromise the no-account, on-device principle).

## Brand Commitments

- Name: **Monthly Ledger** (short name "Ledger" on home screens).
- Voice: plain, direct, everyday language about money; calm and practical, never alarming or salesy; no finance jargon where an ordinary word works.
- Existing app icon in `icons/`.

## Evidence on Hand

No testimonials, user counts, reviews, press or usage data exist. Do not invent any. The live app at https://t-ffy.github.io/Monthly-Ledger/ and its GitHub releases are the only public evidence.

## Product Principles

1. **Private by default.** Data stays on the person's device with no account; nothing is collected or sent anywhere.
2. **Works fully offline.** Every core task works without a connection; updates arrive quietly when one exists.
3. **Every amount is accounted for.** Income is assigned to accounts, and balances always add up and can be traced in a statement.
4. **Plain language over finance jargon.** Say what happens in words anyone understands.
