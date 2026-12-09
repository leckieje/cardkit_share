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
