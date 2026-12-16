# Chapter 5 Outline: AI as Player (The Jarvis Trials)

## Chapter Thesis
Replacing scripted wargame commanders with a local language model (`Jarvis`) inside ZeroDay's real turn loop is straightforward architecturally—once strict visibility boundaries, schema validation, and replay provenance are enforced—and immediately transforms a mostly passive game into an order-rich one, while exposing practical bottlenecks in output formatting, hidden reasoning budgets, sampling variance, and the gap between *order activity* and *military effectiveness*.

---

## Section 1: From Scripted Commanders to an AI Player
- **Why play the real game, not a toy wrapper**: Recap of ZeroDay's 15-phase daily loop (`design/overview.md`), how M17b (`ZeroDay sweeps`) proved that single-order scripted commanders (`roc-anti-ship-half` `+35.1`, `pla-port-first` `-36.1`) swing campaign outcomes far more than many physical parameter tweaks, and why the baseline (`pla-idle` submitting `[]`, `roc-586-tactical` issuing 4–5 marches) leaves most of the order API unused.
- **Meet Jarvis**: Local vLLM container (`Qwen3.8-Flash-Next-NVFP4`, 262k context, 32k output budget, 4 shared GPU slots) already used on the machine for codebase scouting and test-fault writing—and why those repo-reading/auto-retrying routes could not be reused as a player.

## Section 2: Wiring an LLM into the Turn Loop (Milestone 65)
- **The `Seat.plan(view)` boundary**: How `JarvisSeat` plugs into `turn_loop.run_campaign` identically to scripted seats, keeping `SEATS_BY_NAME` and golden sweeps untouched.
- **Enforcing fog of war and statelessness**: Projecting `SeatView` into a deterministic, tool-free JSON packet (`morning_view.py`) and deriving the prompt contract directly from `core_engine/orders.py` (`order_contract.py`, SHA-256 versioned), with no cross-day memory or opponent leakage.
- **The validation & one-correction contract**: Strict JSON/codec decoding + `order_faults` against the same view; one retry with that side's own errors only; independent engine check before resolving any phase.
- **Engineering guardrails (`JarvisAccess` and `llm_match`)**: Slot locking, `/v1/models` root pinning (guarding against config vs. served-model mismatch), `/tokenize` budget preflight (peak 22,286 prompt tokens in golden mornings), private attempt logs, and bit-exact offline `ReplaySeat` verification with zero model calls.
- **The first full 31-day match**: Dec 14, 2026 seed-1 Jarvis-vs-Jarvis run (`6a964873`): 62 submissions, 483 orders (170 PLA / 313 ROC vs. 0 / 4 scripted), 10 corrected format errors, exact offline replay.

## Section 3: Measuring Behaviour Across 15 Games (Milestone 66)
- **Experimental design**: Why M66 tested all four pairings (`SS`, `JS`, `SJ`, `JJ`) across 3 seeds plus 3 seed-1 replicates—separating PLA and ROC effects, holding seed/code constant (`6a964873`), and introducing `record_readers/order_activity.py` (PR `#1278`).
- **Headline findings on order activity**:
  - Jarvis was active on 338 of 372 primary mornings vs. 26 of 372 for scripts; submitted 1,625 PLA orders and 1,296 ROC orders (+129 to +309 ROC orders per game).
  - Used 6–7 of 8 PLA order types and all 3 ROC types (scripts used 0 and 1)—yet PLA Jarvis notably issued **zero `march` orders** across all 8 PLA-Jarvis games.
  - Repetition structure: 46.2% exact repeats (920 returning after a break, 430 matching yesterday), plus substantial seed-1 run-to-run variance (−67 to +91 orders) under identical seeds and prompts.
- **Why M66 stopped at counting orders**: M66 deliberately tested whether Jarvis uses the order API and passed replay before attempting larger outcome sweeps, deferring play-quality judgments until more seeds exist.

## Section 4: Preliminary Campaign Outcomes vs. the Scripted Baseline
- **What ZeroDay measures on day 31**: No win/loss verdict or culmination threshold (`design/overview.md`); campaigns run 31 fixed days and `CloseDayReport` counts surviving battalions ashore alongside sunk hulls, lost airframes, hexes held, and delivered cargo ([notes/outcomes.md](notes/outcomes.md)).
- **Early results across the first 15 games**:
  - `SS` seeds 1–3 (`159/91`, `135/102`, `166/97`) match M17b's `base` identically; 11 of 12 Jarvis runs fall inside M17b's 40-seed `base` range (`115–180` PLA ashore, mean `147.9`, SD `17.16`), with only `14-1-SJ-replicate` (`191`) above it, while all 12 stay inside ROC `base` (`85–105`).
  - Early directional hints: `JS` (`pla-jarvis` alone) trailed `SS` in all 3 primary seeds (`−25, −15, −20` PLA ashore), whereas two `roc-jarvis` seed-1 games (`02-1-JJ-primary` `179`, `14-1-SJ-replicate` `191`) saw sharply fewer sunk hulls (`25` and `33` vs. `58`), echoing M17b's `roc-anti-ship-half` sensitivity (`+35.1`). Every Jarvis run lost fewer PLA airframes than the `SS` run at the same seed (`131–223` vs. `220–249`).
- **What 3 seeds can and cannot show**: Why 3 seeds cannot separate signal from scenario dice (`SD = 17.16`) or LLM sampling variance (`−31` to `+23` PLA ashore across seed-1 replicates)—yet still establish end-to-end feasibility, variance-sizing requirements, and concrete hypotheses for upcoming sweeps.

## Section 5: Failure Modes, Friction, and Lessons from Running Local Models
- **The `"fields"` wrapper bug**: All 61 invalid first replies across 496 live mornings were format errors, 56 of them caused by mimicking the prompt schema's `"fields"` nesting—and all 61 fixed on the single correction attempt.
- **Reasoning budget exhaustion**: 15 length cutoffs in counted games (plus 1 excluded start), mostly returning empty content after spending all 32,768 tokens in hidden reasoning; how `recover.py` adapted the protocol without weakening validation.
- **Operational realities**: Wall-clock cost (~1–1.7 hours per Jarvis seat per 31-day game), GPU sharing/interruption recovery (overnight `SIGSTOP`/`SIGCONT` hold on slot 10), and the need for operator visibility.

## Section 6: What Comes Next (and Bridge to Chapter 6)
- **Immediate engineering roadmap**: Closing `#1277`/PR `#1278`, shipping opt-in streaming reasoning traces (`#1279`, piloted in game 15) so humans can watch *why* the model chose orders, and concurrent seat/multi-game scheduling (`#1280`).
- **From playing to evaluating and training**: Moving from "does Jarvis submit legal, varied orders?" to "does Jarvis play *well*?" (outcome sweeps, stronger models, diagnosing omissions like zero PLA marches), setting up Chapter 6 ("AI as trainer: AI adversaries").
