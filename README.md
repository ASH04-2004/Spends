# Spends: handover notes for an AI assistant

> **If you are an AI asked to change this app, read this whole file first.**
> The owner is not a developer. They will paste or upload files and copy your output back to GitHub from an iPhone.
> Your job: change what they ask, **without ever losing their saved data**, and give back complete files they can upload as-is.

---

## 1. What this is

**Spends** is a personal expense and investment tracker. It is a single-file web app (PWA) installed on an **iPhone** via Safari → Share → *Add to Home Screen*.

- **Hosting:** GitHub Pages, repo `ASH04-2004/Spends`, branch `main`, folder `/ (root)`.
  Live URL: `https://ash04-2004.github.io/Spends/` (note the capital S).
- **No backend, no accounts, no network calls.** All data lives in `localStorage` inside the installed home-screen app on the phone. GitHub only serves the code.
- **Privacy is a promise made to the owner:** nothing they enter leaves the phone. Do **not** add analytics, external fonts/scripts/CDNs, fetch calls, or anything that sends data anywhere.

## 2. Files

| File | Purpose |
|---|---|
| `index.html` | The entire app: HTML + CSS + JS in one file. Almost every change happens here. |
| `sw.js` | Service worker. Cache-first for the app's own files, so the app opens offline. |
| `manifest.json` | PWA name, icons, colours. |
| `icon-180.png`, `icon-512.png` | App icons (orange square with ₹). |
| `README.md` | This file. |

All paths are **relative** (`./`, `sw.js`, `icon-180.png`). Keep them relative: the app lives under the `/Spends/` sub-path.

## 3. The two rules that protect the owner's data

### Rule 1: never break stored data
- Storage key: **`localStorage['spends.v1']`**. **Never rename it.** A new key = the app opens empty.
- The stored object shape (section 4) must keep loading. If you need a new field or a new structure, **add it with a default and migrate old data inside `load()`**. Never require users to re-enter data.
- Never remove a category, sub-category or type that existing entries may use without migrating those entries (see how `household` was migrated in `load()`).
- Keep **Back up / Restore** compatible: a backup file made by any earlier version must still restore. Restore **merges by `id`** and never duplicates. Keep it that way.
- The app's **web address must not change** (don't tell the owner to rename the repo). localStorage is per-origin+app; a new address = empty app (recoverable only via Restore).

### Rule 2: always bump the service-worker cache version
`sw.js` is cache-first. If `index.html` changes but `sw.js` doesn't, **the iPhone keeps showing the old version**.
Every time you change any app file, change `const CACHE = 'spends-vN'` in `sw.js` to the next number (current: **`spends-v13`**) and give the owner both files.

## 4. Data model (as stored in `spends.v1`)

```js
{
  entries: [Entry],
  trips:   [{ id, name, start:'YYYY-MM-DD', end:'YYYY-MM-DD' }],
  pms:     [{ id, name }],               // Portfolio Management Services the owner invests through
  cats: [Category],   // see below
  flows: [InflowType], // see below
  balances: { 'YYYY-MM': { opening?: number, actual?: number, notedOpen?: true, notedClose?: true } },
            // opening = ACTUAL opening typed by owner; actual = actual closing; noted* = owner checked a mismatch
  recurring: [{ id, sig, t:{amt,cat,sub?,note?,itype?,iname?,pms?}, day:1-31, last:'YYYY-MM', paused:boolean }],
  settings: {
    top: [catId],                        // up to 3 main tiles, in order
    quick: [{ id, name, amt, cat, sub?, note?, pay?:'cash', on }],   // quick-add buttons; on = shown on Today
    removedCats?: [catId],               // built-ins the owner deleted (don't re-seed)
    lastBackup: ISOString | null,
    autoAdd?: boolean,                   // open straight to the add sheet
    recDismissed?: [sig]                 // suggestions the owner said are not recurring
  }
}
```

**Recurring** (owner asked that the app detect these itself):
- `runRecurring()` runs on launch and on return to the app. For each non-paused rule it adds one entry per month after `last`, up to the current month, on `day` (clamped to month end, and only once that date has arrived). Added entries carry `rec: ruleId`, and `last` advances. It never backfills months before a rule was created: `addRule` sets `last` to the later of the newest matching entry's month or the previous month.
- `sig(e)` identifies "the same thing": expense → `exp|cat|sub|note(lowercased)`; investment → `inv|itype|iname or pms id`.
- `suggestions()`: groups non-recurring entries that are *identifiable* (expense with a note, or Bills & subscriptions; investment with a name or PMS; never Trips or inflow). It suggests a group seen in **2+ different months**, with **no month having more than 2**, the latest within the last 3 months, all amounts within ±10% of the latest, and not already a rule or dismissed. The suggested day is the median day-of-month.
- UI: an orange dot on ⚙︎ when suggestions exist; Settings → *Recurring* sheet (Looks recurring: Add monthly / Not recurring; Active: tap to edit amount or day, pause or resume, delete); a 💡 hint in the add sheet when the chosen category/type has suggestions; and in Edit entry, a *↻ Repeat monthly* button (or *Recurring · Manage* if it already is one).

**Every Entry:** `id` (string, unique), `amt` (number, rupees, ≤2 decimals), `date` (`'YYYY-MM-DD'`, **local** date: never use `toISOString()` for "today"), `ts` (ms timestamp at creation, used for sort order).

**Expense entry:** `cat` = a category **id** from `db.cats` (e.g. `travel`, `household`, or a custom `c…` id), `sub` = one of that category's option names or `null`, `note` (required when the category has `kind:'other'`). For `kind:'trips'`: also `trip` (trip id) and `tsub` ∈ `Travel | Stay | Food | Shopping | Activities`. An expense is anything that isn't `invest` or `inflow` (`isExp`). Optional `pay:'cash'`; absent means UPI/bank, which is the default, and all older entries are UPI.

**Categories** (`db.cats`, per phone, editable in Settings → Categories): `[{ id, name, e (emoji), color, opts:[{ n, hidden? }], hidden?, kind?:'trips'|'other', custom? }]`. Array order = display order. `db.settings.top` = ids of up to 3 main tiles (in order). Every other visible category appears inside the **Misc** tile, in `db.cats` order. Hidden categories and options are only hidden from the add screen; old entries still show. Built-in defaults live in `DEFAULT_CATS` in code. On load, any default id missing from `db.cats` (and not in `settings.removedCats`) is appended, so new built-ins reach existing phones. Options are never re-added automatically. Renaming a category is free (entries store the id). Renaming an option rewrites `sub` in entries, quick buttons and recurring templates (`renameOption`). A category or option can only be deleted while unused (otherwise: hide).

**Legacy migration** (`migrateEntry`, run on load AND on restore): `cat:'misc'` + `sub:<old misc name>` → that category id via `OLD_MISC` (Shopping→shopping, Bills & subscriptions→bills, Personal care→personal, Household→household, Trips→trips, Health & fitness→health, Gifts→gifts, Other→other) with `sub:null`; travel `Auto`→`Auto/Cab`, `Commute`→null. Recurring templates are migrated the same way and their `sig` recomputed; `recDismissed` sigs go through `migrateSig`. Old `settings.fares {Auto,Metro,Local}` become quick buttons (`faresToQuick`).

**Inflow entry:** `cat: 'inflow'`, `sub` = an inflow type name from `db.flows`, `note` (required for the type with `kind:'other'`), optional `pay:'cash'`.

**ATM withdrawal entry:** `{ cat:'atm', amt, date, note? }`, added from the Balance tab's + (a *Inflow | 🏧 ATM withdrawal* switch at the top of the sheet). It is not spending and not income (`isExp` excludes it). It only lowers the expected bank balance.

**Inflow types** (`db.flows`, per phone): `[{ n, e, hidden?, kind?:'other' }]`. Array order = chip order. Seeded once from `DEFAULT_FLOWS` (💰 Salary · 🤝 Paid back · 🔁 Refund · 💼 Fees · 📝 Other); new defaults are not re-seeded on existing phones. Edited in Settings → Categories → *Inflow types*: drag to reorder, edit emoji and name inline (renaming rewrites `sub` on inflow entries), show/hide switch, delete only if unused (Other can't be deleted), and add new (inserted before Other). Inflows are neither expenses nor investments: expense views filter with `isExp(e)` (= `cat` is one of the 4 expense categories), never with `!isInv(e)`.

**Investment entry:** `cat: 'invest'`, `itype` ∈ `stocks | mf | pms`; `iname` (optional free-text stock/fund name, for stocks/mf); `pms` (pms id, for pms). PMS names are stored once in `pms[]`, so renaming updates all past entries.

**Legacy data handled in `load()`:** `cat:'household'` → `misc/Household`; travel `sub:'Commute'` → `null`; invest entries with no `itype` display as "Other"; old `settings.commute` is ignored.

**Balance maths** (`monthCalc(key)`, bank/UPI only, **cash is excluded** at the owner's request because they don't know how much cash is at home): `flows()` counts *inflow* = non-cash inflows, *spent* = non-cash expenses, *invested*, *atm* = ATM withdrawals, plus `cashSpent`/`cashIn`, which are shown as a muted "not counted" line only. *Expected opening* = previous month's closing (its actual closing if entered, else its expected closing), available only from the month after the earliest month with any balance entered. *Opening used* = actual opening if entered, else expected opening. **Expected closing = opening + inflow − spent − invested − ATM withdrawals.** Each month starts from the actual figure when entered, so an unexplained mismatch never carries forward. `openingAt(date)` gives the balance at the start of any day, for date-range exports. The balance sheet export: Debit = Opening + Inflow (UPI/bank); Credit = Spent (UPI/bank) + Invested + ATM withdrawals + Expected closing (totals equal), then a "Not counted above (cash)" block. Expense views (Today, Monthly, categories) still include cash spending; only the Balance tab ignores it.

**Backup file** (`spends-backup-YYYY-MM-DD.json`): `{ app:'spends', version:6, exported, entries, trips, pms, balances, recurring, cats, flows, settings:{top, quick, recDismissed} }`. Backups go to the owner's iCloud Drive, **never to GitHub** (the repo is public). Restore runs `migrateEntry` on incoming entries, merges entries, trips, pms, recurring and cats by id, inflow types by name, quick buttons by id/name (old backups' `fares` are converted), and balances only for months not already present. CSV exports are for reading only, not restorable.

## 5. Categories and emojis (chosen by the owner; don't change them unasked)

Defaults (`DEFAULT_CATS`, in this order; the owner's top 3 = Travel, Food, Outings):
- 🚇 Travel: Auto/Cab · Metro · Local
- 🍕 Food
- 🪩 Outings: Food · Fun & activities · Concerts & events
- 🛍️ Shopping
- 💳 Bills & utilities: Electricity · Gas bill · Internet · Phone recharge · Subscriptions · Maintenance · Other
- 🧴 Personal care
- 🏠 Household: Groceries · Fruits & vegetables · Other
- 🩺 Medical: Doctor consultation · Medicines
- ✈️ Trips (kind `trips`): trip with location + dates, then ✈️ Travel · 🏨 Stay · 🍽️ Food · 🛍️ Shopping · 🏄 Activities
- 🏋️ Health & fitness
- 🎁 Gifts
- 🧹 House help: Maid · Cook · Car cleaner · Cleaning service apps
- 🛡️ Insurance: Health · Life · Car · Other
- 🚗 Vehicle: Petrol · Service & repairs · Parking · FASTag
- 🪔 Festivals & puja: Puja items · Donations
- 📝 Other (kind `other`): the note is required and becomes the title
- The Misc tile uses 🧾.
- Investments: 📈 Stocks · 🏦 Mutual funds · 🧑‍💼 PMS
- Inflow (defaults, editable per phone): 💰 Salary · 🤝 Paid back · 🔁 Refund · 💼 Fees · 📝 Other

Only the "Other" option is added to the categories where the owner asked for it (Bills & utilities, Household, Insurance). Don't add it elsewhere unasked. The same app is shared with the owner's family (each phone customizes its own categories), so built-in changes affect everyone.

## 6. How the UI works

- Top tabs: **Expenses** (default on open) | **Investments** | **Balance**. ⚙︎ opens Settings. The + button adds whatever the active tab is about (expense / investment / inflow).
- **Expenses → Today** (default): shows one day's spend and entries. ‹ › moves day by day, **bounded to the 1st of the current month and today**. Quick-add buttons that are switched on appear here (only on today).
- **Expenses → Monthly:** ‹ › moves between months (no future months). Shows the month total, breakdown by category (bars, with sub-type splits for Travel/Outings/Misc), a **Trips** section (card per trip: dates, total, split by trip sub-type; tap to edit or delete the trip), then a **Days** list; tapping a day opens that day's view with "‹ All of <Month>" to go back, and day arrows bounded to that month.
- **Investments:** monthly only, with ‹ › months. Total, breakdown by type with each stock/fund/PMS name listed, then entries by day.
- **Balance:** monthly with ‹ ›. The card shows *Expected opening* (from the 2nd month on), an editable *Actual opening* (called *Opening balance* in the first month), + Inflow, − Spent, − Invested, = *Expected closing*, and an editable *Actual closing*. Each pair shows "Matches ✓" (within ₹1) or the difference; tapping a difference marks it "checked" (greyed, kept as history). Changing the number clears the checked flag. Owner's routine: actual opening on the 1st of each month, actual closing on the last night. Below the card: that month's inflow entries.
- **Search** (magnifier in the header): searches title, note, category, sub-type, trip, investment type/name, PMS name, inflow type, month name, year, date text and amount (numbers match amounts by prefix). Multiple words must all match. Filter chips: All / Expenses / Investments / Inflow. Results are grouped by month with totals (Spent / Invested / Inflow). Tap a result to edit it. With an empty query it shows the 30 most recent entries.
- **Month-end backup prompt:** after the owner enters a month's *Actual closing*, the app asks "<Month> closed. Back up your data now?".
- **Add expense screen:** tiles = the up-to-3 `top` categories + a 🧾 Misc tile. Misc shows the other visible categories as chips; then the chosen category's visible options appear as chips (optional; a single option is pre-selected).
- **Paid by (cash):** a small *Paid by: UPI | 💵 Cash* switch on the add/edit screen for expenses **and inflows** (not investments), **UPI by default every time, nothing remembered per category** (owner's explicit choice: no prompts, no auto-defaults; it was deliberately kept away from the amount so it isn't tapped by mistake). Cash entries show "💵 Cash" in lists. Today and Monthly show "💵 Cash ₹X · UPI ₹Y" under the total when any cash exists. Searchable by "cash" or "upi". The CSV has a *Paid by* column. Quick buttons and recurring templates can carry `pay:'cash'`. Cash is excluded from the Balance tab (see Balance maths); when the owner takes cash out of an ATM they log an *ATM withdrawal* so the bank check still matches. There's no wallet counting (by design).
- **Quick-add buttons** (Today only): any number, defined in Settings → Quick-add buttons (name, amount, category, option, note, on/off).
- **+ button:** adds an expense or an investment depending on the active tab. Tap any entry to edit or delete it.
- **Settings:** *Open straight to Add expense* toggle (`settings.autoAdd`; on launch, or on return after 30s+ in background, it jumps to Expenses → Today and opens the add sheet), Categories (one drag list: 'Main tiles · up to 3' above an 'Inside Misc' divider. Drag ≡ to reorder or move between sections, with edge auto-scroll; a 4th item dragged into the top pushes the last one into Misc. Each row has a show/hide switch and › to edit name, emoji and options; options can be **dragged to reorder**, shown/hidden, renamed, added, and deleted if unused; plus a New category field), Quick-add buttons, Recurring, Back up data, Restore from backup, **Export spreadsheet** and **Export balance sheet**. Both open an export sheet: *Month* (This month / Last month chips plus an iOS-style scroll wheel of month and year) or *Date range* (one continuous From–To). The spreadsheet lists every entry (Expense / Investment / Inflow) plus totals. The balance sheet is a two-sided account: Debit (money in) = Opening balance + Inflow; Credit (money out) = Spent + Invested + Expected closing balance; both totals equal. For a whole month it adds Actual in bank and the difference. Files are shared via the iOS share sheet as `Spends <period>.csv` / `Balance sheet <period>.csv`.
- PMS add and rename happen inside the Add-investment sheet (`＋ Add PMS`, `✎ Rename`), not in Settings.
- Backup reminder banner appears when there's no backup for 30+ days.

## 7. Owner's preferences (learned while building it)

- Likes the **current look**: minimal, warm off-white in light mode, near-black in dark mode (follows the iPhone setting), orange accent `#e0592a` / `#ff7a45`, system font. They reviewed glass, navy/gold, forest, light-grey and pure-black themes and **rejected all of them**. Don't restyle unless asked.
- **No explanatory or "teaching" text in the UI** (they removed lines like "saved, not spent"). Keep labels short.
- Don't show stats they didn't ask for (a per-day average was removed).
- Expenses must open on **Today**; adding an expense should take as few taps as possible.
- Entry is always **manual**. They explicitly don't want bank statement, SMS or screenshot import.
- They prefer reviewing options/mockups before big visual changes, and like to go step by step.

## 8. Platform constraints (iPhone home-screen web app)

- Data is in the installed app's own storage, separate from Safari tabs. Deleting the home-screen icon deletes the data, so the owner relies on monthly backups saved to iCloud Drive.
- iOS's 7-day storage eviction does not apply to home-screen apps.
- File export uses `navigator.share({files})` (opens the iOS share sheet → *Save to Files*), with an `<a download>` fallback.
- Inputs use `font-size ≥ 16px` to stop iOS zooming. The layout respects `env(safe-area-inset-*)`.
- `confirm()`/`alert()` are not used. There's an in-page `ask()` dialog instead (keep it that way).
- `navigator.storage.persist()` is requested on load.

## 9. How to deliver a change (what to tell the owner)

1. Make the change in `index.html` (keep it one self-contained file, no external resources).
2. Bump `CACHE` in `sw.js`.
3. Give the owner the **complete** `index.html` and `sw.js` as files (not snippets or diffs).
4. Owner uploads them on GitHub (repo → *Add file* → *Upload files* → same names overwrite → *Commit changes*). Pages redeploys in about 1–2 minutes.
5. Owner closes and reopens the app (sometimes twice) to get the new version. Their data stays.
6. Suggest a **backup before** any big change.

## 10. Test before handing over

Load with existing data in `spends.v1` (including legacy shapes from section 4) and check: no console errors; Today/Monthly/Investments render; add, edit and delete an expense, a Misc→Other entry (note required), a trip expense with a new trip, and an investment of each type, including a new and a renamed PMS; day and month navigation bounds; the backup JSON includes everything; restoring the same file twice adds nothing the second time.

## 11. Back Tap shortcut (owner's setup)

The owner opens Spends with a **double tap on the back of the iPhone**: Settings → Accessibility → Touch → Back Tap → Double Tap → Shortcut *Add spend*, which is one action: **Open URLs `webapp://`**. That URL opens the home-screen web app, but iOS can't target a specific one, so it only works because Spends is the **only** web app on the home screen. If the owner adds another web app, the double tap may open that one instead. Combined with `autoAdd`, the double tap lands on the add sheet.
