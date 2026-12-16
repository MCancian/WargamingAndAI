# Jarvis Trials: Current Status

As of **2026-12-16**, Jarvis (a local OpenAI-compatible vLLM agent) is integrated into ZeroDay's real campaign turn loop and orders API, has completed an initial single-match proof (Milestone 65) and a 15-game order-activity comparison study (Milestone 66), and has two open engineering follow-ups for streaming reasoning traces and concurrency.

## Timeline and Milestones

| Date (UTC/Local) | Event / Artifact | Reference | Status |
|---|---|---|---|
| 2026-09-28 | Earliest recorded Jarvis probe history in agent skill: served root `/models/Qwen3.8-Flash-Next-NVFP4`, `max_model_len` 262,144 (`jarvis.conf` named `MiniMax-M2.7`; model self-reported `qwen-3.5`). | `~/.claude/skills/agent-jarvis/references/probes.md` | Verified |
| 2026-11-18 | Earlier ZeroDay briefing on parameter sensitivity (15-phase golden baseline, no Jarvis player yet). | `/var/home/qyfs/GoogleDrive/Presentations/ZeroDay_tracing_assumptions_to_campaign_outcomes.html` | Context |
| 2026-12-07 to 2026-12-14 | M17 (`e878e174`) and M17b Commanders (`316b0248`, PR `#1267` merged at `3fe09f07`) outcome sweeps establish 40-pair scripted baselines and 11 single-order scripted commander cases. | `/var/home/qyfs/GoogleDrive/Presentations/ZeroDay sweeps/CLAUDE.md` | Baseline |
| 2026-12-14 | **Milestone 65 ("LLM commanders")** opened at base `ac6c2e58ca3ded6bb1555f8e3508f1da22314b0a` (PR `#1269`). Three stacked PRs implemented by Astra (`gpt-6.3-astra` via Codex CLI) and reviewed by Claude Code Opus 5.5, Grok 4.7, and DeepSeek v4.1 Flash. | [ZeroDay M65](https://github.com/MCancian/ZeroDay/milestone/65); `/var/home/qyfs/zeroday-reviews/65/execution-status.md` | All 3 PRs merged |
| 2026-12-14 | First full 31-day Jarvis-vs-Jarvis golden match (`seed 1`) played at pre-squash commit `6a964873c026d4d65c9da3a3281f45070db0320e` (`engine_version` `1.113.0`) and replayed offline with zero model calls. | `/var/home/qyfs/zeroday-reviews/65/closing/live-summary.md`; `/var/home/qyfs/zeroday-reviews/65/pr-1272/6a964873c026d4d65c9da3a3281f45070db0320e/live/` | Complete & verified |
| 2026-12-14 23:56 UTC | PRs `#1273` (`096ae722`, closes `#1270`), `#1274` (`e5d0bd28`, closes `#1271`), and `#1275` (`b66e3855`, closes `#1272`) squash-merged to `origin/main`. Closing panel review completed at `b66e3855` with no closing-fix PR required. | PRs `#1273`, `#1274`, `#1275`; `/var/home/qyfs/zeroday-reviews/65/closing/findings.md` | Merged (`origin/main` at `b66e3855`) |
| 2026-12-15 02:33 UTC | **Milestone 66 ("LLM and scripted play compared")** opened (`#1277`). Draft PR `#1278` (`m66-1277-order-activity`, tip `a6b360a50454a583a557e7f8d043c9020db1e277`) adds `record_readers/order_activity.py` and passes `GATE GREEN` (`336a7f4e45bc906ae7e88806a8cf67357f88c4c9`). | Issue `#1277`; PR `#1278`; `/var/home/qyfs/zeroday-reviews/66/execution-status.md` | PR `#1278` open (`DRAFT` / awaiting USER merge) |
| 2026-12-14 to 2026-12-16 20:08 UTC | **15-game M66 study executed** from pinned play checkout `6a964873` (`~/Projects/ZeroDay-wt/65-1272`) and analyzed on `a6b360a5` (`~/Projects/ZeroDay-wt/66-1277-analysis`). All 12 primary games (4 pairings × 3 seeds) and 3 seed-1 replicates completed 31 days and passed offline replay. | Issue `#1277`; `/var/home/qyfs/zeroday-reviews/66/execution-status.md`; `/var/home/qyfs/zeroday-reviews/66/finish/schedule.json` | Complete & verified |
| 2026-12-16 15:07 local (20:07 UTC) | 13-slide M66 deck generated (`ZeroDay - Jarvis and scripted play.html`) covering the 12 primary games and 3 seed-1 repeats. | `/var/home/qyfs/GoogleDrive/Presentations/ZeroDay sweeps/ZeroDay - Jarvis and scripted play.html`; `/var/home/qyfs/zeroday-reviews/66/deck/` | Published to Google Drive |
| 2026-12-16 17:08–17:10 UTC | Two follow-up issues filed out of M66 observations: `#1279` (opt-in reasoning streaming/playback, off by default; piloted in game 15) and `#1280` (configurable Jarvis concurrency). | Issues `#1279`, `#1280` | Open |

## Repository and Checkout State

- `origin/main` in `MCancian/ZeroDay` is at `b66e3855fd3fd2239471438df5751afa85a8080a` (PR `#1275` merged).
- Note: the local main checkout at `/var/home/qyfs/Projects/ZeroDay` currently points to `735099af` (PR `#1265`), behind `origin/main`.
- Active pinned worktrees used by M65/M66 live under `/var/home/qyfs/Projects/ZeroDay-wt/`:
  - `65-1272` (`6a964873`): pinned historical play checkout used for M65 demonstration and all 15 M66 games.
  - `65-1272-pr` (`12c12dd3`): matches merged `b66e3855` (`git diff 12c12dd3 b66e3855` is empty).
  - `66-1277` / `66-1277-analysis` (`a6b360a5`): PR `#1278` branch and analysis checkout.
- Milestone `#65` (`LLM commanders`) has 0 open and 6 closed issues, though the GitHub milestone object itself remains marked `open`.
- Milestone `#66` (`LLM and scripted play compared`) is `open` (2 open issues reported by GitHub API, including `#1277` and PR `#1278`).

## Seats Played and Games Run

Jarvis replaces either or both commanders in `data/scenarios/golden_inputs.json` (31-day horizon, 15 phases/day):
- **PLA Jarvis seat** (`pla-jarvis`): compared against `pla-idle` (which submits `[]` every morning).
- **ROC Jarvis seat** (`roc-jarvis`): compared against `roc-586-tactical` (the golden ROC seat, which submits a tactical march for `BDE-586` to `hex_44_16` on days when PLA battalions are ashore and `BDE-586` is ready, out of contact, and not yet at `hex_44_16`).

Completed, replayed games in the M66 dataset (15 total; slot `01` is the M65 offline scripted baseline and slot `02` is the M65 Jarvis-vs-Jarvis demonstration):
- **12 primary games**: `{SS, JS, SJ, JJ}` × seeds `{1, 2, 3}` (slots `01`–`12`), where first letter = PLA (`S` scripted, `J` Jarvis) and second letter = ROC.
- **3 replicate games**: `{JS, SJ, JJ}` × seed `1` (slots `13`–`15`), run concurrently (one Jarvis slot per game; slot `15` also piloted `#1279` streaming).
- **2 excluded interrupted starts** (preserved separately, not counted): an initial slot `03` attempt (stopped day 6 PLA on an empty length cutoff) and an initial slot `07` attempt (exited 143 on day 5 ROC with missing response metadata).

## What Is Next

1. **Close M66 (`#1277` / PR `#1278`)**: USER merges draft PR `#1278` (`record_readers/order_activity.py`), then `~/zeroday-reviews/66/finish-checks/after-merge.sh` verifies landed Git blobs and updates `#1277` with the checked aggregate tables.
2. **Opt-in streaming reasoning viewer (`#1279`)**: Turn the game-15 external streaming pilot (`~/zeroday-reviews/66/stream/`) into a permanent opt-in feature (off by default, owner-only traces outside Git and campaign records, preserving validation and replay).
3. **Configurable concurrency (`#1280`)**: Allow concurrent first requests for PLA and ROC on the same morning and use up to 4+ machine slots across games, while preserving serial isolation and provenance.
4. **Unstarted / future questions** (not yet scheduled in issues):
   - Evaluating **quality of play and campaign outcomes** (M66 deliberately measured order submissions only and disclaimed quality conclusions; 3 seeds are insufficient for outcome variance against M17b's 40-pair sweep baseline).
   - Investigating prompt/wire-shape refinement for the `"fields"` wrapper observed in 56 of 61 format rejections (causation `[UNVERIFIED]`).
   - Testing stronger/alternative LLMs, persistent memory across days, or AI-vs-AI training loops (Chapter 6, marked "Not yet built" in `WargamingAndAI/README.md`).
