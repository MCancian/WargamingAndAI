# Decision models as a ZeroDay player

Can a small decision model, trained by self-play reinforcement learning (RL) and/or imitation in the manner of AlphaStar, play one side of ZeroDay instead of a large language model? What would it need on one workstation, and what would its play be evidence of?

Tags: **CONFIRMED** means read on the paper, the lab's page or the maintainer's page. **SECONDARY** `[verify]` means read on a third-party page. `[UNVERIFIED]` means taken from memory or a search snippet. ZeroDay facts cite paths relative to the ZeroDay repo. Published facts cite numbered entries in [Sources](#9-sources). The Jarvis set-up, results and outcomes are in [jarvis-method.md](jarvis-method.md), [results-so-far.md](results-so-far.md) and [outcomes.md](outcomes.md).

## 1. Summary

- **Feasible on one workstation, for one side against a fixed opponent, with a restricted action space.** The CPU is the bottleneck, not the GPUs. The only recorded engine speed is "some 80 CPU-seconds" per campaign. On 112 hardware threads that is at most about 121,000 scripted campaigns a day (estimate, §6), or about 3.75 million PLA morning decisions. That budget is in the range small-compute methods use (DreamerV3: 100M steps on one GPU [B3]; EfficientZero: 100k steps [B1]). It is far below AlphaStar or OpenAI Five, which used about 200 game-years per agent and 45,000 game-years respectively (§3).
- **Self-play for both sides (a league) is a multi-week job on this machine.** A rewrite of the engine for GPU vectorisation is a months-long engineering project: ZeroDay has fifteen rule-heavy phases, route search and a unit count that changes during play. Neither is needed for a first result.
- **The cheapest first step is not deep RL.** It is a parametric policy search, for example CMA-ES over a few dozen plan parameters scored on the 40 sweep seeds. It runs in hours to days and gives the ceiling that a learner must beat.
- **Imitation of Jarvis is not available yet.** The 15 Jarvis games give 248 PLA-Jarvis and 248 ROC-Jarvis mornings, which is too few to train on. Generating enough would take weeks of Jarvis time (§6, option B).
- **What a learned player would show.** A player that maximises PLA battalions ashore on day 31 finds the best play under ZeroDay's rules, including the loopholes the rules leave open (the overview's "Not modelled" list). It is evidence about the model's sensitivity to command choices and about its exploitable gaps, not evidence of how the PLA would fight. A doctrinal player has to be built in on purpose, through an imitation anchor, constraints or a KL penalty (§5).
- **Single biggest unknown: how many games a learner needs.** Each episode has 31 structured decisions per side, and the outcome varies widely from seed to seed: scripted day-31 PLA ashore ranges 115–180 over 40 seeds ([outcomes.md](outcomes.md)). Nothing published gives that sample cost for a game of this shape. A close second unknown is whether the 80 CPU-second figure is current and how much of it is record-keeping that training could skip.

## 2. ZeroDay as a learning problem

| Property | What holds | Source |
|---|---|---|
| Decision points | One order list per side per morning, 31 days. That is 31 decisions per side per game, each a set of orders. There is no orders phase, and the fifteen phases resolve with no further input. | `design/overview.md`, `design/orders.md` |
| Game length | Fixed 31 days: 3 bombardment days, then 28 landing days. No early end. | `design/overview.md` |
| Order kinds | 10 kinds. Either side: `March`. PLA only: `QueueMove`, `DropObjective`, `HoldDrop`, `AirBasing`, `AirMissions`, `GroundFireShares`, `MissileReserve`. ROC only: `AntiShipShare`, `SamRadars`. At most one order per subject per side. | `design/orders.md#index`, `core_engine/orders.py` |
| Order structure | A mix of choices per unit (march destination hex and mode per brigade; queue end and landing pin per brigade), integer percent splits (0–100, summing to at most 100) per fleet, theatre or Counter kind, integer missile keeps and on/off radar switches. Orders the validator rejects end the campaign at dawn, so a learner needs action masks built from the same eligibility helpers the validator uses. | `design/orders.md`, `core_engine/orders.py` |
| Defaults | No order means the default rule applies: "all eligible anti-ship units fire and air missions follow doctrine". The golden PLA seat `pla-idle` issues no orders at all. A learner therefore learns departures from doctrine-coded defaults. | `design/orders.md#percent-orders`, [results-so-far.md](results-so-far.md) |
| Scale of the board | 466 ten-kilometre hexes (462 on the main island) and 4 active theatres. Authored Counters include 117 PLA and 30 ROC brigades, 119 PLA and 18 ROC squadrons, 24 ROC coastal batteries, 41 ROC SAM Counters, 18 ROC ship groups and 4 PLA amphibious groups. Opening totals are 920 PLA and 114 ROC battalions. | `data/map/hexes.json`, `data/map/main_island.json`, `data/map/theatres.json`, `data/counters/*/*.json`, [outcomes.md](outcomes.md) |
| Action-space size (estimate) | Per morning, factored. **ROC non-march orders:** `AntiShipShare` gives about 102 values (101 percents or no order) for each of 12 theatre × Counter-kind pairs, so 102^12 ≈ 10^24; `SamRadars` gives 3^4 = 81. **PLA `AirMissions`:** integer triples with sum ≤ 100 give C(103,3) = 176,851 ≈ 10^5.2 per theatre, so about 10^21 for 4 theatres. **Marches:** each brigade on the island picks from about 462 hexes × modes; 10 brigades alone exceed 10^26. This is comparable to AlphaStar's "approximately 10^26" per step [A1], but it is factored and mostly ordinal, so per-subject action heads with masks fit it. Coarsening percents to 10% steps cuts `AirMissions` to C(13,3) = 286 per theatre. | arithmetic on `design/orders.md` and `core_engine/orders.py` |
| Observation | A filtered morning `SeatView` per side. Each side sees its own Counters whole. **PLA** sees all ROC Counters on day 1 (minefields excepted), then only those its ISR found yesterday, plus yesterday's fire and its invasion plan. **ROC** sees live PLA battalions afloat or ashore and crossing or offloading groups, but not the mainland. Jarvis's text rendering of the view peaks at 22,286 prompt tokens. A learner would encode it as an entity list (Counters) plus per-hex features. | [jarvis-method.md](jarvis-method.md) §2–4, `core_engine/day_loop/seat_view.py` |
| Hidden information | Yes, asymmetric and persistent. It is an imperfect-information game for both sides, closer to Stratego or StarCraft than to chess. | as above |
| Randomness | Counter-based, keyed dice. Each draw is a blake2b hash of `(seed, day, phase, kind, entities, attempt)`, so "The same key draws the same number whatever else was drawn". Runs are seeded and reproducible, and Jarvis games replay exactly offline. Two policies played on one seed share every draw whose key they share, which cuts variance in paired comparisons (common random numbers). | `core_engine/dice.py`, [jarvis-method.md](jarvis-method.md) §5 |
| Seed noise | Sweeps use seeds 1–40 and treat a paired mean shift of ±10 battalions as "a clear move". Scripted day-31 PLA ashore spans 115–180 across 40 seeds. | `tools/workflows/sweeps/results_file.py` (`SEEDS = tuple(range(1, 41))`), `tools/workflows/sweeps/paired_changes.py` (`OUTCOME_MOVE = 10`), [outcomes.md](outcomes.md) |
| Reward | There is no win/loss verdict. The natural scalar is PLA battalions ashore on day 31 (`OUTCOME_DAY = 31`), with ROC ashore beside it; the ROC reward is its negative. Close day counts ashore every day, so a dense, potential-based daily signal is available (§5). Other recorded quantities (hulls sunk, airframes lost, cargo delivered) could be secondary terms, but choosing them is an authorial decision. | `design/overview.md`, `design/sweeps.md#outcome`, `tools/workflows/sweeps/results_file.py` |
| Engine speed | **Recorded:** "A campaign takes some 80 CPU-seconds, so a table of some thirty cases and its pairs take hours on 112 cores." That is the only figure found. A `bench` subcommand prints seconds per campaign (`core_engine/day_loop/command_line.py`), but no saved output of it was found. Not measured here. Unknowns: which commit the 80 s refers to; how much of it goes to the per-phase conservation validator and the record (about 30 MB per campaign), which training could skip. | `tools/workflows/sweeps/README.md#run`, `core_engine/day_loop/turn_loop.py` |
| Interface for a learner | A seat is any object with `plan(view) -> ControllerOrders`, called each morning by `run_campaign`. A learned policy can plug in like the scripted and Jarvis seats, in-process, with no engine change. `run_campaign` plays from day 1 to the horizon. No API for branching or restoring a mid-campaign state was found, and search methods (AlphaZero/MuZero-style) would need one `[UNVERIFIED]`. | `core_engine/day_loop/seats.py`, `core_engine/day_loop/turn_loop.py`, [jarvis-method.md](jarvis-method.md) §2 |
| Existing policies to start from | Scripted seats: `PlaIdle`, `PlaPortFirst`, `PlaMassOneHex`, `PlaMissionsAfterLanding`, `PlaReserveHalf`, `PlaFireWhereFought`, `PlaStrikeInTheatre2`, `PlaMarchToPort`, `PlaLogisticsToHeldPort`, `RocHolds`, `RocBeachMarch`, `RocRadarsWhenAshore`, `RocAntiShipHalf` and others. Plus 15 recorded Jarvis games. | `core_engine/day_loop/seats.py`, [results-so-far.md](results-so-far.md) |
| Cost with an LLM in the loop | Roughly 1.0–1.7 hours of wall time per Jarvis seat per game, against about 80 CPU-seconds for an all-scripted campaign. | [results-so-far.md](results-so-far.md) §3 |

## 3. Precedents

### Landmark systems

| System | Parameters | Training compute and duration | Experience | Human data | Hidden information | Large action space | Tag |
|---|---|---|---|---|---|---|---|
| AlphaStar (StarCraft II) | 139M weights [A1]; 55M at inference `[verify]` | "32 third-generation tensor processing units (TPUs) over 44 days" per agent; about 900 league players [A1]. The 2019 blog says 16 TPUs for 14 days [A2]. | Up to "200 years of real-time StarCraft play" per agent (blog) [A2] | Yes: supervised start on anonymised human replays, which alone beat the Elite AI in 95% of games; RL also conditions on human strategy statistics [A1][A2] | Camera-like interface hides units; LSTM core [A1]; value net sees full state in training [A3] | About 10^26 choices per step; autoregressive action heads [A1] | CONFIRMED |
| AlphaStar Unplugged (offline RL) | not found | not found | 2.8M filtered episodes, "more than 30 years of game played" [A4] | Only human replays (offline) | as AlphaStar | as AlphaStar | CONFIRMED |
| OpenAI Five (Dota 2) | About 159M; LSTM is 84% of it [A3] | 770±50 PFlop/s·days at the champion win, 820 at stop; up to 1,536 optimiser GPUs; 180 days over 10 real months [A3] | "about 45,000 years of Dota self-play" [A5] | None, pure self-play; some mechanics scripted [A3] | Game-state API inputs plus LSTM [A3] | 8,000 to 80,000 actions per timestep [A3] | CONFIRMED |
| AlphaZero (chess, shogi, Go) | not stated in preprint | 5,000 first-generation TPUs for self-play, 64 second-generation TPUs for training [A6] | 44M chess games in 9 h; 24M shogi in 12 h; 21M Go in 34 h [A6] | None | n/a (perfect information) | Flat or plane-encoded policy; 800 MCTS simulations per move [A6] | CONFIRMED |
| MuZero | not found | Board games: 16 TPUs to train, 1,000 for self-play; Atari: 8 and 32 [A7] | Atari 20.0B frames; Reanalyse 200M frames [A7] | None; learns its own model | n/a | Policy over a superset of legal actions, illegal moves masked [A7] | CONFIRMED |
| DeepNash (Stratego) | not found | not found; 7.21M learner steps [A8] | not found | None, "from scratch" [A8] | Model-free R-NaD self-play toward an approximate Nash equilibrium, no search [A8] | Separate heads for deployment, piece and destination [A8] | CONFIRMED |
| Libratus (2-player poker) | n/a (no network) | "about 25 million core hours" in total [A9] | 120,000-hand match [A9] | None found `[UNVERIFIED]` | Abstraction blueprint plus nested safe subgame solving [A9] | Action abstraction among "nearly 20,000" actions [A9] | CONFIRMED |
| Pluribus (6-player poker) | n/a | Blueprint "in 8 days on a 64-core server", 12,400 core hours, "No GPUs", under $150 [A10][A11] | self-play | None [A10] | Depth-limited search over every possible hand; four leaf continuation strategies [A11] | Bet-size and information abstraction [A10] | CONFIRMED |
| Cicero (Diplomacy) | Dialogue model 2.7B; planner network size not found [A12] | Dialogue fine-tuning on 256 V100s; RL compute not found [A12] | 125,261 human games for imitation [A12] | Yes: human-imitation anchor | Planner predicts all players' policies from state and dialogue [A12] | One order per unit; piKL search regularised toward the human-imitation policy [A12][C5] | CONFIRMED |

Points that bear on ZeroDay:

- Three of these needed no human data at all: AlphaZero, OpenAI Five and DeepNash. Two of the three (AlphaZero, OpenAI Five) did need very large compute.
- The only CPU-only superhuman system is Pluribus, and it relied on game-specific search and abstraction, not a general learner.
- Hidden information was handled two ways: recurrent memory plus a training-time value function that sees the full state (AlphaStar, OpenAI Five), or equilibrium-seeking self-play (DeepNash, Pluribus). Both apply to ZeroDay's filtered `SeatView`.

### Small-compute and sample-efficient methods

| Method | Headline numbers | Bearing on ZeroDay | Tag |
|---|---|---|---|
| EfficientZero | Atari 100k (about two hours of game experience), 194.3% mean human. "only needs 4 GPUs to train 7 hours" [B1] | Needs a learned model plus search; ZeroDay's episodes are 31 steps with structured actions | CONFIRMED |
| EfficientZero V2 | Beats DreamerV3 on 50 of 66 tasks [B2] | as above | CONFIRMED |
| DreamerV3 | Minecraft diamonds with "1 GPU for 9 days, without human data", 100M environment steps, 200M-parameter model. VPT used 720 GPUs for 9 days [B3] | Shows that one GPU suffices when the simulator is fast enough to supply 100M steps | CONFIRMED |
| Decision Transformer / IQL / CQL (offline RL) | DT matches offline-RL baselines from logged trajectories with returns, e.g. 1% of DQN-replay, 500k transitions [B4][B5][B6] | Needs a large logged dataset of varied quality; ZeroDay's scripted seats can produce it cheaply, Jarvis only slowly | CONFIRMED |
| Behaviour cloning then RL | AlphaStar's supervised start [A2]; the VPT comparison in [B3] | The route to a doctrinal or LLM-like start (§5) | CONFIRMED |
| Sample Factory | One machine, "throughput higher than 10^5 environment frames/second" with self-play and population-based training [B7] | Its architecture (asynchronous CPU rollouts, batched GPU inference) is the template for running ZeroDay on 112 threads | CONFIRMED |
| EnvPool | One million Atari frames per second on a 256-core DGX-A100 [B8] | Gains depend on a C++ engine; ZeroDay is Python | CONFIRMED |
| GPU-vectorised simulators (Pgx, Craftax, JaxMARL) | Pgx: 10–100× faster than Python versions; 9×9 Go AlphaZero in about 8 h on one A100 [B9]. Craftax: "up to 250x faster", 1B PPO steps "in under an hour" on one GPU [B10]. JaxMARL: about 14× faster, up to 12,500× with vectorised runs [B11] | Each is a ground-up rewrite with array state. Pgx lists varying agent counts as out of scope [B9]. ZeroDay's phases, route search and changing Counter sets make a rewrite a major project | CONFIRMED (the static-shape requirement as a general rule: `[UNVERIFIED]`) |
| Invalid-action masking | Masking matters more "as the space of invalid actions grows" [B12] | Required: an invalid order list ends a ZeroDay campaign at dawn | CONFIRMED |

## 4. Wargame-specific precedent

| Effort | Scale handled | Method | Conclusion or status | Tag |
|---|---|---|---|---|
| DARPA Gamebreaker (2020) | Commercial games, including Command: Modern Operations, StarCraft II and an AFRL wargame | AI to find balance-breaking strategies; nine teams | Program "now complete"; no published results found [C1][C2] | CONFIRMED (no results found) |
| DARPA SCEPTER | Up to 10,000 agents | Machine-generated courses of action; abstraction; top courses of action passed to high-fidelity simulation | Explores scenarios "10k-100k times faster than real-time" [C3] | CONFIRMED |
| DARPA AlphaDogfight (2020) | One-on-one simulated dogfight | Deep RL | Learned agent beat an F-16 pilot 5–0 in simulation [C4] | CONFIRMED |
| RAND RR-A1722-4 (2024) | Survey of wargame types | Assessment | AI is "much more attractive for the repeated modeling of zero-sum, force-on-force conflicts" in games built on computational models [C6] | CONFIRMED |
| Naval Postgraduate School, hierarchical RL for combat simulation | Combat simulation, map-size-independent observations | Hierarchical RL with scripted low level | Deep RL "has yet to perform at or above the human level in the long-horizon, complex tasks"; local observations help, but "initial tests did not show improved performance" [C7][C8] | CONFIRMED |
| RL in Command: Modern Operations (IEEE Access 2024) | not read | Shaped plus sparse rewards, curriculum | not read [C9] | `[UNVERIFIED]` |
| AlphaZero-style hex wargame (arXiv 2502.13918) | Large maps, "hundreds of units", simultaneous moves | AlphaZero plus recurrent networks | Generalises across terrains with little training [C10] | CONFIRMED |
| Johns Hopkins APL generative wargaming | AFSIM, three players | LLM agents, not RL | LLM can fill the analyst role: "a resounding yes" [C11] | CONFIRMED |
| CASIA 庙算·智胜 platform | Tactical wargame, real-time human–machine; unit and map counts not found | Platform for human–human, machine–machine and human–machine play [C12] | Opened in 2020 | CONFIRMED (scale not found) |
| CASIA review, 自动化学报 2023 | Survey of 兵棋 AI | Knowledge-driven, then data-driven, then hybrid | Names asymmetric decisions, realistic randomness and asynchronous multi-agent coordination as the challenges [C13] | CONFIRMED (abstract) |
| Large-scale deep RL in hex war-games (IEEE BIBM 2020) | Hex grid, multi-agent | Hierarchical: task assignment plus shared route network; grouped self-play | not read [C14] | `[UNVERIFIED]` |
| 先知·兵圣 human–machine competition (from 2018) | Tactical, later campaign level | Teams' AI against humans | 50+ teams reported [C15] | SECONDARY `[verify]` |

- What the precedents show: learned agents work at tactical scale (a dogfight, hex tactical battles). At operational or campaign scale, the work is hierarchical with scripted low levels, or it remains a platform or competition without published strength results. No found precedent trains an RL agent on an operational, multi-domain, 31-turn campaign of ZeroDay's kind.

## 5. Doctrine and a decision model

- **Two different players.**
  - A *best-response* player maximises the reward under ZeroDay's rules. Whatever it finds is a property of the rules: for example, items on the "Not modelled" list such as no friendly stacking caps, every convoy crossing on its sailing day, and no weather (`design/overview.md#not-modelled`).
  - A *doctrinal* player plays as PLA doctrine prescribes, even where that scores lower. RL produces the first by default. The second needs doctrine written into the training.
- **Doctrine already in the engine.** Bombardment builds "packages by doctrine", and with no order "air missions follow doctrine" (`design/overview.md`, `design/orders.md`). A learner chooses deviations from those defaults.

| Route for doctrine | What it does | Demonstrated where | Tag |
|---|---|---|---|
| Potential-based reward shaping | Speeds learning without changing the optimum: shaping is potential-based exactly when it is "consistent with the optimal policy" [C16]. Daily ashore counts can serve as a potential. Doctrine written as shaping therefore cannot make the converged player doctrinal. | Theory; widely used | CONFIRMED |
| Non-potential reward terms | Changes the optimum. Writing doctrine as reward is writing a new objective, and the author must own its weights. | general | n/a |
| Constraints and masks | Forbid or bound orders (constrained RL, e.g. CPO [C17]; or hard action masks). Doctrine becomes a feasibility region. | No wargame demonstration found | CONFIRMED (method) |
| Imitation of doctrinal templates | Write scripted seats from doctrine, clone them, then fine-tune with RL (the AlphaStar pattern [A2]) | AlphaStar for human play; no doctrinal case found | CONFIRMED (pattern) |
| KL anchor to a doctrinal or LLM-imitation policy | Maximise value minus λ·KL from an anchor policy. λ sets how far the player may leave doctrine, which makes it a measurable dial. | Cicero/piKL in chess, Go and Diplomacy [A12][C5] | CONFIRMED |
| LLM as planner, small model as executor | The LLM sets intent infrequently; a fast model acts | StarCraft II (JEV-Star [C21]); robotics (Plan-Seq-Learn [C18]) | CONFIRMED (abstracts) |
| LLM-written or LLM-judged reward | LLM writes reward code (Eureka: beats human rewards on 83% of tasks, robotics only) or suggests goals (ELLM, in Crafter) [C19][C20] | Not strategy games | CONFIRMED |
| Distilling LLM play into a small policy | Small student learns from LLM teacher's decisions | LLM4Teach (MiniGrid, Habitat) [C22]; cyber defence, 8B teacher to a 64,910-parameter student [C23] | CONFIRMED (abstracts) |

- **A chain for ZeroDay** (none of it demonstrated for a wargame):
  1. Fine-tune an LLM on doctrine; that route is already judged workable.
  2. The fine-tuned LLM plays ZeroDay.
  3. Clone its play into a small policy.
  4. Run RL with a KL anchor to that policy.
  - The distance of the final policy from the anchor, and the score it gains, measure what doctrine costs under the model's rules.

## 6. Options for ZeroDay, ranked by cost

All throughput figures are **estimates** from the single recorded figure of 80 CPU-seconds per campaign.

- **Base rate:** 112 threads ÷ 80 s ≈ 1.4 campaigns/s ≈ 5,040/h ≈ 121,000/day, or 121,000 × 31 ≈ 3.75M decisions per side per day. That is an upper bound: the CPU has 56 physical cores with two threads each, and policy inference and the learner also need cycles. A working figure is half: about 60,000 campaigns/day.
- **Check on the figure:** 45 cases give at most 1 + 45 + C(45,2) = 1,036 configurations. At 40 seeds that is about 41,440 campaigns × 80 s ÷ 112 ≈ 8.2 h, consistent with the README's "hours". The case count comes from `game_records/sweeps/cases.json`.

| # | Option | What must be built | Compute and games (estimate, arithmetic shown) | Evidence of |
|---|---|---|---|---|
| A | **Parametric policy search** (CMA-ES or Bayesian optimisation over a scripted seat with 10–50 knobs: queue order and pins, theatre percents, missile keeps, march rules) | A parameterised `Seat`; a driver reusing the sweep's process pool and seeds | 1,000–5,000 candidates × 40 seeds = 40,000–200,000 campaigns ÷ 60,000/day ≈ 0.7–3.3 days. CPU only. | The best PLA (or ROC) result within a named plan family, and which knobs move the outcome. It sets the baseline any learner must beat. |
| B | **Behaviour cloning of Jarvis** (distillation) | Observation encoder (Counter entities plus hex features); factored, masked order heads; a data pipeline from `DD-side.json` records | Existing data: 8 PLA-Jarvis games = 248 mornings, too few. For 1,000 more Jarvis-PLA games at about 1.0–1.7 h per seat ([results-so-far.md](results-so-far.md)) with 4 slots in parallel: 1,000–1,700 h ÷ 4 ≈ 10–18 days of GPU time. Concurrency at full per-game speed is `[UNVERIFIED]`. Training a model of a few million parameters takes hours on one GPU (estimate). | A fast, cheap surrogate of Jarvis that can be played at sweep scale. It shows what Jarvis's policy does across 40 seeds; it is no stronger than Jarvis. |
| C | **Single-side RL against a fixed opponent** (PPO with action masks, asynchronous rollouts on CPU, inference on one GPU) | B's network; a Sample Factory-style actor/learner loop [B7]; reward = day-31 PLA ashore with daily potential shaping; paired seeds for evaluation | Budget of 1M–10M decisions = 32,000–320,000 campaigns ÷ 60,000/day ≈ 0.5–5.5 days per run. Several runs for tuning: 2–4 weeks. Whether 10M decisions suffice is the open question (DreamerV3 used 100M steps [B3]). | A best response to that opponent under ZeroDay's rules: a stress test that finds high-leverage choices and model loopholes. Not doctrine. |
| D | **League self-play, both sides** (AlphaStar-style population with exploiters) | C plus a league manager, opponent sampling and an ROC network | C × population. 4–8 agents at 10M decisions each = 1.3M–2.6M campaigns ÷ 60,000/day ≈ 3–6 weeks (estimate) | Approximate equilibrium play under the rules: how far each side can push the outcome against an adaptive opponent. This is the closest analogue to the landmark systems. |
| E | **Doctrine-anchored hybrid** (§5 chain: doctrinal LLM → cloning → KL-regularised RL) | B and C, a fine-tuned doctrinal LLM, and a λ sweep | Sum of B and C, plus LLM fine-tuning | Price of doctrine under the model: score gained per unit of KL away from doctrinal play. |
| F | **Engine rewrite for speed** (JAX/GPU, or a compiled core) | Reimplement fifteen phases, routes, dice and validators as fixed-shape arrays; prove equivalence to the Python engine on records | Months of engineering (estimate). Published rewrites claim 10–250× [B9][B10]. | Nothing new by itself; it only makes C–E cheaper. |

- **GPUs:** a policy of a few million parameters barely loads one 96 GB GPU. The two or four GPUs matter for the LLM side (Jarvis data generation, the doctrinal fine-tune), not for RL. Jarvis already shares its GPU with an OCR container ([jarvis-method.md](jarvis-method.md) §1).
- **Search methods** (AlphaZero, MuZero, Pluribus-style subgame solving) need a branchable state. That interface was not found in `turn_loop.py` `[UNVERIFIED]`.

## 7. "JEV": what was found

- **Jev exists.** It is a proprietary "System One" decision model from TypeSafe AI.
  - The vendor's docs say: "Jev is TypeSafe's flagship model and the first System One model." It takes a state ("text, JSON, or images") and typed questions (Choice, Score, Noul, Box), and returns typed answers with probabilities and confidence: "No text generation, no parsing." [D1][D2] CONFIRMED.
  - The parameter count is not disclosed; neither are the weights. Access is through an API. Early access opened on 15 September 2026, and training reportedly used "Reinforcement Learning for Calibrated Decisions" on synthetic data [D3] `[verify]`.
- **Jev in RL and StarCraft II:**
  - *Can Jev be Your Q or Policy in Reinforcement Learning?* (arXiv, 8 October 2026) [D4] CONFIRMED (abstract). Jev is used **frozen** as a reference policy, exploration judge and replay rater on MiniGrid and Atari. The authors argue it cannot serve as the value function. Training with Jev beats a standard learner.
  - *JEV-Star* (arXiv, v2 10 December 2026) [C21] CONFIRMED (abstract). Jev selects StarCraft II actions (median 0.422 s per response) under persistent GPT-6 planning, at an estimated USD 3.71 per game. The combined system won full games against built-in AI up to level 7. Jev alone stalled against level 2. The authors say planning's contribution is not isolated by a controlled ablation.
- **Fit for ZeroDay:**
  - Jev is a hosted, frozen decision model. It is not a small model trained here by self-play or imitation.
  - Using it would send ZeroDay's morning view to an outside service.
  - Its 32k-token state limit [D3] `[verify]` is above Jarvis's 22,286-token peak view.
  - It could fill the "LLM-as-prior" roles in §5 (anchor policy, exploration judge). It would not be the trained player.
- **Other candidates:**
  - The JEPA family: I-JEPA [D5]; V-JEPA 2, 1.2B parameters, with a robot-planning variant trained on under 62 hours of robot video [D6]. These are self-supervised world models for perception and planning, not game-playing policies. Nothing found ties them to wargames.
  - The spelling "J-EV" returned nothing in AI.

## 8. Open questions for the author

- Which player does the chapter need: a best-response player (a stress test of ZeroDay's rules), a doctrinal player, or the gap between them?
- Is day-31 PLA ashore the right reward for a learner, given that the game deliberately gives no verdict? Should hulls sunk, airframes lost or ROC ashore count, and with what weights?
- Is the 80 CPU-second figure current at the engine version a study would use? Can training runs skip the per-phase conservation validator and the 30 MB record? Running the `bench` command would answer the first.
- Should a learned seat stay inside the sweep's rules (an in-process `Seat`, 40 fixed seeds), so its results read beside the sweep cases and the Jarvis games?
- Is it acceptable that ZeroDay state never leaves the machine? That rules out hosted decision models such as Jev.
- Does the ROC side deserve a learner, given that its order space is three kinds and `roc-586-tactical` issues 4–5 orders per game?

## 9. Sources

Tags as stated at the top. "Abstract" means only the abstract page was read.

**A. Landmark systems**
- [A1] Vinyals et al., "Grandmaster level in StarCraft II using multi-agent reinforcement learning", *Nature* 575 (2019). Author PDF: https://gwern.net/doc/reinforcement-learning/model-free/alphastar/2019-vinyals.pdf (journal page not reachable). CONFIRMED. The 55M inference figure is `[verify]`.
- [A2] DeepMind, "AlphaStar: Mastering the real-time strategy game StarCraft II" (2019): https://deepmind.google/discover/blog/alphastar-mastering-the-real-time-strategy-game-starcraft-ii/. CONFIRMED.
- [A3] OpenAI, "Dota 2 with Large Scale Deep Reinforcement Learning": https://arxiv.org/abs/1912.06680. CONFIRMED.
- [A4] "AlphaStar Unplugged": https://arxiv.org/abs/2308.03526. CONFIRMED.
- [A5] OpenAI, "OpenAI Five defeats Dota 2 world champions": https://openai.com/index/openai-five-defeats-dota-2-world-champions/. CONFIRMED.
- [A6] "Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm" (AlphaZero preprint): https://arxiv.org/abs/1712.01815. CONFIRMED.
- [A7] "Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model" (MuZero): https://arxiv.org/abs/1911.08265. CONFIRMED.
- [A8] "Mastering the Game of Stratego with Model-Free Multiagent Reinforcement Learning" (DeepNash): https://arxiv.org/abs/2206.15378. CONFIRMED.
- [A9] Libratus, IJCAI 2017 paper: https://noambrown.com/papers/17-IJCAI-Libratus.pdf. CONFIRMED.
- [A10] "Superhuman AI for multiplayer poker", *Science* (2019), author PDF: https://noambrown.com/papers/19-Science-Superhuman.pdf. CONFIRMED.
- [A11] Meta AI, Pluribus blog: https://ai.meta.com/blog/pluribus-first-ai-to-beat-pros-in-6-player-poker/. CONFIRMED.
- [A12] "Human-level play in the game of Diplomacy by combining language models with strategic reasoning" (Cicero), *Science* (2022), author PDF: https://noambrown.com/papers/22-Science-Diplomacy-TR.pdf. Also https://ai.meta.com/research/cicero/. CONFIRMED.

**B. Small-compute methods**
- [B1] EfficientZero: https://arxiv.org/abs/2111.00210. CONFIRMED.
- [B2] EfficientZero V2: https://arxiv.org/abs/2403.00564. CONFIRMED.
- [B3] DreamerV3: https://arxiv.org/abs/2301.04104. CONFIRMED.
- [B4] Decision Transformer: https://arxiv.org/abs/2106.01345. CONFIRMED.
- [B5] Implicit Q-Learning: https://arxiv.org/abs/2110.06169. CONFIRMED (abstract).
- [B6] Conservative Q-Learning: https://arxiv.org/abs/2006.04779. CONFIRMED (abstract).
- [B7] Sample Factory: https://arxiv.org/abs/2006.11751. CONFIRMED.
- [B8] EnvPool: https://arxiv.org/abs/2206.10558. CONFIRMED.
- [B9] Pgx: https://arxiv.org/abs/2303.17503. CONFIRMED.
- [B10] Craftax: https://arxiv.org/abs/2402.16801. CONFIRMED.
- [B11] JaxMARL: https://arxiv.org/abs/2311.10090. CONFIRMED.
- [B12] "A Closer Look at Invalid Action Masking in Policy Gradient Algorithms": https://arxiv.org/abs/2006.14171. CONFIRMED (abstract).

**C. Wargames and doctrine methods**
- [C1] DARPA Gamebreaker program page: https://www.darpa.mil/research/programs/gamebreaker. CONFIRMED.
- [C2] DARPA news, Gamebreaker teams (2020): https://www.darpa.mil/news/2020/gamebreaker-ai. CONFIRMED.
- [C3] DARPA SCEPTER: https://www.darpa.mil/research/programs/scepter-strategic-chaos. CONFIRMED.
- [C4] DARPA AlphaDogfight trials: https://www.darpa.mil/news/2020/alphadogfight-trial. CONFIRMED.
- [C5] "Modeling Strong and Human-Like Gameplay with KL-Regularized Search" (piKL): https://arxiv.org/abs/2112.07544. Also https://arxiv.org/abs/2210.05492. CONFIRMED (abstracts).
- [C6] RAND RR-A1722-4, *Understanding the Limits of AI for Warfighters, Vol. 4: Wargames* (2024): https://www.rand.org/pubs/research_reports/RRA1722-4.html. CONFIRMED.
- [C7] Hierarchical RL for combat simulation: https://arxiv.org/abs/2402.06694, https://arxiv.org/abs/2402.06075. CONFIRMED (abstracts).
- [C8] Dissertation on hierarchical RL in combat simulation: https://arxiv.org/abs/2408.13333. CONFIRMED (abstract).
- [C9] RL in Command: Modern Operations, *IEEE Access* 12 (2024), DOI 10.1109/ACCESS.2024.3406148: https://ieeexplore.ieee.org/document/10540085/. `[UNVERIFIED]`.
- [C10] AlphaZero-style hex wargame agent: https://arxiv.org/abs/2502.13918. CONFIRMED (abstract).
- [C11] Johns Hopkins APL, generative wargaming (2025): https://www.jhuapl.edu/news/news-releases/250303-generative-wargaming. CONFIRMED.
- [C12] CASIA 庙算·智胜 opening: https://hub.baai.ac.cn/view/3522. Portal: http://wargame.ia.ac.cn/main. CONFIRMED.
- [C13] 兵棋 AI review, 自动化学报 49(5), 2023, DOI 10.16383/j.aas.c210547: https://www.aas.net.cn/cn/article/doi/10.16383/j.aas.c210547. CONFIRMED (abstract).
- [C14] "Large Scale Deep Reinforcement Learning in War-games", IEEE BIBM 2020: https://ieeexplore.ieee.org/abstract/document/9313387. `[UNVERIFIED]`.
- [C15] 先知·兵圣 competition reports: https://www.sohu.com/a/251833597_358040, http://www.fyjs.casic.cn/n7583179/c10955314/content.html. SECONDARY `[verify]`.
- [C16] Ng, Harada and Russell, "Policy invariance under reward transformations" (1999): https://people.eecs.berkeley.edu/~russell/papers/icml99-shaping.pdf. CONFIRMED.
- [C17] Constrained Policy Optimization: https://arxiv.org/abs/1705.10528. CONFIRMED (abstract).
- [C18] Plan-Seq-Learn: https://arxiv.org/abs/2405.01534. CONFIRMED (abstract).
- [C19] Eureka: https://arxiv.org/abs/2310.12931. CONFIRMED.
- [C20] ELLM: https://arxiv.org/abs/2302.06692. CONFIRMED.
- [C21] "JEV-Star: Fast, Low-Cost StarCraft II Control with Language-Model Planning": https://arxiv.org/abs/2609.27331. CONFIRMED (abstract).
- [C22] LLM4Teach: https://arxiv.org/abs/2311.13373. CONFIRMED (abstract).
- [C23] LLM-to-RL distillation for cyber defence: https://arxiv.org/abs/2607.28826. CONFIRMED (abstract).

**D. "JEV" and JEPA**
- [D1] TypeSafe AI: https://typesafe.ai/. CONFIRMED.
- [D2] TypeSafe docs, introduction: https://docs.typesafe.ai/introduction. CONFIRMED.
- [D3] Wikipedia, "Jev (AI model)": https://en.wikipedia.org/wiki/Jev_(AI_model). SECONDARY `[verify]`.
- [D4] "Can Jev be Your Q or Policy in Reinforcement Learning?": https://arxiv.org/abs/2610.11692. CONFIRMED (abstract).
- [D5] I-JEPA: https://arxiv.org/abs/2301.08243. CONFIRMED.
- [D6] V-JEPA 2: https://arxiv.org/abs/2506.09985. Also https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/. CONFIRMED.
