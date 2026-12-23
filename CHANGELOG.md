# Changelog

All notable changes to the MDR Exchange Tracker are documented in this file, newest first, grouped under Added / Changed / Fixed / Removed (a group is left out of a version's entry when it has nothing in it).

Versioning switched from date-slug build tags (e.g. `2026-11-06-qol-batch`) to SemVer (`MAJOR.MINOR.PATCH`) starting at `1.0.0` on November 8, 2026. Entries from before that date keep their original build tag as the historical record of what they were actually called at the time — they were not renumbered retroactively. See `README.md` for what SemVer means in this project and how to deploy a new version.

## [1.9.1] - 2026-12-23
### Added
- Completed tab, lock-edit allowlist only: Patient ID is now editable from a record's detail popup. Entering a corrected ID shows a dropdown of every distinct Patient Name already on file for that exact ID when there's more than one (a typo'd spelling); picking one saves both together. A single name on file fills in automatically; an ID with no history saves just the ID.
- Correcting Patient ID here also refreshes the Patient ID component of the record's ExchKey, so a later Appsmith/data.csv load doesn't carry the old ID forward.

## [1.9.0] - 2026-12-22
### Added
- 📎 Appsmith Correct (🧩 Settings, lock-edit allowlist only): a permanent, re-runnable tool that corrects Reference #s, Entry ID, Shipped By and Pickup Date against an Appsmith export (CSV). Matches each record by Entry ID first, falling back to an exact reference-set match when a record's own Entry ID is blank. Nothing is written until a before/after preview is reviewed and Apply is clicked; unchecked rows are skipped, and a CSV of exactly what changed can be downloaded afterward.
- Reads Description text to extract each shipment's reference number(s): "SO"/"ONS"/"Sales Order" labels an SO reference, "PUEX"/"Pickup/Exchange" labels a PUEX reference, "PURL ######" is read as both an SO-range reference and the literal PURL token. An unlabeled number is read as SO (6 digits starting with 1), PUEX (5 digits starting with 3), or a Patient ID mention to leave alone (5 digits starting with 1 or 2).
- A file row whose Description can't be resolved to any reference number, and a tracker record that matches nothing in the file at all, are both called out for manual review rather than guessed at.
- When SGI reattempts a shipment without a new Appsmith entry, two different tracker records can end up matching the same Entry ID; the review list distinguishes them with a report-only "-1"/"-2" suffix — the Entry ID actually saved stays an exact, unsuffixed match to Appsmith's.
- New "Brightree" theme — a cosmetic option matching Brightree's own light-blue-and-white look. The theme button now cycles Dark → Light → Brightree → Dark.

## [1.8.0] - 2026-12-22
### Added
- Completed tab: a user on the lock-edit allowlist can now permanently delete a record straight from its detail popup (a true duplicate, or a record that should never have existed). Same irreversible SharePoint delete already used for the non-kept side of a Find Duplicates merge, with the same confirm-before-delete warning. Everyone else never sees the button.

## [1.7.5] - 2026-12-19
### Fixed
- A real data-loss bug on any job with more than one Brightree pickup/exchange event (e.g. two patients shipping under one combined Appsmith entry, each with their own PUEX): a second event's Confirmed/Void CSV row was silently overwriting the first one's confirmed quantities instead of adding to them, so the Completed tab's MDR Confirmed total only ever reflected one of the two PUEX events. Power BI now tags every row with its own PUEX ID, and the app uses it to tell "the same PUEX reappearing" (still refreshes to the newest number, unchanged) apart from "a different PUEX on the same job" (now adds alongside what's already there instead of replacing it). A CSV without the PUEX ID column still behaves exactly as before.
### Changed
- The same PUEX ID tagging also applies to the Daily/Active side: two patients sharing one combined job who each have their own same-named piece (e.g. both have a "D Cylinder") are now kept as separate, correctly-tracked lines instead of risking one quietly absorbing the other's quantity. Existing records self-heal automatically the first time a tagged row matches them, but only when there's exactly one same-named piece on file to attach it to — if there's more than one (ambiguous which patient's is which), they're left alone rather than guessed at, and the new data comes in as its own line.

## [1.7.4] - 2026-12-18
### Changed
- Completed tab: added an always-visible "Showing X of Y records" line above the table, separate from the "Loading more..." row that only exists briefly inside it, so it's never ambiguous whether everything has actually finished loading or there's genuinely more further down. Also loads 100 rows at a time instead of 25, and starts loading the next batch well before you actually scroll to the bottom, so continuous scrolling feels less stop-and-go.

## [1.7.3] - 2026-12-18
### Fixed
- The Completed tab's stat bar was still showing the Active tab's badges (Incomplete, Pending, Partial, Processing, Complete, No Pick up, 1:1 Match, Memory Download), none of which mean anything once a job is Confirmed/Void. It now shows Fulfilled / Satisfied / Abandoned counts (plus No Match if any), matching the Match column already shown in the table, scoped to the same search box and Pending Review toggle as the rows on screen.

## [1.7.2] - 2026-12-18
### Added
- Add/Edit Record now warns right under the Patient ID field as you type if it doesn't look like a real Patient ID — every real one is 5 digits starting with "1", so typing a reference number or Job # into that field by mistake (the exact bug behind 1.7.1's "Unknown Patient" fix) gets flagged immediately instead of silently turning into a placeholder later. Also checked when opening an existing record that already has a bad value saved in it.

## [1.7.1] - 2026-12-18
### Fixed
- A Patient ID with no matching history (1.7.0's "PIDerr") now always shows as "Unknown Patient" everywhere it's displayed — the table, the PDF and CSV exports, the Activity Log, the merge/duplicate/rebooking dialogs, and the Add/Edit Record modal — instead of the raw "PIDerr" text. On the backend it's still stored as a placeholder so it's never confused with a real name, but each one now gets its own number (1PIDerr, 2PIDerr, ...) instead of every one sharing the exact same text — two different unresolved patients could otherwise look like the exact same person and get wrongly flagged or merged as duplicates. A later CSV/Confirmed-Void import that resolves the real Patient ID can now also replace this placeholder automatically, the same way it already does for a blank/"Unknown" name. A one-time cleanup renumbered every existing record that already had the old, unnumbered "PIDerr" text.

## [1.7.0] - 2026-12-16
### Added
- Patient ID ↔ Patient Name auto-fill in Add/Edit Record. Typing 3+ digits of a Patient ID shows a live dropdown of matching patients from everything already loaded; typing 3+ letters into Patient Name does the same, matching the first 3 letters of a first or last name only (never a middle-of-the-name match). Picking an entry fills both fields and locks the other one so they can't be changed separately afterward — click the 🔗 next to the locked field to clear both and search again (a user on the lock-edit allowlist can still edit either field regardless). Finishing a Patient ID without picking from the dropdown: a single match fills in the name automatically; more than one different name on file leaves Name for you to type instead of guessing; no history at all fills Name with "PIDerr". An already-typed, real-looking name is never silently overwritten. A one-time cleanup also backfilled Patient Name on every existing record that was still blank/"Unknown," wherever its Patient ID resolves to exactly one name already on file.

## [1.6.3] - 2026-12-15
### Fixed
- ExchKey (corrects 1.6.0–1.6.1): the rule for a resolved Patient ID or tracking number in the key was wrong. A placeholder (`PIDerr`/`XXXXXXX`) turning into a real value is still the same record and still updates in place. But a real value changing to a **different** real value (e.g. SGI creating a brand new Job # because the first attempt failed, or a genuinely different Patient ID showing up on the same PUEX/Entry) is **not** the same record — it now correctly creates a new one and shows up in the Rebookings/Conflicts review, the same way a conflicting Job # has always been handled, instead of silently overwriting the existing record's Job # or Patient ID with a value that actually belongs to a different booking or patient. A value that reverts back to a placeholder on a later refresh is still ignored either way, as fixed in 1.6.2.

## [1.6.2] - 2026-12-14
### Fixed
- ExchKey follow-up to 1.6.1: the Job # field itself was already protected from a reverted/blank value, but the stored ExchKey string wasn't — since Power BI's export is a snapshot, not kept history, a later load could in theory momentarily report the Patient ID or tracking number as unresolved again even after a real value had already been seen, and the stored key would have quietly shown that placeholder again. A resolved Patient ID or tracking number in the stored key can no longer regress back to its own placeholder; only a genuine real-to-real change still updates it.

## [1.6.1] - 2026-12-14
### Fixed
- ExchKey follow-up to 1.6.0: if a first job attempt failed and SGI created a brand new Job # for the exact same PUEX/Entry, the record's Job # was staying stuck on the old, abandoned one — only the internal ExchKey was quietly refreshing, not the Job # field itself. Job # now updates to the new value immediately, the same way Pickup Date already tracks source changes, whenever a row is confirmed to be the same PUEX+Entry event by ExchKey.

## [1.6.0] - 2026-12-14
### Added
- Records now identify themselves using Power BI's own stable ExchKey (built from Brightree's PUEX ID and Appsmith's Entry ID) instead of only guessing from patient name, reference numbers, and Job #. Once a row carries this key, it becomes the primary way that row is matched to an existing record; the old patient/reference/Job# matching only kicks in as a fallback for older records that don't have a key yet (they get one stamped on automatically the first time they match). The Patient ID and Job # portions of the key can still change in place without creating a duplicate record. Requires three new SharePoint columns: `ExchKey`, `DateTimeAdded`, `DateTimeUpdated`.
- Every record now tracks when it was first added and when it was last updated. The added time is stamped once and never changes; the updated time refreshes every time something about the record actually changes.
### Removed
- The two leftover one-time tools in the Settings menu, Ref Cleanup and BT Sync. Both were explicitly temporary (from versions 1.4.17 and 1.4.21) and had long since served their purpose.

## [1.5.5] - 2026-12-13
### Fixed
- A lot of jobs that finished out as Confirmed or Void were staying stuck on "Unknown" for Patient Name on the Completed tab, even though the Confirmed/Void file itself had the real patient name and ID on that row. Load Daily already fills in a blank/"Unknown" Patient Name or Patient ID from an incoming row when it matches an existing record, but Load Confirmed/Void never did — it only filled those in for a brand-new record, not when updating an existing one. Load Confirmed/Void now fills in a blank/"Unknown" Patient Name or blank Patient ID the same way Load Daily does, and only ever fills a blank — it never overwrites a real name or ID already on the record.
### Changed
- Cleanup (no behavior change): removed two old functions nothing in the app was calling anymore (a leftover pre-1.5.0 locked-field check, and the exact-match duplicate grouping that 1.5.2 fully replaced), and corrected a few stale code comments. Also brought the Find Duplicates / merge-badge matching logic up to date so it recognizes a combined Patient ID (e.g. "18378, 18461") the same way Load Daily and Load Confirmed/Void already do.

## [1.5.4] - 2026-12-12
### Fixed
- Jobs for an unidentified patient (blank Patient Name, or "Unknown", with no Patient ID yet) could duplicate — then triplicate — every time the daily or Confirmed/Void CSV was loaded, as long as that job stayed open and kept reappearing in the export. Matching an incoming row onto an existing record requires a real name or Patient ID to compare on, on purpose, but that meant the exact same unidentified shipment could never re-match its own existing record either. Now, only when neither side has a real name or ID to compare, matching falls back to requiring Job # AND the reference number to both agree — strong enough that two genuinely different unidentified patients still won't merge, but the same unidentified shipment now correctly resolves onto its own record instead of duplicating.

## [1.5.3] - 2026-12-03
### Fixed
- The Activity Log popup (either the per-record Log button or the App Activity Log) could get cut off by the bottom of the window when you clicked "Load more" to see older entries. It already repositions itself to stay on-screen when it first opens, but wasn't re-checking its position after it grew from loading more entries. It now re-checks and re-positions itself every time more entries are loaded.

## [1.5.2] - 2026-12-02
### Fixed
- When 2 or more patients shared the same tracking/reference number on one job (e.g. twins on the same shipment), the app showed them as separate, duplicate-looking rows instead of recognizing them as one combined record. The automatic "⧉ Find Duplicates" grouping now uses the same matching rule everywhere (same job, and either a matching Patient ID/name or an overlapping reference). When merged, if both patients have a real, different Patient ID, they're combined into one comma-separated value (e.g. "18378, 18461") instead of one being silently dropped. Opening a combined record's patient page in Brightree now opens the first listed patient. A later daily CSV import for just one of those patients will still correctly match the combined record.

## [1.5.1] - 2026-12-02
### Fixed
- Merging two duplicate records (⧉ Find Duplicates, or the review popup after Add Record) could silently drop a piece's SGI-reported qty to blank. When both records had a piece with the same name/type, the merge kept only the keeper's copy and threw away the other one entirely. The keeper's piece still wins on everything that locks/identifies it (fromSource, expected qty, type); the SGI-reported side (received qty, checked, serial #, Memory Download) now merges in instead. If both copies actually had a different reported qty, neither is guessed — the keeper's is kept and a note is added to MDR Notes flagging the conflict.

## [1.5.0] - 2026-11-20
### Added
- Locked-field manual override: a user on the lock-edit allowlist (Account Settings 🧩, default: antwainjordan@mdr.net only) can now edit a value that's locked from source — Patient Name, Patient ID, Pickup Date, Entry ID, Job #, Shipped By, and the piece-level MDR Requested qty box. On the next CSV import, source wins if it disagrees with the manual value, and a note naming the actual field(s) changed is added to MDR Notes (which shows up in the Activity Log as a labeled override).
- PURL: any MDR employee can flag an added piece as PURL instead of PKP, for a request that can't easily be pulled from source yet. A PURL piece gets a ⚙️ before its PKP badge (MDR-only) and is never matched, altered, or removed by CSV data. A literal "PURL" token typed into the Reference field (or already present on an incoming CSV row) always sorts to the very first position, as plain text.
- New Settings menu (🧩, next to Clear Cache) consolidating Load CSV, Ref Cleanup, BT Sync, and GitHub — formerly four separate toolbar buttons — plus a new Account Settings panel for adding/removing who's on the lock-edit allowlist. Requires a SharePoint list named `AppSettings` (Title + Value columns).
### Changed
- The quick "+Add Item" view and the full Add/Edit Record popup's item picker both drop the old Exchange/Pickup choice: SGI gets a single PKP control (no dropdown, no PURL), MDR keeps a PKP/PURL choice.

## [1.4.38] - 2026-11-16
### Changed
- Verified (MDR RCV) column is MDR-only now, same as Closed (Brightree) — SGI no longer sees it at all (it used to show up disabled/view-only for SGI).

## [1.4.37] - 2026-11-16
### Changed
- "Export as" CSV: dropped the No Pickup and Verified columns, added Drop Off Date (the Late By Date) right after Pickup Date.

## [1.4.36] - 2026-11-16
### Fixed
- "Pending Review" and "Add Pending Correction" (both Completed-tab-only tools) were showing up on the Active view too. A routine that runs on every render was unconditionally re-showing every MDR-only toolbar button, overriding the Completed-tab visibility check for just those two. They're now excluded from that blanket show.

## [1.4.35] - 2026-11-16
### Fixed
- Reference number links (SO Order / PuEx, Brightree) now stay clickable for MDR previewing SGI View for testing — they only go plain-text for a real SGI-authenticated session. Previously the preview toggle itself flipped this off, same as a real SGI login would.

## [1.4.34] - 2026-11-16
### Fixed
- Pickup Date (a locked/source field, same as MDR Requested qty) only ever got filled in the first time it was blank and then froze — a later report correcting the date never took. It now updates to track the most recent source value whenever it changes, and Late By Date recalculates whenever Pickup Date changes instead of only the first time it's set.

## [1.4.33] - 2026-11-16
### Changed
- "➕ Add Pending Correction" no longer appears while the Status filter is set to Pending — it only ever applies to a Confirmed/Void job.

## [1.4.32] - 2026-11-16
### Fixed
- When a daily report carried more than one line for the same item name on one job, every one of those lines was matching the same existing piece and overwriting its MDR-requested qty in turn, so only whichever line processed last survived. Incoming same-named lines are now summed into one real total before matching.

## [1.4.31] - 2026-11-16
### Fixed
- Merging same-named pieces (1.4.29) was summing every duplicate's MDR-requested qty into the merged total, including a leftover manual (SGI) quantity that never actually matched source — so the merged line inherited the lock and showed an inflated, unconfirmed MDR-requested number. The merge now only sums MDR-requested qty from the duplicate(s) that actually matched source. Also reordered two related cleanups so the manual-qty-to-zero fix (1.4.30) always runs before the duplicate merge.

## [1.4.30] - 2026-11-16
### Changed
- SGI manual entries now put the typed qty only into the return qty — MDR Requested shows 0 and stays locked until a source entry matches the item by name, at which point it's overwritten with the real requested qty from source. SGI's return qty box is now editable at any time, not just once at add time. One-time cleanup zeroed MDR Requested on every existing unmatched manual piece, backfilling any blank return qty from that piece's original typed qty first.

## [1.4.29] - 2026-11-16
### Added
- Same-named pieces on a job now merge into one line instead of staying split across separate Exchange/Pickup entries — e.g. "D Cylinder" x6 and "D Cylinder" x1 become a single "D Cylinder" x7. Expected and received quantities are summed, a merged line is checked only if every piece that fed into it was checked, and it's marked source if any of them were. One-time cleanup merged every existing record's duplicate-named pieces immediately; the quick-add popup and the full Add/Edit Record modal now also merge into an existing same-named piece instead of creating a duplicate line.

## [1.4.28] - 2026-11-16
### Changed
- Every piece type now collapses to Pickup — Exchange and Return no longer exist as distinct types anywhere in the app. The EXC badge is gone; everything shows PKP. One-time cleanup also rewrote every piece already saved across every existing record.

## [1.4.27] - 2026-11-16
### Changed
- Reverted 1.4.26's name+type match key: Pickup vs. Exchange/Return type shouldn't be a factor in matching for now. Daily load piece matching is back to name alone — a hand-added piece becomes source as soon as a source line with the same item name comes in, regardless of type.

## [1.4.26] - 2026-11-16
### Changed
- Reverted 1.4.25's "flip every piece to source" change. A hand-added piece should only convert to source when a source line actually matches it (same item AND same type); a source line for a different type of the same item now correctly comes in as its own separate source line.
- Daily load piece matching now keys on item name + type together, not name alone.

## [1.4.25] - 2026-11-16
### Changed
- (Reverted in 1.4.26 — recorded for history.) Daily load: once a job showed up in today's daily feed at all, every piece already on that record was marked source/locked — not just the one piece whose name matched a line in today's row.

## [1.4.24] - 2026-11-16
### Removed
- The offline/offsite demo build. `index-offline.html` and the `offline-sample-csv/` sample data are no longer part of the project and are not maintained going forward. The live site (`index.html`) is unaffected.

## [1.4.23] - 2026-11-16
### Added
- Daily loads now read the new pieces format from Power BI (e.g. "Pickup 1 Concentrator SN: 21235800 (Memory Download)") as well as the old "Pickup -- Name → 1" format.

## [1.4.22] - 2026-11-13
*(Built in a different working session than the rest of this file's history; reconstructed here from project notes since it was never carried into this changelog at the time.)*
### Changed
- Restored the Add Record duplicate Job # check on the live site.
- Hand-added items no longer read Fulfilled.
- BT Sync no longer sets Job Closed.
### Removed
- Ref Cleanup.

## [1.4.21] - 2026-11-12
### Changed
- Completed tab: everything Brightree reported now shows up, and missing items show 0 instead of blank (blank now only means no Brightree lines are on file for the job at all).
- A Brightree line now pairs with the requested item by serial number when the names differ, and also pairs by name when SGI chose a different type.
### Added
- TEMPORARY (`index.html` only): 🔄 BT Sync button (MDR only), for a one-time pass over the Completed tab reconciling it against a Brightree PUEX Line Item Report export (`MDR_BT_Sync.csv`). Shows a preview first; nothing saves until Apply.

## [1.4.20] - 2026-11-12
### Added
- Match column: new "Abandoned" label (red), shown when SGI reported items returned on a line and Brightree confirmed a different amount. Order: Fulfilled, then Abandoned, then Satisfied, then No Match.

## [1.4.19] - 2026-11-12
### Added
- Match column: Fulfilled (every line confirmed exactly as requested) vs. Satisfied (matched and accepted but not exactly as requested — something short, over, voided, blank, or added at confirm).
### Changed
- The 👀 icon next to the MDR requested qty now looks the other way (a CSS mirror only).
### Removed
- Completed tab's separate SGI Returns column — each MDR Confirmed/Void card already shows all three numbers (MDR requested, what SGI entered, what Brightree confirmed/voided), so the standalone column and the detail popup's "Returns" section were redundant.

## [1.4.18] - 2026-11-12
### Changed
- Merge: Confirmed/Void (MDR) wins. Once a PUEX is Confirmed or Void in Brightree, a merge can't override that with SGI's side. Full keeper-selection and field-carryover rules documented for the merge path; references are combined with no repeats; a name-mismatch warning shows before confirming a merge.
- Load CSV: newest Confirmed/Void row wins — a Confirmed or Void PUEX can't be undone in Brightree, so a matching row's Brightree lines and status always replace what's on the record, instead of the 1.3.0 rule that sent a second Confirmed/Void row to Pending Review.
- Name matching (Ref Cleanup and the merge warning) now tolerates a single-letter match and extra words (e.g. "Coolidge, Mary G." matches "Coolidge, Mary Grace").
- Ref Cleanup rows held back because the name didn't match now show their changes and an Include checkbox so a true typo can still be applied.

## [1.4.17] - 2026-11-12
### Fixed
- No repeated reference numbers on a job. Each number now appears once per record, in its original order; a repeat is removed on tracker load (one-time cleanup), on Load CSV (new records and merges), and on Add/Edit Record save.
### Added
- TEMPORARY (`index.html` only): 🧹 Ref Cleanup button (MDR only, next to Load CSV), for a one-time cleanup from Appsmith's `MDR_Reference_Cleanup.csv` export. Matches existing records only by Entry ID; shows a preview first, nothing saves until Apply.

## [1.4.16] - 2026-11-12
### Added
- Patient name in the table opens the patient's Brightree Orders page for MDR (via xMDR Tools' PID → PatientKey lookup); plain text for SGI.
- Edit Record layout reorganized (Patient ID | Reference, Patient Name | Job #, Entry ID | Pickup Date, Shipped By | Drop Off By), with MDR-only links on several field labels.
- Reference boxes (MDR only): single click copies, double-click opens the Sales Order or PUEX in Brightree.
- Shipped By field, filled from the daily's Assigned To column as first name + last initial, locks once set from the CSV.
- Serial # box, shown for items in a known serial-tracked item list or any piece that already has a serial.
### Changed
- SGI and hand-added records: once saved, SGI can only edit Patient ID, Job # and Reference unless those are locked from source.
- GitHub button moved into the 🧩 Settings menu (previously its own toolbar button).
### Fixed
- Copy buttons: every ⧉ icon stopped its own click, so the copy code never ran — copying now works and no longer also opens the record.
- Empty area below the table: hidden date-picker calendars had no anchor and stretched the page far below the table — they're now anchored to their date field.
### Removed
- The temporary 🧾 PUEX Backfill button (its one-time status catch-up was done).

## [1.4.15] - 2026-11-11
### Changed
- Active tab piece cards reworked: lock icon and remove button moved outside the card, three-column layout inside, narrower qty boxes, MDR box always blue in every theme and in SGI view.
- The lock map now decides editability for every record — a hand-added record starts unlocked, and its source fields lock only once Load CSV matches it. Job # now locks when it came from the CSV; Reference stays editable.
- Confirmed and Void jobs are now hidden from SGI's view entirely (MDR still sees them under ✓ Completed). For SGI, Complete now means Job Closed.
### Added
- TEMPORARY (`index.html` only): 🧾 PUEX Backfill button (MDR only), a one-time catch-up of PUEX statuses Brightree had but the tracker never got, from a Brightree PUEX Line Item Report export. Removed in 1.4.16.

## [1.4.14] - 2026-11-11
### Changed
- Active tab: new piece card layout — checkbox outside the card on the left, remove button outside on the right for hand-added pieces, lock and PKP/EXC/RTN badge in the top-left corner, qty boxes stacked and smaller on the right.

## [1.4.13] - 2026-11-12
### Changed
- Active tab: piece rows are boxed cards again (colored border by Match/Short/Over), and the MDR requested qty is its own box again (always blue, read-only), replacing the inline "×N" tag from 1.4.10–1.4.12.

## [1.4.12] - 2026-11-12
### Fixed
- The received-qty box on the Active tab's piece rows had almost no visible border before a piece was checked in. The border now uses a lighter, clearly visible default color.

## [1.4.11] - 2026-11-11
### Added
- 📊 Inventory Reports button in the header (MDR view only, requires xMDR Tools extension 1.19.0+), opening a window that runs and reports on xMDR Tools' Inventory Reports.
### Changed
- `<meta name="version">` now carries the app version instead of an old date stamp.

## [1.4.10] - 2026-11-10
### Changed
- Active tab: "Pieces / Items" rows go back to their own flat, single-line style instead of the Completed tab's boxed card layout, and the column is widened (up to 400px).

## [1.4.9] - 2026-11-10
### Changed
- Completed tab now loads 25 rows at a time instead of rendering every completed/void record at once (this is what was making the tab slow to open); the next 25 load automatically once you've scrolled about 2/3 of the way down. Searching still shows every match at once.
- Smaller, tighter piece cards on both Completed and Active; PKP/EXC/RTN badge moved into the qty row; Completed tab's Actions column lines up by brackets; piece-card icons about 30% bigger.

## [1.4.8] - 2026-11-10
### Changed
- Completed tab: MdR Request qty box gets a 👀 icon; 2-box cards (SGI Returns) split into a left/right half instead of spreading evenly; lock and return-type badge split into a top/bottom half.

## [1.4.7] - 2026-11-10
### Changed
- Completed and Active: qty/icon pairs in each piece card now spread evenly across the card's full width instead of bunching in the middle.

## [1.4.6] - 2026-11-10
### Fixed
- Active tab: a layout regression from 1.4.5 had turned the "Pieces / Items" rows into a tall, gappy vertical stack — they now use the same 2-part card as the Completed tab's comparison cards.
### Changed
- Item names centered in the card's header row on both tabs; the return-type badge now stacks under the source lock icon instead of sitting beside it.

## [1.4.5] - 2026-11-10
### Changed
- Completed tab: reworked both piece cards around the same 2-part layout — a header row on top, a row of qty boxes centered underneath — so SGI Returns and MDR Confirmed/Void line up again piece for piece.

## [1.4.4] - 2026-11-10
### Changed
- Completed tab: MDR Confirmed/Void card's 3 quantity boxes restacked as labeled rows instead of side by side. SGI Returns card unchanged.

## [1.4.3] - 2026-11-10
### Changed
- Completed tab: consistent centered alignment across Drop Off Date, Patient, Job #, Total Qty, and Match; capped the Patient column's width so long names wrap instead of stretching the column.

## [1.4.2] - 2026-11-10
### Changed
- Completed tab: renamed "1:1 Match" to "Fulfilled" (it was never actually a quantity check). "Pickup Date" column renamed to "Drop Off Date", with row sort following it. Tightened several columns to make more room for the piece cards.

## [1.4.1] - 2026-11-10
### Fixed
- Completed tab Actions column overflow: a piece card with 3 quantity boxes had no width cap matching its column and could bleed past the column boundary. It now wraps its quantity boxes onto a second line when there isn't room.

## [1.4.0] - 2026-11-10
### Changed
- Replaced "Load Daily" and "Load Confirmed/Void" with one "📥 Load CSV" button (MDR only). Power BI's "MDR | SGI PUEX Report" export can now include New, Confirmed, and Void rows together in one file — each row is routed automatically by its own `Pickup/Exchange Status` into exactly the same matching/merge logic the two old buttons always used.
- The upload is now locked to matching headers only (`Patient Name`, `Job #`, `Pieces`, `OtherIDs`, `DropOff By`, `Pickup Date`, `Entry ID`, `Pickup/Exchange Status`), not a filename check.

## [1.3.1] - 2026-11-10
### Fixed
- A real identity-collision risk: SGI sometimes leaves patient name as the literal placeholder "Unknown", and a blank name could also round-trip through SharePoint's `Title` field and come back as "Unknown" too. Two different "Unknown" records could get treated as the same patient if they ever shared a reused job#/reference/entry ID. "Unknown" (and a truly blank name) never counts as a name match on its own now.
### Added
- Manual "Add Record" duplicate check: saving a new record for a Job # that already exists no longer silently creates a duplicate — a review popup opens comparing it against the existing record, with Merge Now or Keep Both — Resolved.
- New "⧉ Find Duplicates" tool: scans existing records for likely duplicates (same Job # + patient match, or same Job # + same reference #) and surfaces each pair to Approve (merge) or Reject (dismiss).
- New non-blocking alert: if a Daily or Confirmed/Void row comes in with a reference # that already exists on a different Job #, you're notified via toast and the App Log.
- A row with a real patient name but no resolvable Patient ID now shows a small "⚠ no PID" flag next to the Patient ID in the table.
### Changed
- Completed tab: the SGI Qty box is now always orange, regardless of match/short/over/issue state.

## [1.3.0] - 2026-11-09
### Fixed
- A real data-loss bug: a job # can legitimately have more than one Brightree pickup/exchange event (e.g. two patients shipping to the same address), but "Load Confirmed/Void" matched by job#/reference/Entry ID, not pickup date — so a second event's CSV row was silently overwriting the first event's Confirmed/Void numbers with no trace left behind.
### Added
- New rule: nothing merges without approval. Once a job already has Confirmed/Void data on it, anything new goes to a "Pending Review" queue instead of overwriting it — Approve adds its quantities into the job's total, Reject discards it.
- Completed tab: a job with something waiting shows a "🕐 N Pending" badge next to its Job #; new "🕐 Pending Review" toolbar toggle filters to just those jobs.
- New "➕ Add Pending Correction" button (Completed tab, MDR only): manually queue recovered Confirmed/Void numbers for a job. Needs a new SharePoint column, `PendingResolved`.

## [1.2.1] - 2026-11-09
### Fixed
- Completed tab Actions column spacing: proper padding from the MDR Confirmed/Void column, each category top-aligned on its own line, no more visual overlap with the row below when all 4 categories were flagged.

## [1.2.0] - 2026-11-09
### Changed
- Completed tab Actions column rebuilt around 4 labeled categories (MdR Request Issues, SGI Reports, SGI Returns, SGI or Patient Missing) instead of one free-text sentence per piece. A piece with no issue on any axis is left out of the breakdown; items sharing the same icon within a category are grouped onto one line.

## [1.1.0] - 2026-11-09
### Added
- Completed tab: an outer status icon on every piece card (🚫 whole job No Pickup/all-zero, 🛑 SGI's entered qty blank, ✍🏼 manually added, ✅ otherwise).
- Completed tab: qty boxes restructured into a boxed, blue Requested Qty as the first box, with the SGI card always showing 2 boxes and the MDR Confirmed/Void card always showing 3.
### Changed
- 🚨 consolidated to one icon, centered above the Actions text, instead of appearing next to individual piece rows.
- Renamed the Completed tab's "SGI" column header to "SGI Returns" (table) / "Returns" (detail popup); the "MDR Confirmed/Void" popup label is now dynamic ("MdR Confirmed" or "MdR Voided").

## [1.0.0] - 2026-11-08
### Changed
- Switched version tracking from date-slug build tags to SemVer, starting fresh at `1.0.0`.
### Fixed
- A real data-masking bug: on a job flagged No Pickup / all-zero, the Completed tab's SGI column forced every piece's displayed qty to a flat `0`, even when SGI had actually entered a real, different, non-zero number for that specific piece. The SGI column now always shows SGI's own real entered qty per piece; the 🚫 "no pickup" treatment only applies to a piece that is itself genuinely blank or actually `0`. The identical fix was applied to the MDR Confirmed/Void column.

## [2026-11-08-piece-icons-mdr-box] - 2026-11-08
### Fixed
- Piece icon convention unified across the Active dashboard and Completed tab: 🏷️ = exact 1:1 match, 🔺 = received more than requested, 🔻 = received less than requested (the Completed tab's SGI column had the over/short arrows backwards before this fix).
### Changed
- Active dashboard: a manually-added piece's qty now shows in a plain, non-editable box; the remove button is a pencil icon at rest, swapping to ✕ on hover.
- Active dashboard: every piece now shows a second boxed qty (MDR requested), always blue, always non-editable, next to the existing SGI return qty box.
- Completed tab restyled to match the Active dashboard exactly (boxed markup, pill badge, lock icon).

## [2026-11-06-completed-search-fix] - 2026-11-06
### Fixed
- The search bar did nothing on the Completed tab — it filtered the Active view but the Completed tab's render function never checked it. Search now works there the same way it does on Active.

## [2026-11-06-qol-batch] - 2026-11-06
### Added
- Copy buttons (live site only): hover over Patient ID, patient name, Job #, or any reference/SO number to see a small copy icon.
- Typeable date fields: Pickup Date, Date Returned, and the Custom date range's Start/End fields are now text boxes you can type or paste into, alongside the existing calendar picker.
- Collapsible SGI Notes / MDR Notes columns, independently or both at once.
- App version label next to the logo/app title.
### Changed
- Reference numbers now display with a space after each comma everywhere they're shown as a single line, including CSV exports. Search now also ignores spaces and commas in reference numbers.
- "Last Updated" moved next to the SGI/MDR view toggle button, in larger text.
### Fixed
- Zoom lag: browser zoom fired a burst of resize events while animating, and the sticky table header was recalculating its position on every single one — now coalesced to once per animation frame.
### Investigated, not resolved
- A report that a record showed an expected oximeter quantity of 3 when the PUEX stated 1. Traced daily-import parsing, merge/dedup logic, and the Confirmed/Void round-trip and found no code path that sums piece quantities together, so the cause was still unconfirmed as of this version.

## [2026-11-06-completed-tab-icons] - 2026-11-06
### Fixed
- The Completed tab's MDR column and Total Qty went blank (and every row read "1:1 Match") after any reload. `ResolvedPieces` and `MatchReasons` were only ever saved to the browser's own cache, never to SharePoint — they now round-trip through 2 new SharePoint columns.
### Changed
- Completed tab redesigned: the two plain-text piece columns became icon-based and clearly labeled SGI vs. MDR Confirmed/Void, plus a new Actions column.
### Added
- Duplicate SharePoint records (same patient + Job #) are now flagged with a "⧉ N records · Merge" button, on both the Completed tab and the Active view.

## [2026-11-04-completed-tab] - 2026-11-04
### Added
- MDR: new ✓ Completed tab replaces the old "Hide Completed PUEXs" toggle — a separate, read-only view of every Confirmed/Void record, plus a Total Qty Confirmed/Voided column.
- A Confirmed/Void CSV row with no matching Patient ID, Job #, or reference now shows "No Match" on the Completed tab, with the specific reason(s) listed underneath.
### Changed
- "All Active" now always excludes Confirmed/Void jobs — they live on the Completed tab instead.
### Fixed
- Importing a Void status used to overwrite the record's own piece quantities with 0, permanently losing what SGI had originally entered on the next re-import. That data is now preserved untouched.

## [2026-11-03-pkce-sign-in] - 2026-11-03
### Changed
- Sign-in rebuilt on the authorization code flow with PKCE (plain `fetch`, no library) — tokens no longer travel in the URL.
- Token renewal now uses a refresh token instead of a hidden iframe, so browsers that block third-party cookies no longer break it.

## [2026-11-03-sticky-header-fix] - 2026-11-03
### Fixed
- The sticky header added in `2026-11-03-mdr-code-review-fixes` was pinning a few rows down into the table instead of staying at the top of the screen. The table's horizontal-scroll wrapper was silently also capturing vertical scroll; the table area now has its own bounded scroll pane with the header genuinely pinned to its top.

## [2026-11-03-mdr-code-review-fixes] - 2026-11-03
From a full code review pass (dead code, confusing/overlapping logic, cosmetic consistency).
### Added
- Table column headers now stay stuck to the top of the screen while scrolling.
### Changed
- MDR: "All Active" now excludes Confirmed/Void jobs by default — new "Show Completed PUEXs" / "Hide Completed PUEXs" buttons.
### Fixed
- A single-piece job not yet checked in now matches the "Partial" Status filter and Pending+Incomplete dual-bucket rule, same as its own row chip already did.
- The quick "Add Items" popup now logs to the App Log, and its piece picker works the same as the full Add/Edit Record screen.
- Manually adding a piece now fills in the received quantity with what you typed instead of leaving it blank.
### Removed
- 5 unused CSS rules (no visible effect).

## [New: offline demo build] - 2026-11-03
*(This build was fully removed in 1.4.24 — kept here for history.)*
### Added
- `index-offline.html` — a standalone copy with no Microsoft sign-in or SharePoint dependency, for local testing/demo use.
- Anonymized sample CSVs (`offline-sample-csv/`) — real job data with every patient name swapped for a fake one.

## [2026-11-03-mdr-pending-counts-match-view] - 2026-11-03
### Changed
- MDR: every still-open job (including late/Incomplete ones) now shows under Pending too, so MDR warehouse staff watching Pending or 1:1 Match never miss something SGI physically returned without updating the system.
- 1:1 Match and Memory Download both now exclude jobs already pulled off the Confirmed/Void CSV.
- Every stat badge now counts only what's actually in the table right now, including the Status dropdown and chip filter.

## [2026-11-03-partial-dual-bucket] - 2026-11-03
### Changed
- A Partial, not-yet-Confirmed job now shows under both the Pending and Incomplete filters/counters at once, regardless of Job Closed or the Late By Date, until every piece is explicitly checked or the job is Confirmed.

## [2026-11-03-status-bucket-rebuild] - 2026-11-03
### Changed
- Rebuilt how Complete/Pending/Incomplete are decided, for both MDR and SGI: Complete is Confirmed; Job Closed but not yet Confirmed is Pending; everything still open splits on the Late By Date. Incomplete is no longer MDR-only.
- Partial and No Pick up stay as separate, overlapping counters/filters.
- Processing (MDR) is deprecated — logic removed; chip and dropdown option stay visible (marked ⚠️) but always show/match 0 records until rebuilt.

## [2026-11-03-static-banner-11match] - 2026-11-03
### Added
- New 1:1 Match stat chip (both sides): jobs where every piece came back checked at exactly the expected quantity.
### Changed
- The SGI top banner is now a static strip (no scrolling) with twice-as-large text.
- The MDR "don't print before SGI returns" reminder no longer shows for antwainjordan@mdr.net.

## [2026-11-03-marquee-partial-nopickup] - 2026-11-03
### Added
- New "Last Updated" timestamp next to the Exchange/Pickup/Mixed/All Done legend.
- New always-on scrolling banner across the top of the page, SGI only, reporting whether Late & Incomplete and/or Returned Jobs are hidden or shown.
- New "Partial" Status dropdown option (both sides) and a clickable Partial stat chip (filters + sorts by Pickup Date).
- New "No Pick up" status, counter, and Status dropdown option.
- Row numbers added to the Job # column (table, CSV export, PDF export).
- MDR: a reminder now shows on every page load not to print the report before SGI's data is back in; CSV/PDF export also shows a brief "SGI approximate arrival" notice.
### Changed
- The Month/Custom date filter now defaults to Custom: 30 days ago through 7 days from today, instead of All.
- The Pending/Partial/Complete/No Pick up counters now reflect only the records in the current search/Hide-toggle/date-range scope.
- "Hide Incomplete" renamed to "Hide Late & Incomplete" / "Show Late & Incomplete"; MDR also gets its own 2-state banner about SGI's incomplete PUEXs tied to the same button.
### Removed
- The "Export as" label above the CSV/PDF buttons.

## [2026-10-30-late-by-calculated] - 2026-10-30
### Changed
- Late by Date is now calculated by the tracker (Pickup Date + 3 business days, weekends never count) instead of coming from the report, and is no longer editable by anyone. One-time cleanup recalculated every existing record's Late By Date from its Pickup Date.

## [2026-10-30-reference-slash-cleanup] - 2026-10-30
### Fixed
- One-time cleanup: existing records with a leftover "/" in the Reference field now get it converted to a comma automatically the next time the app loads.

## [2026-10-30-reference-slash-normalize] - 2026-10-30
### Fixed
- Reference field: a "/" typed between reference numbers is now converted to a comma on save.

## [2026-10-30-confirmed-void-btn-fix] - 2026-10-30
### Fixed
- "Load Confirmed/Void" showing as an oversized button with a stray "Choose File / No file chosen" control inside it — the file input just wasn't hidden like the other upload buttons.

## [2026-10-30-hide-returned-jobs-toolbar] - 2026-10-30
### Changed
- Moved "Hide Returned Jobs" (SGI view only) out of the Job Closed column header and onto the toolbar row next to Hide Incomplete.

## [2026-10-30-hide-returned-jobs-toggle] - 2026-10-30
### Added
- New "Hide Returned Jobs" button above the Job Closed column, SGI view only.

## [2026-10-30-hide-incomplete-toggle] - 2026-10-30
### Added
- New "Hide Incomplete" button next to the Status filter.

## [2026-10-30-confirmed-void-dupe-match-fix] - 2026-10-30
### Fixed
- "Load Confirmed/Void" only updated the first matching record it found for a job, leaving a pre-existing duplicate stuck in Pending. It now resolves every matching record for a job, and warns when a patient had duplicates.

## [2026-10-30-confirmed-void-filename-fix] - 2026-10-30
### Fixed
- "Load Confirmed/Void" was rejecting the real exported file because its name had to match one exact string. It now just checks the filename contains "Confirmed" and "Void" and ends in `.csv`.

## [2026-10-30-confirmed-void-import] - 2026-10-30
### Added
- New "Load Confirmed/Void" button (MDR only): imports Brightree's `Confirmed & Void_data.csv` and matches it onto existing records the same way Load Daily does.
### Changed
- "Confirmed (Portal)" renamed to "Closed (Brightree)" everywhere it appears.
### Fixed
- "Load Daily" now refuses to import `data.csv` if it contains anything other than "New" rows.

## [2026-10-14-export-split-return-tz] - 2026-10-14
### Added
- New "Export as" split button (CSV and PDF), replacing the separate Export PDF and Export CSV buttons.
### Changed
- Daily loads now keep "Return" pieces (treated as Pickups) instead of dropping them.
- Serial numbers now follow their device, filled from the device name into the SN field.
- Memory Download stays with the device it belongs to (★ MD marker).
- Dates now follow Central (Alabama) time everywhere.
- Saves to SharePoint now always go out one at a time per record.
### Fixed
- Opening a downloaded copy of the page from a drive now shows a locked screen with a link to the live site instead of opening without sign-in.

## [2026-09-02-fix-piece-save-race] - 2026-09-02
### Fixed
- Checking the last piece on a job could, a few minutes later, silently un-check Job Closed again — two overlapping saves to SharePoint could arrive out of order and the older one would overwrite the newer state. Saves to the same record are now always sent in the order they happened.

## [2026-09-02-nopickup-incomplete-typerm] - 2026-09-02
### Added
- MDR view: new "Incomplete" status for jobs with zero progress.
- "No Pickup" checkbox next to Job Closed.
### Removed
- The Type filter (Exchange/Pickup/Mixed) from the toolbar.

## [2026-08-18-dailyload-dedup-fix] - 2026-08-18
### Fixed
- A patient ID exported in a slightly different number format (e.g. "13961" vs "13961.00") was being read as a different patient, creating a duplicate record instead of updating the existing one.
- Opening the App Activity Log no longer adds its own "opened the log" entry to the log.

## [2026-08-13-sgi-verified-pending] - 2026-08-13
### Added
- SGI view: a Verified column so SGI can see when MDR has confirmed a record (view only).
### Changed
- SGI view: a Closed job now stays in your Pending queue until MDR marks it Confirmed.
- Partial is now purely an indicator of how items came back — it no longer affects whether an order counts as Pending or Complete.
- Moved the MDR/SGI view toggle up next to the app logo; Custom date-range pickers moved next to the Custom chip.
- The MDR/SGI view-preview toggle is no longer visible to actual SGI accounts.
### Fixed
- The Pending count now includes Partial records instead of undercounting them.
- Search feels smoother on large lists (debounced instead of firing on every keystroke).
- A record that fails to delete from SharePoint is now retried automatically instead of silently reappearing on refresh; an edit-vs-delete conflict now shows a warning instead of silently disappearing.

## [2026-08-12-monthfix-lazyload] - 2026-08-12
### Fixed
- Selecting the Pending or Processing status ignored the Month/Custom date filters — they now combine correctly.
### Changed
- Month filter redesigned: quick chips for the current month plus the previous two, and a new "Custom" chip for picking any start/end date range.
- Performance: the exchange table now loads 50 rows at a time and loads more automatically as you scroll.
- Search now always checks every matching record, even ones not yet scrolled into view.
