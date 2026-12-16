# Chapter 4 Outline: AI as Architect — Building ZeroDay

**Core thesis**: Building a complex, scientifically defensible wargame with AI coding agents fails if you treat agents as autonomous programmers writing into an unguarded repo. ZeroDay succeeds over 55 active days (640 commits, 596 PRs, 66 milestones) because the human author shifts from *writing Python* to *designing an institutional architecture*—one where every rule has one home, every agent role is isolated by tier and model family, and an uncompromising automated gate makes it mechanically impossible for agents to hallucinate, drift, or grade their own homework.

---

## Section 1: The Problem of AI-Built Simulations
- **Why simulations are hostile to naive "vibe coding"**: A 15-phase operational campaign model (PLA invasion of Taiwan over a 31-day horizon) has tightly coupled state, subtle conservation invariants, and stochastic dependencies where a single silent default or RNG stream shift invalidates every downstream result.
- **Lessons imported in blood (`HexCombat`)**: ZeroDay begins on `2026-09-24` (`acd2f748`) by refusing to port legacy code or unverified habits. Only explicit failure modes earn rules: odd-r vs. axial hex math (23/308 neighbors matched), substring enum matches, RNG stream displacement (`+9` phantom effect), bolted-on audit viewers (32 retroactive issues), and sealift budget livelocks.
- **The architectural shift**: The human (`USER`) acts as game designer, final adjudicator, and release authority (`CLAUDE.md`), while AI agents act as planners, implementers, scouts, fault writers, and adversarial reviewers.

## Section 2: One Home Per Fact — Legibility as an Agent Constraint
- **Why legibility is functional, not aesthetic**: A fresh agent starts with no memory of past PRs. ZeroDay's codebase philosophy (`CLAUDE.md`, `design/layout.md`) asks: *Can a fresh agent predict where a new fact, rule, receipt row, or figure goes—and would the gate catch it if placed elsewhere?*
- **Separating State, Scenario, Rules, and Records**: The 15-phase turn loop (`design/overview.md`), `GameState` vs. `Scenario`, `Counter` / `CounterMember` / `EquipmentHolding` custody (`design/counters.md`), and typed phase reports designed *with* each phase rather than bolted on later.
- **Anti-history and single-source documentation**: Why ZeroDay bans history, dates, PR numbers, and retired vocabulary from code comments and phase docs (`check_comments.py`, `check_markdown.py`, `retired_names.py`), and generates contract tables directly from Python (`#821`, `design/phase_seams.md`).

## Section 3: Division of Labor Across Models and Tiers
- **Tiered, tool-agnostic skills**: Why `CLAUDE.md` and `.claude/skills/` name roles by tier (*strong* vs. *weak*) and pass briefs as files by path (`#582`, `~/.claude/agent-roster.md`), enabling `Claude`, `OpenAI/Codex` (`gpt-6.1-sol`, `gpt-6.3-astra`), `Grok` (`grok-4.7`), `agy-neon`, and local/weak models (`Jarvis`, `Luna`, `opencode`) to work from identical contracts.
- **The four operational roles**:
  1. *The Orchestrator*: Writes no code; manages stacked PRs, checkpoints (`execution-status.md`), gates, and review synthesis (`.claude/skills/milestone-execution/SKILL.md`).
  2. *Strong Owners*: One strong agent per issue in an isolated worktree (`../ZeroDay-wt/`), retired after reporting so fixes start fresh without context rot (`#1217`).
  3. *Weak Scouts*: Read-only `explore` and `lens` reconnaissance (`tools/workflows/scouting`), quote-checked against pinned git SHAs so scouts cannot hallucinate file lines (`#916`, `#917`, `#1262`).
  4. *Cross-Family Review Panels*: Requiring at least one strong reviewer from a *different model family* than the author (`.claude/skills/milestone-review/SKILL.md`) so shared blind spots do not pass unseen.

## Section 4: The Lifecycle of a Milestone and a Change
- **Three change classes**: Separating *Unlabeled*, *Architectural*, and *Behavioral* PRs before code is written (`CLAUDE.md`).
- **From talk-through to closing sweep**:
  1. *Milestone Planning*: `explore` scouting, one-unit-per-turn human talk-through, explicit domain/cap/proof registries, and two-round panel plan review.
  2. *Stacked Execution*: Pipelining dependent PRs in sibling worktrees, `git rebase --onto` + `range-diff` restacking, and enforcing "Necessity of additions" (`milestone-review/SKILL.md`) and bounded 60-minute simplification experiments (`experiment.md`).
  3. *Blind Changed-Test Proof*: Replacing self-grading tests (where a fault writer who read the tests saw 46 of 47 faults caught on `M3f`) with `prove_changed_tests` (`#200`)—AST-diffed test selection, blind faults from `Jarvis`/`Luna`, and `Red-proof:` trailers for missed faults.
  4. *Closing Audit & Outcome Sweeps*: The 64-seed `phase-contract` audit and the multi-hour, 23,360-campaign outcome sweep (`#1184`, `design/sweeps.md`).

## Section 5: The Gate and the Golden Measurement Window
- **Why `GATE GREEN` is a cryptographic, not social, verdict**: `bash tools/gate.sh` verifies a clean tree before and after execution, locks `uv`, logs live to `.gate/events.log`, and runs 11 checks concurrently—never trusting exit codes or agent claims (`CLAUDE.md`, `#552`, `#557`).
- **Mechanical enforcement of architecture**: How `mypy --strict`, `check_naming.py`, `check_comments.py`, `check_markdown.py`, `check_presentations.py`, and the traced `phase-contract` check (`#1105`) turn architectural rules into build failures.
- **Breaking validators on purpose**: ZeroDay's rule that no new check lands without failing once (`GATE RED`) on a deliberate fault (`#454`, `#1249`).
- **The digest-pinned Golden Record**: Moving from 12 MB JSON diffs in git to a canonical sorted-key SHA-256 manifest (`#230`, `tools/gate/golden/manifest.json`), where any moved simulation outcome flips `approval` to `pending` until `USER` inspects the figures and approves.

## Section 6: Friction, Failures, and Evolution Over 55 Days
- **The cost of building the workshop while flying**: How ZeroDay's commit history divides between domain milestones (M0–M17b) and process/tooling milestones (M3b–M3n, M36, M43, M51–M59, M64).
- **War stories from `.gate/` and git**: The 45-minute hidden HTML-diff/fork-pool stall (`#555`), `VIRTUAL_ENV` and `-qq` breaking `pytest-output` (`#349`, `#1142`), `rstrip()` corrupting follow-up patches (`#349`), and silent missing write channels in `phase-contract` (`#1105`).
- **Transition to Chapter 5 (*AI as Player*)**: By `2026-12-14`, with M17 outcome sweeps and M17b Commanders closed, the architecture is complete and verified—opening M65 (*LLM commanders*) and M66 (*LLM and scripted play compared*).
