# Chapter 2 Bibliography & HexCombat Source Inventory

Exhaustive inventory of every book, article, report, game, software tool, author, organization, URL, and attributed quote mentioned in [`HexCombat.html`](file:///var/home/qyfs/GoogleDrive/Presentations/HexCombat.html) (*"Bicycling With Chainsaws: Using AI to build and fight wargames"*, Matt Cancian, U.S. Naval War College).

---

## Summary Counts

- **Cited scholarly & practitioner works (Section A):** 12 distinct works cited across the slides.
  - **In local `lore` library (`/var/home/qyfs/Projects/lore-library`):** 10 of 12 (`perla2011wargaming`, `weuve2004wargame`, `rubel2006epistemology`, `bloomfield1959teaching`, `reddie2018nextgeneration`, `lingreenberg2022wargaming` [plus SSRN `lingreenberg2021wargaming`], `tecott2021case`, `anderson2025access` [plus `anderson2024access`], `lostumbo2016defense`, `heginbotham2015uschina`).
  - **Not in local `lore` library (as standalone items):** 2 of 12 (`Perla 1990` — though extensively quoted and cited inside `weuve2004wargame`, `rubel2006epistemology`, `perla2011wargaming`, and `reddie2018nextgeneration`; and `Allis 1994`).
- **Games & simulation projects mentioned (Section B):** 3 (`HexCombat`, `Quincy Wargame`, `Chess`) + 1 commercial database (`ChessBase`).
  - **Related `lore` items documenting the Quincy Wargame lineage:** 2 (`odell2022active` / `odellndactive`, and `cancian2023first`).
- **AI/software tools, organizations, and people (Section C):** Recorded exhaustively below (including Matt Cancian's own works in `lore`, e.g., `cancian2023first`, `cancian2025what`).

> **Note on slide numbering:** `HexCombat.html` contains 16 `<div class="slide">` elements in presentation order (numbered 1–16 below), each labeled in the HTML source with an internal comment ID (e.g., `Slide 2.5a`). Three HTML comments denote slides moved out of the main deck (`Slide 2.5c`, `Slide 4.5`, `Slide 3.5`); no content from those moved slides remains in `HexCombat.html`.

---

## A. Cited Literature (Books, Articles, Reports, Dissertations)

### 1. Perla (1990) — *The Art of Wargaming*
- **Full citation:** Perla, Peter P. *The Art of Wargaming: A Guide for Professionals and Hobbyists*. Annapolis, MD: Naval Institute Press, 1990.
- **HexCombat slide(s):**
  - Slide 3 (`Slide 2.5a`, "The DOD Practitioner Tradition"): *"Wargaming is an experiment in human interaction. Without human players there may be a model, but there is no game."* — attributed to `Perla, The Art of Wargaming, 1990` (p. 274; note Perla's formal definition of a wargame also appears on p. 164 as cited in `weuve2004wargame`, p. 7).
  - Slide 14 (`Slide 9.3`, "Bicycling With Chainsaws"): *"And by Perla’s definition this is a model, not a game."*
- **In `lore` library:** **No** (as a standalone item; `lore lookup` returned `present: false`). Extensively cited and quoted inside `weuve2004wargame`, `rubel2006epistemology`, `perla2011wargaming`, and `reddie2018nextgeneration`. Related Perla items in `lore`: `perla2011wargaming`, `perla2016hear`, `perla2017peter`, `perla2019rolling`.
- **Source note:** [perla-1990.md](perla-1990.md)

### 2. Perla & McGrady (2011) — "Why Wargaming Works"
- **Full citation:** Perla, Peter P., and ED McGrady. "Why Wargaming Works." *Naval War College Review* 64, no. 3 (Summer 2011): 111–130. https://digital-commons.usnwc.edu/nwc-review/vol64/iss3/8.
- **HexCombat slide(s):**
  - Slide 3 (`Slide 2.5a`, "The DOD Practitioner Tradition"): *"a synthetic experience … more akin to real-life experience than to reading a novel or watching a video."* — attributed to `Perla & McGrady, 2011` (p. 112 in printed journal; PDF page 3).
  - Slide 15 (`Slide 9.4`, "Part of a Larger Whole"): Comparison table row `Perla, McGrady` | Object: `Human decisions` | Adjudication: `Expert judgment`.
- **In `lore` library:** **Yes** — `perla2011wargaming` (`/var/home/qyfs/Projects/lore-library/items/perla2011wargaming`).
- **Source note:** [perla-mcgrady-2011.md](perla-mcgrady-2011.md)

### 3. Weuve et al. (2004) — *Wargame Pathologies*
- **Full citation:** Weuve, Christopher A., Peter P. Perla, Michael C. Markowitz, Robert Rubel, Stephen Downes-Martin, Michael Martin, and Paul V. Vebber. *Wargame Pathologies*. Research Memorandum CRM D0010866.A1/Final. Alexandria, VA: CNA Corporation / U.S. Naval War College, September 2004. https://doi.org/10.21236/ADA596774; http://www.dtic.mil/docs/citations/ADA596774.
- **HexCombat slide(s):**
  - Slide 3 (`Slide 2.5a`, "The DOD Practitioner Tradition"): `a player is “a human decisionmaker in a game” — beware the “spoil-sports who destroy the magic circle.”` — attributed to `Weuve et al., Wargame Pathologies, 2004` (p. 7 and p. 30 in report; PDF pp. 11 and 35). Note: "magic circle" is borrowed via Katie Salen and Eric Zimmerman (*Rules of Play*, 2004) from Johan Huizinga (*Homo Ludens*, 1955).
- **In `lore` library:** **Yes** — `weuve2004wargame` (`/var/home/qyfs/Projects/lore-library/items/weuve2004wargame`).
- **Source note:** [weuve-2004.md](weuve-2004.md)

### 4. Rubel (2006) — "The Epistemology of War Gaming"
- **Full citation:** Rubel, Robert C. "The Epistemology of War Gaming." *Naval War College Review* 59, no. 2 (Spring 2006): 108–127. https://digital-commons.usnwc.edu/nwc-review/vol59/iss2/8.
- **HexCombat slide(s):**
  - Slide 3 (`Slide 2.5a`, "The DOD Practitioner Tradition"): `wargaming “is still more a craft than a discipline.”` — attributed to `Rubel, The Epistemology of War Gaming, 2006` (p. 109 and pull-quote on p. 123; PDF pp. 3 and 17).
- **In `lore` library:** **Yes** — `rubel2006epistemology` (`/var/home/qyfs/Projects/lore-library/items/rubel2006epistemology`). Related Rubel items in `lore`: `rubel2018future`, `rubel2022make`.
- **Source note:** [rubel-2006.md](rubel-2006.md)

### 5. Bloomfield & Padelford (1959) — "Teaching Note: Three Experiments in Political Gaming"
- **Full citation:** Bloomfield, Lincoln P., and Norman J. Padelford. "Teaching Note: Three Experiments in Political Gaming." *American Political Science Review* 53, no. 4 (December 1959): 1105–1115. https://doi.org/10.2307/1952078; https://www.jstor.org/stable/1952078.
- **HexCombat slide(s):**
  - Slide 4 (`Slide 2.5b`, "The Social-Science Turn"): *"A 1959 pedigree. Political gaming entered the discipline at MIT — could expert role-play yield 'significant predictive indications' about a real crisis?"* — listed in footer `Bloomfield & Padelford 1959` (quote on p. 1106; PDF p. 2).
  - Slide 15 (`Slide 9.4`, "Part of a Larger Whole"): *"A problem of limited war might conceivably be played through successive political and military phases, each utilizing the most appropriate gaming techniques but each also forming part of a larger whole."* — attributed to `Bloomfield & Padelford, 1959` (p. 1114; PDF p. 10).
- **In `lore` library:** **Yes** — `bloomfield1959teaching` (`/var/home/qyfs/Projects/lore-library/items/bloomfield1959teaching`).
- **Source note:** [bloomfield-padelford-1959.md](bloomfield-padelford-1959.md)

### 6. Reddie et al. (2018) — "Next-generation wargames"
- **Full citation:** Reddie, Andrew W., Bethany L. Goldblum, Kiran Lakkaraju, Jason Reinhardt, Michael Nacht, and Laura Epifanovskaya. "Next-generation wargames: Technology enables new research designs, and more data." *Science* 362, no. 6421 (December 21, 2018): 1362–1364. https://doi.org/10.1126/science.aav2135.
- **HexCombat slide(s):**
  - Slide 4 (`Slide 2.5b`, "The Social-Science Turn"): Listed in footer `Bloomfield & Padelford 1959 · Reddie et al. 2018 · Lin-Greenberg, Pauly & Schneider 2022`.
- **In `lore` library:** **Yes** — `reddie2018nextgeneration` (`/var/home/qyfs/Projects/lore-library/items/reddie2018nextgeneration`). Related Reddie items in `lore`: `reddie2023evidence`, `reddie2024taiwan`.
- **Source note:** [reddie-2018.md](reddie-2018.md)

### 7. Lin-Greenberg, Pauly & Schneider (2022) — "Wargaming for International Relations research"
- **Full citation:** Lin-Greenberg, Erik, Reid B.C. Pauly, and Jacquelyn G. Schneider. "Wargaming for International Relations research." *European Journal of International Relations* 28, no. 1 (2022): 83–109. https://doi.org/10.1177/13540661211064090. (Working paper version: "Wargaming for Political Science Research," SSRN 3676665, 2021.)
- **HexCombat slide(s):**
  - Slide 4 (`Slide 2.5b`, "The Social-Science Turn"): *"Critically, the value of wargames is not in determining outcomes, but in shedding light on how decisionmakers arrived at those outcomes."* — attributed to `Lin-Greenberg, Pauly & Schneider, EJIR 2022, pg. 91` (verified at p. 91; PDF p. 9).
  - Slide 15 (`Slide 9.4`, "Part of a Larger Whole"): Comparison table row `Lin-Greenberg, Pauly, Schneider` | Object: `Human decisions` | Adjudication: `Experimental control`.
- **In `lore` library:** **Yes** — `lingreenberg2022wargaming` (`/var/home/qyfs/Projects/lore-library/items/lingreenberg2022wargaming`), plus working paper `lingreenberg2021wargaming`.
- **Source note:** [lin-greenberg-2022.md](lin-greenberg-2022.md)

### 8. Tecott & Halterman (2021) — "The Case for Campaign Analysis"
- **Full citation:** Tecott, Rachel, and Andrew Halterman. "The Case for Campaign Analysis: A Method for Studying Military Operations." *International Security* 45, no. 4 (Spring 2021): 44–83. https://doi.org/10.1162/isec_a_00408.
- **HexCombat slide(s):**
  - Slide 5 (`Slide 2.5b`, "Isn't That Campaign Analysis?"): `The first step of campaign analysis is to “formulate a question with a precise outcome.”` — attributed to `Tecott & Halterman, The Case for Campaign Analysis` (manuscript PDF in `lore`, p. 8; published pagination `[UNVERIFIED]` against manuscript p. 8).
  - Slide 11 (`Slide 7`, "Where the Invasion Culminates"): *"Many critical variables cannot be estimated with precision… the method is explicitly designed to facilitate valid inference in the face of uncertainty."* — attributed to `Tecott & Halterman` (manuscript PDF in `lore`, p. 4).
- **In `lore` library:** **Yes** — `tecott2021case` (`/var/home/qyfs/Projects/lore-library/items/tecott2021case`; contains October 19, 2020 accepted manuscript PDF and HTML).
- **Source note:** [tecott-halterman-2021.md](tecott-halterman-2021.md)

### 9. Anderson & Press (2025) — "Access Denied?"
- **Full citation:** Anderson, Nicholas D., and Daryl G. Press. "Access Denied? The Sino-American Contest for Military Primacy in Asia." *International Security* 50, no. 1 (Summer 2025): 118–151. https://doi.org/10.1162/ISEC.a.7. (Earlier manuscript: "Access Denied? Air Power vs. A2/AD in Maritime East Asia," 2024.)
- **HexCombat slide(s):**
  - Slide 5 (`Slide 2.5b`, "Isn't That Campaign Analysis?"): `Anderson & Press (2025) — is cratering runways worth the missiles? No — the PLARF buys more by hitting shelters and parking areas.` (Discussed on pp. 133–134 / PDF pp. 16–17).
- **In `lore` library:** **Yes** — `anderson2025access` (`/var/home/qyfs/Projects/lore-library/items/anderson2025access`), plus `anderson2024access` (technical appendix / 2024 manuscript).
- **Source note:** [anderson-press-2025.md](anderson-press-2025.md)

### 10. Lostumbo et al. (2016) — *Air Defense Options for Taiwan*
- **Full citation:** Lostumbo, Michael J., David R. Frelinger, James Williams, and Barry Wilson. *Air Defense Options for Taiwan: An Assessment of Relative Costs and Operational Benefits*. Research Report RR-1051-OSD. Santa Monica, CA: RAND Corporation, 2016. ISBN 978-0-8330-8910-6. https://www.rand.org/pubs/research_reports/RR1051.html.
- **HexCombat slide(s):**
  - Slide 5 (`Slide 2.5b`, "Isn't That Campaign Analysis?"): `Lostumbo et al. (2016) — which air-defense force buys Taiwan the most? SAMs over fighters.`
- **In `lore` library:** **Yes** — `lostumbo2016defense` (`/var/home/qyfs/Projects/lore-library/items/lostumbo2016defense`).
- **Source note:** [lostumbo-2016.md](lostumbo-2016.md)

### 11. Heginbotham et al. (2015) — *The U.S.-China Military Scorecard*
- **Full citation:** Heginbotham, Eric, Michael Nixon, Forrest E. Morgan, Jacob L. Heim, Jeff Hagen, Sheng Tao Li, Jeffrey Engstrom, Martin C. Libicki, Paul DeLuca, David A. Shlapak, David R. Frelinger, Burgess Laird, Kyle Brady, and Lyle J. Morris. *The U.S.-China Military Scorecard: Forces, Geography, and the Evolving Balance of Power, 1996–2017*. Research Report RR-392-AF. Santa Monica, CA: RAND Corporation, 2015. ISBN 978-0-8330-8219-0. https://www.rand.org/pubs/research_reports/RR392.html.
- **HexCombat slide(s):**
  - Slide 5 (`Slide 2.5b`, "Isn't That Campaign Analysis?"): `Heginbotham et al. (2015) — ten analyses, one per mission area, each scored on its own` + Quote: *"Perhaps the most direct follow-on to this study would be the creation of a unified model to assess the interrelationships between the different scorecards."* — attributed to `Heginbotham et al., The U.S.-China Military Scorecard (RAND, 2015), 355` (verified on printed p. 355; PDF p. 395).
- **In `lore` library:** **Yes** — `heginbotham2015uschina` (`/var/home/qyfs/Projects/lore-library/items/heginbotham2015uschina`).
- **Source note:** [heginbotham-2015.md](heginbotham-2015.md)

### 12. Allis (1994) — *Searching for Solutions in Games and Artificial Intelligence*
- **Full citation:** Allis, L. Victor (Louis Victor). *Searching for Solutions in Games and Artificial Intelligence*. PhD diss., Rijksuniversiteit Limburg (Maastricht University), 1994. ISBN 90-9007488-0.
- **HexCombat slide(s):**
  - Slide 6 (`Slide 2.5d-I`, "The Accounting Problem"): Under `Chess — the best case`: `32 pieces · 64 squares · Fully deterministic, fully known rules · ~10^44 legal positions · Incalculable by brute force. Allis, 1994.` (Note: exact upper-bound vs. exact reachable position count in Allis 1994 vs. later Tromp/Österlund refinements `[UNVERIFIED]` without inspecting Allis 1994 directly.)
- **In `lore` library:** **No** (`lore lookup` returned `present: false`).
- **Source note:** [allis-1994.md](allis-1994.md)

---

## B. Games, Simulations, and Analytical Software Mentioned

| Name | Type / Description in HexCombat | Slide(s) | In `lore` / Related Records |
|---|---|---|---|
| **HexCombat** | Turn-based, rigidly adjudicated hex-and-counter campaign wargame of a PLA invasion of Taiwan, chaining 4 campaign-analysis models (IJFS/Fires, Anti-ship & Mine Warfare / Crossing, Amphibious Offload, Ground Combat & Supply) and played by LLMs at N = 1,000 iterations ("outcome wargaming"). | Slides 1, 9, 10, 11, 12, 14, 15, 16 | **No** (the project/presentation itself; see Chapter 4–5 of this book). |
| **Quincy Wargame** | Manual/hybrid operational wargame of U.S.–China/Taiwan conflict; Slide 6 cites `2,500 counters — 78× chess's pieces` and `126 pages of stochastic rules developed over years`. Designed by Matthew Cancian and Eric Heginbotham for the Quincy Institute's *Active Denial* project (2022) and later adapted/evolved into the CSIS Taiwan invasion wargame (2023). | Slide 6 (`2.5d-I`) | **Related reports in `lore`:** `odell2022active` (pp. 307–309 confirms >2,500 counters by Cancian & Heginbotham) and `cancian2023first` (p. 2 describes >2,500 counters and a 70-page umpire manual; the 126-page figure in Slide 6 is `[UNVERIFIED]` in published reports and likely reflects the expanded/working rulebook). See [quincy-wargame-2022.md](quincy-wargame-2022.md). |
| **Chess** | Benchmark deterministic two-player game (32 pieces, 64 squares, ~10^44 legal positions) used to illustrate combinatorial explosion and why complex games are analyzed via play rather than exhaustive enumeration. | Slides 6 (`2.5d-I`), 7 (`2.5d-II`) | **No** (general reference game; Allis 1994 cited for intractability). |
| **ChessBase** | Commercial chess database / opening-book software, shown in Slide 7 image alt-text (`ChessBase opening book: each candidate move listed with the number of games played, the score, average player ratings, and a win-draw-loss bar`). | Slide 7 (`2.5d-II`) | **No**. |

---

## C. Authors, Practitioners, Organizations, AI Tools, and Metadata URLs

### People Mentioned
- **Matt Cancian** (Matthew Cancian) — Presentation author; listed as `Associate Professor, Naval War College` (Slides 1, 16). Related works in `lore`: `cancian2023first` (with Mark F. Cancian and Eric Heginbotham), `cancian2025what`.
- **Eric** — Mentioned on Slide 8 (`Slide 4.15`): *"Tracked ship purchases and arrivals; then Eric hand-jammed them into his combat spreadsheet."* Likely refers to Eric Heginbotham (`heginbotham2015uschina`, `odell2022active`, `cancian2023first`) `[UNVERIFIED]`.

### Organizations & Venues Mentioned
- **U.S. Naval War College (NWC)** — Slides 1, 16 (Cancian's affiliation; also institutional home of `rubel2006epistemology`, `perla2011wargaming`, and co-author of `weuve2004wargame`).
- **U.S. Department of Defense (DOD)** — Slides 2, 3 ("DOD practitioners", "The DOD Practitioner Tradition").
- **Massachusetts Institute of Technology (MIT)** — Slide 4 (`Political gaming entered the discipline at MIT`).
- **RAND Corporation (RAND)** — Slide 5 (`Heginbotham et al., The U.S.-China Military Scorecard (RAND, 2015), 355`; also publisher of `lostumbo2016defense`).
- ***European Journal of International Relations* (*EJIR*)** — Slide 4 (`Lin-Greenberg, Pauly & Schneider, EJIR 2022, pg. 91`).
- **Military actors referenced in examples/models:** **PLA** (People's Liberation Army), **PLARF** (PLA Rocket Force), **ROC** (Republic of China / Taiwan) — Slides 1, 5, 9, 11, 12.

### AI & Software Tools Mentioned
- **`deepseek-v4-flash`** — Slide 1 (shown as `agent_model: deepseek-v4-flash` playing `Red Commander`).
- **ChatGPT** — Slide 8 (`Then: One Model — ChatGPT to reason about a workbook`).
- **GitHub Copilot** — Slide 8 (`Next: Two Models, Manual Link — Github Copilot to link two models together in a Python dashboard`).
- **Local LLM** — Slide 8 (`Now: Federation of models — Multiple terminals, git workflow, local LLM, a slave to my research assistants`).

### Non-Bibliographic URLs in `HexCombat.html`
The HTML `<head>` embeds two open-source font licenses (Inter and Outfit) and standard SVG XML namespace declarations; no bibliographic hyperlinks (`<a href=...>`) appear anywhere in the slide body:
- `https://github.com/rsms/inter` (Inter font license comment in `<head>`)
- `https://github.com/Outfitio/Outfit-Fonts` (Outfit font license comment in `<head>`)
- `https://scripts.sil.org/OFL` (SIL Open Font License v1.1 URL in `<head>`)
- `http://www.w3.org/2000/svg` (inline SVG namespace on Slides 6, 11, 12)

---

## D. Complete Slide-by-Slide Map of `HexCombat.html`

| # | HTML Comment Label | Slide Heading | Sources, Quotes, Games, Orgs, Tools Appearing |
|---|---|---|---|
| 1 | `Slide 1: Cover Action` | *Bicycling With Chainsaws* | Matt Cancian (Naval War College); `deepseek-v4-flash` (Red Commander); HexCombat map & action log (PLA/ROC, Taichung Port). |
| 2 | `Slide 2: Introduction` | *Extending Campaign Analysis With Wargames* | DOD practitioners & social scientists; manual boardgame image (`Manual Boardgame`). |
| 3 | `Slide 2.5a` | *The DOD Practitioner Tradition* | **Perla (1990)** quote; **Perla & McGrady (2011)** quote; **Weuve et al. (2004)** quote ("magic circle"); **Rubel (2006)** quote. |
| 4 | `Slide 2.5b` | *The Social-Science Turn* | **Bloomfield & Padelford (1959)** + MIT + quote ("significant predictive indications"); **Reddie et al. (2018)**; **Lin-Greenberg, Pauly & Schneider (2022, *EJIR*, pg. 91)** quote. |
| 5 | `Slide 2.5b` | *Isn't That Campaign Analysis?* | **Tecott & Halterman (2021)** quote; **Anderson & Press (2025)** (PLARF runway vs. shelter/parking strikes); **Lostumbo et al. (2016)** (Taiwan SAMs vs. fighters); **Heginbotham et al. (2015, RAND, p. 355)** quote. |
| 6 | `Slide 2.5d-I` | *The Accounting Problem* | **Chess** (~10^44 legal positions) & **Allis (1994)**; **Quincy Wargame** (2,500 counters, 126 pages of stochastic rules). |
| 7 | `Slide 2.5d-II` | *The Need For Games* | **Chess**; **ChessBase** opening book; grandmaster annotation vs. millions-of-games statistics vs. rigid wargame adjudication bottleneck. |
| 8 | `Slide 4.15` | *From One Model to Many* | **ChatGPT**; **GitHub Copilot**; local LLM; "Eric" (hand-jamming ship tracker outputs into combat spreadsheet). |
| 9 | `Slide 4.6` | *If You Can't Read the Code, Read the War* | HexCombat / Taiwan invasion model (ROC off-island strikes threshold: ~500 bug vs. 14; golden scenario validation). |
| 10 | `Slide 3` | *Deep Simulation Mechanics* | HexCombat's 5 mechanics: IJFS, Anti-Ship & Mine Warfare, Amphibious Offload, Ground Combat, Supply System. |
| 11 | `Slide 7` | *Where the Invasion Culminates* | **Tecott & Halterman (2021)** quote ("valid inference in the face of uncertainty"); HexCombat offload sweep (2,060 t/day culmination). |
| 12 | `Slide 9.1` | *An LLM Is Giving the Orders.* | HexCombat scripted policy (N=30) vs. LLM vs. LLM (N=30) victory-margin experiment (Δ median −3, K–S D=0.37, p=0.035). |
| 13 | `Slide 9.2` | *Show Me the Player Who Did the Read-Aheads* | Human expert players vs. LLM model preparation/endurance comparison (no named external citation). |
| 14 | `Slide 9.3` | *Bicycling With Chainsaws* | **Perla (1990)** ("And by Perla's definition this is a model, not a game"); epistemological limits of LLM Red players and retired-colonel Red players. |
| 15 | `Slide 9.4` | *Part of a Larger Whole* | Synthesis table: **Perla & McGrady**, **Lin-Greenberg, Pauly & Schneider**, **Outcome wargaming (N=1,000)**; **Bloomfield & Padelford (1959)** quote. |
| 16 | `Slide 10` | *The whole argument, in one sentence* | Chained campaign-analysis models (Fires → Crossing → Offload → Ground, 1,000 runs); Matt Cancian, Naval War College. |
