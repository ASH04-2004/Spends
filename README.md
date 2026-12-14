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
Every time you change any app file, change `const CACHE = 'spends-vN'` in `sw.js` to the next number (current: **`spends-v4`**) and give the owner both files.

## 4. Data model (as stored in `spends.v1`)

```js
{
  entries: [Entry],
  trips:   [{ id, name, start:'YYYY-MM-DD', end:'YYYY-MM-DD' }],
  pms:     [{ id, name }],               // Portfolio Management Services the owner invests through
  settings: {
    fares: { Auto?: number, Metro?: number, Local?: number },   // quick-add fares; 0/absent = no button
    lastBackup: ISOString | null,
    autoAdd?: boolean                    // open straight to the add sheet
  }
}
```

**Every Entry:** `id` (string, unique), `amt` (number, rupees, ≤2 decimals), `date` (`'YYYY-MM-DD'`, **local** date: never use `toISOString()` for "today"), `ts` (ms timestamp at creation, used for sort order).

**Expense entry:** `cat` ∈ `travel | food | outings | misc`, plus:
- `sub`: travel → `Auto|Metro|Local|null`; food → `null`; outings → `Food|Fun & activities|Concerts & events|null`; misc → **required**, one of `Shopping, Bills & subscriptions, Personal care, Household, Trips, Health & fitness, Gifts, Other`.
- `note`: string (optional; **required when misc/Other**, where it *is* the description).
- If `sub === 'Trips'`: `trip` (trip id) and `tsub` ∈ `Travel | Stay | Food | Shopping | Activities`.

**Investment entry:** `cat: 'invest'`, `itype` ∈ `stocks | mf | pms`; `iname` (optional free-text stock/fund name, for stocks/mf); `pms` (pms id, for pms). PMS names are stored once in `pms[]`, so renaming updates all past entries.

**Legacy data handled in `load()`:** `cat:'household'` → `misc/Household`; travel `sub:'Commute'` → `null`; invest entries with no `itype` display as "Other"; old `settings.commute` is ignored.

**Backup file** (`spends-backup-YYYY-MM-DD.json`): `{ app:'spends', version:2, exported, entries, trips, pms, settings:{fares} }`. CSV export is for reading only, not restorable.

## 5. Categories and emojis (chosen by the owner; don't change them unasked)

- Main expense categories (shown as 4 tiles): 🚇 Travel · 🍕 Food · 🪩 Outings · 🧾 Misc
- Misc sub-types: 🛍️ Shopping · 💳 Bills & subscriptions · 🧴 Personal care · 🏠 Household · ✈️ Trips · 🏋️ Health & fitness · 🎁 Gifts · 📝 Other
- Inside a trip: ✈️ Travel · 🏨 Stay · 🍽️ Food · 🛍️ Shopping · 🏄 Activities
- Investments: 📈 Stocks · 🏦 Mutual funds · 🧑‍💼 PMS

These are defined in the `MISC_SUBS`, `CATS`, `TRIP_SUBS`, `INV_TYPES` arrays near the top of the script.

## 6. How the UI works

- Top tabs: **Expenses** (default on open) | **Investments**. ⚙︎ opens Settings.
- **Expenses → Today** (default): shows one day's spend and entries. ‹ › moves day by day, **bounded to the 1st of the current month and today**. Quick-add buttons for Auto/Metro/Local appear here (only on today, only if a fare is set).
- **Expenses → Monthly:** ‹ › moves between months (no future months). Shows the month total, breakdown by category (bars, with sub-type splits for Travel/Outings/Misc), a **Trips** section (card per trip: dates, total, split by trip sub-type; tap to edit or delete the trip), then a **Days** list; tapping a day opens that day's view with "‹ All of <Month>" to go back, and day arrows bounded to that month.
- **Investments:** monthly only, with ‹ › months. Total, breakdown by type with each stock/fund/PMS name listed, then entries by day.
- **+ button:** adds an expense or an investment depending on the active tab. Tap any entry to edit or delete it.
- **Settings:** *Open straight to Add expense* toggle (`settings.autoAdd`; on launch, or on return after 30s+ in background, it jumps to Expenses → Today and opens the add sheet), Auto/Metro/Local fares, Back up data, Restore from backup, Export CSV.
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
