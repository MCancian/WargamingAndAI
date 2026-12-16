# Rubel (2006) — "The Epistemology of War Gaming"

- **Citation:** Rubel, Robert C. "The Epistemology of War Gaming." *Naval War College Review* 59, no. 2 (Spring 2006): 108–127. https://digital-commons.usnwc.edu/nwc-review/vol59/iss2/8.
- **Lore library status:** **Present** — `rubel2006epistemology` (`/var/home/qyfs/Projects/lore-library/items/rubel2006epistemology`).
- **HexCombat slide(s):** Slide 3 (`Slide 2.5a`, "The DOD Practitioner Tradition").

## Core Argument
Robert Rubel (then chairman of the Naval War College's Wargaming Department) investigates what kind of knowledge wargames produce and under what conditions that knowledge is valid. Drawing on John Hanley's five-level spectrum of indeterminacy (none, statistical, stochastic, strategic, structural), Rubel argues that warfare is marked by *structural indeterminacy* and therefore requires a weakly structured tool like wargaming. Because of this, wargames produce *indicative*, conditional knowledge ("insights, not proofs") rather than definitive predictions—yet gaming still remains "more a craft than a discipline" lacking shared epistemological standards. Rubel analyzes *game artifacts* (simulation bugs, invalid or overly aggressive player behavior), adapts Clausewitz's *Kritik* to treat wargame outputs as "artificial military history," draws a sharp distinction between *rigidly assessed* and *freely assessed* games, and warns that single-run Monte Carlo dice games risk letting lucky rolls swamp capabilities unless iterated hundreds or thousands of times.

## Key Quotes
- **From `HexCombat.html` (Slide 3 / `2.5a`) and `rubel2006epistemology` (pp. 109, 123 / PDF pp. 3, 17):**
  > “War gaming, even after centuries of practice, is still more a craft than a discipline, and it is quite possible for rank amateurs, dilettantes, and con artists to produce large, expensive, and apparently successful but worthless or misleading games for unsuspecting sponsors.”
- **On indicative knowledge (`rubel2006epistemology`, p. 112 / PDF p. 6):**
  > “Perhaps the best way to characterize this conditionality is to say that knowledge produced by war games is indicative—that is, at its best it can indicate the possibilities of a projected warfare situation and certain potential cause-and-effect linkages.”
- **On rigidly assessed vs. freely assessed games (`rubel2006epistemology`, p. 120 / PDF p. 14):**
  > “We describe as ‘rigidly assessed’ those games that proceed strictly according to rules governing movement, detection, and combat. ... The game goes where the rules take it; if the rules and the combat-resolution tables are good representations of reality, the outcome constitutes artificial military history, and one can usefully work backward from outcomes and look for reasons.”
- **On Monte Carlo iteration limits (`rubel2006epistemology`, p. 122 / PDF p. 16):**
  > “It would be different if we contemplated a hundred or even a thousand iterations of the game; by looking at the most frequent outcomes, we might then place the ‘outliers’ in their proper perspective. ... However, most war games are conducted once, and thus the impact of outlying results arising from the peculiarity of Monte Carlo methods must be considered.”

## How `HexCombat` Uses It
- **Slide 3 (`2.5a`):** Uses Rubel's "more a craft than a discipline" quote to summarize the DOD tradition's self-critique—wargaming lacked a formal epistemological and methodological foundation.
- **Implicit theoretical bridge throughout `HexCombat`:** Rubel's 2006 discussion of rigidly assessed games and the need for 100–1,000 iterations to tame stochastic variance directly anticipates HexCombat's central move (Slides 7, 11, 15): running a rigidly adjudicated wargame *N = 1,000* times with LLMs to obtain distributions rather than single anecdotes.

## Contribution to Chapter 2 (Wargaming Theory)
1. **Epistemology & validity:** Supplies the core philosophical framework (Hanley's indeterminacy spectrum, indicative knowledge, Clausewitzian *Kritik*, artificial military history).
2. **Rigid vs. free adjudication:** Provides the exact conceptual distinction needed to classify HexCombat alongside 19th-century *starr* (rigid) Kriegsspiel and contrast it with seminar/umpire-driven games.
3. **The Monte Carlo dilemma:** Articulates why stochastic rules require large-N iteration—identifying the exact technological bottleneck that AI helps overcome.
