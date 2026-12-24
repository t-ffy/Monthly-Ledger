# Monthly Ledger

A personal finance app that runs entirely in the browser. Track monthly income and expenses, set spending limits per category, and save toward goals.

**Your data never leaves your device.** There is no account, no server and no sync. Everything is stored in the browser on the device you use, so each person who opens the app on their own phone or computer has their own private ledger.

## Features

- **Dashboard**: leads with money waiting in **To assign** and what's **Left to spend** across your accounts, plus a **Getting started** list on new devices, your accounts needing attention first, a plain-language monthly summary and recent activity.
- **Income and Expenses**: add entries with a description, amount, category and date, browse them month by month, and edit inline or delete any entry with Undo.
- **Repeating entries**: tick **Repeat every month** for salary, rent, subscriptions and bills. Each month they appear in a due list to add with one tap (or skip), spot entries already added by hand, and can be edited or stopped at any time (with Undo).
- **Accounts and income sources**: pick your own accounts on a new device, manage accounts under **Manage accounts** on the **Accounts** page, and manage income sources on the **Income sources** page (or add one straight from the entry form). Changes apply to past entries too.
- **Accounts (envelope budgeting)**: income lands in **To assign**, and you move it into accounts such as Groceries or Rent. Expenses are paid from an account, unspent money rolls over to the next month, and **Fund accounts** fills each account from To assign in one tap (each account chooses whether to add its monthly budget or top up to it). **Move money** shifts money between accounts, for example to cover overspending. Each account has a statement with a running balance. Budget bars turn amber at 80% of an account's monthly budget and red when you go over.
- **Account pages**: each account leads with what's left to spend and its monthly budget, followed by a statement with a running balance. Edit or remove any record from the statement; removals can be undone.
- **Settings**: choose the **New** or **Classic** account page layout under **Styles** (saved per device), set your currency, and replay the walkthrough.
- **First-run walkthrough**: a one-minute introduction on a new device, skippable and replayable.
- **Savings goals**: a goal is an account with a target amount and an optional target date. Add money to it from To assign and track the percentage saved and the amount remaining.
- **Backup and restore**: download all your data as one file, and restore it on the same or a new device. The dashboard reminds you if you haven't backed up in 30 days.
- Installable on phones and desktops, and works offline after the first visit.
- Light and dark themes that follow your device setting.
- Choice of currency.

## Using it

### Open it on a website (recommended)

Host the folder on any static web host. For GitHub Pages:

1. In this repository, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save.
3. After a minute the app is live at `https://<your-username>.github.io/<repository-name>/`.

Share that link with anyone who should use the app. Each person's data stays on their own device.

### Install it like an app

When the browser allows it, the app offers an **Install** button itself: a banner at the top of the page and, on wider screens, an **Install app** button in the sidebar. On iPhone and iPad it shows the steps instead. You can also install from the browser:

- **Android (Chrome)**: tap the menu (⋮), then **Install app** or **Add to Home screen**, then **Install**.
- **iPhone/iPad (Safari or Chrome)**: tap **Share**, then **Add to Home Screen**. Chrome has Share at the top right of the address bar.
- **Desktop (Chrome or Edge)**: click the install icon in the address bar, or the menu, then **Cast, save and share → Install page as app**.

If no install option appears, the app may already be installed on that device (Chrome then offers **Open in app** instead), or the browser may be in a private or incognito window, where installing isn't available.

### Run it locally

Any static file server works. With Python:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly from disk also works, but offline support and installing need `http://localhost` or `https://`.

## Where the data lives

- Entries, accounts, money moves, repeating items, budgets and your currency are saved in the browser's `localStorage` under the key `monthly-ledger-v1`. Use **Backup & restore** to keep a copy elsewhere or move it to another device.
- Data is separate for each device, and for each browser on that device. People sharing one device and browser share one ledger.
- The app asks the browser to keep its storage persistent, but **clearing your browser's site data deletes your ledger**, and so does uninstalling the app on some phones.
- The first time the app opens on a device, the ledger is empty. To explore with made-up data first, use **Explore with a sample month instead** under the **Getting started** list on the dashboard; those entries are marked as examples and **Clear examples** removes them (along with untouched sample budgets and unused sample accounts).

## Upcoming updates

Planned improvements are listed in [ROADMAP.md](ROADMAP.md).

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | App name, icons and colours used when installing |
| `sw.js` | Service worker that caches the app for offline use and installs updates |
| `version.json` | Current version number and release note shown in the update prompt |
| `scripts/release.py` | Stamps a new version into `sw.js` and `version.json` |
| `icons/` | App icons (SVG sources and PNG exports) |

## Updates

Each time the app opens with an internet connection (and whenever the connection comes back, or after it has been in the background for 30 minutes), it checks the published site for a newer version. With no connection it skips the check and runs from its offline copy as usual.

- **In a browser tab**, a new version is applied automatically and the page reloads. If someone is typing into a form at that moment, the update waits until they leave or reopen the page, so nothing they typed is lost.
- **In an installed copy** (added to the home screen or installed from the browser), a prompt shows the new version number and what changed, with **Update now** and **Later**. Choosing **Later** asks again the next time the app opens.
- Updates never touch saved data: entries, budgets and goals stay on the device.
- The running version is shown at the bottom of the sidebar on wider screens.

### Publishing an update

1. Make your changes.
2. Stamp a new version number and a one-line description of what changed:

   ```bash
   python3 scripts/release.py 1.2.0 "Adds export to CSV."
   ```

   This updates `VERSION` in `sw.js` and the details in `version.json`, which is what the update prompt shows. Without Python, edit those two files by hand and keep the version numbers identical.
3. Optionally, write fuller release notes in `release-notes/<version>.md` (for example `release-notes/1.2.0.md`).
4. Commit and push to `main`. GitHub Pages republishes the site within a few minutes, and each device picks up the update the next time it opens online.

A GitHub Actions workflow (`.github/workflows/release.yml`) then creates a GitHub release named `v<version>` automatically. It uses `release-notes/<version>.md` if it exists, or the note in `version.json` otherwise. A version that already has a release is skipped. You can also run it by hand from the **Actions** tab.

Changes pushed without a new version number are not delivered to devices that already have the app, because they keep running their offline copy.
