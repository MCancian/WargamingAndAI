# Allis (1994) — *Searching for Solutions in Games and Artificial Intelligence*

- **Citation:** Allis, L. Victor (Louis Victor). *Searching for Solutions in Games and Artificial Intelligence*. PhD diss., Rijksuniversiteit Limburg (Maastricht University), 1994. ISBN 90-9007488-0.
- **Lore library status:** Not present in `/var/home/qyfs/Projects/lore-library` (`lore lookup` returned `present: false`).
- **HexCombat slide(s):** Slide 6 (`Slide 2.5d-I`, "The Accounting Problem").

## Core Argument
Allis's doctoral dissertation is a foundational work in artificial intelligence and combinatorial game theory. It formalizes a three-tier taxonomy of what it means for a two-player perfect-information game to be "solved" (*ultra-weakly*, *weakly*, and *strongly* solved), introduces Proof-Number Search (PNS) and Threat-Space Search, and classifies games by their *state-space complexity* (number of legal positions) and *game-tree complexity* (size of the search tree). While simpler games such as Connect Four or Qubic could be solved by exhaustive or proof-number search, chess—despite having only 32 pieces on 64 squares and fully known deterministic rules—possesses an astronomically large state space (around $10^{44}$ legal positions, with a game-tree complexity far larger still), rendering brute-force enumeration computationally impossible. *(Note: exact figure $\sim 10^{44}$ legal positions as printed in Allis 1994 vs. later exact bound $4.82 \times 10^{44}$ by Tromp/Österlund is `[UNVERIFIED]` against Allis's text itself.)*

## Key Quotes / Data Points
- **From `HexCombat.html` (Slide 6 / `2.5d-I`):**
  > “Chess — the best case: 32 pieces · 64 squares · Fully deterministic, fully known rules · ~10^44 legal positions · Incalculable by brute force. Allis, 1994.”
  > “Chess isn’t solved by enumeration — it’s analyzed by playing games.”

## How `HexCombat` Uses It
- **Slide 6 (`2.5d-I`):** Establishes a *fortiori* mathematical boundary for wargaming ("The Accounting Problem"). If even chess—fully deterministic, perfect information, 32 pieces, 64 squares—has $\sim 10^{44}$ positions and cannot be solved by brute-force enumeration, then chaining operational campaign models together into a stochastic, imperfect-information wargame (like the 2,500-counter Quincy Wargame) is vastly beyond analytical calculation. Therefore, linked models *must* be analyzed by playing games rather than solving closed-form equations.

## Contribution to Chapter 2 (Wargaming Theory)
1. **Why chaining models breaks analytical calculation:** Grounds the transition from static campaign-analysis spreadsheets to dynamic wargames in formal computational complexity rather than mere convenience.
2. **Analogy to chess analysis (Slides 6–7):** Connects combinatorial intractability to *how* intractable games are studied—either by expert move evaluation (Grandmasters, analogous to qualitative practitioner wargaming) or by large-sample statistical aggregation over millions of played games (ChessBase, analogous to high-iteration LLM outcome wargaming).
