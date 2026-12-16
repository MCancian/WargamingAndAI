# Reddie et al. (2018) — "Next-generation wargames"

- **Citation:** Reddie, Andrew W., Bethany L. Goldblum, Kiran Lakkaraju, Jason Reinhardt, Michael Nacht, and Laura Epifanovskaya. "Next-generation wargames: Technology enables new research designs, and more data." *Science* 362, no. 6421 (December 21, 2018): 1362–1364. https://doi.org/10.1126/science.aav2135.
- **Lore library status:** **Present** — `reddie2018nextgeneration` (`/var/home/qyfs/Projects/lore-library/items/reddie2018nextgeneration`).
- **HexCombat slide(s):** Slide 4 (`Slide 2.5b`, "The Social-Science Turn").

## Core Argument
Published in *Science*, Reddie et al. argue that traditional analog wargames—whether exploratory seminar games or structured tabletop exercises—created a "theory-rich, data-poor" scholarly environment because small player pools, heavy logistical overhead (e.g., RAND's Sigma II-64), and single playthroughs prevented statistical inference and replication. They survey three ways to generate quantitative data from games: (1) mining archival wargame records (citing Reid Pauly and Jacquelyn Schneider), (2) treating commercial multiplayer games like *World of Warcraft* or *EVE Online* as natural experiments or custom "mods," and (3) building custom digital experimental platforms from scratch—exemplified by the Project on Nuclear Gaming (PONG) and its online *SIGNAL* game—to run large-*n* randomized treatments and pair gameplay logs with machine learning and inverse reinforcement learning. They caution that online experimental games face laboratory effects, non-expert vs. expert validity gaps, and external validity challenges.

## Key Quotes
- **On the "theory-rich, data-poor" problem (`reddie2018nextgeneration`, p. 1362–1363 / PDF p. 1–2):**
  > “Instead, both policy-makers and scholars have tended to focus upon process-oriented investigations of behavior inside of the game environment (for example, analyzing the dialogue between players to achieve exploratory insights) rather than utilizing each game as a unit of analysis for causal inference.” (p. 1362)
  > “In sum, computer-based simulations, exploratory games, and structured exercises have led to a theory-rich, but data-poor, environment for scholarly inquiry.” (p. 1363)
- **On digital experimental platforms & AI (`reddie2018nextgeneration`, p. 1364 / PDF p. 3):**
  > “These data might be leveraged to create autonomous agents that are representative of various player strategies in the training data as well as serve as venues for human-machine and machine-machine gameplay.”
  > “Although an ability to reliably predict the actions of adversaries and the outcomes of conflict remains unlikely, new types of experimental tools have the potential to shed light on dynamics that have thus far existed only in theory.”

## How `HexCombat` Uses It
- **Slide 4 (`2.5b`):** Cited in the social-science lineage (`Bloomfield & Padelford 1959 · Reddie et al. 2018 · Lin-Greenberg, Pauly & Schneider 2022`) to represent the modern experimental/digital turn in academic wargaming—bringing treatments, replication, and large-*n* data collection to games while still keeping *human decision-makers* as the primary object of study.

## Contribution to Chapter 2 (Wargaming Theory)
1. **Technological shift & large-*n* gaming:** Explains how digital game architectures broke the single-playthrough barrier for experimental IR research.
2. **Causal inference unit of analysis:** Highlights the shift from qualitative process observation to treating each game iteration as a unit of analysis for causal inference—a step HexCombat extends to operational campaign outcomes.
3. **Bridge to AI agents:** Explicitly anticipates machine-machine gameplay and autonomous player models, while underscoring the enduring external-validity gap between game agents and real adversaries.
