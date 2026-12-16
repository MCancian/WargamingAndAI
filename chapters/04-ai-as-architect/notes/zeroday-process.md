# ZeroDay Development Process

ZeroDay (`/var/home/qyfs/Projects/ZeroDay`) is a turn-based simulation of a PLA invasion of Taiwan written in Python 3.12 (`CLAUDE.md`, `design/overview.md`). Its development process separates human design authority from agent execution, and separates authoring, verification, and review across independent AI models and automated checks. Every rule in the process lives in one canonical file rather than being repeated across instructions (`CLAUDE.md`, `design/layout.md`).

## 1. Human vs. Agent Authority

`USER` (the human author) retains authority over game rules, scope, documentation word caps, outcome changes, and merges (`CLAUDE.md`, `.claude/skills/milestone-planning/SKILL.md`):

- **Game design and parameters**: Design questions are framed in domain terms—ships, troops, and turns—never as accumulators or data structures (`CLAUDE.md`). Missing values or domains are logged as open questions for `USER` rather than filled by agent defaults (`.claude/skills/milestone-planning/SKILL.md`).
- **Merging and approval**: Agents open draft PRs; `USER` merges every PR (`CLAUDE.md`, `.claude/skills/milestone-execution/SKILL.md`). `USER` also holds exclusive authority to raise Markdown word caps (`tools/gate/markdown_allowed.json`) and to set `approval` to `approved` in `tools/gate/golden/manifest.json` (`CLAUDE.md`).
- **One question at a time**: Independent decisions go to `USER` one at a time, with at most four choices, a one-line consequence each, and a recommendation framed in codebase philosophy when asked (`CLAUDE.md`).
- **Issue discipline**: Agents never comment on GitHub issues; questions for `USER` go in the issue body under `Open questions for USER` (`CLAUDE.md`, `.claude/skills/milestone-execution/process-feedback.md`).

## 2. Change Classes

Every PR declares one change class chosen by intent before code is written (`CLAUDE.md`):

| Class | Label | Scope | What Review Reads |
|---|---|---|---|
| **Unlabeled** | none | Tooling, docs, tests, refactors that move no outcome | The diff |
| **Architectural** | none | Changes the shape of state, orders, phase reports, the record, or the draw API | The diff against the design chapters and `design/overview.md` |
| **Behavioral** | `behavioral` | Changes that may move a simulation outcome | The figures moved and why, beside the diff |

An unrelated fix to a doc or skill already touched by a PR is folded into that PR and noted in its body (`CLAUDE.md`).

## 3. Named Agents, Tiers, and Model Diversity

Agent profiles live outside the repository in `~/.claude/agent-roster.md` (referenced by `CLAUDE.md`), with CLI invocation instructions in `~/.claude/skills/agent-<cli>/SKILL.md`. Skills refer to roles by capability tier—**strong** or **weak**—rather than model names or CLI-specific tools, and pass briefs as files by path so any CLI backend (`claude`, `pi`, `codex`, `agy`) reads identical instructions (`CLAUDE.md`, `.agents/AGENTS.md` symlinked to `CLAUDE.md`).

- **Strong tier**: `OpenAI` (`gpt-6.1-sol`), `Astra` / `Astra (Codex)` (`gpt-6.3-astra`), `Grok` (`grok-4.7`), `agy-neon` (`gemini-4-neon-high`), `Claude API` (`claude-opus-5-5` via `agent-pi`), `Claude Code Opus` (`claude-opus-5-5` via `agent-claude`), and `Copilot subagents` (`kimi-k3`).
- **Weak tier**: `Luna` (`gpt-6-luna`), `Jarvis` (local container), `agy-flash` (`gemini-4-hydrogen-high`), `opencode` (`deepseek-v4.1-flash`, sharing one machine-wide slot with `GLM` / `glm-5.3`), `Claude Code Sonnet`, and `Claude Code Haiku`.

Key role assignments:

1. **Orchestrator**: Coordinates milestone planning, execution, testing, and closing without writing code (`milestone-execution/SKILL.md`). It launches scouts, briefs owners and reviewers, verifies gates, adjudicates findings, and maintains the single checkpoint table in `execution-status.md` (`~/zeroday-reviews/<milestone>/`).
2. **PR Owner (Strong)**: Assigned per issue using the roster's milestone execution default (`Claude API` via `agent-pi`, unless overridden). Each owner works in an isolated sibling worktree (`../ZeroDay-wt/<milestone>-<issue>`). Once an owner reports, it is retired; any fix round goes to a fresh owner on the same roster row and route with a standalone fix brief rather than resuming the old session (`~/.claude/agent-roster.md`, `.claude/skills/milestone-execution/SKILL.md`, `.claude/skills/milestone-execution/runtime.md`).
3. **Review Panel (Cross-Family Strong + Optional Weak)**: `.claude/skills/milestone-review/SKILL.md` requires at least one strong reviewer from a different model family than the author (planner, PR owner, or milestone owners) so author and reviewer do not share blind spots. Weak seats are optional (default on for plans and closing, off for PRs). `Jarvis` is excluded from panel seats and instead serves as the default blind fault writer in changed-test proof (`tools/workflows/test_evidence/README.md`).
4. **Scouts (Weak)**: Four read-only scouts run through `tools/workflows/scouting` (`Jarvis` with `Luna` fallback) in two modes: `explore` (before planning or owner briefing) and `lens` (before PR or closing review) (`.claude/skills/scouting/SKILL.md`, `tools/workflows/scouting/README.md`).

## 4. The Milestone Lifecycle

Major work is organized into GitHub milestones whose descriptions serve as specs (`.claude/skills/milestone-planning/SKILL.md`):

1. **Planning (`.claude/skills/milestone-planning/SKILL.md`)**:
   - **Explore**: Runs `scouting` in `explore` mode at the pinned base SHA to gather quote-checked answers to placement, reuse, vocabulary, and impact questions.
   - **Talk it through**: One planner walks the milestone or phase chapter through with `USER`, one unit per turn, recording each decision directly into the milestone/chapter alongside an implementation index, Markdown cap authority, catalogued values/domains, verified proof harnesses, and per-section proof obligations.
   - **Plan review & issues**: Runs `tools/workflows/milestone_review` in `plan` mode across the panel, conducts a mandatory second round with a fresh instance of the same strong model, revises the plan with `USER`, and then cuts one GitHub issue per plan section.
2. **Execution (`.claude/skills/milestone-execution/SKILL.md`)**:
   - Issues are implemented as **stacked PRs**, each branching from the one below it so an upper owner starts as soon as the lower PR's tip is gated green, without waiting for lower reviews to finish.
   - For each issue: run `explore` scouting, brief a strong owner via `owner-brief.md`, read the owner's `owner-report.md` and `.gate/events.log`, run `lens` scouting on `BASE..TIP`, dispatch reviewers into detached `TIP` worktrees, verify every claimed finding by running it, send accepted fixes to a fresh owner (or accept a reviewer's own gated draft fix PR against the owner's branch), and run a second review round if source code changed.
   - When lower fixes land, upper PRs restack via `git rebase --onto` and verify patches with `git range-diff`, re-gating any changed tree.
3. **Testing / Changed-Test Proof (`.claude/skills/milestone-testing/SKILL.md`, `tools/workflows/test_evidence/README.md`)**:
   - After planned PRs merge, the orchestrator runs `tools/workflows/test_evidence/prove_changed_tests` across `BASE..TIP` without model orchestration overhead.
   - The tool identifies added or modified test functions by AST (ignoring moves/comments) and asks a **blind fault writer** (`Jarvis` or `Luna` in an isolated environment with no shell tools and no access to tests) to write 1 to 6 faults per changed implementation module (1 per 25 changed lines) using only the milestone description and module source/diff.
   - Each fault runs against the changed tests; faults missed by changed tests are rerun against the golden check and full test suite. Any fault missed by everything is compiled unread by the orchestrator into a single `follow-up.md` GitHub issue.
   - One strong owner resolves the follow-up PR by either proving a test catches each fault using `tools/workflows/test_evidence/red_proof.sh` (appending a `Red-proof:` trailer verified by `check_pr_proof`) or documenting why the fault is equivalent or unreachable in built phases.
4. **Closing (`.claude/skills/milestone-closing/SKILL.md`)**:
   - **Closing review**: Gathers landed PR review decisions (`tools/workflows/milestone_review/review_decisions.py`), runs `lens` scouting with `--window milestone`, and runs `milestone_review` in `closing` mode alongside a **phase contract audit** (`tools/workflows/phase_contract_audit/run`) over 64 seeds (with traced seeds) checking that runtime field reads and writes match `design/phase_seams.md`. Accepted findings land in one closing-fix issue and PR whose own review acts as the second round.
   - **Close**: In a fresh clone at the measured `TIP` commit, the orchestrator verifies a zero-mismatch phase contract audit, `GATE GREEN` from `bash tools/gate.sh`, `approved` status on `tools/gate/golden/manifest.json`, and then launches the full multi-seed **outcome sweep** (`tools/workflows/sweeps/README.md`), publishing its results JSON and generated `presentation.html` before closing the milestone.

## 5. Briefs, Templates, and External Evidence

Every review and execution artifact lives outside the repository in `~/zeroday-reviews/<milestone>/` so scratch logs never pollute git (`CLAUDE.md`, `.claude/skills/milestone-execution/SKILL.md`).

- **Self-contained, non-duplicative briefs**: Owner briefs (`.claude/skills/milestone-execution/SKILL.md`) hold only issue numbers, roster/route assignments, worktree/branch/base coordinates, quoted plan rows, and reporting paths; rules live in `CLAUDE.md`, scope/proof in the GitHub issue, and launch syntax in `~/.claude/skills/agent-<cli>/SKILL.md`.
- **Canonical review header**: All review seats share `.claude/skills/milestone-review/templates/review-header.md`, which caps tool calls and reply rows, forces line-range reads, enforces a 5-column findings table (`claim`, `where`, `failure scenario`, `proposed change`, `confidence`), and specifies five architectural concerns: `[names]`, `[structure]`, `[tokens]`, `[simplicity]`, and `[fails]`.
- **Necessity of additions & bounded experiments**: Every review packet embeds the "Necessity of additions" test (`.claude/skills/milestone-review/SKILL.md`), requiring any new mutable field to exhibit a reachable state where existing facts stay identical while the new value differs. Disputed simplifications are settled with a time-boxed (60-minute, <=3 window) **bounded simplification experiment** (`.claude/skills/milestone-review/experiment.md`) comparing full records via `tools/gate/golden/compare_records.py`.
- **Brief caps and preflight**: `tools/workflows/milestone_review/preparation.py` enforces a 120,000-byte brief cap (`MAX_BRIEF_BYTES`) and runs `preflight` credential/model probes on uncapped strong seats before writing evidence (`tools/workflows/milestone_review/README.md`).

## 6. The Gate (`tools/gate.sh`)

`bash tools/gate.sh` is the single mechanical truth for repository health (`tools/gate.sh`, `CLAUDE.md`). It runs inside a 15-minute deadline, clears `.gate/`, verifies a clean working tree against `HEAD` before and after checks, syncs the environment via `uv run --locked`, and runs 11 checks concurrently:

| Check | Purpose & Source |
|---|---|
| `ruff-check` | Python linting (`uv run --no-sync ruff check`) |
| `ruff-format` | Python formatting (`uv run --no-sync ruff format --check`) |
| `mypy` | Strict static typing across all tracked Python files (`mypy --strict`) |
| `pytest` | Full test suite (`pytest -q`, with `faulthandler_timeout = 300` and `GATE_TEST_EVENTS` trace logging) |
| `pytest-output` | Enforces silent, parseable pytest output (`tools/gate/check_pytest_output.py`) |
| `markdown` | Enforces `tools/gate/markdown_allowed.json` word caps across all 100 Markdown files, rejects hard wraps, padded tables, broken relative links/headings, ruling numbers, and retired vocabulary (`tools/gate/check_markdown.py`) |
| `comments` | Enforces comment budgets (`5 + code_lines // 4`), max 20-line comment blocks, and present-tense rules banning dates, PR/issue/milestone/lesson numbers, and history words (`tools/gate/check_comments.py`) |
| `naming` | Checks Python naming conventions and refuses 128+ retired domain identifiers, fields, modules, and writer identities shared with `check_markdown.py` via `tools/gate/retired_names.py` (`tools/gate/check_naming.py`) |
| `presentations` | Verifies generated phase-chapter HTML presentations and contract-derived tables match source chapters (`tools/gate/presentations/check_presentations.py`) |
| `golden` | Plays the pinned 31-day campaign and verifies its canonical record digest and input/lock hashes (`tools/gate/golden/check_golden.py`) |
| `phase-contract` | Runs concurrent traced 3-day campaigns on seeds 1–3 (plus untraced seed 1 parity) to verify every observed state read and assignment against `design/phase_seams.md` (`tools/gate/check_phase_contract.py`) |

Key gate invariants (`CLAUDE.md`, `tools/gate.sh`):
- **Verdict rule**: Only `GATE GREEN` read directly from full gate output or the last line of `.gate/events.log` (matching `HEAD^{tree}`) counts; exit codes and agent claims are not verdicts.
- **`--quick` mode**: Omits `pytest`, `pytest-output`, `golden`, and `phase-contract`, printing `QUICK GREEN` or `QUICK RED` so owners avoid duplicating full suite runs already executed by the orchestrator.
- **Break-once proof**: Any PR introducing a new validator or gate check must deliberately break the check once on `bash tools/gate.sh` and observe `GATE RED` before landing (`CLAUDE.md`, `tools/workflows/test_evidence/README.md`).

## 7. The Golden Record & Approval Workflow

ZeroDay replaces multi-megabyte JSON golden files in git with a digest manifest (`tools/gate/golden/manifest.json`) written by `tools/gate/golden/write_golden_candidate.py` and verified by `tools/gate/golden/check_golden.py` (`CLAUDE.md`, `.claude/skills/run-campaign/SKILL.md`):

- **What is pinned**: `manifest.json` stores `approval` (`pending` or `approved`), `execution` settings (`data/scenarios/golden_inputs.json`, `seed: 1`, `pla-idle` vs `roc-586-tactical`), SHA-256 hashes of all `data/` input files read by the scenario loader and `uv.lock`, `engine_version`, and `record_digest` (SHA-256 of canonical sorted-key JSON excluding `header.git_sha`).
- **Silent-change protection**: `check_golden.py` plays the campaign through the real turn loop (`core_engine/day_loop/turn_loop.py`), verifies input hashes and `record_digest`, and writes an HTML diagnostic page (`game_records/golden/current_golden.html`). If outcomes move, `tools/gate/golden/rebuild_pinned_record.py` rebuilds the `before` record from `main` in a throwaway worktree so `compare_records.py` lists every changed path.
- **Approval rule**: `write_golden_candidate.py` writes `approval: "pending"` whenever the campaign digest changes (preserving `approved` only when the record differs solely by `header.git_sha` and `header.engine_version`). Only `USER` edits `pending` to `approved` after inspecting the moved figures (`CLAUDE.md`).
