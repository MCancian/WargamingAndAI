# HexCombat Presentation Slides (`HexCombat.html`)

Source: `/var/home/qyfs/GoogleDrive/Presentations/HexCombat.html` (local copy: `presentations/HexCombat/HexCombat.html`, self-contained single-file HTML with embedded base64 images and inline SVGs; no external local asset references; no embedded speaker notes).

Note: Slide order reflects the exact DOM order of the 16 `.slide` elements in `HexCombat.html` (HTML comments retain earlier section numbering like `Slide 2.5a`, `Slide 4.15`, `Slide 9.1`, etc.).

---

## Slide 1 — Bicycling With Chainsaws (Cover)

- **Title:** Bicycling With Chainsaws
- **Subtitle:** Using AI to build and fight wargames
- **Presenter:** Matt Cancian — Associate Professor, Naval War College
- **Visual:** Full-bleed `HexCombat Map` background with an overlaid LLM thinking stream panel:
  - Header: `agent_model: deepseek-v4-flash` | `Red Commander`
  - `[THOUGHT]` The 5th Amphibious Brigade has established a secure beachhead at hex_44_15. ROC 584th Armored is moving to counter-attack.
  - `[THOUGHT]` Taichung Port (hex_33_7) must be seized within 10 turns to enable heavy auto-JLSF sealift operations. Delaying will result in supply cascading failure.
  - `[THOUGHT]` I will pin the 584th Armored with the 14th Amphibious Brigade and commit the 5th Amphibious for combat support to guarantee a FEBA push.
  - `> move(brigade_id="PLA-73-14-Amphibious", hex_id="hex_43_13", mode="tactical")`
  - `> commit(brigade_id="PLA-72-5-Amphibious", hex_id="hex_43_13")`
  - `> end_turn(seed=742819)`

---

## Slide 2 — Extending Campaign Analysis With Wargames

- **Title:** Extending Campaign Analysis With Wargames
- **Subtitle:** Overcoming a methodological gap with AI and wargames
- **Bullets:**
  - **1. Wargaming Theory:** DOD practitioners and social scientists use wargaming to understand human decisions
  - **2. The Gap:** Wargames could tell us about outcomes, but there have been limitations in adjudication and time
  - **3. AI as Architect:** AI can build chains of campaign analysis models together - with enough oversight
  - **4. AI as Commander:** AI can substitute for human players - but with unclear fidelity
  - **5. Bicycling with Chainsaws:** AI creates new opportunities and pitfalls at a rapid pace
- **Visual:** Photo of a manual boardgame (`Manual Boardgame`).

---

## Slide 3 — The DOD Practitioner Tradition

- **Title:** The DOD Practitioner Tradition
- **Lead Quote:**
  > “Wargaming is an experiment in human interaction. Without human players there may be a model, but **there is no game**.”
  > — Perla, *The Art of Wargaming*, 1990
- **Supporting Quotes:**
  - “a **synthetic experience** … more akin to real-life experience than to reading a novel or watching a video.” — Perla & McGrady, 2011
  - a player is “**a human decisionmaker in a game**” — beware the “spoil-sports who destroy the magic circle.” — Weuve et al., *Wargame Pathologies*, 2004
  - wargaming “is still **more a craft than a discipline**.” — Rubel, *The Epistemology of War Gaming*, 2006

---

## Slide 4 — The Social-Science Turn

- **Title:** The Social-Science Turn
- **Bullets:**
  - **Games as social science.** Treatments, subjects, replication.
  - **A 1959 pedigree.** Political gaming entered the discipline at MIT — could expert role-play yield “significant predictive indications” about a real crisis?
  - **The object never moved.** Rigorous method, same subject: the human decision-maker.
- **Citation line:** Bloomfield & Padelford 1959 · Reddie et al. 2018 · Lin-Greenberg, Pauly & Schneider 2022
- **Right Panel Quote:**
  > “Critically, the value of wargames is not in determining outcomes, but in shedding light on how decisionmakers arrived at those outcomes.”
  > — Lin-Greenberg, Pauly & Schneider, *EJIR* 2022, pg. 91
- **Reveal / Punchline (fragment):** **I want the outcomes!**

---

## Slide 5 — Isn't That Campaign Analysis?

- **Title:** Isn't That Campaign Analysis?
- **Left Column (*It does examine outcomes*):**
  - The first step of campaign analysis is to **“formulate a question with a precise outcome.”**
  - — Tecott & Halterman, *The Case for Campaign Analysis*
- **Right Column (*But not at the operational level*, fragment):**
  - **Anderson & Press (2025)** — is cratering runways worth the missiles? No — the PLARF buys more by hitting shelters and parking areas.
  - **Lostumbo et al. (2016)** — which air-defense force buys Taiwan the most? SAMs over fighters.
  - **Heginbotham et al. (2015)** — ten analyses, one per mission area, each scored on its own
- **Bottom Callout (fragment):**
  > “Perhaps the most direct follow-on to this study would be the creation of a unified model to assess the interrelationships between the different scorecards.”
  > — Heginbotham et al., *The U.S.-China Military Scorecard* (RAND, 2015), 355

---

## Slide 6 — The Accounting Problem

- **Title:** The Accounting Problem
- **Banner:** Chaining models makes them incalculable
- **Left Card (*Chess — the best case*):**
  - 32 pieces · 64 squares
  - Fully deterministic, fully known rules
  - **~10⁴⁴ legal positions**
  - Incalculable by brute force. Allis, 1994.
  - **Diagram (SVG):** Chess opening tree (`1. e4` → Sicilian / French; `1. d4` → d5 / Nf6; `1. c4` → e5 / c5; “…and every reply keeps branching…”).
- **Right Card (*Quincy Wargame — What linked models look like*, fragment):**
  - **Visual:** Photo of a manually adjudicated hex map, densely stacked with counters.
  - **2,500 counters** — 78× chess's pieces
  - **126 pages of stochastic rules** developed over years
- **Bottom Line (fragment):** Chess isn't solved by enumeration — it's analyzed by playing games.

---

## Slide 7 — The Need For Games

- **Title:** The Need For Games
- **Subtitle:** Two ways to analyze chess. Both rest on games already played.
- **Left Card (*Ask a grandmaster — one game*):**
  - Judgement, written straight onto the moves.
  - `24. Nd5` `!!` — brilliant — the move that wins the game
  - `29. Qh4` `!?` — double-edged — nobody is sure
  - `37. Rxf7` `??` — a blunder — the game is lost right here
  - One man's **!!** is another man's **??**
- **Right Card (*Or count the games — millions of games*, fragment):**
  - Move · games played · score · rating · win-draw-loss.
  - **Visual:** ChessBase opening book screenshot.
  - But there is no chance of playing millions of rigidly-adjudicated wargames
- **Bottom Banner (fragment):**
  - **Rigid adjudication is needed to produce the numbers needed for statistical analysis of strategic outcomes... but the time required to adjudicate has precluded playing many games**
- **Reveal Line (fragment):** **But now…**

---

## Slide 8 — From One Model to Many

- **Title:** From One Model to Many
- **Three-Stage Progression:**
  1. **Then — One Model:** ChatGPT to reason about a workbook. Ask a question, get a formula, paste it in.
     - *Visual:* Air combat spreadsheet.
     - *Caption:* Air combat model resolved in a workbook. One macro button — and `#DIV/0!` wherever it broke.
  2. **Next — Two Models, Manual Link (fragment):** Github Copilot to link two models together in a Python dashboard.
     - *Visual:* Merchant ship tracker.
     - *Caption:* Tracked ship purchases and arrivals; then Eric hand-jammed them into his combat spreadsheet.
  3. **Now — Federation of models (fragment):** Multiple terminals, git workflow, local LLM, a slave to my research assistants.
     - *Visual:* Agent session building this deck.
     - *Caption:* Air combat, amphibious lift, etc. - all relevant models together
- **Bottom Statements (fragments):**
  - **Chaining the models of campaign analysis together into a unified, digital model for a wargame is now feasible for non-programmers.\***
  - **\*It did require me to learn about programming and LLMs.**

---

## Slide 9 — If You Can’t Read the Code, Read the War

- **Title:** If You Can’t Read the Code, Read the War
- **Subtitle:** A change looks fine. How would I know?
- **Left Column:**
  - The model reported that the ROC would need **~500** off-island strikes per turn to make the invasion inviable.
  - **That doesn't make sense.**
  - *(fragment)* The real threshold: **14**
- **Right Column (*Needed validation mechanisms*, fragment):**
  - **The golden scenario**
  - One scripted game, replayed after every single code change.
  - Its outcomes are pinned — hulls sunk, battalions ashore, aircraft shot down, etc.
  - Catches unintentional changes in the way that the models interact.
- **Bottom Line (fragment):** This allows non-programmers to ensure that the outcomes aren’t artifacts of code they don’t understand.

---

## Slide 10 — Deep Simulation Mechanics

- **Eyebrow:** Recommendation 1 — the model as the contribution
- **Title:** Deep Simulation Mechanics
- **Interactive Mechanic Cards (each paired with an embedded pipeline/flow diagram):**
  - **📡 Integrated Joint Fires (IJFS):** C4ISR, kill chains, and suppression mathematics. *(Visual: IJFS Pipeline Chart)*
  - **🚢 Anti-Ship & Mine Warfare:** Cross-strait attrition and naval minefield clearing rates. *(Visual: Anti-Ship Aircraft Sortie Funnel)*
  - **🌊 Amphibious Offload *(default active)*:** Sealift capacity and beachhead throughput module. *(Visual: Offload Flow Sankey Chart)*
  - **⚔️ Ground Combat:** Kinetic engagements, terrain modifiers, and unit cohesion. *(Visual: Ground Combat Resolution Flow)*
  - **📦 Supply System:** Logistic lines from nodes and combat penalties for disruption. *(Visual: Supply DOS Pool and Burn Flow)*

---

## Slide 11 — Where the Invasion Culminates

- **Eyebrow:** Recommendation 2 — sensitivity analysis
- **Title:** Where the Invasion Culminates
- **Quote:**
  > “Many critical variables cannot be estimated with precision… the method is explicitly designed to facilitate **valid inference in the face of uncertainty**.”
  > — Tecott & Halterman
- **Text:** In HexCombat, a sweep turns **one knob**. Here: beach offload throughput. The tipping point is sharp — and it is a number no one could have guessed.
- **Key Figures:**
  - **4,400** t/day · PLA overruns
  - **2,060** t/day · coin flip
  - **1,600** t/day · PLA defeated
- **Chart (SVG):** *Logistics binds — PLA win rate vs beach throughput* ("Throttle the follow-on's beach offload and the invasion culminates below the ROC count"). Points plotted from 600 to 4400 short tons/day (0% win through 1600; crossing 50% coin-flip at ≈2060 t/day; 100% win by 3000–4400 baseline).
- **Footnote:** Sweep of `beaches[*].offload_rate` · 20 seeds/point · `selfplay_default` · fixed engine (commit `be447e6`).

---

## Slide 12 — An LLM Is Giving the Orders.

- **Title:** An LLM Is Giving the Orders.
- **Left Panel:**
  - **Chart (SVG):** *Victory margin · scripted vs LLM* (histogram of `PLA − ROC battalions at game end` from `-5` to `+20`, comparing `scripted policy · N=30` vs `LLM vs LLM · N=30`).
  - **Stats:** `Δ median: −3` | `K–S D: 0.37` | `p: 0.035`
  - **Caption:** Same scenario, engine and seeds — only the order-giver changed.
- **Right Panel (Order Log):**
  - `Role: Red Commander`
  - `[THOUGHT]` Taichung Port must be seized within 10 turns to enable heavy sealift. Delaying will result in supply cascading failure.
  - `[THOUGHT]` I will pin the 584th Armored with the 14th Amphibious and commit the 5th for combat support to guarantee a FEBA push.
  - `> move(brigade="PLA-73-14-Amph", hex="43_13")`
  - `> commit(brigade="PLA-72-5-Amph", hex="43_13")`
  - `> end_turn(seed=742819)`
- **Bottom Line (fragment):** Not a lookup table. Not a human either.

---

## Slide 13 — Show Me the Player Who Did the Read-Aheads

- **Title:** Show Me the Player Who Did the Read-Aheads
- **Subtitle:** The case for elite players assumes a preparation nobody verifies.
- **Left Column (*The expert player*):**
  - Real judgment. Real institutional instinct.
  - Skimmed the packet on the flight in.
  - One game. Four hours. A Tuesday.
- **Right Column (*The model*, fragment):**
  - No stake. No career risk. No fatigue.
  - Read every annex. The whole order of battle.
  - Will do it two hundred more times.
- **Bottom Line (fragment):** Show me the human who read all of it, and I will show you a liar or a prodigy.

---

## Slide 14 — Bicycling With Chainsaws

- **Title:** Bicycling With Chainsaws
- **Subtitle:** The speed and the hazard arrive together. What this does *not* license:
- **Callout:**
  - **An LLM playing Red is not evidence about the PLA.**
  - It has no secret insight into doctrine, no access to intent, and no standing to represent a foreign decision maker.
- **Bullets / Statements (fragments):**
  - Neither is a retired American colonel role-playing one — and that objection is as old as the method.
  - And by Perla’s definition this is a model, not a game. A wargame by structure, a simulation by staffing — **nothing here depends on the label**.
  - So claim what the instrument actually supports: **campaign outcomes under stated assumptions** — not the behaviour of an adversary.

---

## Slide 15 — Part of a Larger Whole

- **Title:** Part of a Larger Whole
- **Comparison Table:**

| Tradition | Object | Adjudication |
|---|---|---|
| Perla, McGrady | Human decisions | Expert judgment |
| Lin-Greenberg, Pauly, Schneider | Human decisions | Experimental control |
| **Outcome wargaming at N = 1,000** | **Campaign outcomes** | **Rigid, mechanical — played by an LLM** |

- **Bullets (fragment):**
  - The **iteration ceiling** was technological, and it has moved.
  - An engine that measures outcomes answers a question the field set aside — culmination at **2,060 t/day**, with an interval, not an anecdote.
  - The engine is open and the commander’s seat takes all comers. **Bring your own chainsaw.**
- **Closing Quote (fragment):**
  > “A problem of limited war might conceivably be played through successive political and military phases, each utilizing the most appropriate gaming techniques but each also **forming part of a larger whole**.”
  > — Bloomfield & Padelford, 1959

---

## Slide 16 — Closing Thesis & Questions

- **Eyebrow:** The whole argument, in one sentence
- **Thesis:** AI lets a wargame analyze the outcomes of **chained campaign-analysis models**.
- **Chain Diagram:**
  - `Fires` (*IJFS kill chain*) → `Crossing` (*anti-ship & mines*) → `Offload` (*beach throughput*) → `Ground` (*FEBA & supply*)
- **Caption:** Four campaign-analysis models, one campaign — joined by decisions, run **1,000 times**.
- **Footer:** Questions? — Matt Cancian, Associate Professor, Naval War College
