# Jarvis Trials: Technical Setup and Method

This note documents how Jarvis plugs into ZeroDay's real campaign engine, what information it receives and returns each morning, how capacity and backend identity are enforced, and how the M65/M66 trials were verified and recovered.

## 1. Runtime and Pre-Existing Jarvis Roles

- **Container and endpoint**: Jarvis is a local, weak, OpenAI-compatible vLLM server running in podman container `jarvis` at `http://127.0.0.1:8088`, sharing the host GPU with an OCR container (`~/.claude/skills/agent-jarvis/SKILL.md`, `~/.claude/agent-roster.md`).
- **Prior tooling roles vs. player role**: ZeroDay already used Jarvis for development workflows—read-only scouting (`tools/workflows/scouting/scout_runs.py` via `pi`, which allows file reads) and mutation fault writing (`tools/workflows/test_evidence/prove_changed_tests.py::ask_jarvis`, which silently resends empty responses). Milestone 65 (`tools/workflows/llm_match/`) intentionally built a **separate, tool-free, stateless** HTTP player so Jarvis cannot read repo files, see hidden state, retain cross-turn history, or silently retry empty replies (`tools/workflows/llm_match/jarvis_access.py`, `jarvis_seat.py`).

## 2. Plugging Into the Real Turn Loop and Orders API

ZeroDay runs a 31-day campaign (`data/scenarios/golden_inputs.json`), 15 phases per day (`design/overview.md`), through `core_engine/day_loop/turn_loop.py::run_campaign`:

1. **Morning view isolation**: At the start of each day, `turn_loop.run_campaign` calls `seat_view(...)` (`core_engine/day_loop/seat_view.py`) separately for `Controller.PLA` and `Controller.ROC`. Each `SeatView` is a filtered copy of the morning snapshot:
   - PLA sees its own counters whole, the 14 beaches/ports (site holding only when ROC holds them), ROC counters on day 1 (except minefields) or those found by ISR yesterday, `yesterday_fire` (air, attack helicopter, rocket), and `InvasionView` (`sailing_queue`, `drop_rows`, `drop_start_day`, `out_of_reach_theatre_ids`).
   - ROC sees its own counters whole (with `found_today` hidden), live PLA battalions afloat or ashore, and crossing/offloading amphibious groups with non-lost hulls; `invasion` is `None` and `yesterday_fire` is empty.
2. **Seat boundary (`Seat.plan`)**: `run_campaign` calls `pla.plan(view_of(Controller.PLA))` then `roc.plan(view_of(Controller.ROC))` serially (`turn_loop.py:140-141`).
   - Shared scripted seats live in `SEATS_BY_NAME` (`core_engine/day_loop/seats.py`). Live Jarvis players are instantiated per match in `tools/workflows/llm_match/match.py::player` (`pla-jarvis`, `roc-jarvis`) and wrapped in `TimedSeat` (`planning_log.py`), leaving `SEATS_BY_NAME` and golden sweep inputs untouched.
3. **Engine dawn check**: After both seats return `ControllerOrders`, `run_campaign` independently runs `order_faults(view, orders)` on both lists before executing any of the 15 phases.

## 3. Morning Request, Contract, and Reply Validation (`JarvisSeat`)

Implemented in `tools/workflows/llm_match/jarvis_seat.py`, `morning_view.py`, and `order_contract.py` (PR `#1273`):

- **System message (fixed, versioned contract)**:
  - Header: `SHA-256 <CONTRACT_VERSION>\n<CONTRACT>` (`CONTRACT_VERSION = df02620c4b0c6840d6b55330436a16011807116e4b9b5cd3b0aa1111b4b487e7` in M65/M66 `run.json`).
  - `CONTRACT` is compact JSON derived directly from the `Order` union in `core_engine/orders.py` (`_shape()`), stating reply rules, public order constraints (`design/orders.md`, `PERCENT_MAX = 100`), and the 10 allowed order tags with side restrictions and field schemas:
    - Either side: `march`
    - PLA only: `queue_move`, `drop_objective`, `hold_drop`, `air_basing`, `air_missions`, `missile_reserve`, `ground_fire_shares`
    - ROC only: `sam_radars`, `anti_ship_share`
- **User message (filtered `morning_view`)**:
  - Deterministic, sorted projection of `SeatView` containing only explicitly selected fields: `day`, `side`, `theatre_ids`, `hexes` (`hex_id`, `theatre_id`, `main_island`, plus `airborne_drop`/`air_assault_drop` booleans for PLA), and `counters` (`id`, `controller`, `kind`, `position`).
  - For PLA only, adds `sailing_queue`, `sea_destination_ids`, `drop_start_day`, `drop_head_id`, `drop_rows`, and eligible `munition_ids` computed via shared eligibility helpers in `core_engine/day_loop/order_faults.py`.
  - Omits internal indexes, change logs, hidden units, seed, previous turns, tools, and opponent messages.
- **Strict decoding and one-correction policy**:
  - Every request uses `model="jarvis"`, `temperature=0.2`, `max_tokens=32768`, no tools, no multi-turn history.
  - Answer content is parsed strictly (`_unique_fields` rejects duplicate keys; rejects floats and non-finite numbers; `core_engine/saved_record/codec.py::decode` validates `ControllerOrders` with non-string tags rejected before lookup; `order_faults(view, orders)` validates legality against the same `SeatView`).
  - **At most 2 attempts per side per morning**: if attempt 1 completes normally but fails decoding or `order_faults`, `JarvisSeat` resends the identical morning request with a second user message `{"validation_errors": errors}` asking for a complete replacement JSON array. Errors are never sent to the opponent or carried to the next day. A second invalid reply raises `InvalidOrdersError` and halts the match before resolving the day.

## 4. Capacity, Identity, and Context Checks (`JarvisAccess`)

Implemented in `tools/workflows/llm_match/jarvis_access.py` and `tools/workflows/agent_runs/model_slots.py` (PR `#1274`):

1. **Slot locking**: Acquires one of four exclusive `fcntl.flock` locks (`$XDG_RUNTIME_DIR/revue/jarvis.0.lock`..`jarvis.3.lock`, 1,200 s queue timeout) before probing and holds it until the HTTP connection closes. (Whether the vLLM server's internal `max_num_seqs` equals 4 is `[UNVERIFIED]` per `agent-jarvis/SKILL.md`.)
2. **Backend probe and pinning**: Queries `GET /v1/models` (10 s timeout), requires exactly one `id == "jarvis"` slot with a non-empty `served` `.root` and positive integer `max_model_len`, and pins the first observed `.root` for the entire match (refusing any mid-match model swap). In M65/M66, the pinned served root was `/models/Qwen3.8-Flash-Next-NVFP4` with `max_model_len = 262144`.
3. **Token budget preflight**: Posts the chat messages to `POST /tokenize` (`add_generation_prompt=True`) and verifies `prompt_tokens + 32768 <= max_model_len` before sending `/v1/chat/completions`. Peak prompt usage in the 62 scripted golden mornings was `22,286` tokens (PR `#1273`; verified `22,286` on day 1 PLA in M65 `01-pla.json`).
4. **Completion check**: Requires `response_model == "jarvis"`, `finish_reason == "stop"`, and non-whitespace `content`. Empty or length-truncated (`finish_reason == "length"`) outputs raise `CallError` without retrying in base `llm_match`.

## 5. Provenance, Private Logging, and Offline Replay (`match.py`, `planning_log.py`)

Implemented in `tools/workflows/llm_match/match.py` and `planning_log.py` (PR `#1275`):

- **CLI**: `uv run python -m tools.workflows.llm_match play --scenario ... --seed ... --pla-seat ... --roc-seat ... --out DIR` and `replay DIR`.
- **Private directory outside Git**: Stores `run.json` (git SHA, cwd, scenario, seed, seat names, horizon, SHA-256 of all 50 input files, `prompt_version`, model settings), per-turn `DD-side.json` files (attempt requests, responses, metadata, validation errors, monotonic wall seconds), `record.json` on completion, or `failure.json` on stop.
- **Provenance and replay**: Both `play` and `replay` verify a clean Git checkout matching `run.git_sha == header.git_sha`, matching `cwd`, and matching SHA-256 hashes for all 50 scenario inputs. `replay` re-runs `turn_loop.run_campaign` with `ReplaySeat` (zero model calls) and checks full `Record` equality including `header`.

## 6. M66 Study Execution and Operational Adaptations

In Milestone 66 (`#1277`, `/var/home/qyfs/zeroday-reviews/66/`):
- **Pinned revisions**: All 15 games ran at `6a964873` (`engine_version` `1.113.0`); order-activity analysis ran at `a6b360a5` (`record_readers/order_activity.py`, PR `#1278`), which partitions daily accepted orders into `first`, `yesterday`, and `returning` plus `tags`.
- **Length-cutoff recovery wrapper (`recover.py`)**: Base `llm_match` halts on `finish_reason == "length"`. After two length cutoffs in early M66 runs (`03` excluded, `04` day 25 ROC), USER authorized `recover.py` to grant **one extra generation on the identical request** after a confirmed length cutoff (still never passing partial output to validation; a second cutoff on the same request pauses play). Prefix turns were replayed deterministically and byte-checked against prior requests.
- **Concurrent repeats & streaming pilot**: Slots `13`–`15` overlapped in wall time (each using 1 slot at a time via `parallel.py`). Slot `15` used an external streaming wrapper (`~/zeroday-reviews/66/stream/stream_play.py`) adding only `stream=true` on the wire to record `reasoning` text to owner-only files (`traces/DD-SIDE-ATTEMPT-DRAW.txt`), returning the assembled final answer to the unchanged `JarvisSeat`.
