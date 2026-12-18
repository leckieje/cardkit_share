# Feature: Use curated saved examples + npm audit (2026-12-18)

- [x] 1. Example curation (live data, no deploy): unselected 3 flawed AI-written examples (Leisure Arts Hospitality Nov, Searchlight Oct, AUGUST SPOTLIGHT); selected the 3 originals (Full month +14%/-11%, Full month +21%, 1st half +53%). Active five = the original hand-written cards.
- [x] 2. `sheets-service/ai.py` `get_example_cards()`: default URL is now `http://127.0.0.1:$PORT` (Node's port, 8080 on Cloud Run) instead of hard-coded `:3000`, so saved examples are actually read.
- [x] 3. `ai.py` quarterly prompt: always uses `FALLBACK_EXAMPLES_QUARTERLY` (the saved pool is monthly-style).
- [x] 4. `scripts/cardkit-shim.js`: new `getCurrentCardText()`; "Save as example" saves the card text as it currently reads (including edits), not the raw AI output. `index.html` shim cache-buster → `v=20261218a`.
- [x] 5. `npm audit fix` (non-breaking): 11 → 6 advisories; critical `proxy-addr` and high `body-parser`/`nanoid`/`form-data` fixed. Remaining 6 are moderate, all `uuid` via `@google-cloud/storage` (needs a breaking major upgrade; low exposure).
- [ ] 6. Commit, push, deploy, verify live

## Review
- Verified: browser test with network mocks: AI fill → edit Line 2 → Save sends `line2: "Edited by the editor."`. Python reaches Node `/api/card-examples/active` on `$PORT` and gets the 5 examples. Server smoke test after `npm audit fix`: static + helmet headers, `/api/sheets/raw` with `after`, gzip, JSON body parsing (400 on bad JSON), nanoid OK.
- Note: the first examples fetch on a cold instance can exceed the 5 s timeout. That card then uses the built-in examples (currently identical), and the next card retries.
- Security: no new endpoints or inputs. The examples fetch is container-local (127.0.0.1). Dependency updates are within existing semver ranges.

# Fix: AI Auto-fill accuracy & line2 quality (2026-12-18)

## Root causes (verified against live app + captured prompts)
1. **Variable shadowing bug — main cause of "full-period numbers given to an industry".** In `sheets-service/ai.py`, each auto-card function loops `for sector in current_sectors:`, overwriting the user's `sector` param with the *last* sector iterated. Every card, even with no sector selected, gets `"SECTOR SPOTLIGHT"` + `SECTOR FOCUS: This card covers only Telecommunications deals` while the stats are for all deals. Present in month (`ai.py:743`), quarter (`:914`), YTD (`:1073`), custom (`:1231`). Reproduced: Nov 2026 with no sector → "The number of Telecommunications deals … 155 deals".
2. **line2 too short / off-style:** rules say "line2: 1-2 sentences … Don't cram both", so the model often returns ~18 words; the good examples are 2 sentences, ~25–35 words. No length check.
3. **Numbers spelled out:** rule "Write numbers under 10 as words" gets over-applied → "twenty-three percent", "one hundred fifty-five deals".
4. **Bogus history claims** ("least active November since 2025"): for monthly cards the frontend sends only 3 months of rows, so the "same month across years" history has just 2 years.
5. **Saved examples never reach the prompt:** `get_example_cards()` calls `NODE_SERVER_URL` (default `127.0.0.1:3000`), but Node listens on 8080 in Cloud Run and the env var isn't set, so it silently uses the hard-coded fallback examples. (That turns out to be fortunate: 2 of the 5 *selected* saved examples are flawed AI output, e.g. "…tracked by WSJ Pro for Searchlight Capital Partners declined twelve percent…", and saved examples store the raw AI text, not the user's edits.)

## Plan
- [x] 1. `ai.py`: rename the loop variable (`for sec in current_sectors`) in all 4 auto-card functions so the user's `sector` is preserved.
- [x] 2. `ai.py`: tighten line2 rules in all 4 prompts → "exactly 2 sentences, 25–40 words, follow the examples' structure"; add a server-side check that retries once if line2 has < 20 words.
- [x] 3. `ai.py`: replace the numbers rule → "Use digits for all percentages and for numbers 10+ (23%, 155 deals). Spell out only one–nine."
- [x] 4. `ai.py`: compute "same period across years" history from the full server-side dataset (`get_server_rows()`, sector-filtered when a sector is set) instead of the 3-month payload.
- [x] 5. Leave saved examples OFF for now (don't wire `NODE_SERVER_URL`). Recommend curating/deselecting the 2 bad selected examples before turning that on later.
- [x] 6. Verify: capture prompts locally (Gemini stubbed) to confirm no sector leak; then run ~4 live-equivalent samples (no sector, a sector, 1st half, quarter), checking titles, numbers vs `_stats`, line2 length.
- [x] 7. Review section.

## Review

All changes are in **`sheets-service/ai.py`**:
- **Sector bug fixed:** the per-row/loop variables in the 4 auto-card functions are renamed `row_sector`/`sec`, so the user's `sector` filter is no longer overwritten.
- **Prompt rules (all 4 prompts):** line2 must be exactly 2 sentences of 25–40 words following the examples' structure. New numbers rule: digits for every % and for 10+, words only for one–nine, never "percent". New **Scope** rule: totals describe ALL deals (or only the selected sector) and are never given to one sector or firm.
- **`generate_card_json()` + `_card_problems()`:** one shared Gemini call path. If line2 is under 20 words or 10+ numbers / "percent" are spelled out, it retries once with the specific problems listed and keeps the retry only if it's better.
- **`get_history_rows()`:** "same period across years" history now uses the full server dataset (sector-filtered when needed), not the 3-month browser payload (2 → 11 years).
- **Verified:** prompts captured locally with Gemini stubbed (no sector leak, correct titles, scope lines, 11-year history, retry path). Real Gemini runs: 5 cases (Nov no-sector ×2, Nov 1st half, Nov Insurance, Q3). All have correct titles and headline %, no sector leak, digits only, line2 21–32 words. Spot-checked "Consulting +300%, eight deals" against raw data ✓.
- **Security:** no new inputs. `sector` is still only used as a string-equality filter and inside the prompt, as before. No credentials or new endpoints.
- **Not changed:** saved examples remain unused (`NODE_SERVER_URL` unset). Curate/deselect the 2 bad selected examples before wiring that up. Saved examples store raw AI text rather than user edits (shim `promptSaveExample`); worth fixing at the same time.

# Investigation: Slow Data Load (2026-12-10)

## Findings
- Live logs: the slow load at 18:33:44 UTC was **25.2 s** for the first `/api/sheets/raw` call; the follow-up call took 0.6 s. Normal warm calls take 0.4–2 s.
- It was the **first data request on a fresh Cloud Run instance** (`e30c603f`, auto-started 06:59 UTC by min-instances, idle ~11.5 h). Flask's in-memory cache was empty, so that request paid for the lazy `google.cloud.storage` import, GCS client/auth, an 8.7 MB blob download and JSON parse.
- **Bug:** `server/routes/sheets.js` `/raw` proxy forwards only `spreadsheet` and `range` and **drops `after`**. So the "recent data" phase in `initSheetsTable()` actually downloads all 24,176 rows, and the browser downloads the full dataset **twice**, one after the other.
- **No compression:** each response is 8.7 MB raw; gzip gets it to 1.7 MB (5×). Express has no `compression` middleware.
- The Flask cache TTL is 5 min (`GCS_LOCAL_TTL`). After that, a user's request blocks while the blob is re-downloaded.

## Proposed fixes (ranked by impact ÷ effort)
- [x] 1. `server/routes/sheets.js`: forward `after` to Flask (1 line). Phase 1 becomes ~1 month of rows, so the table and stats show almost immediately.
- [x] 2. `server/index.js`: add gzip via the `compression` package (new dependency) → 8.7 MB → ~1.7 MB per load.
- [x] 3. Warm the cache on startup: in `start.sh`, after "Flask service ready", fire one background `/raw` request so the first real user doesn't pay the ~25 s cost.
- [ ] 4. (Optional) `sheets-service/app.py`: serve the stale cache while refreshing from GCS in a background thread, so the 5-min TTL refresh never blocks a user.
- [ ] 5. (Optional, costs money) Cloud Run `--no-cpu-throttling` keeps CPU allocated on the idle min instance.
- [ ] 6. Verify: time the live `/raw` calls (recent vs full, `Content-Encoding: gzip`), check the first-request latency after deploy, and confirm table and stats still populate.

## Review (fixes 1–3)

- **`server/routes/sheets.js`**: `/raw` now forwards the optional `after` query param to Flask (only when it's a non-empty string; repeated/array params are ignored).
- **`server/index.js`** + **`server/package.json`/`package-lock.json`**: added `compression@^1.8.2` middleware, so responses are gzipped (`Vary: Accept-Encoding` set).
- **`start.sh`**: after "Flask service ready", fires one background `curl` to `/raw` to load the GCS data into Flask's memory before users arrive. The spreadsheet ID is the same public ID already in `cardkit-shim.js`; it isn't a secret.
- Verified locally against a stub Flask service: `after` forwarded (500 vs 24,000 rows), gzip active (1.70 MB → 154 KB on stub data), syntax checks pass (`node --check`, `sh -n`). The start.sh warm-up can only be verified after deploy (it uses container `/app` paths).
- Security: no new user-controlled paths; `after` is passed through `URLSearchParams` (encoded) and Flask parses it with `strptime`, ignoring bad values. `npm audit` shows 11 **pre-existing** advisories (e.g. `proxy-addr` critical, `body-parser`/`nanoid`/`form-data` high), none from `compression`. Worth a separate `npm audit fix` pass.
- Not done (optional): background stale-while-refresh in `app.py`, `--no-cpu-throttling`.

# Feature: Reset Layout Button

Problem: saved projects (`?p=id`) store drag offsets (SVG `transform`s) and re-apply them on load, so cards dragged under the old layout come back misplaced. Text x/y come from config functions and aren't saved — only drag offsets are.

- [x] 1. `views/wsjpro.html` — add `<button id="ck-reset-layout">Reset layout</button>` next to AI Auto-fill
- [x] 2. `scripts/cardkit-shim.js` — add `resetLayout()`: clear drag transforms on every named SVG element via Snap (`Snap(el).transform('')`, so Snap's cached matrix is cleared too, not just the DOM attribute). Text, font sizes, theme and size are untouched. Existing MutationObserver then auto-saves, so the project's saved layout is fixed too.
- [x] 3. Wire the button via a delegated document click listener (works regardless of when the view renders)
- [x] 4. `index.html` — bump the `cardkit-shim.js?v=` cache-buster so browsers pick up the new shim
- [x] 5. Verify on localhost: drag elements, click Reset → defaults; confirm text edits survive
- [x] 6. Security check + review section

## Review

- **`views/wsjpro.html`**: added a "Reset layout" button (`#ck-reset-layout`) next to AI Auto-fill.
- **`scripts/cardkit-shim.js`**: new `resetLayout()` clears drag transforms on all named SVG elements via `Snap(el).transform('')`; wired with a delegated document click listener. The existing MutationObserver auto-saves the reset layout to the current `?p=` project.
- **`index.html`**: shim cache-buster `v=20260716r` → `v=20261209a`.
- Verified with a scripted headless-Chrome test: simulated drags (`t-140,75`) on Line 1, Line 2 and Big Number → Reset → all identity; stayed reset after a forced redraw (size switch); edited text ("42") preserved; auto-save triggered.
- Security: no user input handled, no `innerHTML`, no new network calls (reuses existing autosave endpoint), no credentials.

# Feature: WSJ Pro Card Default Layout (stacked, left-aligned)

Goal: match mockup — header, big number below it, then Line 1 and Line 2 full-width below, all on one left edge.
Scope: `modes/wsjpro.config.json` only (both themes). Header and big number are hard-coded to x=5% in the bundle, so lines align by using that same 5%.

- [x] 1. Line 1 / Line 2: remove `"x": "30%"` so they fall back to the bundle default 5% (same as header + big number)
- [x] 2. Big number: `y` 165 → 140 (sits just under header)
- [x] 3. Line 1: `y` 110 → 185; Line 2: `y` 180 → 250
- [x] 4. Apply to both dark and light themes
- [x] 5. Verify on localhost (headless screenshot + user check)
- [x] 6. Review section

Note: Big Number Dek (y 200, empty by default) would overlap Line 1 if used — leaving as-is unless asked.

## Review

- **`modes/wsjpro.config.json`** (both themes): removed `"x": "30%"` from Line 1/Line 2 so all four text blocks share the bundle's 5% left edge; big number `y` 165→140, Line 1 `y` 110→185, Line 2 `y` 180→250. Body text now also wraps within the card instead of clipping.
- Verified via headless Chrome screenshot (dark/Social) and user check on localhost.
- Security: config-only position changes; no scripts, credentials, or external references added.

# Feature: WSJ Pro Card Rebrand (logo + color scheme)

Scope: `modes/wsjpro.config.json` + new logo files in `logo/`. No bundle/JS changes. Fonts unchanged.

- [x] 1. Add new logo — copy `/Users/leckiej/Documents/wsj-pro-logo.svg` to `logo/WSJPro_Logo-2026-light.svg` (white `#F8F9FA` fill, for dark backgrounds)
- [x] 2. Make dark-ink variant — `logo/WSJPro_Logo-2026-dark.svg`, same file with fill swapped to `#121212` (for the light theme)
- [x] 3. Dark theme colors — background `#1A2F35` → `#121212`; text `#F5F5F0` → `#F8F9FA`; highlight (header) gold `#a18e53` → `#F8F9FA`
- [x] 4. Light theme colors — background `#F8F9FA`; text `#121212`; highlight `#121212`
- [x] 5. Point both themes' `logo.src` at the new files; resize to new aspect ratio (528×140 ≈ 3.77:1) → width 90, height 24
- [x] 6. Verify locally (static server) — dark/Social checked via headless Chrome; both themes approved by user on localhost; security review of SVG (no scripts/external refs)
- [x] 7. Review section

Old logo files are left in place (unreferenced) so rollback is a one-line change.

## Review

- **`logo/WSJPro_Logo-2026-light.svg`** — new masthead logo as supplied (`#F8F9FA` fill), used on the dark theme.
- **`logo/WSJPro_Logo-2026-dark.svg`** — same logo with fill swapped to `#121212`, used on the light theme.
- **`modes/wsjpro.config.json`** — dark theme: bg `#121212`, text + header `#F8F9FA` (gold removed). Light theme: bg `#F8F9FA`, text + header `#121212`. Both logos → new files at 90×24.
- Verified via headless Chrome on a local static server: dark card renders with near-black bg, white header, new logo. (Data-panel JSON error is expected without the Node server.)
- Security: SVGs contain only `<path>` elements — no scripts, event handlers, or external refs. No credentials touched.

# Feature: Period Type Expansion + Dynamic Card Examples

## Feature 1: YTD + Custom Range Period Types

- [x] 1a. HTML — Add YTD/Custom radio buttons + control containers to `views/wsjpro.html`
- [x] 1b. Frontend stats — Add `computeStatsYtd()`, `computeStatsCustom()`, wire `initStats()` dispatch
- [x] 1c. Frontend auto-card — Add ytd/custom branches to `handleAutoCard()` and `getCardContext()`
- [x] 1d. Backend — Add filter/summary functions, auto-card handlers, verify, chat support in `ai.py`

## Feature 2: Dynamic Card Examples with History

- [x] 2a. Card examples API — Create `server/routes/card-examples.js` with GCS CRUD
- [x] 2b. Mount route — Add `/api/card-examples` to `server/index.js`
- [x] 2c. Dynamic prompt examples — Replace hardcoded examples in `ai.py` with dynamic fetch
- [x] 2d. Frontend history tab — Add `initHistory()`, `renderHistoryTab()`, save-as-example flow
- [x] 2e. HTML — Add history tab toggle + container to `views/wsjpro.html`

## Review

### Feature 1 Changes

**`views/wsjpro.html`**: Added YTD and Custom radio buttons to period type selector. Added `#ck-ytd-controls` (month dropdown) and `#ck-custom-controls` (from/to date pickers) spans, hidden by default.

**`scripts/cardkit-shim.js`**:
- `initStats()` — Populates YTD month dropdown, wires change listeners for new controls, extends period-type toggle to show/hide all 4 control sets.
- `computeStats()` — Dispatches to `computeStatsYtd()` or `computeStatsCustom()` for new period types.
- `computeStatsYtd()` — Filters Jan 1 through selected month. YoY = same window last year. PoP = through previous month. Uses unique deal code counting pattern. Historical ranking across all years.
- `computeStatsCustom()` — Filters by date picker range. YoY = shift both dates back 1 year. Uses unique deal code counting.
- `filterRowsByDateRange()`, `computeRangeStats()`, `getYtdHistoricalStats()` — Shared helpers.
- `handleAutoCard()` — Added ytd/custom payload branches. YTD sends `{year, through_month, period_type: 'ytd'}`. Custom sends `{start_date, end_date, period_type: 'custom'}` with MM/DD/YYYY dates.
- `getCardContext()` — Added ytd/custom branches for chat context.
- `verifyCardText()` — Added `pop_deals` to valid counts list.
- `handleChat()` — Now sends `period_context` so backend can filter by active period type.

**`sheets-service/ai.py`**:
- `filter_rows_by_ytd()`, `filter_rows_by_date_range()` — New date filter functions.
- `compute_ytd_summary()`, `compute_range_summary()` — Same pattern as existing compute_period_summary, returns (summary_text, deal_count) with unique deal code counting.
- `compute_historical_ytd()` — Per-year deal counts for Jan–throughMonth.
- `auto_card_ytd()` — Full card generation with verified facts, YoY, PoP, sector changes, top firms, _stats dict.
- `auto_card_custom()` — Full card generation with verified facts, YoY, sector changes, top firms, _stats dict.
- `auto_card()` dispatch — Added ytd/custom routing.
- `verify_card()` — Added ytd/custom branches for ground truth verification.
- `build_verify_context()` — Added ytd/custom branches for chat-based verification.
- `chat()` — Reads `period_context` from request; falls back to it when question doesn't mention a date (for YTD/custom periods).

### Feature 2 Changes

**`server/routes/card-examples.js`** (new file): GCS-backed CRUD API at `jon_leckie/card-examples/{id}.json`. Routes: GET / (list), GET /active (5 active for prompt), POST / (create), PUT /:id/select (toggle), GET /:id (full), DELETE /:id. ID validation with regex, max 5 selected enforced.

**`server/index.js`**: Mounted `/api/card-examples` route.

**`sheets-service/ai.py`**:
- `FALLBACK_EXAMPLES_MONTHLY`, `FALLBACK_EXAMPLES_QUARTERLY` — Hardcoded examples extracted into constants for fallback.
- `get_example_cards()` — Fetches active examples from Node server with 60s cache, formats for prompt. Falls back to None on failure.
- All 4 `auto_card*()` functions now use `get_example_cards() or FALLBACK_*` instead of inline hardcoded examples.

**`scripts/cardkit-shim.js`**:
- `initViewTabs()` — Tab switching between Data and Card History views.
- `loadCardHistory()`, `renderHistoryTab()` — Fetches and renders card example list with select/load/delete buttons.
- `promptSaveExample()` — After auto-card generation, shows "Save as example" / "Skip" buttons.
- `buildPeriodLabel()` — Generates human-readable period label for all period types.

**`views/wsjpro.html`**: Added Data/History tab toggle (`#ck-view-tabs`), wrapped data section in `#ck-data-container`, added `#ck-history-container`.

---

## Previous Fix: Sector/Firm Count Discrepancy

### Problem
For first half of September 2026:
- Frontend "Top sectors" + manual table count: Industrial Goods = 56, Health Care = 40
- AI chat (from monthly aggregates): Industrial Goods = 48, Health Care = 33

### Root Cause
Frontend `computeStatsMonth()` and `computeStatsQuarter()` counted rows for sectors/firms instead of unique deal codes.

### Fix
Changed to `sectorDeals[sector][dealCode] = true` and `firmDeals[peFirm][dealCode] = true` pattern in both functions.
