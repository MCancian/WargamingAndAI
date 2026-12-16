# Using LLMs for Programming — Matt Cancian

Source: `/var/home/qyfs/GoogleDrive/Presentations/using-llms-for-programming.html` (26 slides). Combines the LLM mental model (`introduction-to-llms.html`) and agentic engineering workflow (`my-llm-workflow.html`).

---

## Slide 1 — Using LLMs for Programming
*Section: `Introduction` · ID: `title`*

My research system, in practice

### Using LLMs for Programming

Matt Cancian

Associate Professor, Naval War College

First draft

**Speaker Notes:**

> Opening: this is about organizing programming work with LLMs, not a promise that an LLM can replace disciplinary judgment. The author and affiliation follow the requested wording; institutional endorsement is not implied.

---

## Slide 2 — Outline
*Section: `Introduction` · ID: `outline`*

The route

### Outline

01What are LLMs?02How I use LLMs03What you can build with LLMs

**Speaker Notes:**

> Three parts: a practical mental model; how the ZeroDay repository organizes agent work; and the campaign analysis this workflow makes possible.

---

## Slide 3 — What are LLMs?
*Section: `1 · What are LLMs?` · ID: `what-are-llms`*

01 / What are LLMs?

### The life of a single instance

*[Chart/Diagram: The life of a single LLM instance | t = 0 · SPAWN | SYSTEM PROMPT | THE DROP | WINDOW CLOSES | ? | Starts blank | “Who am I?” | “What day is it?” | Zero memory of past chats | “You are Claude, | a helpful AI assistant. …]*

It isn’t a person sitting at a desk. It’s a temporary worker briefed for one job.

**Speaker Notes:**

> LLM means large language model. Each chat spins up a fresh instance with no self-knowledge or memory of earlier sessions. A system prompt gives it a name, rules, and tools, then drops it cold into whatever the user asks—coding, medical questions, or everyday writing—before the instance disappears when the session ends.

---

## Slide 4 — What an LLM Practically Is
*Section: `1 · What are LLMs?` · ID: `practically`*

### What an LLM Practically Is

↶ revise → edit / test again

*[Chart/Diagram: LLM interacts with files and programs only through tools — THE MODEL | LLM | Knows only its | training data | Can only output text | asks | result | BRIEFED TOOLS | Read a file | Change a file | Run & check | OUTSIDE WORLD …]*

200k context window · illustration

050k100k150k200k

Close

### Context example & accounting

**Speaker Notes:**

> This direct implementation view uses an expanded illustrative user prompt, counted as displayed. Its added 20% interception change and battalion comparison are not historical results. Actual owner actions show a read/edit/check/revise cycle: file reads; Python-driven changes; tests; formatting and documentation errors; approved fixes; further tests; and delivery. One cycle is expanded and later work compressed. The raw initial implementation contains 29 tool calls: 1 read, 26 bash, 1 supervisor contact, and 1 write. That means 29 calls, not 29 repetitions of the drawn cycle. Earlier requests and returned text remain visibly stacked. Whole-request checkpoints are 53,671 at edits, 78,626 at later checks, and 86,022 at the report. The feedback build shows the prior log-read request; its returned errors enter the next request. Report usage is 85,644 input plus 378 output. No compaction occurs before this report. The final overview groups real snapshots without interpolating unmeasured values. The original PR owner has a wider orchestrator; this view isolates the implementation, and its historical receipt does not measure the expanded prompt. The section-two parent example follows compaction, so the two views are not controlled efficiency or total-cost comparisons. The first five layers are captured examples, not this model’s exact startup prompt. Selected payloads use o200k_base estimates. Recorded checkpoints use provider input plus cached input plus output for one request, never a sum across requests. Hidden wrappers and unselected history are not attributed to the text-only tally. Step 07 uses an illustrative 10,000-token estimate for multi-file codebase reads returned into context. The 200k window is illustrative.

---

## Slide 5 — Model, agent, harness
*Section: `1 · What are LLMs?` · ID: `agent-basics`*

Three terms, one picture

### Model ≠ agent ≠ harness

01

#### Model

Trained on examples to generate text and code.

The same model can fill many roles.

02

#### Custom agent

A base model + role instructions.

A new job, not necessarily new training.

03

#### Harness

The app that lets it work.

Files, tools, permissions, and the work loop.

A “reviewer” can be the same base model with a different brief.

**Speaker Notes:**

> A custom agent is not a separately trained intelligence merely because it has a name. In this workflow, role instructions are layered on a base model; the harness supplies tools and permissions. Actual configurations can also select different models and tool sets. Examples of harnesses include pi and Claude Code; no particular product is needed to understand the distinction.

---

## Slide 6 — Context rot: clutter hides the signal
*Section: `1 · What are LLMs?` · ID: `context`*

The scarce resource

### Context rot: clutter hides the signal.

*[Chart/Diagram: Context clutter can reduce answer quality before capacity is full | ACCUMULATED CONTEXT | Capacity is not the only limit | Useful facts | sources, decisions | Old discussion | may no longer matter | Noisy logs | Stale attempts | Contradictions | Still room in the window. Still vulnerable to errors. | Quality can fall before the window is full. …]*

**Speaker Notes:**

> Context rot means declining reliability in using supplied information as context grows; the text does not physically decay. This is distinct from reaching the hard capacity limit. Chroma’s Context Rot experiments show nonuniform, model- and task-dependent degradation as input length increases; this diagram is conceptual, not a performance measurement. Relevant, accurate material can still be overlooked or outweighed by irrelevant, repeated, stale, or conflicting context before a provider's limit is reached. A fresh agent also receives its governing instructions and current task. The selected packet can improve orientation but may omit details; compaction or handoff is lossy, and a reset does not guarantee better performance.

---

## Slide 7 — A Non-Programmer’s Ladder
*Section: `1 · What are LLMs?` · ID: `ladder`*

My learning curve

### A Non-Programmer’s Ladder

Then

#### Help with a spreadsheet

Ask for a formula. Paste it in. Try it.

Next

#### Connect separate models

Link ship tracking and combat analysis.

Now

#### Coordinate agents

Build connected models. Test, review, and inspect.

The barrier falls. The need to learn does not.

**Speaker Notes:**

> Adapted from the three-stage capability ladder in HexCombat, paper/presentation.html lines 709–747, currently titled “From One Model to Many.” The original moves from ChatGPT-assisted workbooks, to GitHub Copilot and a manually linked ship/combat workflow, to multiple terminals and connected campaign models. “Model” here can mean a military simulation, unlike the language model on the earlier slide.

---

## Slide 8 — How I use LLMs
*Section: `2 · How I use LLMs` · ID: `how-i-use-llms`*

02 / How I use LLMs

### I organize the work. Not just the prompt.

Research assistants building a model—not a military staff.

02

**Speaker Notes:**

> The following diagrams simplify the repository's documented workflow rather than claiming every task uses the same number of agents. The project uses design chapters, GitHub milestones and issues, source-linked scouting, implementation owners, independent review, automated checks, and human approval.

---

## Slide 9 — Git is the history. GitHub is the website.
*Section: `2 · How I use LLMs` · ID: `git-github`*

The workshop’s notebook

### Git is the history. GitHub is the website.

*[Chart/Diagram: Git saves versions locally; a branch tries a change, then a reviewed change joins the main line. GitHub hosts the shared project online. — Your computer · Git | saved versions | try a change | review → merge | share | GitHub | A website for | Git projects. | Discussion + review]*

A branch is a safe place to try. A merge accepts the change.

**Speaker Notes:**

> Git is version-control software; GitHub is a hosted service for Git repositories and collaboration. A repository is the project's files and recorded history. The simplified diagram omits details such as pushing and pulling, conflicts, and squash merges. ZeroDay uses pull requests, with the human merging after review.

---

## Slide 10 — Milestones, issues, pull requests
*Section: `2 · How I use LLMs` · ID: `milestones`*

From a research goal to a bounded job

### One goal. Small, checkable jobs.

Milestone

#### The destination

“Model crossing losses.”

Scope, decisions, and completion criteria.

Issue

#### One piece of work

“Account for missile hits.”

A bounded task with a clear result.

Pull request

#### The proposed change

Code + tests + explanation.

Review before it joins the project.

In this repository: one issue → one pull request.

**Speaker Notes:**

> Example labels illustrate the documented process, rather than quoting current live GitHub issues. Milestone descriptions are the multi-PR specification. Design questions stay with the human; agents record open questions in issue bodies rather than comments. Source: CLAUDE.md “Operating rules” and the milestone planning/execution skills.

---

## Slide 11 — The repository is shared memory
*Section: `2 · How I use LLMs` · ID: `shared-memory`*

A new agent should not start from zero

### The repository is shared memory.

design/

#### What the game means.

Rules, assumptions, and responsibilities.

.claude/skills/

#### How agents work.

Briefs, handoffs, review, and approval.

core_engine/ + tests/

#### What runs. What is checked.

The implementation and its checks.

records + viewer/

#### What happened. What we can see.

Saved evidence, not an agent’s recollection.

**Speaker Notes:**

> Folder names are real repository paths, except “records” here is a plain-language grouping: record schemas live under core_engine/records and generated records under ignored game_records. Agent behavior is also governed by CLAUDE.md, linked as AGENTS.md. The point is one discoverable home for a fact, not an ever-longer conversation.

---

## Slide 12 — Jarvis scouts. The orchestrator judges.
*Section: `2 · How I use LLMs` · ID: `jarvis`*

Discovery before implementation

### Jarvis scouts. The orchestrator judges.

*[Chart/Diagram: A question goes to four Jarvis scouts: placement, reuse, vocabulary, and impact. Source-linked answers go through a quote check and an orchestrator's judgment into an information packet. — Question | Bound the job. | Placement | Where does it belong? | Reuse | What exists already? | Vocabulary | What do we call it? | Impact | What else changes? | Evidence check | Check the quotes. …]*

Jarvis = local LLM. Read-only discovery. Advice is not approval.

**Speaker Notes:**

> Source: tools/scouting/README.md and .claude/skills/scouting/explore-questions.md. Four seats read the same pinned source. Each tries Jarvis, then at most one Luna fallback when necessary. The command checks source quotations; the orchestrator judges explore scope and inference. At review stages a strong reviewer judges scout leads. Selected behavior claims need a run, not a quotation alone. Optional scouts can fail without becoming an approval bottleneck. This slide depicts the exploration path and does not claim Jarvis is a reviewer.

---

## Slide 13 — The orchestrator carries the packet
*Section: `2 · How I use LLMs` · ID: `orchestration`*

Coordination, not one giant conversation

### The orchestrator carries the packet.

*[Chart/Diagram: A human defines the goal. A checked information packet reaches the orchestrator, which briefs an implementer. The proposal and evidence go to independent review; findings return to the orchestrator and fixes return to the implementer. The human approves merging. — Checked packet | Sources + decisions | Orchestrator | Brief · verify · synthesize | Human direction | Implementer | Build + test + explain | Independent review | Proposal + same evidence | Findings → verify → fix → review as needed]*

The orchestrator coordinates. The human decides what ships.

**Speaker Notes:**

> Source: .claude/skills/milestone-execution/SKILL.md. During milestone execution the orchestrator does not author implementation code; one strong implementation owner works per issue. The reviewer gets the pinned proposal and relevant evidence, not merely the implementer's assurance. Accepted fixes go back to the implementation owner; material source fixes get a focused second round. Required strong review, automated checks, and human approval are distinct requirements.

---

## Slide 14 — Review is not a vote
*Section: `2 · How I use LLMs` · ID: `review`*

Deliberate separation of roles

### Review is not a vote.

#### Fresh reviewer

Read the change. Challenge the assumptions.

#### Verified findings

A plausible criticism still needs evidence.

#### Human judgment

Keep, fix, or investigate. Explain the choice.

A required strong reviewer comes from a different model family.

Extra scouts and reviewers add perspectives—not a guarantee of truth.

**Speaker Notes:**

> Source: .claude/skills/milestone-review/SKILL.md. Required strong review uses another model family from the author. Additional weak seats are optional, with defaults varying by review stage. Findings are synthesized and selected factual behavior claims verified; the policy is not “all models must agree.” Different models can share blind spots, so model diversity does not establish statistical independence or correctness.

---

## Slide 15 — Check the code. Check the consequences.
*Section: `2 · How I use LLMs` · ID: `checks`*

Evidence before acceptance

### Check the code. Check the consequences.

Automated gate

#### Does it meet the rules?

Types, tests, validators, and documented structure.

Golden campaign

#### Did outcomes move?

Compare a repeatable run with the pinned record.

Human approval

#### Is the change intended?

Explain moved outcomes. I approve before merging.

Tests can be wrong too. Inject faults to see what they miss.

**Speaker Notes:**

> Source: CLAUDE.md “Measurement window” and “The gate,” plus the milestone-testing skill. Golden equality is a regression check, not real-world validation. Records that move outcomes beyond allowed metadata require a pending manifest and USER approval. New validators are broken deliberately once; milestone testing separately uses blind faults to test the changed tests. This draft changes no engine rules or golden manifest.

---

## Slide 16 — Same task. Separate contexts.
*Section: `2 · How I use LLMs` · ID: `orchestrated-context`*

How I use LLMs / orchestration

### Same task. Separate contexts.

↶ revise → edit / test again

200k context window · illustration

050k100k150k200k

Close

### Context example & accounting

**Speaker Notes:**

> This shows orchestration of the original Harpoon-block assignment. The first illustration adds a hypothetical interception rule and landing question, not historical results. The parent writes an owner brief, launches that implementation worker, reads its report, then receives a ship-rating decision for the next issue. Its final retained request follows compaction: 51,454 input plus 72 output. The child’s context is separate, not included in the parent bar; these are not controlled efficiency measurements. The first five layers are captured examples, not this model’s exact startup prompt. Selected payloads use o200k_base estimates. Recorded checkpoints use provider input plus cached input plus output for one request, never a sum across requests. Hidden wrappers and unselected history are not attributed to the text-only tally. The 200k window is illustrative.

---

## Slide 17 — What you can build with LLMs
*Section: `3 · What you can build` · ID: `what-you-can-build`*

03 / What you can build with LLMs

### From a research question to inspectable analysis.

ZeroDay: a turn-based Taiwan campaign simulation.

03

**Speaker Notes:**

> ZeroDay models a PLA invasion of Taiwan as a 31-day campaign in the golden scenario, with fifteen ordered phases each day. The following exhibits come from a fresh run of the repository's real turn loop, not hand-invented numbers or a recreated combat model.

---

## Slide 18 — You Can Sweep a Parameter. You Cannot Sweep a Strategy.
*Section: `3 · What you can build` · ID: `parameter-strategy`*

What a simulation can tell us

### You Can Sweep a Parameter. You Cannot Sweep a Strategy.

#### Vary an assumption.

Faster unloading. More ships. Different missile effectiveness.

#### Not every possible decision.

Timing × routes × targets × responses. The choices multiply.

Compare policies consistently. Don’t claim to solve the war.

**Speaker Notes:**

> Adapted from HexCombat, paper/presentation_backups.html lines 373–418, extracted by Luna and checked at the source. “Sweep” means systematically vary values and compare runs. The title is a rhetorical shorthand: selected strategies can be compared, but exhaustive enumeration of all adaptive campaign strategies is not a feasible analytical promise. The draft deliberately omits the source's chess position count and its stronger hardware claim. The upcoming figures show one run, not a parameter sweep or proof of competent play.

---

## Slide 19 — One day. Fifteen linked phases.
*Section: `3 · What you can build` · ID: `zeroday`*

The model’s shape

### One day. Fifteen linked phases.

Find → strike → cross → land → fight → sustain.

Find & strikeISR · air combat bombardment

Get acrosssealift · anti-ship fire crossing losses

Get ashorelanding points · landing air insertion

Fight & sustainmovement · ground combat supply

Prepare tomorrowmobilization · fleet return close day

Declared assumptions

→

Turn-by-turn simulation

→

Saved phase reports

→

Figures + receipts

Each phase leaves a record. The viewer reads it; it does not replay the battle.

**Speaker Notes:**

> Source: design/overview.md and core_engine/phase_order.py. The grouping is for presentation only; the engine runs fifteen separately ordered phases. Some phases still use explicitly declared stub rules, so fifteen reports does not mean fifteen equally complete submodels. Saved reports and map snapshots drive the viewer without recomputing game rules.

---

## Slide 20 — How many battalions are ashore?
*Section: `3 · What you can build` · ID: `campaign`*

Campaign view

### How many battalions are ashore?

*[Chart/Diagram: Battalions ashore by campaign day | Campaign day | Battalions ashore | Ships ready | PLA, day 1: 0 battalions ashore | PLA, day 2: 0 battalions ashore | PLA, day 3: 0 battalions ashore | PLA, day 4: 37 battalions ashore | PLA, day 5: 55 battalions ashore | PLA, day 6: 66 battalions ashore | PLA, day 7: 81 battalions ashore | PLA, day 8: 84 battalions ashore …]*

Illustrative 31-day run · seed 1 · scripted policies: PLA idle / ROC holds · not a forecast.

**Speaker Notes:**

> This plot reads each Close day report's ashore_by_controller values, with no interpolation of missing days and no engine rerun in the viewer. Counts are battalions present ashore, not combat power or a win/loss judgment. The scenario has scripted order seats pla-idle and roc-holds; other phases still run, but this is not a demonstration of an adaptive campaign strategy. Record source: golden scenario · engine 1.103.0 · source 9703d4d3722cc5621f6bab9f1bf4ccc5212df2fb.

---

## Slide 21 — Where did the ships go?
*Section: `3 · What you can build` · ID: `formation`*

Zoom in / crossing losses

### Where did the ships go?

*[Image: Actual ZeroDay viewer snapshot: day 4, 5th Amphibious Combined Arms Brigade convoy, with 26 ships. At end of crossing, 8 intact, 4 damaged, 14 sunk. Teal cargo, blue escorts, magenta decoys; red crosses show sunk ships.]*

Day 4 · 5th Amphibious convoy · teal cargo · blue escorts · magenta decoys · red × sunk.

**Speaker Notes:**

> A snapshot rendered by viewer.convoy_formations.convoy_formations_html and the repository's existing viewer CSS from the new recorded run. The chosen convoy is brigade:PLA-72-5-Amphibious. The overview shows final conditions after all missile raids and mines, not the starting formation. The ship symbols are not to scale. Solid lines are raid bearings, not observed ship tracks. Source: golden scenario · engine 1.103.0 · source 9703d4d3722cc5621f6bab9f1bf4ccc5212df2fb, day 4 Crossing losses.

---

## Slide 22 — Step through the recorded attacks
*Section: `3 · What you can build` · ID: `attacks`*

From a total to an explanation

### Step through the recorded attacks.

#### After 8 missile attacks

*[Image: Viewer snapshot after the eighth missile attack: ship formation and the selected attack's actual recorded missile defense tally.]*

13 intact3 damaged10 sunk

#### Then, after the mines

*[Image: Viewer snapshot after the mine encounter: final formation with recorded mine-hit markers and 14 sunk ships.]*

8 intact4 damaged14 sunk

Same convoy. Same crossing. A checkable sequence—not just a loss rate.

**Speaker Notes:**

> These are two states of the existing viewer's actual attack-step function, reading recorded hits. The left is after raid 8; the defence tally describes that selected raid only, while ship conditions are cumulative. The right is after the mine encounter. No mine location is recorded; hit markers identify affected ships, not mine positions. The net increase is four sunk ships; do not equate that with every mine's outcome because a mine can also damage a ship or sink an already damaged ship. Source: golden scenario · engine 1.103.0 · source 9703d4d3722cc5621f6bab9f1bf4ccc5212df2fb, day 4, selected convoy.

---

## Slide 23 — A sunk ship is not the end of the story
*Section: `3 · What you can build` · ID: `losses`*

Linked campaign consequences

### A sunk ship is not the end of the story.

Selected convoy · day 4

26

#### ships cross

8 intact · 4 damaged · 14 sunk

Cargo loss

4

#### battalions lost

Of 9 at departure; 5 remain aboard.

Questions this opens

#### What arrives? What unloads? What can fight?

Carry consequences into later turns.

Trace the chain: ship → cargo → landing → combat → supply.

**Speaker Notes:**

> For the selected convoy the existing viewer's cargo-progress table reports departure 9 battalion equivalents, delivered 0, still aboard 5, lost to date 4 at the Crossing losses boundary. The whole-battalion cargo-loss receipt independently records four drowned battalions for this brigade on day 4. This is a selected convoy, not the whole fleet. Model limitations include no attacks on offloading cargo and no damaged-lift handling modifier. The slide explains the chain, not a measured counterfactual combat effect. Source: golden scenario · engine 1.103.0 · source 9703d4d3722cc5621f6bab9f1bf4ccc5212df2fb.

---

## Slide 24 — The record is the product
*Section: `3 · What you can build` · ID: `receipts`*

Make a claim inspectable

### The record is the product.

Question

→

Figure

→

Recorded event

→

Rule + assumption

#### “Why did this ship sink?”

Find its hit, attacker, and recorded outcome.

#### “What if this assumption changes?”

Run a new comparison. Do not ask the LLM to guess.

LLMs help build the instrument. The instrument supplies the evidence.

**Speaker Notes:**

> Source: design/overview.md (“The record is the product”) and the run-campaign skill. Typed reports contain missile, hit, formation, cargo, and arrival rows, while the saved record freezes inputs and map facts. A new analysis can filter and plot saved reports. A counterfactual requires an appropriately controlled new run through the actual turn loop, not an LLM-written narrative.

---

## Slide 25 — What this does—and does not—establish
*Section: `3 · What you can build` · ID: `limits`*

Keep the analytical boundary visible

### Inspectable ≠ validated.

#### What you get

Explicit assumptions. Repeatable runs. Traceable consequences.

#### What you still owe

Source quality. Model validation. Judgment about relevance.

A campaign model supports an argument. It does not certify a prediction.

**Speaker Notes:**

> ZeroDay has declared stub phases and explicit omissions in design/overview.md, including weather, convoy speed, and attacks on offloading cargo. Placeholder ratings are distinguished in the data source audit. Automated checks establish internal and regression properties, not empirical validity. This presentation reports no calibrated forecast, strategic optimum, or victory verdict.

---

## Slide 26 — Delegate the typing. Keep the judgment.
*Section: `Conclusion` · ID: `closing`*

The takeaway

### Delegate the typing. Keep the judgment.

Specify the question. Organize the work. Demand evidence.

Discussion

**Speaker Notes:**

> Close by returning to the main claim: LLMs lower the labor and integration barriers to building research software, while making disciplined specification, context management, review, and verification more important. Questions about desired talk length, audience, emphasis, live demonstrations, limitations, and institutional framing are saved in the draft's Questions panel.

---
