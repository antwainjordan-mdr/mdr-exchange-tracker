# MDR Exchange Tracker

**Version:** `1.9.1` (December 23, 2026)
**Owner:** Antwain Jordan, Medical Resources Inc. (MDR)
**Live site:** https://antwainjordan-mdr.github.io/mdr-exchange-tracker/

A shared tracker for equipment exchanges and pickups between MDR and SGI Logistics. Each row is one job: the patient, the pieces SGI should exchange or pick up, and the check-in, closing and confirming steps. Records are stored in SharePoint (site **MDRExchangeTracker**, list **ExchangeRecords**). Everyone sees the same data.

## Recent changes

- **1.9.1** — Completed tab, lock-edit allowlist only: Patient ID is now editable from a record's detail popup. If more than one Patient Name is on file for the corrected ID, a dropdown lets you pick the right one (works through typos); a single name auto-fills; an ID with no history just saves the ID. Also keeps the record's ExchKey Patient ID in sync.
- **1.9.0** — New 📎 Appsmith Correct tool (🧩 Settings, lock-edit allowlist only): a permanent, re-runnable correction tool that matches an Appsmith export to existing records by Entry ID (or an exact reference-set match when Entry ID is blank) and corrects Reference #s, Entry ID, Shipped By and Pickup Date. Nothing saves until you review a before/after preview and click Apply. Also adds a new 💠 Brightree theme (the theme button now cycles Dark → Light → Brightree → Dark).
- **1.8.0** — A user on the lock-edit allowlist can now permanently delete a record from the Completed tab, straight from its detail popup (a true duplicate, or a record that should never have existed). Same irreversible SharePoint delete already used for the non-kept side of a Find Duplicates merge, with the same confirm-before-delete warning. Everyone else doesn't see the button.
- **1.7.5** — Fixed a real data-loss bug on any job with more than one Brightree pickup/exchange event (e.g. twins/combined shipments): a second event's Confirmed/Void CSV row was silently overwriting the first one's confirmed quantities instead of adding to them. Power BI now tags every row with its own PUEX ID, and the app uses it to add a genuinely different event's numbers alongside what's already there instead of replacing it.

See [CHANGELOG.md](./CHANGELOG.md) for the full version history.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (single file). This is what GitHub Pages serves. |
| `README.md` | This file. |
| `CHANGELOG.md` | Full version history. |

`data.csv` (the Power BI export) is **not** part of the app and must never be committed to the repo. You pick it from your PC with **Load CSV**.

**Version marker:** `const VERSION = '...'` near the top of the script, following standard SemVer (`MAJOR.MINOR.PATCH`):
- **MAJOR** - breaks or redefines something existing (a SharePoint schema change, a field that no longer means what it used to, an auth-method swap, a core status rule rebuilt). Resets MINOR and PATCH to 0.
- **MINOR** - new, additive capability; nothing old stops working. Resets PATCH to 0.
- **PATCH** - a pure bug fix, no new behavior.

It prints in the browser console on load (`[MDR Exchange Tracker] v1.7.5 (2026-12-19)`), alongside `const BUILD_DATE = '...'` for the calendar date of that deploy. Bump VERSION on every deploy, and add a `CHANGELOG` entry (with a matching `version` field) when the change is something users will see — and add a matching entry to `CHANGELOG.md` and update this file's **Recent changes** section (see "Deploying an update" below).

---

## Signing in

- Open the live site and click **Sign in with Microsoft**. Use your Microsoft 365 account.
  - `@mdr.net` accounts get the **MDR** view.
  - SGI accounts get the **SGI** view, branded "SGI Logistics Portal".
  - Any other domain is refused.
- You stay signed in all day. Sign-in uses the Microsoft authorization code flow with PKCE, and the app keeps a refresh token. The access token is renewed quietly about 5 minutes before it expires (a plain background request, no hidden iframe). If the refresh is refused (for example after about a day, or if the account was changed), a "Session expired" screen asks you to sign in again.
- Click your email (the chip in the header) to **sign out**. Signing out also clears the records cached in that browser.
- **Opening a saved copy from a drive** (for example `Y:\MDR Apps\Exchange Tracker\index.html`) shows a locked screen with an **Open live site** button. Sign-in only works on the live site.
- After a fresh sign-in, a **What's New** box shows the latest update. **Updates** in the header shows the full history.

## The header buttons

| Button | Who | What it does |
|---|---|---|
| SGI View / MDR View | MDR | Preview what the other side sees. Testing only, changes nothing. |
| Light / Dark Mode | All | Switches the theme. Remembered per browser. |
| Flash: On / Off | All | Turns the red pulsing on overdue rows on or off. |
| Refresh | All | Reloads every record from SharePoint. |
| **CSV** (green) | All | Downloads the rows **on screen** as a CSV (see Exporting). |
| **PDF** (red) | All | Prints or saves the rows on screen as a PDF report. MDR also gets a brief "SGI approximate arrival" notice when clicking either export button, logged to the App Log. |
| **✓ Completed** | MDR | Opens the Completed tab — a separate, read-only comparison of Confirmed/Void jobs (see Completed tab below). |
| Add Record | All | Adds a job by hand. Saving on a Job # that already exists no longer silently creates a duplicate — both records are kept, and a review popup opens (and reopens on reload until resolved) comparing the two so you can merge or keep them separate. |
| **⧉ Find Duplicates** | MDR | Scans every record for likely duplicates — same Job # + same patient, or same Job # + same reference # — and lists each pair to Approve (merge) or Reject (dismiss). Nothing merges without you clicking Approve. |
| Clear Cache | All | Wipes this browser's saved data and tokens and reloads. Fixes most odd behavior. You sign in again after. |
| **🧩 Settings ▾** | MDR | A menu holding **📥 Load CSV**, **GitHub** (antwainjordan@mdr.net only), and **🧩 Account Settings** — see Locked-field overrides & PURL below. |
| App Log | MDR | Who did what, and when (sign-ins, loads, exports, refreshes). |
| Updates | All | Full update history. |

Next to the buttons, the **presence bar** shows who else has the tracker open (seen in the last 10 minutes). The **sync light** shows Saved, Syncing, Synced or an error.

Next to the Exchange/Pickup/Mixed/All Done legend, **Last Updated** shows the most recent time the tracker was refreshed by **Load CSV**.

**MDR only:** on every page load, a reminder pops up not to print the report before SGI's data is back in. Close it with the X or by clicking outside it — that's logged to the App Log, and it doesn't block anything else from loading. (This reminder does not show for antwainjordan@mdr.net.)

## Filters

- **Month chips:** All, plus the current month and the two before it. **Custom** opens start and end date pickers. Months and ranges filter on **Pickup Date**. On a fresh load, the filter defaults to **Custom: 30 days ago through 7 days from today** instead of All.
- **Search:** patient name, patient ID, job #, reference numbers, piece names and serial numbers. It searches every matching record, not only the rows already loaded on screen.
- **Status:**

| Status | MDR view | SGI view |
|---|---|---|
| Incomplete | Not Job Closed, and the Late By Date has already passed — **or** Partial and not yet Confirmed (see below). | Same. |
| Pending | **Every still-open job, including late/Incomplete ones** — so MDR warehouse staff watching Pending (or 1:1 Match) never miss something SGI physically returned without updating the system. Use **Hide Late & Incomplete** to actually hide the late ones from view when wanted. | Job Closed but not yet Confirmed, **or** still open but the Late By Date hasn't passed yet — **or** Partial and not yet Confirmed. |
| Partial | Multi-piece job with at least one piece checked but not all of them — Job Closed or not. A Partial, not-yet-Confirmed job shows under **both** Pending and Incomplete at once (deliberately — so it can't be missed under either filter), regardless of Job Closed or the Late By Date, until every piece is explicitly checked or the job is Confirmed. Leaving a piece unchecked is never treated as "not picked up" — that's a separate, explicit checkbox (No Pickup). | Same. |
| Processing | ⚠️ Deprecated — logic removed. Chip and dropdown option stay visible but always show/match 0 records until it's rebuilt. | (not shown) |
| Complete | Confirmed (set by Load CSV, either a Confirmed or a Void row). | Same. |
| No Pick up | No Pickup is checked, regardless of other status. | Same. |
| All Active | Everything **except** Confirmed/Void jobs — those are sealed onto the separate **✓ Completed** tab instead (see below). | Everything. |

**Every stat badge counts only what's actually in the table right now** — including the Status dropdown and whichever chip filter is active, not just search/Hide-toggle/date-range. Selecting a Status (e.g. Complete) drops every other badge to match what's really on screen for that selection. **1:1 Match** and **Memory Download** both exclude jobs already pulled off the Confirmed/Void CSV.

- **Hide Late & Incomplete** (button next to Status): hides whatever rows the table is currently flashing red for — late by date passed, not complete, not closed — on top of whatever else is filtered. Click again to bring them back. View-only, changes no data, and resets on reload.
- **Hide Returned Jobs** (button next to Hide Late & Incomplete, SGI view only): hides any job already Job Closed — i.e. already returned to MDR — so SGI can see what still needs attention instead of scrolling past jobs just waiting on MDR to confirm. Click again to bring them back. View-only, never affects MDR's view.
- The **counter pills** (Incomplete, Pending, Partial, Processing, Complete, No Pick up, 1:1 Match, Memory Download) only count the records in the current search/Hide-toggle/date-range scope, not every record in the tracker. Click **Partial**, **1:1 Match**, or **Memory Download** to filter the table down to just those records, sorted by Pickup Date — click again to flip the sort direction, a third click clears the filter. **1:1 Match** means every piece on the job came back checked at exactly the expected quantity (no shortage, no overage).
- **Partial, Shortage and Overage** chips on each row only describe how items came back; they never move a record between statuses. (The Partial *Status filter and counter* above is a separate, stricter rule.)
- The table loads 50 rows at a time and loads more as you scroll. Click a column header with ⇅ to sort.
- **Top banner (SGI only):** a static, always-visible banner across the very top of the page reports whether Late & Incomplete and/or Returned Jobs are currently hidden or shown, for the active date range. It cannot be hidden. **MDR** sees its own separate banner tied to the same Hide/Show Late & Incomplete button, about SGI's incomplete PUEXs — informational text only.

## Reading a row

| Column | Notes |
|---|---|
| # (Job #) | A plain row number — the first visible row is always 1. Changes as filters/sorting change which rows are visible. |
| Pickup Date | Click to set or change. |
| Patient | Name and patient ID. **NEW** marks rows from a Daily load. 🔒 means the value came from the source file and is locked. |
| Job # | SGI job number. MDR: it links to SGI RapidShip tracking. |
| Pieces / Items | Every piece, with **EXC** (Exchange) or **PKP** (Pickup). A device's serial number shows on its own line under it (`SN: ...`), and ★ MD marks the device that needs a Memory Download (MDR only). |
| Reference | SO and PuEx numbers. MDR: 6-digit numbers starting with 1 open the Brightree Sales Order, and 5-digit numbers starting with 3 open the PuEx. SGI sees plain text. |
| Date Returned | Set automatically when the job is closed, or set by hand. |
| Job Closed (SGI) | Checking it stamps Date Returned with today's date. |
| No Pickup | Marks the job as nothing collected: every piece is checked with qty 0, and Date Returned and Job Closed are stamped. Shows an X. |
| Verified (MDR RCV) | MDR confirms the items were received. SGI can see it but can't change it. |
| Closed (Brightree) | MDR's final sign-off. It moves the record to Complete for both sides. Checked by hand, or automatically by **Load CSV**. |
| SGI Notes / MDR Notes | Free text, saved when you leave the box. SGI can read MDR notes but not edit them. |
| Activity (clock icon) | That record's full change history from SharePoint. |

**Row colors:** a blue bar is Exchange, purple is Pickup, yellow is Mixed. A pulsing red row is **overdue**: its Drop-off By date is today or earlier and it isn't Closed or Complete.

## Checking in pieces

- Tick a piece's checkbox when it comes back. The received qty fills in with the expected qty (shown as ×N). Change it if a different number came back, and **SHORT** or **OVER** appears.
- **Select All / Deselect All** ticks or clears every piece on the row. When the last piece is checked, the job closes automatically and Date Returned is set to today.
- **+ Add item** adds a piece that wasn't on the source list, from the item library or by typing a new name. Pieces added this way can be removed (✕). Pieces from the source are locked.
- **Serial numbers follow their device.** When a device name ends in a serial (for example `Oximeter MBH2601549` or `Concentrator B238300208DS`), that serial fills the piece's **SN** field automatically. It shows under the device and in Edit Record. A serial someone already typed is never overwritten. Accessories and model words (bags, cables, `Ped Reg Drive MAX4LPM`) don't get one.
- **Memory Download stays with its device.** The daily marks it on the device's own line (`Exchange - Memory Download -- Oximeter MBH2311043`), so that exact piece is flagged ★ MD. It is counted in the Memory Download pill and printed on the PDF/CSV notes (MDR only).
- The **Memory Download** checkbox in **Edit Record** is for the whole order. If you tick it and no piece is flagged yet, the app flags the device (the oximeter or apnea monitor, otherwise the piece with a serial). Unticking it clears the flag from every piece.

## Load CSV (MDR)

A single **📥 Load CSV** button handles everything. Power BI's **"MDR | SGI PUEX Report"** export can include **New**, **Confirmed**, and **Void** rows together in one file — each row is routed to the matching/merge logic for its own status, so nothing about how a row resolves onto a record depends on which files you pick.

1. Export the report from Power BI, including whichever of New/Confirmed/Void you want to load — all three at once is fine, so is just one.
2. Click **Load CSV** and pick the file.
3. The app checks the file has the columns the combined report always has (`Patient Name`, `Job #`, `Pieces`, `OtherIDs`, `DropOff By`, `Pickup Date`, `Entry ID`, `Pickup/Exchange Status`). If any are missing, nothing is loaded and you get a message telling you which columns it expected — there's no filename check, so a correctly-headed file loads no matter what it's named.
4. Each row is then split out by its own `Pickup/Exchange Status` and handled accordingly:
   - **New** rows match each row to an existing record by **patient plus at least one shared reference** (or the same Entry ID or job #; patient IDs like `13961` and `13961.00` count as the same), fill in blanks on existing records, add new references and pieces, update expected quantities, add new records for anything that can't be matched, treat **Return** lines as **Pickups**, and fill each device's serial number from its name. It **never** removes pieces or overwrites MDR's check-in work.
   - **Confirmed** and **Void** rows match each row to **every** existing record it fits, not just the first one found (so a pre-existing duplicate record doesn't leave one copy stuck in Pending), fill in **Closed (Brightree)** (and **Verified** for Confirmed, or the full **No Pickup** behavior for Void) only for fields that aren't already set, and create a new record, already resolved, for any row that doesn't match an existing one. A second, genuinely different Brightree event on the same job (tagged with its own PUEX ID column when present) adds alongside the first event's numbers instead of overwriting them.
   - **Rebookings/conflicts:** if the same patient and reference come in with a **different** job #, both New and Confirmed/Void rows keep the records separate and list them so you can check them.
   - Any row with a status other than New/Confirmed/Void is skipped and noted in the console.
5. Saves only the new or changed records to SharePoint, and puts a timestamped copy of the CSV in SharePoint Documents under **Daily Uploads**.
6. If SharePoint isn't connected, a red banner says the records were saved locally only. **Don't refresh** until it clears.
7. Once a job is marked Closed (Brightree), it moves to Complete for both MDR and SGI and drops out of the default Pending view and print.

## Completed tab (MDR)

Click **✓ Completed** in the toolbar to open a separate, read-only view of every Confirmed/Void job. Click **← Back to Active** to return.

**Columns:** Drop Off Date, Patient, Job #, **SGI**, **MDR Confirmed/Void**, **Actions**, Reference, Total Qty Confirmed/Voided, Match. Everything on this page is plain text — no checkboxes, no editable fields, no Select All; these records are sealed, except for the one allowlist-only action below.

- **Deleting a record (lock-edit allowlist only):** open a record's detail popup — a **🗑 Delete Record** button appears in the footer only for someone on the lock-edit allowlist. Confirms before deleting, then permanently removes the record from SharePoint — same irreversible delete the duplicate-merge button already uses, no undo in the app itself.

- **Correcting Patient ID (lock-edit allowlist only):** in that same detail popup, Patient ID is an editable field instead of the plain locked display. Type a corrected ID — if more than one Patient Name is already on file for that exact ID (usually a typo'd spelling), a dropdown of the real options appears; picking one saves the ID and the name together. A single name on file fills in automatically; an ID with no history on file just saves the ID itself. Also keeps the record's ExchKey Patient ID in sync so a later Appsmith/data.csv load doesn't carry the old ID forward.

- **Stat bar:** Fulfilled / Satisfied / Abandoned counts (plus No Match if any), scoped to the same search box and Pending Review toggle as the rows on screen.
- **SGI column** — requested quantity (from the Daily CSV) vs. what SGI actually entered at pickup. Always 2 quantities, never 3. A clean match: ✅ (confirmed) EXC/PKP 🔒 (from source) `[item] x3 🏷️ x3` (exact match). SGI returning less or more than requested is informational only, not an issue: 🔺 (less) / 🔻 (more). A piece SGI added by hand (not from the Daily CSV) always reads ✍🏼 on both sides. A piece SGI never checked in at all reads 🛑 (blank, never verified) and shows up in the Actions column asking to verify with SGI. If every piece on the job is zero or No Pickup is checked, the whole row reads 🚫 instead.
- **MDR Confirmed/Void column** — the same pieces compared against what that Confirmed/Void CSV row itself reported. 🏷️ exact match, ➕ shortage (Brightree confirmed less than requested — needs an inventory correction), ➖ overage (confirmed more — no action needed), 🚫 voided/all-zero, 🛑 "was removed from order" (a piece MDR requested that Brightree's CSV doesn't mention at all), ⁉️ a piece Brightree reported that was never requested (added at confirm time — worth checking for a PURL/PUEX). If SGI's own entered amount disagrees with what Brightree confirmed, a 3rd quantity and an alert icon are added: 🚚 (Brightree confirmed less than SGI said) or ⚠️ (more), plus 🚨 to flag it for investigation. When a job has more than one distinct Brightree PUEX event (tracked via the PUEX ID column, when present), each event's pieces are kept and compared separately instead of one overwriting the other.
- **Actions column** spells out, in plain English, what (if anything) needs follow-up for each piece on the row — shortages, voids, manually-added pieces, and SGI/Brightree mismatches each get their own line. A row with nothing to fix reads **🏷️ Exact Match**.
- **Duplicates:** if two (or more) SharePoint records exist for the same patient + Job #, a small **⧉ N records · Merge** button appears next to the Job #, here and on the Active view. Merging combines notes, pieces, and reference numbers onto one record and **permanently deletes** the other one(s) from SharePoint — there's no undo in the app itself (your SharePoint site's recycle bin may still catch it for a while, depending on your retention settings).
- **Total Qty Confirmed/Voided** sums the MDR column.
- **Match:** a record matched normally (patient plus a shared reference, Entry ID, or job #) shows **Fulfilled** — this means the Confirmed/Void CSV row resolved onto an existing record, not that quantities actually matched; a real shortage or overage still shows under Actions regardless of this label. A Confirmed/Void CSV row that didn't match anything existing — so it has no real SGI side to compare against — shows **No Match** in red, with the specific reason(s) underneath: No matching Patient ID, No matching Job #, and/or No matching PUEX/reference.
- **SharePoint setup required:** this tab's MDR column, Actions column, and No Match flag depend on 2 SharePoint columns — `ResolvedPieces` and `MatchReasons` — on the ExchangeRecords list, plus a third, `PendingResolved`, for the Pending Review queue. See "SharePoint lists used" below. Without them, everything still works in the browser you're using, but it goes blank for anyone else (or after a refresh) because there's nowhere to save it.

## Exporting

Both the CSV and PDF buttons use exactly the rows on screen (current month, range, status and search).

- **CSV** columns: #, Pickup Date, Drop Off Date, Patient, Patient ID, Job #, Pieces / Items, Reference, Notes, Job Closed (Yes/No). The Notes text matches the PDF: No Pickup, ★ Memory Download (MDR only), SGI notes, quantity differences and MDR notes. The file is named `MDR_Exchange_Report_YYYY-MM-DD.csv` and opens cleanly in Excel.
- **PDF** opens the print dialog with a one-table report. Rows are colored by type, and overdue rows are marked. Choose **Save as PDF** to keep a file.

## Dates and time zone

All "today" dates use **Central (Alabama) time**, whatever the PC's clock is set to. That covers Date Returned, the overdue check, export file names and the Daily Uploads archive name. Times shown in the App Log, the activity history and the PDF header are in Central time too. Audit timestamps are stored in UTC, which is normal, and converted for display.

## How saving works (for troubleshooting)

- Every change saves to this browser first, then to SharePoint.
- Saves for the same record always go out **one at a time, in order**: single edits, Load CSV batches and refresh retries all use the same queue. An older save can't undo a newer one, and a new record is created on SharePoint only once.
- A record whose SharePoint save hasn't been confirmed is kept on **Refresh** and retried automatically.
- SharePoint throttling (429/503) is retried with back-off. The sync light says "Rate-limited, retrying".
- A record deleted locally but not yet on SharePoint is retried until it succeeds, so it doesn't come back on refresh.

## Locked-field overrides & PURL

**Who can edit a locked field.** A value locked from source — Patient Name, Patient ID, Pickup Date, Entry ID, Job #, Shipped By, and the piece-level MDR Requested qty box — is normally read-only once it's locked. A user on the **lock-edit allowlist** (🧩 Settings ▾ → 🧩 Account Settings; defaults to `antwainjordan@mdr.net` only) can edit it anyway, same place in the UI as always, no special mode to turn on.

**What happens on the next CSV import.** A manual edit to a field that was actually locked is remembered as an override. The next time Load CSV brings in that record:
- If source now agrees with the manual value, nothing happens — the override just stands.
- If source disagrees, **source wins**: the manual value is overwritten, and a note naming the actual field(s) changed is added to MDR Notes (e.g. "Pickup Date was overwritten because source data was not updated..."). Because MDR Notes is a synced field, that note shows up as a normal entry in the record's Activity Log (SharePoint's own version history) — it reads as a labeled manual override, not a silent edit.

**PURL.** Any MDR employee — not just someone on the lock-edit allowlist — can add a piece as **PURL** instead of PKP, for a request that can't easily be pulled from source yet (for example, a PUEX you know about but haven't synced into Appsmith). A PURL piece:
- Shows a ⚙️ before its PKP badge, MDR view only — SGI never sees it and never has a PURL option.
- Keeps the requested qty you typed (it isn't zeroed out the way an ordinary manually-added piece is).
- Is never matched, altered, or removed by CSV source data, ever — none of the "source wins on mismatch" behavior above applies to it.
- A literal `PURL` token typed into the Reference field (by anyone, or already present on an incoming CSV row) always sorts to the very first position, displayed as plain text like any other reference number.

**Account Settings** itself (adding/removing who's on the allowlist) is restricted to someone already on the allowlist, so nobody can grant themselves override access. It needs the **AppSettings** SharePoint list — see below.

## SharePoint lists used

| List | Used for |
|---|---|
| ExchangeRecords | The records (one item per job). Needs 3 columns the Completed tab depends on — see below. |
| AppAudit | The App Log entries. |
| AppSettings | The lock-edit allowlist and any future shared app settings. Needs the default **Title** column plus one more **Plain text** column named `Value`. Add it once: open the site, **+ New > List**, name it `AppSettings`, then **+ Add column > Single line of text** (or Multiple lines), name it `Value`, save. If this list doesn't exist yet, Account Settings falls back to the `antwainjordan@mdr.net`-only default and tells you to create it before saving. |
| Presence list | Who's online (heartbeat every 4 minutes). |
| Documents > Daily Uploads | Archived copies of each `data.csv` loaded. |

### Adding the Completed tab's 3 columns (one-time setup)

The Completed tab's MDR column, Actions column, No Match flag, and Pending Review queue are saved to SharePoint through 3 columns on **ExchangeRecords** — `ResolvedPieces`, `MatchReasons`, and `PendingResolved`. Add them once, the same way for all three:

- Open the ExchangeRecords list, click **+ Add column**, choose **Multiple lines of text**
- Name it `ResolvedPieces`, choose **Plain text**, and save
- Repeat for a column named `MatchReasons`, Plain text, save
- Repeat for a third column named `PendingResolved`, Plain text, save

There's no "unlimited length" toggle to look for — that setting only exists for document library columns. A list's Multiple lines of text column already holds roughly 64,000 characters by default, same as the existing `Pieces` column. After all three columns exist, open the tracker and run **Load CSV** once (with a Confirmed/Void export, or a combined one) to backfill every record whose CSV row still matches. A record confirmed before these columns existed, or whose original Confirmed/Void CSV export is no longer available, stays blank on the left — there's no way around that one.

## Known limitations

- The Completed tab's MDR column, Actions column, No Match flag, and Pending Review queue only work once the `ResolvedPieces`/`MatchReasons`/`PendingResolved` SharePoint columns exist (see above) — without them they render correctly in your own browser but go blank for anyone else or after a refresh.
- A record confirmed before those columns existed (or whose original Confirmed/Void export is no longer available) can't be backfilled and stays blank on the Completed tab's left side.
- Merging duplicate records permanently deletes the non-kept record(s) from SharePoint with no in-app undo (your SharePoint site's own recycle bin may still catch it, depending on retention settings).
- The multi-PUEX-event tracking added in 1.7.5 only keys off the PUEX ID column when Power BI's export includes it; a CSV predating that column still behaves the way earlier versions did (a second event's numbers can overwrite the first's).
- The **Processing** status is deprecated: the chip and dropdown option are still visible but always show/match 0 records until it's rebuilt.

## Deploying an update

1. Edit `index.html`, bump `VERSION` (SemVer - see the note above), and add a `CHANGELOG` entry with a matching `version` field if users will notice the change.
2. Add a matching entry to `CHANGELOG.md` (Keep a Changelog format: version + date heading, grouped under Added/Changed/Fixed/Removed), and update this file's version number near the top and its **Recent changes** section.
3. Commit and push **only** `index.html`, this README, and `CHANGELOG.md` to `antwainjordan-mdr/mdr-exchange-tracker`. Never commit any `.csv`.
4. After GitHub Pages updates (a minute or two), open the live site, press Ctrl+F5, and check the console shows the new version.
5. Tag the release in the repo to match (`git tag v1.0.0 && git push --tags`, or a GitHub Release) - this is done outside what's in this file, directly against the GitHub repo.

## Azure setup for sign-in

- App registration redirect URI must be listed under the **Single-page application** platform (it already is): `https://antwainjordan-mdr.github.io/mdr-exchange-tracker/`
- Delegated permissions needed: `User.Read`, `Sites.ReadWrite.All` (admin consent already granted, including for SGI). `offline_access` is requested at sign-in and needs no extra consent step.
- **Implicit grant** (access tokens / ID tokens) is no longer used by the app. Leave it enabled until MDR and an SGI guest account have both signed in on this build, then uncheck both boxes under Authentication.
