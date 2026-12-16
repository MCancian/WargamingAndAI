# Jarvis Trials: Preliminary Campaign Outcomes (Milestone 65 / 66)

> **Preliminary status (2026-12-16):** This note records day-31 campaign outcomes for the first **15 completed games** (`12` primary games across 3 seeds + `3` seed-1 replicates, all at `engine_version` `1.113.0` and play revision `6a964873`). Milestone 66 itself (`#1277`, PR `#1278`) measured order submissions only and drew no conclusions on quality of play. Many more games are planned; treat every pattern below as early/exploratory and append new batches using the [extension procedure](#6-how-to-extend).

ZeroDay intentionally has **no win/loss verdict or culmination rule**: every campaign runs to a fixed 31-day horizon (`3` bombardment days plus `28` landing days), and `CloseDayReport` counts surviving battalions ashore without declaring a winner (`design/overview.md`). Outcome sweeps in Milestone 17b compare configurations primarily by **PLA battalions ashore on day 31**, treating a paired 40-seed mean shift of `±10` battalions (`OUTCOME_MOVE = 10`) as a clear move (`tools/workflows/sweeps/paired_changes.py`).

---

## 1. Per-Game Day-31 Outcomes (15 Completed Games)

Letters in `Pair` indicate PLA then ROC (`S` = scripted baseline `pla-idle` / `roc-586-tactical`; `J` = `pla-jarvis` / `roc-jarvis`). Definitions from ZeroDay's record schemas and `record_readers`:

- **PLA / ROC Ashore, Dead, Drowned, Afloat**: Day-31 `CloseDayReport` (`ashore_by_controller` and `tallies`; opening totals are `920` PLA and `114` ROC battalions, with remaining PLA battalions on the mainland).
- **Hulls Sunk (`L+E`)**: Day-31 `FleetReturnReport` via `record_readers/fleet_hulls.py::fleet_totals` (`Lift + Escort` sunk, excluding `Decoy` hulls sunk shown in parentheses).
- **Air Lost (`PLA / ROC`)**: Opening minus day-31 closing airframes across all `CountUnit.AIRFRAME` lines (`record_readers/held_equipment.py::quantities_by_side_and_line`: combat squadrons, transport, attack helicopters, and PLA ISR; opening totals are `2,369` PLA and `408` ROC airframes).
- **Hexes (`P/C/R`)**: Day-31 `GroundCombatReport` via `record_readers/ground_combat_counts.py::hexes_held` (`PLA alone / Contested / ROC alone`).
- **Cargo (`t`)**: Cumulative troop cargo tons delivered through day 31 via `record_readers/delivered_tons.py::delivered_history` (beach + JUB + port + airbridge; airbridge cargo was `0.0` in all 15 games; `taipei` port was PLA-held on day 31 in all 15 games).

| Game ID | Pair | Seats (`PLA` / `ROC`) | Seed | Role | PLA Ashore | ROC Ashore | PLA Dead / Drowned (Afloat) | ROC Dead | Hulls Sunk (`L+E`, Decoy) | Air Lost (`PLA / ROC`) | Hexes (`P/C/R`) | Cargo (`t`) | Source `record.json` |
|---|---|---|---:|---|---:|---:|---|---:|---|---|---|---:|---|
| `01-1-SS-primary` | SS | `pla-idle` / `roc-586-tactical` | 1 | primary | 159 | 91 | 7 / 19 (1) | 23 | 58 (`29+29`, 33) | 223 / 289 | 9/0/26 | 353,760.0 | [`/var/home/qyfs/zeroday-reviews/65/pr-1272/6a964873c026d4d65c9da3a3281f45070db0320e/offline/scripted/record.json`](file:///var/home/qyfs/zeroday-reviews/65/pr-1272/6a964873c026d4d65c9da3a3281f45070db0320e/offline/scripted/record.json) |
| `02-1-JJ-primary` | JJ | `pla-jarvis` / `roc-jarvis` | 1 | primary | 179 | 97 | 7 / 7 (16) | 17 | 25 (`12+13`, 30) | 172 / 286 | 9/0/28 | 412,280.0 | [`/var/home/qyfs/zeroday-reviews/65/pr-1272/6a964873c026d4d65c9da3a3281f45070db0320e/live/record.json`](file:///var/home/qyfs/zeroday-reviews/65/pr-1272/6a964873c026d4d65c9da3a3281f45070db0320e/live/record.json) |
| `03-1-JS-primary` | JS | `pla-jarvis` / `roc-586-tactical` | 1 | primary | 134 | 93 | 7 / 19 (12) | 21 | 58 (`29+29`, 33) | 199 / 290 | 9/0/26 | 265,820.0 | [`/var/home/qyfs/zeroday-reviews/66/restart/runs/03-1-JS-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/restart/runs/03-1-JS-primary/record.json) |
| `04-1-SJ-primary` | SJ | `pla-idle` / `roc-jarvis` | 1 | primary | 168 | 94 | 7 / 19 (6) | 20 | 57 (`28+29`, 33) | 215 / 287 | 9/0/26 | 377,960.0 | [`/var/home/qyfs/zeroday-reviews/66/recovery/runs/04-1-SJ-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/recovery/runs/04-1-SJ-primary/record.json) |
| `05-2-SS-primary` | SS | `pla-idle` / `roc-586-tactical` | 2 | primary | 135 | 102 | 7 / 19 (7) | 12 | 68 (`40+28`, 36) | 249 / 287 | 8/0/28 | 266,827.0 | [`/var/home/qyfs/zeroday-reviews/66/recovery/runs/05-2-SS-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/recovery/runs/05-2-SS-primary/record.json) |
| `06-2-JS-primary` | JS | `pla-jarvis` / `roc-586-tactical` | 2 | primary | 120 | 101 | 5 / 19 (6) | 13 | 68 (`40+28`, 36) | 203 / 290 | 10/0/28 | 209,687.0 | [`/var/home/qyfs/zeroday-reviews/66/recovery/runs/06-2-JS-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/recovery/runs/06-2-JS-primary/record.json) |
| `07-2-SJ-primary` | SJ | `pla-idle` / `roc-jarvis` | 2 | primary | 137 | 105 | 6 / 19 (6) | 9 | 63 (`37+26`, 36) | 223 / 291 | 8/0/30 | 269,027.0 | [`/var/home/qyfs/zeroday-reviews/66/continuation/runs/07-2-SJ-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/continuation/runs/07-2-SJ-primary/record.json) |
| `08-2-JJ-primary` | JJ | `pla-jarvis` / `roc-jarvis` | 2 | primary | 162 | 105 | 3 / 20 (1) | 9 | 69 (`42+27`, 36) | 172 / 293 | 9/0/30 | 337,287.0 | [`/var/home/qyfs/zeroday-reviews/66/continuation/runs/08-2-JJ-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/continuation/runs/08-2-JJ-primary/record.json) |
| `09-3-SS-primary` | SS | `pla-idle` / `roc-586-tactical` | 3 | primary | 166 | 97 | 3 / 17 (0) | 17 | 54 (`26+28`, 34) | 220 / 277 | 9/0/27 | 360,690.0 | [`/var/home/qyfs/zeroday-reviews/66/continuation/runs/09-3-SS-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/continuation/runs/09-3-SS-primary/record.json) |
| `10-3-JS-primary` | JS | `pla-jarvis` / `roc-586-tactical` | 3 | primary | 146 | 101 | 3 / 21 (0) | 13 | 45 (`22+23`, 36) | 192 / 278 | 9/0/28 | 304,150.0 | [`/var/home/qyfs/zeroday-reviews/66/finish/runs/10-3-JS-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/finish/runs/10-3-JS-primary/record.json) |
| `11-3-SJ-primary` | SJ | `pla-idle` / `roc-jarvis` | 3 | primary | 176 | 96 | 1 / 17 (6) | 18 | 53 (`25+28`, 34) | 166 / 289 | 9/0/29 | 380,490.0 | [`/var/home/qyfs/zeroday-reviews/66/finish/runs/11-3-SJ-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/finish/runs/11-3-SJ-primary/record.json) |
| `12-3-JJ-primary` | JJ | `pla-jarvis` / `roc-jarvis` | 3 | primary | 159 | 96 | 1 / 17 (0) | 18 | 49 (`24+25`, 34) | 131 / 288 | 9/0/30 | 337,590.0 | [`/var/home/qyfs/zeroday-reviews/66/finish/runs/12-3-JJ-primary/record.json`](file:///var/home/qyfs/zeroday-reviews/66/finish/runs/12-3-JJ-primary/record.json) |
| `13-1-JS-replicate` | JS | `pla-jarvis` / `roc-586-tactical` | 1 | replicate | 155 | 93 | 7 / 19 (5) | 21 | 58 (`29+29`, 33) | 216 / 289 | 9/0/26 | 338,360.0 | [`/var/home/qyfs/zeroday-reviews/66/finish/runs/13-1-JS-replicate/record.json`](file:///var/home/qyfs/zeroday-reviews/66/finish/runs/13-1-JS-replicate/record.json) |
| `14-1-SJ-replicate` | SJ | `pla-idle` / `roc-jarvis` | 1 | replicate | 191 | 94 | 7 / 7 (13) | 20 | 33 (`17+16`, 30) | 206 / 286 | 9/0/28 | 449,680.0 | [`/var/home/qyfs/zeroday-reviews/66/finish/runs/14-1-SJ-replicate/record.json`](file:///var/home/qyfs/zeroday-reviews/66/finish/runs/14-1-SJ-replicate/record.json) |
| `15-1-JJ-replicate` | JJ | `pla-jarvis` / `roc-jarvis` | 1 | replicate | 148 | 93 | 3 / 19 (7) | 21 | 59 (`30+29`, 33) | 144 / 277 | 9/0/28 | 305,360.0 | [`/var/home/qyfs/zeroday-reviews/66/finish/runs/15-1-JJ-replicate/record.json`](file:///var/home/qyfs/zeroday-reviews/66/finish/runs/15-1-JJ-replicate/record.json) |

*(All 15 paths match `/var/home/qyfs/zeroday-reviews/66/finish/schedule.json`. On day 31, `taoyuan` airbridge was PLA-held in 12 games and unheld in the three seed-2 games `05-2-SS-primary`, `06-2-JS-primary`, and `07-2-SJ-primary`.)*

---

## 2. Pairing Summaries and Seed-1 Replicates

### Primary Games by Pairing (`n = 3` seeds each)

| Pairing | PLA Ashore Mean (Range) | Paired `− SS` (Seeds 1, 2, 3) | ROC Ashore Mean (Range) | Hulls Sunk Mean (Range) | PLA Air Lost Mean (Range) | ROC Air Lost Mean (Range) |
|---|---:|---|---:|---:|---:|---:|
| `SS` (both scripted) | 153.3 (135–166) | — | 96.7 (91–102) | 60.0 (54–68) | 230.7 (220–249) | 284.3 (277–289) |
| `JS` (`pla-jarvis` only) | 133.3 (120–146) | −25, −15, −20 (mean −20.0) | 98.3 (93–101) | 57.0 (45–68) | 198.0 (192–203) | 286.0 (278–290) |
| `SJ` (`roc-jarvis` only) | 160.3 (137–176) | +9, +2, +10 (mean +7.0) | 98.3 (94–105) | 57.7 (53–63) | 201.3 (166–223) | 289.0 (287–291) |
| `JJ` (both Jarvis) | 166.7 (159–179) | +20, +27, −7 (mean +13.3) | 99.3 (96–105) | 47.7 (25–69) | 158.3 (131–172) | 289.0 (286–293) |

### Seed-1 Replicates (`Replicate − Primary`, holding seed 1 and seats fixed)

| Pairing | Primary → Replicate (PLA Ashore) | Primary → Replicate (ROC Ashore) | Primary → Replicate (Hulls Sunk) | Primary → Replicate (PLA / ROC Air Lost) |
|---|---:|---:|---:|---:|
| `JS` (`03` → `13`) | 134 → 155 (**+21**) | 93 → 93 (0) | 58 → 58 (0) | 199/290 → 216/289 |
| `SJ` (`04` → `14`) | 168 → 191 (**+23**) | 94 → 94 (0) | 57 → 33 (**−24**) | 215/287 → 206/286 |
| `JJ` (`02` → `15`) | 179 → 148 (**−31**) | 97 → 93 (−4) | 25 → 59 (**+34**) | 172/286 → 144/277 |

*(Note: Replicates `13–15` ran concurrently on the shared vLLM host and slot `15` used `stream=true`, which may contribute to differences alongside `temperature=0.2` sampling variance.)*

---

## 3. Comparison Against the M17b Scripted Baseline

From `/var/home/qyfs/GoogleDrive/Presentations/ZeroDay sweeps/CLAUDE.md` and `game_records/sweeps/results/316b0248994076a41eb06240177291ec38c6e4b2.json` (`measured_commit` `316b0248`, `engine_version` `1.113.0`, 40 seeds `1..40`):

- **Exact seed-for-seed match on `SS`**: M17b's `base` configuration (`pla-idle` vs. `roc-586-tactical`) records `[1, 159, 91]`, `[2, 135, 102]`, and `[3, 166, 97]` for seeds 1–3—identical to M66 slots `01`, `05`, and `09`.
- **40-seed scripted baseline distribution (`base`)**:
  - **PLA battalions ashore**: range **115 to 180**, mean **147.90**, SD **17.16**, median **147.5**, IQR **135.0–162.5**.
  - **ROC battalions ashore**: range **85 to 105**, mean **97.00**, SD **3.62**, median **97.0**, IQR **95.0–99.75**.
- **Where the 12 Jarvis runs sit**:
  - **11 of 12** Jarvis runs (`JS`, `SJ`, `JJ` across primaries and replicates) fall inside the 40-seed `base` PLA ashore range (`115–180`); the single exception is `14-1-SJ-replicate` at **191** (`+11` above the 40-seed `base` max). All **12 of 12** Jarvis runs fall inside the 40-seed `base` ROC ashore range (`85–105`, observed `93–105`).
  - **Comparison with M17b single-order scripted commanders**: In M17b, swapping one side for a single-rule script across 40 seeds spanned from `−36.1` (`pla-port-first`, mean `111.8`, range `93–123`) to `+35.1` (`roc-anti-ship-half`, mean `183.1`, range `144–212`), while most single-order scripts stayed within `±10` (`pla-march-to-port` `−9.2`, `roc-reserves-to-lodgement` `−9.8`, `pla-mass-one-hex` `−3.8`, `roc-radars-when-ashore` `+1.4`, `roc-586-administrative` `−0.7`).
  - **Preliminary contrasts in M66**:
    - `JS` (`pla-jarvis` vs. `roc-586-tactical`) landed fewer PLA battalions than `SS` at all 3 primary seeds (`−25, −15, −20`) and also trailed `SS` at seed 1 in its replicate (`155` vs. `159`), with lower cargo delivered in primaries (`209.7k–304.2k` vs. `266.8k–360.7k` in `SS`). Whether this reflects zero PLA `march` orders or specific air/sealift orders is `[UNVERIFIED]`.
    - `SJ` and `JJ` produced two notable high-landing / low-hull-loss games at seed 1 (`02-1-JJ-primary`: `179` ashore, `25` hulls sunk, `7` drowned; `14-1-SJ-replicate`: `191` ashore, `33` hulls sunk, `7` drowned vs. `SS` seed 1's `159` ashore, `58` sunk, `19` drowned)—resembling M17b's `roc-anti-ship-half` sensitivity (`+35.1` PLA ashore). Whether `roc-jarvis` under-allocated anti-ship fire in those two runs is `[UNVERIFIED]`.
    - Every one of the 12 Jarvis runs lost fewer PLA airframes (`131–223`) than the `SS` run at the same seed (`223`, `249`, `220` for seeds 1–3); the ranges overlap only at `07-2-SJ-primary` (`223`, vs. `249` for `SS` seed 2). Meanwhile ROC airframes lost (`277–293`) stayed near `SS` (`277–289`). Cause `[UNVERIFIED]`.

---

## 4. Plain-Language Reading: What 3 Seeds Can and Cannot Show

### What 3 seeds cannot show
1. **Reliable average campaign effects**: ZeroDay's own baseline fluctuates by **65 battalions** across 40 seeds (`115–180`, SD `17.16`), and even the 3 `SS` seeds in M66 (`159, 135, 166`, mean `153.3`) happen to sit `5.4` battalions above the 40-seed mean (`147.9`). ZeroDay's sweep tool (`paired_changes.py`) requires 40 paired seeds (`df = 39`, `t = 2.023`) and an `±10` battalion threshold to declare a move. With `n = 3` (`df = 2`, `t = 4.303`), 95% confidence intervals on the paired primary differences are far wider than `±10`: `JS − SS` is `−20.0 ± 12.4`, `SJ − SS` is `+7.0 ± 10.8`, and `JJ − SS` is `+13.3 ± 44.6`.
2. **A deterministic "Jarvis score" per seed**: Because Jarvis samples at `temperature = 0.2` (and ran on a shared GPU server), holding seed 1 and seats fixed still produced swings of **+21** (`JS`), **+23** (`SJ`), and **−31** (`JJ`) PLA battalions ashore between primary and replicate games—larger than ZeroDay's cross-seed standard deviation (`17.16`).
3. **Unconfounded variance or failure-free selection**: Two early starts (`03` and `07`) exited on technical errors and were restarted from day 1 (`#1277` notes completion conditioning can bias results); replicates `13–15` ran concurrently; slot `15` used streaming; and slot `10` paused overnight.

### What 3 seeds *can* show
1. **End-to-end outcome sanity**: Jarvis plays full 31-day campaigns to realistic military end states (`120–191` PLA ashore, `93–105` ROC ashore, `25–69` hulls sunk, `taipei` taken) without breaking campaign logistics, causing empty collapses, or hitting absurd extremes.
2. **Experimental sizing requirements**: The seed-1 replicates prove that **LLM run-to-run noise (`−31` to `+23`) is comparable to scenario dice noise (`SD = 17.16`)**. Future outcome evaluations will need both larger seed counts (closer to M17b's 40 seeds) and/or multiple runs per seed.
3. **Concrete hypotheses for larger sweeps**: (a) `pla-jarvis` trailed `pla-idle` in all 3 primary seeds (`−15` to `−25`) while losing fewer PLA aircraft (`−24` to `−46`); and (b) `roc-jarvis` occasionally yields low-attrition / high-landing outliers (`25` and `33` hulls sunk at seed 1). Both are clear targets to test once concurrency (`#1280`) and larger sweeps run.

---

## 5. Companion Figures in M66 (Order Activity vs. Outcomes)

See [results-so-far.md](results-so-far.md) for order volumes, active mornings, order-type counts, `"fields"` format corrections (`61`), and length cutoffs (`15` in counted games). In summary, Jarvis submitted **170–467** PLA orders and **133–313** ROC orders per game (vs. `0` and `4–5` for scripts), yet 11 of 12 Jarvis outcomes still landed inside the 40-seed scripted baseline range (`115–180`), underscoring the gap between *order activity* and *military effectiveness*.

---

## 6. How to Extend

### Where future game records will appear
- **Individual `llm_match` runs**: `tools.workflows.llm_match play` always writes outside Git (`--out DIR/record.json`, alongside `run.json` and `DD-side.json`). M65/M66 runs live under `/var/home/qyfs/zeroday-reviews/65/` and `/var/home/qyfs/zeroday-reviews/66/` (indexed in M66 by `/var/home/qyfs/zeroday-reviews/66/finish/schedule.json`). Future Jarvis batches (e.g., `#1279` trace runs, `#1280` multi-slot runs, or larger seed sweeps) will appear as `<out_dir>/record.json` under new milestone/sweep output directories outside Git (e.g., `/var/home/qyfs/zeroday-reviews/<milestone>/...`), or as sweep JSONs under `game_records/sweeps/results/` if LLM seats are added to ZeroDay's sweep runner.

### Exact script and command used
The table above was extracted read-only from the 15 `record.json` files listed in `/var/home/qyfs/zeroday-reviews/66/finish/schedule.json` using `/tmp/extract_m66_outcomes.py` (with ZeroDay's pinned analysis environment `/var/home/qyfs/Projects/ZeroDay-wt/66-1277-analysis` on `a6b360a5`):

```bash
PYTHONPATH=/var/home/qyfs/Projects/ZeroDay-wt/66-1277-analysis \
  /var/home/qyfs/Projects/ZeroDay-wt/66-1277-analysis/.venv/bin/python \
  /tmp/extract_m66_outcomes.py > /tmp/m66_outcomes.json
```

To extend this note with a new batch of `record.json` files, point a copy of the extractor at the new schedule JSON (or glob of `--out` directories containing `record.json` and `run.json`) and append the resulting rows:

```python
import json
from pathlib import Path
from core_engine.counters.counter_inventory.counter_controller import Controller
from core_engine.counters.counter_inventory.derived_status import BattalionDisposition, HullStatus
from core_engine.counters.counter_inventory.equipment_specs import CountUnit, ShipCategory
from core_engine.phase_names import Phase
from core_engine.report_schemas.close_day import CloseDayReport
from core_engine.report_schemas.landing_points import LandingPointsReport
from core_engine.saved_record.campaign_record import read_record
from record_readers.delivered_tons import delivered_history
from record_readers.fleet_hulls import category_hulls, fleet_totals
from record_readers.ground_combat_counts import hexes_held
from record_readers.held_equipment import quantities_by_side_and_line
from record_readers.record_frames import RecordFrames

# For each entry (or Path to a run directory containing record.json):
record = read_record(rec_path)
frames = RecordFrames(record)
close31 = frames.report_of(CloseDayReport, 31)
ft = fleet_totals(frames, 31, Phase.FLEET_RETURN)
ch = category_hulls(frames, 31, Phase.FLEET_RETURN)
q_lines = quantities_by_side_and_line(frames)
hh = hexes_held(frames, 31)
dh = delivered_history(frames, 31)[-1].cumulative_cargo_tons
```

M17b baseline statistics were read directly from `origin/main:game_records/sweeps/results/316b0248994076a41eb06240177291ec38c6e4b2.json` via `git -C /var/home/qyfs/Projects/ZeroDay show` (read-only).
