# Weuve et al. (2004) — *Wargame Pathologies*

- **Citation:** Weuve, Christopher A., Peter P. Perla, Michael C. Markowitz, Robert Rubel, Stephen Downes-Martin, Michael Martin, and Paul V. Vebber. *Wargame Pathologies*. Research Memorandum CRM D0010866.A1/Final. Alexandria, VA: CNA Corporation / U.S. Naval War College, September 2004. https://doi.org/10.21236/ADA596774.
- **Lore library status:** **Present** — `weuve2004wargame` (`/var/home/qyfs/Projects/lore-library/items/weuve2004wargame`).
- **HexCombat slide(s):** Slide 3 (`Slide 2.5a`, "The DOD Practitioner Tradition").

## Core Argument
Produced jointly by CNA and the U.S. Naval War College's War Gaming Department, *Wargame Pathologies* diagnoses why professional military wargames fail. Defining a "healthy" game as one that meets *gameable* objectives and a "wargame pathology" as whatever causes it to fail, the authors introduce **Game Element Analysis (GEA)**—an expansion of Perla's (1990) anatomy into ten constituent elements: Objectives, Scenario, Database, Models, Rules and Procedures, Infrastructure, Participants (Players, Controllers, Observers), Analysis, Culture & Environment, and Audience(s). For each element, they catalog specific failure modes (e.g., pre-ordained outcomes, opaque models causing player disbelief or controller credulity, "spoil-sports" breaking the magic circle, BOGSATs masquerading as games, or "declaring victory" as analysis) and propose diagnostic questions for designers. Crucially, they argue that wargame analysis is "closer to analytical history than to scientific analysis" (p. 38) and should focus on why players made decisions rather than treating one-off games as scientific proof.

## Key Quotes
- **From `HexCombat.html` (Slide 3 / `2.5a`) and `weuve2004wargame` (pp. 7, 30 / PDF pp. 11, 35):**
  > “A player is a human decisionmaker in a game.” (p. 7)
  > “More problematic, spoil-sports tend to be nihilistic players who do not hesitate to destroy the magic circle.” (p. 30; borrowing "magic circle" from Salen & Zimmerman 2004 / Huizinga 1955, p. 7)
- **On wargame pathologies (`weuve2004wargame`, p. 9 / PDF p. 13):**
  > “1. A *healthy* game is a game that meets the objectives. 2. An *unhealthy* game is a game that does not meet the objectives. 3. A *wargame pathology* is the reason why #2 occurs instead of #1.”
- **On models and accuracy (`weuve2004wargame`, p. 22 / PDF p. 27):**
  > “What is crucial for wargaming, with its focus on creating as accurate a decisionmaking environment as possible, is that the models reflect our best-available understanding of the factors and conditions that affect the player’s decisionmaking process and his ability to gather and interpret information.”
- **On wargame analysis vs. scientific experiment (`weuve2004wargame`, p. 38 / PDF p. 43):**
  > “Wargame analysis that tries to treat wargames as sources of scientific evidence experiments is not generally useful, because of the nature of wargaming itself. ... In this way, good wargame analysis is closer to analytical history than to scientific analysis.”

## How `HexCombat` Uses It
- **Slide 3 (`2.5a`):** Quotes Weuve et al. to highlight both the practitioner insistence that players are human decision-makers and the fragility of human immersion ("spoil-sports who destroy the magic circle")—a vulnerability that AI agents alter (no fatigue, career risk, or nihilistic spoil-sport behavior, though with their own fidelity limits).

## Contribution to Chapter 2 (Wargaming Theory)
1. **Design theory taxonomy (GEA):** Gives Chapter 2 a structured, 10-element checklist for wargame design and a rigorous vocabulary for failure modes (objectives, models, rules, participants, analysis).
2. **Model opacity & validation:** Directly illuminates HexCombat's "If You Can't Read the Code, Read the War" problem (Slide 9): Weuve et al. warn against *opaque models leading to controller credulity* and models reused outside their design assumptions (p. 22–23).
3. **Human fragility vs. AI:** Frames human player pathologies (disengagement, aggression, spoil-sports, unverified preparation) as structural risks of traditional wargaming.
