# ZeroDay Project Timeline

Across 55 active days between **2026-09-24** and **2026-12-14**, ZeroDay (`/var/home/qyfs/Projects/ZeroDay`) accumulates **640 commits** on `main`, **596 pull requests** (566 merged, 29 closed, 1 open), **604 issues** (592 closed, 12 open), and **66 GitHub milestones** (54 closed, 12 open as of 2026-12-15). The repository comprises **764 tracked Python files** (241 in `core_engine/`, 383 in `tests/`, 62 in `tools/`), **100 tracked Markdown files** (`tools/gate/markdown_allowed.json`), and **13 dedicated phase design chapters** (`design/01-isr.md`–`13-mobilization.md`, with Phases 14–15 in `design/overview.md`). In general terms, most commits carry Claude Code trailers, while later implementation owners and cross-family review seats spread across `pi`, `codex`, and `agy` (with local `Jarvis` handling scouting and blind fault generation; see [orchestration](orchestration.md)).

## Summary Counts

| Metric | Count | Notes / Source |
|---|---|---|
| Active span | 55 days | `2026-09-24` to `2026-12-14` (`git log`) |
| Commits on `main` | 640 | 2026-09: 142 · 2026-10: 287 · 2026-11: 152 · 2026-12: 59 |
| Pull requests | 596 | 566 merged, 29 closed, 1 open (`gh pr list`) |
| Issues | 604 | 592 closed, 12 open (`gh issue list`) |
| Milestones | 66 | 54 closed, 12 open (`gh api repos/{owner}/{repo}/milestones`) |
| Tracked Python files | 764 | 241 `core_engine/`, 383 `tests/`, 62 `tools/` (`git ls-files`) |
| Tracked Markdown files | 100 | Governed by `tools/gate/markdown_allowed.json` |
| Test suite size | 6,484 passed, 2 skipped | Observed in PR `#1184` (`a9cbc6b0`, `2026-12-07`) |

## Chronological Phases of Construction

### Phase 1: Founding, Workshop, and Walking Skeleton (`2026-09-24` – `2026-09-30`)

ZeroDay opens on **2026-09-24** with **53 commits in a single day**, the busiest day in the repository's history (`git log`):

- **Founding & initial rulings (`2026-09-24`)**: Commit `acd2f748` establishes `PLAN.md`, `docs/lessons.md` (carrying distilled lessons from the predecessor project `HexCombat`), `docs/phases.md`, and `docs/rulings.md`. After two plan-review rounds (`80542041`, `19412d42`) and explicit rulings on Python 3.12, data preservation, Python-drawn figures, fires-first turn order, and a 31-day campaign horizon (`70e3b86e`), both **M0 Workshop** (gate, templates, layout) and **M1 Walking skeleton** (15 idle stub phases, conservation validator, 31-day turn loop) close on `2026-09-24`.
- **First real phases & structural refactoring (`2026-09-26` – `2026-09-30`)**: **M2 ISR** and **M3 Air combat** close on `2026-09-28`. Immediately following M3, a rapid series of architectural cleanups (**M3b–M3g**, closed `2026-09-28` to `2026-10-01`) refactors the core data model around `Counter`, `CounterMember`, and `EquipmentHolding`, enforces `initial_controller` vs. `current_controller` (`#121`), introduces the golden campaign check in the gate (`#164`, `2026-09-29`), and automates blind mutation testing via `prove_changed_tests` (`#200`, `2026-09-29`).

### Phase 2: Core Campaign Engine & Structural Guardrails (`2026-10-01` – `2026-10-26`)

October is the heaviest development month (**287 commits**):

- **Data model & digest-pinned golden (`2026-10-01` – `2026-10-03`)**: Milestones **M3h–M3n** standardize the Order of Battle, split `Board` into `GameState` and `Scenario` (`#301`), keep the 12 MB golden record out of git by pinning its canonical JSON digest in `manifest.json` (`#230`, `2026-10-01`), and establish phase seams and write permissions (**M3n**, closed `2026-10-03`).
- **Sea, landing, and combat phases (`2026-10-04` – `2026-10-26`)**:
  - **M4 Bombardment** (`2026-10-05`) and **M4a** (`2026-10-05`)
  - **M5 Sealift** (`2026-10-06`)
  - **M9 Landing** (`2026-10-07`) and **M8 / M8a / M8b Landing points, Ports, Air Bridges** (`2026-10-10` – `2026-10-13`)
  - **M10 Fleet return** (`2026-10-13`)
  - **M14 Supply** (`2026-10-15`), **M12 Movement** (`2026-10-16`), **M13 / M13c Ground combat** (`2026-10-21`)
  - **M11 / M11c Air insertion** (`2026-10-26`)
- **Meta-engineering milestones alongside gameplay (`2026-10-06` – `2026-10-17`)**: Rather than deferring tooling debt, `USER` and the agents interleave process milestones: unifying Python and Markdown retired-name checks (`#387`, `2026-10-06`), **M36 Structural review guardrails** & **M37 Contract-derived phase chapters and presentations** (`2026-10-09`–`2026-10-10`), **M43 Faster, diagnosable gate** (`2026-10-14`–`2026-10-15`, introducing `.gate/` logs, `faulthandler_timeout`, `once_per_run`, and `--quick`), and tier-based agent skills (`#582`, `2026-10-15`, linking `AGENTS.md -> CLAUDE.md` so OpenAI/Codex and Claude share identical briefs).

### Phase 3: Contract Audits, Layout Consolidation, and Full 15-Phase Engine (`2026-10-26` – `2026-11-24`)

November (**152 commits**) focuses on closing the remaining phases and mechanically verifying architecture:

- **Contract-driven docs and rules (`2026-10-26` – `2026-10-31`)**: **M51 Shared rules live in their authoring phase** and **M52 Contract tables from code** (`#821`, `2026-10-31`) generate chapter `Current state` and `Carries over` tables directly from Python `PhaseContract` declarations.
- **Anti-ship fire & Crossing losses (`2026-11-03` – `2026-11-14`)**: **M6 Anti-ship fire** (`2026-11-03`), **M7 Crossing losses** (`2026-11-09`), and **M7b Crossing loss refinements** (`2026-11-14`).
- **Process & layout hardening (`2026-11-08` – `2026-11-24`)**:
  - **M54 Local scouts** (`#916`, `#917`, `2026-11-08`–`2026-11-10`) introduces `explore` and `lens` scouting.
  - **M56/M57 Process slimming** (`2026-11-10`–`2026-11-11`) makes owner briefs self-contained and moves the full gate verdict check to the orchestrator (`#940`).
  - **M58 Predictable repo layout** (`51` closed issues, `2026-11-14`–`2026-11-18`) reorganizes modules into `core_engine/`, `record_readers/`, `viewer/`, `tools/gate/`, and `tools/workflows/` under `design/layout.md`.
  - **M59 Lean review tooling** (`30` closed issues, `2026-11-17`–`2026-11-20`) routes every review seat through `dispatch` (`#1053`), slims `CLAUDE.md` to 79 lines (`#1071`), and adds structured decision tables to PRs (`#1048`).
  - **M53 Phase contract audit** (`34` closed issues, `2026-11-03`–`2026-11-24`) instruments campaign execution and adds `phase-contract` to `tools/gate.sh` (`#1105`, `2026-11-23`).
- **All 15 phases live (`2026-11-24`)**: **M15 Mobilization** and **M16 Reference campaign** both close on `2026-11-24`, alongside `#1122` removing the last stub-phase code.

### Phase 4: Outcome Sweeps, Commanders, and Transition to AI Play (`2026-12-04` – `2026-12-15`)

December (**59 commits** through `2026-12-14`) shifts from engine construction to sensitivity sweeps and player interfaces:

- **M17 Outcome sweeps (closed `2026-12-07`)**: `39` closed issues build the paired-seed sweep runner (`tools/workflows/sweeps/`). The closing sweep (`#1184`, `a9cbc6b0`) runs **34 cases across 584 configurations and 40 seeds (23,360 campaigns)** on commit `e878e174` (engine `1.111.0`) and publishes `game_records/sweeps/presentation.html`.
- **M17b Commanders (closed `2026-12-14`)**: `51` closed issues (`2026-12-04`–`2026-12-14`) replace random/stub orders with a unified dawn-checked `orders` API, `SeatView`, campaign replay (`#1214`), named invasion plans (`#1215`), and scripted commander seats (`#1232`–`#1242`), ending with closing fixes (`#1249`, `2026-12-13`, engine `1.113.0`).
- **M64 Review and closing tooling repairs (closed `2026-12-14`)**: `14` closed issues integrate `astra` and `grok` as strong review seats (`#1264`), enable whole-panel `agy-neon` dispatch (`#1265`), and refine scouting citations (`#1262`).
- **Next milestones open (`2026-12-14` – `2026-12-15`)**: **M65 LLM commanders** (created `2026-12-14`, 6 open issues) and **M66 LLM and scripted play compared** (created `2026-12-15`, 2 open issues) transition the project from Chapter 4 (*AI as architect*) to Chapter 5 (*AI as player*).
