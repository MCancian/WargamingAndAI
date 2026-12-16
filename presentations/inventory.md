# Presentations Inventory (`/var/home/qyfs/GoogleDrive/Presentations`)

Inventory of all files and folders in `/var/home/qyfs/GoogleDrive/Presentations/` (excluding git metadata `.git`, `.gitattributes`, `.gitignore`), mapped to the 7-chapter book arc:

- **Ch 1:** Introduction
- **Ch 2:** Wargaming theory
- **Ch 3:** Background about AI
- **Ch 4:** AI as architect: building ZeroDay
- **Ch 5:** AI as player: the Jarvis trials
- **Ch 6:** AI as trainer: AI adversaries
- **Ch 7:** Conclusion

---

## Flagged High-Relevance Decks (Chapters 1–5)

| Presentation / Folder | Chapters | Why It Matters | Extracted To |
|---|---|---|---|
| `HexCombat.html` | Ch 1, 2, 4, 5, 7 | Core book-arc deck ("Bicycling With Chainsaws"): wargaming theory gap, chaining models, validation, culmination sweep, LLM commander trial. | [`HexCombat/slides.md`](HexCombat/slides.md), [`HexCombat/chapter-map.md`](HexCombat/chapter-map.md) |
| `using-llms-for-programming.html` | Ch 3, 4 | 26-slide master deck combining `introduction-to-llms.html` (LLM internals, context rot, non-programmer's ladder) and `my-llm-workflow.html` (orchestrator/Jarvis, git shared memory, ZeroDay validation). | [`using-llms-for-programming/slides.md`](using-llms-for-programming/slides.md) |
| `introduction-to-llms.html` | Ch 3 | 10-slide practical mental model of LLMs (single instance, context window, model vs. agent vs. harness, context rot, non-programmer's ladder); largely subsumed by `using-llms-for-programming.html` (slides 3–7) plus 2 intro-specific payoff slides. | *(see `using-llms-for-programming`)* |
| `my-llm-workflow.html` | Ch 3, 4 | 21-slide engineering workflow deck (orchestrator vs. worker, packets, review ≠ vote, inspectable ZeroDay traces); subsumed by `using-llms-for-programming.html` (slides 8–26). | *(see `using-llms-for-programming`)* |
| `what-i-built-with-llms/` (`what-i-built-with-llms.html`) | Ch 3, 4 | 27-slide concrete showcase of tools built with LLMs: `lore` (OCR/RAG/MCP), VS Code Writer, `shipwatch`, `morse`, `Blockade`, `ZeroDay`, replication, and `EventSchedulerHTML`. | [`what-i-built-with-llms/slides.md`](what-i-built-with-llms/slides.md) |
| `ZeroDay_tracing_assumptions_to_campaign_outcomes.html` | Ch 4 | 22-slide deep dive on ZeroDay's 15-step daily simulation loop and tracing 8 small planning assumptions to campaign outcomes (174 → 146 battalions ashore). | [`zeroday-tracing/slides.md`](zeroday-tracing/slides.md) |
| `ZeroDay sweeps/ZeroDay sweeps.html` | Ch 4, 5 | 31-slide deck (28 parameter sweeps across 14 phases + 3 M17b scripted-commander slides) with full speaker notes and source attributions. | [`zeroday-sweeps/slides.md`](zeroday-sweeps/slides.md) |
| `ZeroDay sweeps/ZeroDay - Jarvis and scripted play.html` | Ch 5 | 13-slide empirical comparison of Jarvis (LLM commander) vs. scripted policies in ZeroDay (order counts, morning activity, retries, seed variance). | [`zeroday-jarvis/slides.md`](zeroday-jarvis/slides.md) |
| `1 hour - wargaming philosophy.pptx` | Ch 2, 4 | 45-slide philosophy & analytic wargaming deck: causal inference framing, 4 purposes of wargames, "firing artillery without a target", ISR/ASCM/ground models. | — |
| `30 minute overview of wargame philosophy and system.pptx` | Ch 2, 4 | 26-slide philosophy deck covering definitions of wargaming, Bartels' and Cancian's 4 purposes, analytic wargaming, and causal inference. | — |
| `ISR Model programming.pptx` | Ch 2, 3, 4, 5 | 28-slide early synthesis ("Modeling, Simulation, and AI in Wargaming"): Perla quote, ML vs. deep learning vs. GenAI vs. classical AI (FSM/ant colony) for Taiwan blockade. | — |
| `Causal Inference for wargamers.pptx` | Ch 2 | 6-slide framing of wargaming in political-science causal-inference terms. | — |
| `Denial ÔÇö The Board Game.pptx` | Ch 2, 4 | 45-slide MIT PhD-era deck on Operations Research + wargame design (salvo equations, ISR/ASBM, EABO/DMO) plus Kurdish fighter motivation slides. | — |

---

## Complete File & Folder Inventory

| File / Folder | Type | Flag (Ch 3–5 / Phil.) | Description | Relevant Chapter(s) |
|---|---|---|---|---|
| `1 hour - wargaming philosophy.pptx` | `.pptx` (45 slides, 23 notes) | **FLAG: Philosophy** | *The First Battle of the Next War* (May 2024): causal-inference framing of wargames, 4 purposes (brainstorming, experimental, educational, analytical), "firing artillery without a target", integrated ISR/ASCM/ground models. | Ch 2, Ch 4 |
| `10 minute introduction of project.pptx` | `.pptx` (7 slides, 0 notes) | — | Short CSIS *First Battle* intro covering core scenario assumptions (Taiwan resistance, immediate US entry, Japan bases, anti-ship munitions). | Ch 2, Ch 4 |
| `15 minute overview - geared towards Marines.pptx` | `.pptx` (13 slides, 11 notes) | — | Jan 2023 CSIS *First Battle* overview tailored for USMC (project, game design, outcomes, casualties, recommendations). | Ch 2, Ch 4 |
| `15 minutes on difficulties of amphibious landings.pptx` | `.pptx` (9 slides, 0 notes) | — | Sasakawa TTX Seminar #3 excerpt on historical island invasions (Okinawa, Luzon) and amphibious landing constraints. | Ch 4 |
| `15 minutes on ground warfare in game.pptx` | `.pptx` (23 slides, 0 notes) | — | Sasakawa TTX Seminar #3 ground-war ruleset (3.5 days/turn, battalion units, 30 km hexes, FEBA mechanics, amphibious attrition). | Ch 4 |
| `15 minutes on surface ships - Japan oriented.pptx` | `.pptx` (20 slides, 5 notes) | — | Comparison of Japanese, U.S., and Chinese surface navies for the CSIS/Sasakawa wargame. | Ch 4 |
| `20 minute overview of CSIS project.pptx` | `.pptx` (19 slides, 17 notes) | — | Standard 20-minute CSIS *First Battle* briefing (PIs, OR-based combat rules, outcomes, casualties, recommendations). | Ch 2, Ch 4 |
| `20 minutes - Navy Strategy Discussion Group.pptx` | `.pptx` (21 slides, 6 notes) | — | PLA Navy surface fleet capabilities briefing (Type 055, Type 052D, VLS/AESA/ASCM systems). | Ch 4 |
| `30 minute - Job Talk.pptx` | `.pptx` (38 slides, 24 notes) | — | June 2023 job talk on *First Battle*: pacing scenario hurdles, analytic wargaming, ASCM adjudication table, experimental wargame theory. | Ch 2, Ch 4 |
| `30 minute overview of results and recommendations.pptx` | `.pptx` (30 slides, 15 notes) | — | Jan 2023 *First Battle* briefing focused on game outcomes, casualty counts, and policy recommendations. | Ch 2, Ch 4 |
| `30 minute overview of wargame philosophy and system.pptx` | `.pptx` (26 slides, 17 notes) | **FLAG: Philosophy** | Feb 2023 philosophy & system deck: defining wargaming in social-science terms, Bartels/Cancian purposes, analytic wargaming, causal inference. | Ch 2, Ch 4 |
| `30 minutes on submarines.pptx` | `.pptx` (15 slides, 0 notes) | — | Technical/operational overview of diesel vs. nuclear submarine warfare in the Taiwan Strait scenario. | Ch 4 |
| `60 minutes on east Asia navies and ASCMs.pptx` | `.pptx` (57 slides, 21 notes) | — | Extended briefing on East Asian surface navies, anti-ship cruise/ballistic missiles, and naval adjudication. | Ch 4 |
| `ASCMs.pptx` | `.pptx` (29 slides, 21 notes) | — | Standalone technical deck on anti-ship cruise missiles (ASCMs) and anti-ship ballistic missiles (ASBMs). | Ch 4 |
| `Blockade - Detailed.pptx` | `.pptx` (21 slides, 16 notes) | — | *A Test of Wills*: CSIS/MIT Taiwan blockade wargame design (economic/humanitarian pain, escalation matrix, shipping models). | Ch 2, Ch 4 |
| `Blockade_Full.pptx` | `.pptx` (28 slides, 16 notes) | — | *Breaking out of Quarantine*: 2028 Taiwan blockade wargame scenarios, escalation ladder, and military/humanitarian results. | Ch 2, Ch 4 |
| `Cancian - J5 Presentation.pptx` | `.pptx` (24 slides, 9 notes) | — | *Great Power Conflict: Contours and Implications* (J5 briefing) synthesizing 30 invasion, 15 nuclear, and 25 blockade wargames. | Ch 2, Ch 4 |
| `Causal Inference for wargamers.pptx` | `.pptx` (6 slides, 0 notes) | **FLAG: Philosophy** | Short personal/methodological deck connecting Marine Corps background, Tufts PhD econometrics, and causal-inference frameworks for wargamers. | Ch 2 |
| `CNO Futures Game Concepts.html` | `.html` (38 slide divs) | — | HTML version of CNO Futures Game Concepts: Problem → Purpose → Objectives framing for 5 Navy concepts (Functional Focus, Protraction, Mission Command, Risk-Taking, Autonomous Warfare). | Ch 2, Ch 6 |
| `CNO Futures Game Concepts.pdf` | `.pdf` (71.8 KB) | — | PDF export of the CNO Futures Game Concepts briefing. | Ch 2, Ch 6 |
| `CNO Futures Game Concepts.pptx` | `.pptx` (7 slides, 7 notes) | — | PowerPoint source of the CNO Futures Game Concepts deck (Method + 5 concepts). | Ch 2, Ch 6 |
| `CSIS Nuclear Outbrief.pptx` | `.pptx` (19 slides, 13 notes) | — | *Confronting Armageddon* (DTRA-sponsored CSIS/MIT): 15 Taiwan invasion games with nuclear weapons (use in 8/15 games, escalation dynamics). | Ch 2 |
| `CSIS presentation China Taiwan wargame v6.pptx` | `.pptx` (19 slides, 19 notes) | — | Mark Cancian's v6 CSIS *First Battle* outbrief (800 counters, 70-page rules for umpires, die-roll adjudication, outcomes). | Ch 2, Ch 4 |
| `Denial ÔÇö The Board Game.pptx` | `.pptx` (45 slides, 42 notes) | **FLAG: Philosophy** | MIT-era Operations Research and wargame design deck (*Denial* board game for DMO/EABO, salvo equations, ISR/ASBM) plus Kurdish combat motivation slides. | Ch 2, Ch 4 |
| `hand out.docx` | `.docx` (1.4 KB) | — | One-page academic handout for *Trained to Kill: Battlefield Participation in Kurdish Fighters* (unrelated to Taiwan/AI). | None |
| `HexCombat-archive/` | Folder (`paper/`, `reports/`) | — | Archive of the linked-asset HexCombat deck: `paper/presentation.html` (16 slides linking 8 figures in `paper/figures/presentation/` and `reports/clean_map_view.png`, plus `mech_*` PNGs). | Ch 1, Ch 2, Ch 4, Ch 5, Ch 7 |
| `HexCombat.html` | `.html` (16 slides, 0 notes) | **FLAG: Core** | Self-contained *Bicycling With Chainsaws* presentation (single-file HTML with embedded images/SVGs) — primary structural spine for the book. | Ch 1, Ch 2, Ch 4, Ch 5, Ch 7 |
| `introduction-to-llms.html` | `.html` (10 slides, 10 notes) | **FLAG: Ch 3** | *Introduction to LLMs: A practical mental model* — single instance lifecycle, context window accounting, model vs. agent vs. harness, context rot, non-programmer's ladder. | Ch 3 |
| `ISR Model programming.pptx` | `.pptx` (28 slides, 7 notes) | **FLAG: Ch 3–5 / Phil.** | *Modeling, Simulation, and AI in Wargaming*: bridges Perla & causal inference to ML, deep learning, GenAI coding struggles (Claude 3.5 / GPT-4o), and classical AI (FSM, ant colony) for the blockade game. | Ch 2, Ch 3, Ch 4, Ch 5 |
| `Japan DTRA project Slides 2.0.pptx` | `.pptx` (12 slides, 5 notes) | — | DTRA nuclear-use Taiwan wargame briefing (four-map setup, nuclear use in 8/15 games, operational effects). | Ch 2 |
| `Job Talk - October 2020.pptx` | `.pptx` (73 slides, 66 notes) | — | Political science dissertation job talk on battlefield participation in Kurdish fighters (unrelated to AI/Taiwan wargaming). | None |
| `Matt Presentation - CSIS Invasion Game.pptx` | `.pptx` (12 slides, 11 notes) | — | Concise 12-slide joint presentation (Matt Cancian & Eric Heginbotham) on CSIS Taiwan invasion game scope, rules, and outcomes. | Ch 2, Ch 4 |
| `MO-4-reader-comparison/` | Folder (4 files) | — | *MO-4 Table Reading and Verification* pause briefing (`MO-4-pause.pdf`, `MO-4-pause.pptx` [14 slides], `How-it-was-made.md`, `speaker-guide.md`): evaluates AI/OCR readers (Jarvis, Hydrogen, Chandra, GPT, Council) on 1,645 table checks and DuckDB provenance. | Ch 3, Ch 4 |
| `my-llm-workflow.html` | `.html` (21 slides, 21 notes) | **FLAG: Ch 3–4** | *My LLM Workflow: Organizing agentic engineering* — git as shared memory, orchestrator + Jarvis scouting, packet handoffs, review ≠ vote, inspectable ZeroDay 15-phase traces. | Ch 3, Ch 4 |
| `Notes for Job Talk Presentation.docx` | `.docx` (956 chars) | — | Formatting/delivery notes for the 2020 Kurdish fighters job talk (colors, lollipop graphs, handout tips). | None |
| `Political Decisionmaking and Denying Chinese Success.pptx` | `.pptx` (40 slides, 25 notes) | — | Analysis of Taiwanese resolve, 5th-columnist risk, "denial within hours" missile requirements, and political obstacles to US/allied denial. | Ch 4 |
| `Sasakawa/` | Folder (6 `.pptx` files) | — | Sasakawa Peace Foundation TTX briefings: `Seminar 1a - Game overview.pptx` (4 slides), `Seminar 1 - Ships and anti-ship missiles.pptx` (57 slides), `Orientation Brief for Turn 1 - Surface Ships.pptx` (20 slides), `Orientation Brief for Turn 3 - Chinese Lift.pptx` (9 slides), `Seminar 3.1_Ground War.pptx` (23 slides), `Submarine Warfare.pptx` (15 slides). | Ch 4 |
| `Solarium Conference.pptx` | `.pptx` (11 slides, 11 notes) | — | Briefing on Western Pacific conflict and the defense industrial base from the CSIS Taiwan wargaming series. | Ch 2, Ch 4 |
| `Trip to Taiwan.pptx` | `.pptx` (12 slides, 6 notes) | — | Trip report from Jan–Feb 2024 Taiwan visit (INDSR discussions, civ-mil dynamics, absence of OR wargaming). | Ch 2 |
| `using-llms-for-programming.html` | `.html` (26 slides, 26 notes) | **FLAG: Ch 3–4** | *Using LLMs for Programming: My research system, in practice* — combines `introduction-to-llms.html` (mental model, context rot, ladder) and `my-llm-workflow.html` (git/orchestrator/ZeroDay traces) into one full deck. | Ch 3, Ch 4 |
| `what-i-built-with-llms/` | Folder (`what-i-built-with-llms.html`, notes, subdirs) | **FLAG: Ch 3–4** | Contains `what-i-built-with-llms.html` (27 slide sections, 20 notes: `lore`, VS Code Writer, `shipwatch`, `morse`, `Blockade`, `ZeroDay`, replication, `EventSchedulerHTML`), `lore-search-scratch.html` (10 slides), `preferences-and-notes.md`, `clementm2016satellites-refreshed.pdf`, `scratch-screenshots/` (16 files), `shipwatch-video-options/` (`index.html`), `shipwatch-weather-options/` (3 `.html` files). | Ch 3, Ch 4 |
| `ZeroDay sweeps/` | Folder (3 decks, `CLAUDE.md`, `Images/`) | **FLAG: Ch 4–5** | Contains `ZeroDay sweeps.html` (31 slides + 31 notes: 28 parameter-sweep slides + 3 M17b scripted-commander slides), `ZeroDay sweeps.pptx` (28 slides + 28 notes), `ZeroDay - Jarvis and scripted play.html` (13 slides + 13 notes: Jarvis LLM vs. scripted play), `CLAUDE.md` (case index for M17/M17b), and `Images/` (216 source clips & photos). | Ch 4, Ch 5 |
| `ZeroDay_tracing_assumptions_to_campaign_outcomes.html` | `.html` (22 slides, 0 notes) | **FLAG: Ch 4** | *ZeroDay: tracing small assumptions to campaign outcomes* — 31-day Taiwan invasion scenario, 15-step daily loop, and 8 single-assumption counterfactual sweeps (174 → 146 battalions ashore). | Ch 4 |
