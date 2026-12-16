# HexCombat Slide-to-Chapter Map

Maps every slide of `HexCombat.html` (`presentations/HexCombat/slides.md`) to the 7-chapter book arc in `README.md`, noting where citations appear (handled in depth separately).

## Book Arc Reference
- **Ch 1 — Introduction:** Hook, central thesis ("AI lets a wargame analyze the outcomes of chained campaign-analysis models"), and the "bicycling with chainsaws" tension.
- **Ch 2 — Wargaming theory:** DOD practitioner tradition, social-science turn, campaign analysis gap, combinatorial & iteration ceilings.
- **Ch 3 — Background about AI:** LLM mental model, non-programmer capability ladder (context/background leading into building).
- **Ch 4 — AI as architect: building ZeroDay:** Chaining models, validation ("read the war", golden scenario), deep simulation mechanics, sensitivity sweeps.
- **Ch 5 — AI as player: the Jarvis trials:** LLM in the commander's seat vs. scripted/human players, epistemic limits, N=1,000 outcome wargaming.
- **Ch 6 — AI as trainer: AI adversaries:** Open commander seat / adversarial AI extensions.
- **Ch 7 — Conclusion:** Methodological synthesis ("part of a larger whole"), limits, and path forward.

---

## Slide-by-Slide Mapping

| Slide | Title | Primary Chapter(s) | Secondary Chapter(s) | Role in Argument & Notes | Citations Present |
|---:|---|---|---|---|---|
| 1 | Bicycling With Chainsaws (Cover) | Ch 1 | Ch 5 | Visual hook: Taiwan hex map + live LLM Red Commander thought/action trace (`deepseek-v4-flash`, Taichung Port, `move`/`commit`/`end_turn`). Sets up the central metaphor and premise. | None |
| 2 | Extending Campaign Analysis With Wargames | Ch 1 | Ch 7 | Roadmap of the entire book: (1) Wargaming theory, (2) The gap, (3) AI as architect, (4) AI as commander, (5) Bicycling with chainsaws. | None |
| 3 | The DOD Practitioner Tradition | Ch 2 | Ch 1 | Establishes the practitioner view: games are about human interaction/decisions ("without human players... there is no game"; "synthetic experience"; "magic circle"; "craft vs. discipline"). | Perla 1990; Perla & McGrady 2011; Weuve et al. 2004; Rubel 2006 |
| 4 | The Social-Science Turn | Ch 2 | Ch 1 | Establishes the academic/experimental tradition (treatments, replication, MIT 1959 pedigree) and the shared focus on decision-making rather than outcomes—leading to the turn: *"I want the outcomes!"* | Bloomfield & Padelford 1959; Reddie et al. 2018; Lin-Greenberg, Pauly & Schneider 2022 |
| 5 | Isn't That Campaign Analysis? | Ch 2 | Ch 1, Ch 4 | Shows why campaign analysis already pursues precise outcomes but remains siloed by mission area (runways, air defense, 10 separate scorecards) rather than operational-level unified models. | Tecott & Halterman; Anderson & Press 2025; Lostumbo et al. 2016; Heginbotham et al. 2015 |
| 6 | The Accounting Problem | Ch 2 | Ch 4 | Explains *why* operational-level chained models cannot be solved analytically: chess (~10⁴⁴ positions) vs. Quincy wargame (2,500 counters, 126 pages of stochastic rules). | Allis 1994 |
| 7 | The Need For Games | Ch 2 | Ch 1, Ch 5 | Explains the iteration ceiling: statistical inference across complex games requires millions of plays (ChessBase analogy vs. one grandmaster), impossible with manual rigid adjudication—until AI ("But now…"). | None (ChessBase example) |
| 8 | From One Model to Many | Ch 3, Ch 4 | Ch 1 | Personal progression ladder: ChatGPT + Excel (`#DIV/0!`) → Copilot + Python ship tracker (manual hand-jam) → Multi-terminal/git/local-LLM "federation of models" chaining campaign models for non-programmers. | None |
| 9 | If You Can’t Read the Code, Read the War | Ch 4 | Ch 3 | Core engineering/validation lesson for AI-assisted architecture: domain sanity checks (~500 strikes vs. real threshold of 14) and the **golden scenario** regression test pinning hulls sunk, battalions ashore, aircraft lost. | None |
| 10 | Deep Simulation Mechanics | Ch 4 | Ch 2 | Concrete architecture of ZeroDay/HexCombat's five linked modules: IJFS, Anti-Ship & Mine Warfare, Amphibious Offload, Ground Combat, Supply System. | None |
| 11 | Where the Invasion Culminates | Ch 4 | Ch 2, Ch 7 | Sensitivity analysis payoff: turning one knob (`beaches[*].offload_rate`, 20 seeds/point) reveals a sharp culmination cliff around 2,060 t/day (4,400 overruns vs. 1,600 defeated). | Tecott & Halterman |
| 12 | An LLM Is Giving the Orders. | Ch 5 | Ch 1 | The AI-as-player experiment: same scenario, engine, and seeds (`N=30` vs. `N=30`), scripted policy vs. LLM vs. LLM (`Δ median = −3`, `K–S D = 0.37`, `p = 0.035`), with sample Red Commander reasoning. | None |
| 13 | Show Me the Player Who Did the Read-Aheads | Ch 5 | Ch 2 | Rebuts naive defense of human elite players: humans skim packets in 4 hours on a Tuesday, whereas an LLM reads every annex/OOB with zero fatigue and plays 200+ times. | None |
| 14 | Bicycling With Chainsaws | Ch 5, Ch 7 | Ch 1, Ch 6 | Epistemic limits and guardrails: an LLM playing Red is *not* evidence about PLA doctrine/intent (nor is a retired US colonel); label ("model" vs. "game" per Perla) matters less than claiming only **campaign outcomes under stated assumptions**. | Perla (implicit reference to Slide 3 definition) |
| 15 | Part of a Larger Whole | Ch 7 | Ch 2, Ch 5, Ch 6 | Places "Outcome wargaming at N = 1,000" (object: campaign outcomes; adjudication: rigid, played by LLM) alongside Perla/McGrady and Lin-Greenberg/Pauly/Schneider; notes open commander's seat ("Bring your own chainsaw", relevant to Ch 6 extensions). | Perla & McGrady; Lin-Greenberg, Pauly & Schneider; Bloomfield & Padelford 1959 |
| 16 | Closing Thesis & Questions | Ch 1, Ch 7 | Ch 4 | One-sentence synthesis ("AI lets a wargame analyze the outcomes of chained campaign-analysis models") and the 4-link chain (`Fires → Crossing → Offload → Ground` run 1,000 times). | None |
