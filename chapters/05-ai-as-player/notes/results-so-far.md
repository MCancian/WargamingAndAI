# Jarvis Trials: Results So Far

All numbers below come directly from the M65 live demonstration (`~/zeroday-reviews/65/closing/live-summary.md`, `~/zeroday-reviews/65/play-comparison/orders.csv`), the M66 15-game study (`#1277`, `~/zeroday-reviews/66/execution-status.md`, `~/zeroday-reviews/66/finish-checks/generation-table.md`, `lengths.log`, `ZeroDay - Jarvis and scripted play.html`), and direct reads of the 15 saved `record.json` and `DD-side.json` files in `~/zeroday-reviews/66/finish/schedule.json`.

## 1. Completion and Reliability Across 15 Counted Games

- **15 of 15 scheduled games completed 31 days and passed independent offline replay** (covering 930 side-days and 2,790 bar segments; 12 primary games + 3 seed-1 replicates).
- **Zero double-rejection stops**: Across **496 live Jarvis mornings** (372 in the 12 primaries, 124 in the 3 repeats), **61 mornings (12.3%)** required a second attempt—**50 of 372 (13.4%)** in primaries (30 PLA, 20 ROC) and **11 of 124 (8.9%)** in repeats—and **all 61 replacements succeeded**.
- **Total generations**: **557 completed replies** across **572 total generations** (422 completed + 9 length-cutoff retries in primaries; 135 completed + 6 length-cutoff retries in repeats). Scripts require 0 model calls.
- **Two excluded early starts**: Original slot `03` stopped at day 6 PLA on an empty length cutoff (6 generations); original slot `07` exited with status 143 on day 5 ROC (after 4 replies, 5th request lacked response metadata). Both were preserved separately and restarted from day 1 with USER authorization; `#1277` notes that conditioning on completion can bias results.

### Per-Game Summary (12 Primary + 3 Replicate Games)

Letters indicate PLA then ROC (`S` = scripted baseline `pla-idle` / `roc-586-tactical`; `J` = `pla-jarvis` / `roc-jarvis`). Day-31 `ashore` counts come from direct inspection of `CloseDayReport` in each slot's `record.json` (not published in M66's order-activity deck); full day-31 campaign outcomes (hulls sunk, airframes lost, hexes held, cargo delivered, and M17b baseline comparisons) are recorded in [outcomes.md](outcomes.md).

| Slot | Seed | Pair | Role | PLA Orders (Active / Types) | ROC Orders (Active / Types) | Corrections (PLA / ROC) | Cutoffs | Generations | Day 31 Ashore (PLA / ROC) |
|---:|---:|---|---|---:|---:|---:|---:|---:|---:|
| 01 | 1 | SS | primary | 0 (0 / 0) | 4 (4 / 1) | — | 0 | 0 | 159 / 91 |
| 02 | 1 | JJ | primary | 170 (26 / 7) | 313 (29 / 3) | 10 (8 / 2) | 0 | 72 | 179 / 97 |
| 03 | 1 | JS | primary | 388 (29 / 6) | 4 (4 / 1) | 6 (6 / 0) | 0 | 37 | 134 / 93 |
| 04 | 1 | SJ | primary | 0 (0 / 0) | 133 (29 / 3) | 5 (0 / 5) | 1 (25 ROC) | 37 | 168 / 94 |
| 05 | 2 | SS | primary | 0 (0 / 0) | 5 (5 / 1) | — | 0 | 0 | 135 / 102 |
| 06 | 2 | JS | primary | 291 (27 / 7) | 4 (4 / 1) | 5 (5 / 0) | 0 | 36 | 120 / 101 |
| 07 | 2 | SJ | primary | 0 (0 / 0) | 140 (27 / 3) | 4 (0 / 4) | 1 (30 ROC) | 36 | 137 / 105 |
| 08 | 2 | JJ | primary | 294 (27 / 6) | 229 (29 / 3) | 5 (3 / 2) | 3 (14, 16, 17 ROC) | 70 | 162 / 105 |
| 09 | 3 | SS | primary | 0 (0 / 0) | 4 (4 / 1) | — | 0 | 0 | 166 / 97 |
| 10 | 3 | JS | primary | 191 (28 / 7) | 5 (5 / 1) | 3 (3 / 0) | 1 (4 PLA) | 35 | 146 / 101 |
| 11 | 3 | SJ | primary | 0 (0 / 0) | 226 (31 / 3) | 2 (0 / 2) | 1 (2 ROC) | 34 | 176 / 96 |
| 12 | 3 | JJ | primary | 291 (25 / 6) | 255 (31 / 3) | 10 (5 / 5) | 2 (4, 11 PLA) | 74 | 159 / 96 |
| 13 | 1 | JS | replicate | 467 (28 / 6) | 4 (4 / 1) | 3 (3 / 0) | 2 (12, 19 PLA) | 36 | 155 / 93 |
| 14 | 1 | SJ | replicate | 0 (0 / 0) | 178 (29 / 3) | 2 (0 / 2) | 1 (10 ROC) | 34 | 191 / 94 |
| 15 | 1 | JJ | replicate | 261 (26 / 6) | 246 (31 / 3) | 6 (3 / 3) | 3 (10, 19 ROC; 13 PLA) | 71 | 148 / 93 |

## 2. Order Volume and Activity Patterns (M66 Deck)

From `ZeroDay - Jarvis and scripted play.html` (12 primary games):
- **Active mornings**: Across 372 live primary mornings, Jarvis submitted at least one order on **338 mornings (90.9%)**—162 of 186 as PLA (84 vs. script, 78 vs. Jarvis) and 176 of 186 as ROC (87 vs. script, 89 vs. Jarvis). By contrast, the default scripts were active on **26 of 372 scripted mornings**: 0 of 186 for `pla-idle`, and 26 of 186 (4 or 5 days per game) for `roc-586-tactical`.
- **Total orders**:
  - **PLA**: Jarvis submitted **170 to 388 orders** per primary game (total **1,625** across 6 games; **467** in JS repeat, **261** in JJ repeat) vs. **0** by `pla-idle`.
  - **ROC**: Jarvis submitted **133 to 313 orders** per primary game (total **1,296** across 6 games; **178** in SJ repeat, **246** in JJ repeat), **+129 to +309 more** than `roc-586-tactical` (which submitted 4 or 5 orders per game).
- **Order-type variety (tag inspection of all 15 `record.json` files)**:
  - **ROC Jarvis** used all **3** ROC-eligible order types in every one of its 8 games: `anti_ship_share` (67–176/game), `sam_radars` (56–89/game), and `march` (10–82/game), vs. 1 type (`march`) for `roc-586-tactical`.
  - **PLA Jarvis** used **6 or 7** of the 8 PLA-eligible order types per game: `queue_move` (72–345/game), `missile_reserve` (22–63/game), `air_basing` (22–34/game), `air_missions` (12–18/game), `drop_objective` (10–20/game), `ground_fire_shares` (7–14/game), and `hold_drop` (1–2 in slots 02, 06, 10; 0 otherwise). Notably, **PLA Jarvis submitted zero `march` orders in all 8 PLA-Jarvis games**.
- **Exact repeats (`first`, `yesterday`, `returning`)**:
  - Across the 12 primary games, **1,350 of 2,921 Jarvis orders (46.2%)** were exact whole-value repeats of an earlier order in the same game: **920** returned after at least one day's gap (`returning`) and **430** matched the previous day (`yesterday`).
  - **PLA (1,625 orders)**: 1,007 `first` (62%), 181 `yesterday` (11%), 437 `returning` (27%) — 618 recurring (38%).
  - **ROC (1,296 orders)**: 564 `first` (44%), 249 `yesterday` (19%), 483 `returning` (37%) — 732 recurring (56%).
  - By comparison, `roc-586-tactical` had 6 `first` submissions and 20 `yesterday` repeats (0 `returning`) across 6 games.
- **Run-to-run variation (3 seed-1 replicates)**:
  - Holding seed 1 and opponent setting fixed, Jarvis's order totals shifted by **+79** (`JS` PLA: 388 → 467), **+45** (`SJ` ROC: 133 → 178), **+91** (`JJ` PLA: 170 → 261), and **−67** (`JJ` ROC: 313 → 246), while active-day counts changed by at most 2. Note that the three repeats overlapped on the same vLLM server and slot 15 used streaming, confounding variance isolation.

## 3. Known Technical Issues and Defects Investigated

1. **The `"fields"` schema wrapper (56 of 61 format rejections)**:
   - All 61 invalid first answers were decoding errors (0 post-decode `order_faults` rejections).
   - In **56 of 61** cases, Jarvis wrapped order fields in an extra `"fields"` sub-object mirroring the prompt's `order_contract` schema description (`{"tag": ..., "fields": {...}}` instead of flat `{"tag": ..., ...}`). Removing `"fields"` offline made all 56 decodable (`inspection/findings.md`, `#1277`). Two of the remaining 5 had a missing/non-string tag and three had other field mismatches. Whether the prompt description caused this is `[UNVERIFIED]`.
2. **Length cutoffs (`finish_reason == "length"`, 15 in counted games + 1 excluded)**:
   - **13 of 15** cutoffs returned empty content (reasoning consumed the 32,768-token output budget); **2 of 15** cut off mid-JSON (`10-3-JS-primary` day 4 PLA at 449 chars; `15-1-JJ-replicate` day 13 PLA at 3,970 chars).
   - Estimated elapsed times on cutoff attempts (~316–605 s) and aggregate server token estimates (~32,854–32,972 tokens where sampled, `cutoff-times.log`) align with hitting the 32,768 output cap, though per-request output token counts are not stored by the adapter (`[UNVERIFIED]` exact split between reasoning and content).
3. **Runtime / reporting issues discovered and addressed**:
   - Pending requests previously displayed `0` calls instead of `—`, and `replay` could omit cancellation reasons on interrupted runs; reproduced and fixed in `b66e3855` (PR `#1275` / `12c12dd3`).
   - Serial execution is slow: full 31-day Jarvis turns totaled roughly **1.0–1.7 hours per Jarvis seat** (~3,711–6,281 s across unrecovered full-game seats; slot 10 PLA recorded 47,699.3 s wall time due to an overnight 42,544.2 s operator pause/resume on day 20, where the actual request took 151.1 s).
   - Multi-slot intra-game concurrency (`#1280`) and permanent streaming reasoning trace support (`#1279`) remain open.
4. **Out-of-scope in M66 (preliminary outcomes tracked separately)**:
   - **Play quality and campaign outcomes**: M66 itself explicitly drew **no conclusions about quality of play**. Preliminary day-31 outcomes across the 15 games—11 of 12 Jarvis games fall inside M17b's 40-seed scripted base range (`115–180`, mean `147.9`), with `14-1-SJ-replicate` at `191`, alongside wide seed-1 replicate swings (`−31` to `+23`)—are documented in [outcomes.md](outcomes.md); larger sweeps are needed to separate signal from dice/sampling noise (`[UNVERIFIED]` causal explanations). Why PLA Jarvis issued zero `march` orders is likewise unexamined (`[UNVERIFIED]`).
