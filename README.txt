HONEYB SPORTY  V1.3.3
Record • Compare • Improve

UPDATE — no sample athlete or competition data is included.

INSTALL / TEST
1. Extract the ZIP. Keep all files together.
2. For desktop testing, open index.html in Chrome/Edge. Browser storage for file:// may vary; a local HTTP server is preferred for testing.
   If Python is installed, open a terminal in this folder and run: python -m http.server 8000
   Then open http://localhost:8000/ in your desktop browser.
3. For iPhone, upload all files (not the ZIP itself) to the root of a separate GitHub Pages repository or HTTPS static host, just as with FestBook/Nectar. Enable Pages for main/root. Open the published HTTPS address in Safari, allow the page to load, then Share > Add to Home Screen. Open the installed app online once before testing offline (airplane mode).
4. All data remains in the browser/device where entered. No server/database/sync service is required. Export a full JSON backup regularly, especially before changing host, uninstalling, or clearing browser data. Restore replaces all data. Export CSV is Excel-compatible; Print / PDF uses the browser print function.

STARTING WORKFLOW
Profiles > Add athlete. Enter name and DOB. Add competition > enter competition name, host, venue, date, category and pool length. Add participating events (event number, stroke, distance, category, relay or individual, round, heat, lane, start time). Save & add another to create additional events. Open competition > Enter result. Timing example: 01:03.50 or 63.50. Add another heat / round copies event details as a new pending entry. Enter other athletes via Profiles; open the shared meet from Competitions > All competitions, then add their participating events separately.

Timing comparisons use sport, event type, distance, participation and relay size. Pool size, age category and event/heat/lane numbers do not affect matching. Competition year can be filtered in Analysis. Original pool size and category remain stored with each result. Relay team timings and splits do not affect individual PBs. Non-finished records are excluded. Masters are editable under Settings. This release focuses on competition records; dedicated practice and target modules are not included.

The approved HoneyB Sporty logo and icon are included. No actual iPhone or hosted/offline test was completed in the build environment. JavaScript syntax checks were run. Please test with dummy records before entering real data.

V1.1.0: Approved logos, separate minutes / seconds / hundredths fields, live event stopwatch, timing source and retained hand reading, and single-record chart. Data schema and local storage key remain unchanged. Export backup from old app before replacing files; restore if opening at a different path or origin. Keep app on screen during stopwatch use. Manual timing is approximate. A stopped reading fills editable fields; choose Official (host) for official timing. The selected saved result is used in analysis. A running stopwatch is not restored after app reload or closure.

V1.1.1: Save finished timing with place blank or 0 and prize awaiting announcement. Pending position/prize stays visible in competition list and dashboard; timing is included in PB and analysis. Later edit the same entry to record official position and prize. Existing results without place and with None are treated as pending unless explicitly confirmed in this version. Storage key and backup schema remain unchanged.

V1.1.2: Select Participation in the prize field to confirm a completed race with no award, even if final place is unavailable. Awards shows separate award, participation and pending lists. Confirmed older None results with a place appear under Participation. Counts are per saved event/heat/round. Existing timing comparisons and backup format are unchanged.

V1.2.0 FINAL FEATURE UPDATE
Completed meets are hidden from the home dashboard, including those completed today. Pending times/positions stay visible. All records remain in Competitions. Filter by name, host, venue, or status. Result entry has optional first-place timing and winner/team name; gap is displayed and exported in CSV. Competition > WhatsApp / share results opens an editable text preview for copying, sharing to WhatsApp, or the phone share sheet when supported. Status posting is manual. Sharing requires network access when using WhatsApp. Only the active athlete is included.

ACTIVATION
1. Backup V1.1.2 before replacing files. Keep the existing published URL to retain local records where possible.
2. Open V1.2.0. Copy the displayed Installation ID.
3. Owner opens the separate HoneyB_Sporty_PRIVATE_License_Generator.html in a modern browser, enters the ID and validity date, and copies the generated activation code. Keep this generator PRIVATE; never upload it to the public app repository. Retain a secure backup of it; future builds must use its matching public key.
4. Paste the activation code into the app, read the local-data warning and tick the agreement, then Agree & activate.
5. For renewal, generate another code with the same ID and new expiry. The date is inclusive. Settings > License / renewal shows validity. Expired installations may export a full backup but cannot enter or edit results. Backups contain records, not the license. Restore after activation.

This is signed offline licensing, bound to a random browser installation ID, not a hardware serial number. Clearing browser storage, moving to another browser or changing website address can require reactivation. Offline client-side enforcement is not tamper-proof; no remote revocation or reliable external time validation. HTTPS/localhost and modern WebCrypto support are recommended. Do not put the private license generator in the public repository.

TESTING: Node-based simulated checks for licensing, completion filtering, host filter, winner reference and summary passed. Local file navigation in the test browser was blocked by policy, so full browser/iPhone/offline and actual WhatsApp sharing tests remain pending. Test on the laptop before uploading to GitHub Pages.

V1.3.0 — MOBILE NAVIGATION & COMPARISON UPDATE
- Tap an event row (including Pending) to go straight to its result entry / stopwatch.
- Personal bests and trends now combine all pool sizes and age categories, matching sport, stroke, distance and individual/relay configuration. Original pool and category data are retained in results and exports. Mixed-course swimming times are not equivalent official records; this is a combined personal tracking view.
- Tap a home personal-best card to open Competitions with its stroke and exact event selected, showing best/latest timing, first-to-best improvement, race count and matching event entries. Clear filters returns to the normal list. Stroke and event filters are also available independently.
- Analysis event options no longer include pool length; competition year replaces category filtering. Original pool/category appear in the history table for reference.
- Tap Gold, Silver, Bronze or Participation to view only that result list; Show all returns to the overview.
- Storage key, data schema, signing key, activation and manifest are unchanged. Back up on the existing installed app before uploading. Upload these files into the existing Sporty repository (main/root), retaining the existing CNAME. Do not upload the private generator or any data backups. After deployment, open the existing app online, close and reopen to load the updated service-worker cache. Do not clear site data or uninstall the app.

V1.3.0 TESTING: JavaScript syntax and Node simulated UI/filter checks passed. Local Chromium navigation was blocked by environment policy. Real iPhone and hosted/offline testing remain pending.

V1.3.1 — DASHBOARD PRIORITY UPDATE
- Athlete summary shows competition count (all meets with athlete entries), events participated (distinct meet, discipline and category; repeated heats/finals counted once; Finished, DNF and DQ counted, Pending/DNS/Withdrawn excluded), and the next upcoming competition date/name.
- Upcoming competitions including today are above personal bests, ordered by date. Past unfinished results are kept in a separate Pending results section. Fully completed competitions are hidden from the dashboard, retained in history.
- Existing combined personal-best cards, navigation, backup format, license and storage key unchanged. Service-worker cache version updated.

V1.3.1 TESTING: Node syntax and simulated dashboard checks passed (participation counts, heat/final deduplication, athlete separation, date sorting, pending/complete status, links, personal bests, empty state, and no data mutation). Live iPhone and offline update testing not performed.

V1.3.2 — RACE-DAY ORDER
- Upcoming competitions are ordered earliest first, followed by past pending competitions and then completed history (newest first). Existing filters remain.
- Races awaiting timing appear first in natural event-number order, then saved/closed races. Blank event numbers are last in each group. Same event number uses round, heat, start time and lane as tie-breakers.
- Saving a timing moves the race into the lower section immediately, even if position/prize is pending. Closed non-finish statuses move there too; all rows remain editable. Dashboard and competition summaries use the same queue order.
- Storage, license and logos unchanged. Upload to the existing repository; retain CNAME. Back up first; do not clear storage or uninstall.

V1.3.2 TESTING: Node syntax and simulated race queue/render checks passed: numeric order, missing numbers, repeated heats and finals, chronological competition order, move after saved timing, pending awards retained, athlete isolation, and no sorting mutations. Live iPhone and hosted/offline tests not performed.

V1.3.3 — ANALYSIS AND AWARD ICONS
Analysis sorts most-participated strokes first by default, with alternate event-frequency and stroke/distance sorting. Stroke counts respect year and stroke filters. Distinct competition/discipline/category counts include Finished, DNF and DQ, exclude pending/DNS/withdrawn and combine repeated rounds. Timing charts and CSV still use valid finished timings. Medal and certificate SVGs are inline and offline-ready. Existing award counts/filters, database and license unchanged.

V1.3.3 TESTING: JavaScript syntax and simulated count, sort, filter, award card and database preservation checks passed. Live iPhone testing remains pending.
