# Quincy Wargame (2022) / CSIS Taiwan Wargame (2023)

- **Primary references in `lore`:**
  - Odell, Rachel Esplin, Eric Heginbotham, John Culver, Eric Gomez, Brian Killough, Steven Kosiak, Jessica Lee, Brad Martin, Mike Mochizuki, and Michael Swaine. *Active Denial: A Roadmap to a More Effective, Stabilizing, and Sustainable U.S. Defense Strategy in Asia*. Quincy Paper No. 8. Washington, DC: Quincy Institute for Responsible Statecraft, June 2022 (Appendix on wargames designed by Matthew Cancian and Eric Heginbotham, pp. 307–309). **Lore ID:** `odell2022active` (`/var/home/qyfs/Projects/lore-library/items/odell2022active`).
  - Cancian, Mark F., Matthew Cancian, and Eric Heginbotham. *The First Battle of the Next War: Wargaming a Chinese Invasion of Taiwan*. Washington, DC: Center for Strategic and International Studies (CSIS), January 2023. **Lore ID:** `cancian2023first` (`/var/home/qyfs/Projects/lore-library/items/cancian2023first`).
- **HexCombat slide(s):** Slide 6 (`Slide 2.5d-I`, "The Accounting Problem") — explicitly labeled `Quincy Wargame — What linked models look like`. (Also informs Slide 2's `Manual Boardgame` photo and Slide 8's reference to `Eric` hand-jamming spreadsheet inputs.)

## Core Argument & Design Significance
In the Appendix to *Active Denial* (2022), Matthew Cancian and Eric Heginbotham describe an operational manual/hybrid wargame simulating a U.S.–China war in the Western Pacific across a detailed Northeast Asia map with **more than 2,500 individual counters** representing ground forces, aircraft, warships, SAMs, and land-attack missiles (`odell2022active`, pp. 307–309). They characterize wargames as "essentially campaign models that pause the action at regular intervals to allow human players to redirect forces and issue orders" (p. 307). Building on that architecture, the 2023 CSIS study (`cancian2023first`, p. 2) ran **24 iterations** of a Taiwan invasion wargame using >2,500 counters, a 5-by-6-foot Western Pacific map plus a Taiwan ground map, die rolls, combat-results tables, computer aids, and a 70-page umpire ruleset derived from historical analogies (Normandy, Okinawa, Falklands) and operations research. `HexCombat.html` Slide 6 refers to the Quincy Wargame as comprising 2,500 counters (78× chess's pieces) and "126 pages of stochastic rules developed over years" *(note: the 126-page rulebook figure appears on Slide 6 and is `[UNVERIFIED]` in the published `odell2022active` / `cancian2023first` reports, which cite 70 pages of umpire rules in the 2023 CSIS project)*.

## Key Quotes
- **From `HexCombat.html` (Slide 6 / `2.5d-I`):**
  > “Quincy Wargame — What linked models look like: 2,500 counters — 78× chess's pieces; 126 pages of stochastic rules developed over years.”
- **From `odell2022active` (pp. 307–309 / PDF p. 309):**
  > “Before describing the game play and outcomes, it is important to note that war games are essentially campaign models that pause the action at regular intervals to allow human players to redirect forces and issue orders. ... The game contains more than 2,500 individual counters to represent ground forces, aircraft, warships, surface-air-missiles, and land-attack missiles. Matthew Cancian and Eric Heginbotham established unit parameters and mechanics following months of operations research...”
- **From `cancian2023first` (p. 2 / PDF p. 8):**
  > “In this way, the results of combat in the wargame were determined by analytically based rules instead of by personal judgment. The same set of rules applied to the first iteration and to the last iteration, ensuring consistency. ... In all, 24 iterations of the game mapped the contours of the conflict...”

## How `HexCombat` Uses It
- **Slide 6 (`2.5d-I`):** Contrasts the Quincy Wargame directly against Chess to illustrate the staggering scale and manual adjudication burden of chaining real campaign-analysis models together—explaining why playing even dozens of iterations manually takes months/years and why "there is no chance of playing millions of rigidly-adjudicated wargames" (Slide 7) without automating adjudication and command decisions.

## Contribution to Chapter 2 (Wargaming Theory)
1. **Concrete bridge from campaign analysis to wargaming:** Shows what happens empirically when analysts actually link air, missile, naval, and ground models into one playable system (2,500+ counters, multi-page stochastic rulebooks).
2. **Empirical benchmark for the iteration ceiling:** Even an extraordinarily well-resourced manual rigid-rule project (`cancian2023first`) topped out at 24 iterations—demonstrating the exact human-time bottleneck that motivates AI-assisted architecture and LLM commanders in Chapters 4–5.
