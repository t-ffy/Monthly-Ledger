---
name: Monthly Ledger
description: A calm, private envelope-budgeting app that runs on your own device.
colors:
  page-mist: "#f4f5f9"
  paper: "#ffffff"
  paper-raised: "#fafbfd"
  hairline: "#e3e6ef"
  track-mist: "#eef0f6"
  ink: "#151a2d"
  ink-soft: "#3d4459"
  ink-muted: "#646b83"
  field-edge: "#878ea3"
  rail-navy: "#131833"
  rail-text: "#aab2cf"
  ledger-indigo: "#3b4fd8"
  ledger-indigo-deep: "#3243c2"
  indigo-wash: "#e8ebfd"
  indigo-edge: "#c9d0f7"
  money-green: "#157a4e"
  money-green-wash: "#e1f3e9"
  overspend-red: "#c23a30"
  overspend-red-wash: "#fbe7e4"
  overspend-red-ink: "#a5291f"
  caution-amber: "#b06d00"
  caution-amber-wash: "#fcf0d8"
  caution-amber-ink: "#7f4f00"
  scrim: "rgba(13,17,32,.48)"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(26px, 3.4vw, 34px)"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.025em"
  figure:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(26px, 2.8vw, 32px)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.025em"
    fontFeature: "tnum"
  figure-hero:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(32px, 4.4vw, 44px)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.025em"
    fontFeature: "tnum"
  figure-assign:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(30px, 4vw, 40px)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.025em"
    fontFeature: "tnum"
  figure-goal:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "28px"
    fontWeight: 700
    letterSpacing: "-0.025em"
    fontFeature: "tnum"
  figure-total:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "24px"
    fontWeight: 700
    letterSpacing: "-0.02em"
    fontFeature: "tnum"
  headline:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Instrument Sans, Segoe UI, system-ui, -apple-system, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.55
  small:
    fontFamily: "Instrument Sans, Segoe UI, system-ui, -apple-system, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Instrument Sans, Segoe UI, system-ui, -apple-system, sans-serif"
    fontSize: "11.5px"
    fontWeight: 600
    letterSpacing: "0.08em"
rounded:
  xs: "8px"
  sm: "10px"
  md: "14px"
  pill: "99px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "20px"
  panel: "22px"
components:
  button-primary:
    backgroundColor: "{colors.ledger-indigo}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "11px 18px"
  button-primary-hover:
    backgroundColor: "{colors.ledger-indigo-deep}"
  button-ghost:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ledger-indigo}"
    rounded: "{rounded.sm}"
    padding: "8px 14px"
  button-ghost-hover:
    backgroundColor: "{colors.indigo-wash}"
  button-danger:
    backgroundColor: "{colors.overspend-red}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "11px 18px"
  input:
    backgroundColor: "{colors.paper-raised}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "10px 12px"
    height: "44px"
  panel:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.md}"
    padding: "{spacing.panel}"
  nav-item:
    textColor: "{colors.rail-text}"
    rounded: "{rounded.sm}"
    padding: "10px 12px"
  nav-item-active:
    backgroundColor: "{colors.ledger-indigo}"
    textColor: "{colors.paper}"
  pill-over:
    backgroundColor: "{colors.overspend-red-wash}"
    textColor: "{colors.overspend-red-ink}"
    rounded: "{rounded.pill}"
    padding: "2px 9px"
  pill-warn:
    backgroundColor: "{colors.caution-amber-wash}"
    textColor: "{colors.caution-amber-ink}"
    rounded: "{rounded.pill}"
    padding: "2px 9px"
  pill-ok:
    backgroundColor: "{colors.money-green-wash}"
    textColor: "{colors.money-green}"
    rounded: "{rounded.pill}"
    padding: "2px 9px"
  walkthrough:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "26px"
    width: "480px"
  chip:
    backgroundColor: "{colors.track-mist}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.pill}"
    padding: "2px 10px"
---

# Design System: Monthly Ledger

## Overview
**Creative North Star: "The Calm Ledger"**

Monthly Ledger is a quiet, orderly book of someone's money. Its job is to make a person feel in control of their money: every figure legible at a glance, every screen arranged the same way, and nothing on screen competing with the numbers. A dark navy frame holds the app steady, and the work happens on pale paper panels inside it. Colour is rationed: a single indigo marks what you can press or where you are, and green, amber and red appear only when money itself needs attention.

The mood is **trustworthy, friendly and efficient**. Trustworthy comes from precise, tabular figures, a fixed structure and plain words. Friendly comes from soft rounded panels, generous spacing and an empty-state message wherever data could be missing, so first-time budgeters are never faced with a blank page. Efficient comes from compact rows, scannable statements and forms that put the most-used fields first.

It deliberately rejects two looks. **Flashy fintech**: no gradients, glows, neon or crypto-dashboard drama. And the **spreadsheet look**: no dense grids of cells or accounting-software chrome. Lists are rows with breathing room, not cells.

**Key Characteristics:**
- A dark navy rail that frames every screen and stays dark in both themes.
- Pale paper panels on a misty page, with hairline borders and the faintest shadow.
- One indigo accent; green, amber and red reserved for money states.
- A characterful grotesque for headings and figures, a plain sans for everything else.
- Tabular figures for every amount, so columns of money line up.
- Light and dark themes built from the same tokens.

## Colors
A cool, ink-on-paper palette with one indigo accent and three money-state colours.

### Primary
- **Ledger Indigo** (#3b4fd8; dark theme #8b98ff): the only accent. Primary buttons, the active navigation item, progress-bar fills under 80% of budget, links, focus rings and section eyebrows.
- **Ledger Indigo Deep** (#3243c2; dark theme #a0abff): hover state for primary buttons.
- **Indigo Wash** (#e8ebfd; dark theme #232b55): soft fills for info banners, the focus halo on inputs, ghost-button hover, and "Monthly" or "Goal" tags.
- **Indigo Edge** (#c9d0f7; dark theme #3a4486): borders on ghost buttons, banners, the To assign panel and inline edit forms.

### Neutral
- **Page Mist** (#f4f5f9; dark theme #0d1120): the page behind all panels.
- **Paper** (#ffffff; dark theme #151a2d): panels and the month switcher.
- **Paper Raised** (#fafbfd; dark theme #1a2035): input fields, empty states and table-row hover, slightly lifted from Paper.
- **Hairline** (#e3e6ef; dark theme #272e46): panel borders and row dividers.
- **Field Edge** (#878ea3; dark theme #646c8a): the border of every input and select, at least 3:1 against its surroundings so fields can be found without colour.
- **Track Mist** (#eef0f6; dark theme #1e2539): empty progress tracks and neutral category chips.
- **Ink** (#151a2d; dark theme #eceef6): headings, figures and primary text.
- **Ink Soft** (#3d4459; dark theme #c3c8da): body copy inside banners, insights and lists.
- **Ink Muted** (#646b83; dark theme #959cb5): labels, hints, dates and secondary details.
- **Rail Navy** (#131833; dark theme #090c18): the sidebar and phone tab bar.
- **Rail Text** (#aab2cf; dark theme #9199b6): inactive navigation text on the rail.

### Money states
- **Money Green** (#157a4e; dark theme #4cc68c) on **Money Green Wash** (#e1f3e9; dark theme #153326): income, positive net balance, "Reached" goals, money added.
- **Caution Amber** (#b06d00; dark theme #f2b74c) on **Caution Amber Wash** (#fcf0d8; dark theme #382a12): an account at 80% or more of its monthly budget.
- **Overspend Red** (#c23a30; dark theme #ff7f74) on **Overspend Red Wash** (#fbe7e4; dark theme #3b1d1d): over budget, negative balances, overspent accounts, form errors and destructive buttons.
- **Overspend Red Ink** (#a5291f; dark theme #ff8f85) and **Caution Amber Ink** (#7f4f00; dark theme #f5c36a): small state text on its wash (pills, the overspent note, "Below zero"), so it reaches 4.5:1. Bars and large figures keep the brighter colours.
- **Scrim** (rgba(13,17,32,.48); dark theme rgba(0,0,0,.6)): dims the page behind the walkthrough, the only modal.

### Named Rules
**The One Accent Rule.** Indigo is the only decorative colour. If something is coloured and it isn't indigo, it must be telling the person about the state of their money.

**The Same Tokens Rule.** Every colour comes from a token defined for both light and dark themes. A literal colour that only works in one theme is a bug.

## Typography
**Display font:** Bricolage Grotesque (falling back to Segoe UI and system-ui), weights 600 and 700. A grotesque with a little personality, used for page titles, panel headings and big figures, which gives the app its friendly edge.
**Body font:** Instrument Sans (falling back to Segoe UI, system-ui and -apple-system), weights 400 to 600. Neutral and highly legible at small sizes, for everything people read or type.

### Hierarchy
- **Display** (700, clamp(26px, 3.4vw, 34px), line-height 1.08, tracking -0.025em, balanced wrapping): one page title per screen.
- **Figure** (700, clamp(26px, 2.8vw, 32px), line-height 1.15, tracking -0.025em, tabular figures): headline amounts in totals rows.
- **Figure Hero** (700, clamp(32px, 4.4vw, 44px), line-height 1.1): the balance sentence on the New account page. **Figure Assign** (700, clamp(30px, 4vw, 40px)): the To assign amount, and both figures in the Dashboard summary. **Figure Goal** (700, 28px): goal percentages. **Figure Total** (700, 24px; 21px on phones): totals rows, including Classic's account figures, whose first figure (the balance) steps up to clamp(28px, 3.2vw, 34px).
- **Headline** (600, 18px, line-height 1.25, tracking -0.01em): panel titles.
- **Body** (400, 15px, line-height 1.55): running text, list rows and form values.
- **Small** (400, 13px): hints, metadata and secondary lines.
- **Label** (600, 11.5px, uppercase, tracking 0.08em, Ink Muted): field labels, table headers and totals labels. Never used as an eyebrow above a heading.

### Named Rules
**The Tabular Figures Rule.** Every amount of money is set with tabular figures, so digits line up in lists, tables and statements.

## Layout
- **Frame:** a 240px Rail Navy sidebar beside a scrolling work area. The content column is capped at 1060px, with 36px above and 64px below.
- **Rhythm:** sections stack 20px apart. Panels have 22px of padding and 16px gaps inside. Smaller groupings use 12px and 8px.
- **Grids:** two-column layouts (entry pages with a 340px form beside the list) collapse to one column under 980px. The Dashboard summary splits in two and stacks under 760px.
- **Breakpoints:** 1180px (stats wrap), 980px (single column), 820px (sidebar becomes a top tab bar), 560px (bottom tab bar of six evenly spaced items, stacked table rows and one-column forms).
- **Phones:** a side gutter of at least 16px, respecting safe areas. Tables turn into stacked rows instead of scrolling sideways, and touch targets are at least 44px: fields, icon buttons, month arrows, the back link and every text action (links and link-style buttons). The Add button of the Income and Expenses forms stays pinned above the tab bar.
- **Page headers:** the page title alone, with the month switcher where it applies. Pages one level down (an account) add a back link to where you came from ("← Accounts" or "← Savings goals"); never add a decorative label above a heading.

## Elevation & Depth
Mostly flat, with tonal layering. Panels are separated by Hairline borders and a barely-there ambient shadow, not by depth. Only floating elements lift.

**Shadow Vocabulary:**
- **Panel ambient** (`0 1px 2px rgba(20,26,45,.04), 0 2px 8px rgba(20,26,45,.04)`; dark theme `0 1px 2px rgba(0,0,0,.25)`): panels and the month switcher.
- **Toast** (`0 8px 24px rgba(0,0,0,.2)`): short confirmations near the bottom of the screen.
- **Floating prompt** (`0 12px 32px rgba(20,26,45,.18)`): the update prompt, the only floating card.
- **Focus halo** (`0 0 0 3px` Indigo Wash): focused inputs.

### Named Rules
**The Paper-on-Mist Rule.** Depth comes from Paper panels on Page Mist with a Hairline border. A new shadow is only justified for something that genuinely floats above the page.

## Shapes
Softly rounded throughout. Panels use 14px corners; buttons, inputs, banners and the month switcher use 10px; icon buttons use 8px; pills, chips and progress bars are fully rounded (99px). Borders are always 1px Hairline, except dashed Hairline around empty states and solid Indigo Edge on ghost buttons and inline edit forms.

## Components

### Buttons
Confident but not loud.
- **Primary:** Ledger Indigo, white text, 10px corners, 11px by 18px padding, 600 weight at 14.5px. Hover darkens to Ledger Indigo Deep; pressing nudges it down 1px.
- **Ghost:** Paper background, Ledger Indigo text, Indigo Edge border, 8px by 14px padding at 13.5px. Hover fills with Indigo Wash.
- **Danger:** Overspend Red with white text, used only to confirm replacing or deleting data.
- **Link:** Ledger Indigo text at 600 weight with no underline until hovered, for inline actions such as Edit, Manage and Open account.
- **Icon buttons:** 32px square, Ink Muted. Edit hovers to Indigo Wash with Ledger Indigo; delete hovers to Overspend Red Wash with Overspend Red.
- **Focus:** every control gets a 2px Ledger Indigo outline offset by 2px (white on the rail).

### Inputs
Raised, calm and roomy. Paper Raised fill, Field Edge border, 10px corners, 10px by 12px padding, at least 44px tall. Hover turns the border Indigo Edge; focus turns it Ledger Indigo with a 3px Indigo Wash halo. Labels sit above in the Label style. Placeholders use Ink Muted at full strength (4.5:1). Choice lists with no sensible default start on a disabled "Choose an account" / "Choose a source" option rather than the first item; the Expenses and Income forms otherwise start on the account or source used last. Money fields carry the currency symbol inside on the left. Errors appear as a line of Overspend Red text under the form, not as red fields.

### Panels
Paper, 14px corners, Hairline border and Panel ambient shadow, with 22px padding. Panel headers pair a Headline title with a Small hint or link on the right.

### Signature: the Dashboard summary
The Dashboard opens with one panel in two halves, not a row of stat cards. **To assign** comes first: a Small Ink Soft label, the amount in Figure Assign, one line saying what to do with it and a primary button ("Put it into accounts", or "Set up accounts" before there are any). **Left to spend** sits beside it after a Hairline divider: the total balance of the spending accounts at the end of the month, with savings goals mentioned in a link rather than added in. A Small Ink Muted line under both gives the month's money in, money out and the share kept. Below come **Your accounts** (accounts that are overspent, over budget or nearly there first, each with spent-of-budget and its balance), **{Month} at a glance** (up to four points, the ones that need doing first, no summary paragraph) and **Recent activity**.

### Getting started and account setup
A new device starts with three income sources (Salary, Freelance, Other) and no accounts. A **Getting started** panel on the Dashboard lists four steps (record income, set up accounts, fund them, record an expense) with numbered circles: done steps take a Money Green tick and a struck-through title, the next step an indigo circle and its button. It offers a sample month while the ledger is empty, can be hidden, and disappears once every step has happened. With no accounts, the Accounts page shows **Set up your accounts**: ten suggestions in two columns, each a checkbox with an optional budget field (typing a budget ticks it), plus a free "Add your own" field. Creating them opens Fund accounts straight away when there are budgets and money in To assign.

### Funding modes
Each account chooses, in its settings, how **Fund accounts** fills it: **Add the monthly budget** (the default: the full budget goes in each month on top of what's left) or **Top up to the monthly budget** (the balance is the budget: only the difference goes in). The Fund accounts panel names each account's mode, shows "+$amount" and the balance after, and never takes more than To assign holds: an account it can't fully fund says how much it's short. Funding can be undone.

### Navigation
A Rail Navy sidebar with icon-and-label items (10px corners, 10px by 12px padding, Rail Text). The active item fills with Ledger Indigo and white text. Under 820px it becomes a top tab bar, and under 560px a fixed bottom bar of six evenly spaced items with icons above labels. On both, a **More** tab (three dots, last) leads to a list of Backup & restore (with when you last backed up), Manage accounts, Income sources and Settings, and stays highlighted on those pages. Accounts are managed in a collapsible **Manage accounts** panel at the foot of the Accounts page; the separate page is for income sources only.

### Pills and chips
Small fully rounded tags in the Label weight at 11.5px: state pills (Over budget, Near budget, Overspent, Reached) use each money state's colour on its wash; "Monthly" and "Goal" tags use Ledger Indigo on Indigo Wash; "Example" and "Hidden" use Ink Muted on Track Mist. Category and account chips in tables use Ink Soft on Track Mist.

### Progress bars
8px fully rounded tracks in Track Mist (10px on goals). The fill is Ledger Indigo under 80% of the budget, Caution Amber from 80%, and Overspend Red over the budget. Each bar is paired with a text label and a pill, so state never relies on colour alone.

### Banners and empty states
Banners are Indigo Wash with an Indigo Edge border and Ink Soft text, used for helpful notices (examples, backups, updates, installing) with their actions on the right. The install banner waits until the walkthrough is closed; on iPhone and iPad it says the Home Screen app keeps its own data. Empty states sit in a dashed Hairline box on Paper Raised, with an indigo icon tile, a short title, one line of plain guidance and, where useful, a ghost button.

### Signature: the To assign panel
The one place a figure goes big: an Indigo Edge panel with the To assign amount at clamp(30px, 4vw, 40px), a one-line explanation, and **Fund accounts** and **Move money** beside it. The amount turns Overspend Red when more has been assigned than received.

### Signature: account rows and statements
Account rows put the name and this month's money in and out on the left, the balance right-aligned in the display face, then the monthly budget field and its progress bar. Statements are quiet tables: date, description, signed amount (Money Green for money in) and a running balance that turns Overspend Red below zero with the words "Below zero" under it. Every row has an edit and a remove button, whose labels name the record and show a small tooltip ("Edit", "Remove") on hover or keyboard focus. Editing opens the form inline, directly under its row, for money moves, expenses and income alike. A segmented **All / Money in / Money out** control sits in the statement header. On phones the description takes the first line beside the two icons, and the date, running balance and amount share the second.

### Signature: the account summary
Two layouts, chosen per device in **Settings → Styles**. "Left" only ever describes the balance; the budget line always describes spending ("Spent $64.00 of your $120.00 monthly budget (53%)", pill "$56.00 under budget" / "$10.60 over budget"), and turns neutral grey while the account is short, with the pill reading just "Budget $120.00". Over budget, the bar stops at the budget in Ledger Indigo and the overspending shows as a short Overspend Red tail after a 2px gap, so the bar never turns entirely red under a healthy balance. Savings-goal accounts read "saved in" instead of "left in".
- **New (default):** the balance as a sentence, "$41.30 left in Groceries" (Display weight at clamp(32px, 4.4vw, 44px), the words in Ink Soft at 17px). When it's below zero it reads "$74.00 short in …" in Overspend Red, followed by a tinted Overspend Red Wash note, "Short by $74.00." plus its cause (started the month short, money moved out, or spending), with an "Add $74.00" button. Move money out is not offered while the balance is zero or below. The monthly budget bar and pill sit underneath, then one Small line ("Started December at … · +… in · −… out") and the Add money / Move money out buttons. A quiet **How this account works** disclosure closes the summary: two sentences on To assign, rolling over and being short, the keyboard shortcuts (A, M, ← →) and a link to replay the walkthrough. Account settings stay collapsed behind "Edit settings", with "Hide this account" as a quiet link; hiding an account that holds money or has a budget first asks, in a Paper Raised box, and offers to move the money out.
- **Classic:** the original four totals side by side (balance, start of month, added, taken out), with the budget bar under them and settings always open.

### Move money forms
Each opener gets its own form: "Add money to Groceries" fixes the destination and asks where the money comes from; "Move money out of Groceries" does the reverse; the Accounts page's general form offers both. A Small helper under the source states what it holds, with a "Move all" link, and a warning appears as soon as the amount is more than it holds. Money never goes below zero from these forms: the move is refused until the amount fits or another source is chosen. Amounts are plain text fields with the decimal keyboard and accept a point or a comma for cents ("12.50", "12,50"). Esc keeps what was typed for next time; Cancel discards it. Errors mark the field (`aria-invalid`) and move focus to it.

### Toasts
Ink on Page Mist at the bottom of the screen for short confirmations, sized to their text up to the screen width. They name what changed and its effect ("Removed Weekly shop ($121.15). Groceries now has $210.85."); removing a money move names both accounts it touched. Adding, funding, merging, restoring, changing a budget and removing a record all show an **Undo** button (44px tall on phones) for 10 seconds, paused while hovered or focused; Removals made while Undo is still showing join it ("Undo 2"), so nothing is lost to a quick second tap. After a removal, focus moves to the next row's Edit button, never to another remove button; Undo returns focus to the restored row. Every toast is also announced to screen readers.

### Walkthrough
Shown once on a new device and replayable from Settings: a Paper card (14px corners, 26px padding, up to 480px wide) over the Scrim, centred on computers and resting at the bottom of the screen on phones. Six short steps (seven in an iPhone or iPad browser tab, which first explains installing and that the Home Screen app keeps separate data), each with an Indigo Wash icon tile, a Headline title and two or three sentences, progress dots with "2 of 6", and Skip, Back and Next. The last step, "Start with your income", mentions Settings → Styles in its text and ends on "Add my first income", which puts focus in the income form. It traps focus, closes with Esc, and makes the page behind inert.

### Style options
Two selectable cards on Paper Raised, each with a small schematic drawing of the layout, a radio-style marker and one sentence. The chosen card takes a Ledger Indigo border with the Indigo Wash halo.

## Do's and Don'ts

### Do:
- **Do** use Ledger Indigo (#3b4fd8) for every primary action, active state, link and progress fill, and nothing decorative besides.
- **Do** reserve Money Green, Caution Amber and Overspend Red for money states, always paired with words or a pill; set small state text in the Ink variants (#a5291f, #7f4f00).
- **Do** offer Undo for anything that adds, moves, merges, restores or removes a person's records, and keep keyboard focus where the person was working.
- **Do** make a person choose when a wrong default would file money in the wrong place; never preselect the first item of a list.
- **Do** use one minus sign (−, U+2212) for every negative amount, and keep "left" for balances only.
- **Do** set every amount in tabular figures, with headline amounts in Bricolage Grotesque 700.
- **Do** build new surfaces from Paper panels (14px corners, Hairline border, Panel ambient shadow) on Page Mist.
- **Do** define any new colour as a token for both light and dark themes.
- **Do** give every list or chart an empty state with plain guidance and, where it helps, one action.
- **Do** keep phone layouts to a single column with the bottom tab bar, stacked table rows and 44px fields.

### Don't:
- **Don't** add gradients, glows, neon colours or other flashy fintech effects.
- **Don't** present money as a dense spreadsheet grid; use rows with breathing room and right-aligned figures.
- **Don't** introduce a second accent colour or use the money-state colours for decoration.
- **Don't** add new shadows to things that don't float; depth comes from Paper on Page Mist.
- **Don't** use finance jargon in labels; follow the terminology in PRODUCT.md.
