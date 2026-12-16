# Tecott & Halterman (2021) — "The Case for Campaign Analysis"

- **Citation:** Tecott, Rachel, and Andrew Halterman. "The Case for Campaign Analysis: A Method for Studying Military Operations." *International Security* 45, no. 4 (Spring 2021): 44–83. https://doi.org/10.1162/isec_a_00408.
- **Lore library status:** **Present** — `tecott2021case` (`/var/home/qyfs/Projects/lore-library/items/tecott2021case`; contains October 19, 2020 accepted manuscript PDF & HTML).
- **HexCombat slide(s):** Slide 5 (`Slide 2.5b`, "Isn't That Campaign Analysis?") and Slide 11 (`Slide 7`, "Where the Invasion Culminates").

## Core Argument
Tecott and Halterman formalize *campaign analysis* as a distinct social-science methodology—separate from abstract operations research, multi-purpose DOD modeling/simulation, formal game theory, and holistic net assessment. Campaign analysis uses transparent, logically rigorous models and explicit uncertainty management to answer discrete questions about specific military operations (often framed as "sufficiency" tests). They codify six steps: (1) formulate a question with a precise outcome, (2) define a political scenario, (3) construct and defend a model, (4) assign parameter values, (5) conduct sensitivity analysis, and (6) interpret and present results. They make two major methodological recommendations: treat the *model itself* as a central scholarly contribution, and replace ad hoc "best/worst case" parameter guesses with an "input distribution approach" (propagating parameter uncertainty via Monte Carlo simulation). Crucially, they note that campaign analysis is easiest for short or single-move operations and grows vastly harder when many sequential human decision forks interact.

## Key Quotes
- **From `HexCombat.html` (Slide 5 / `2.5b`) and `tecott2021case` (manuscript p. 8; published journal page `[UNVERIFIED]`):**
  > “Researchers conducting campaign analysis 1) formulate a question with a precise outcome, 2) define a political scenario, 3) construct and defend a model that represents the military operation within that scenario and outputs the outcome that answers the question, 4) sets values for model parameters, 5) runs the model with sensitivity analysis, and 6) interprets and presents the results of the analysis.”
- **From `HexCombat.html` (Slide 11 / `7`) and `tecott2021case` (manuscript p. 4):**
  > “Military operations are difficult to model well, and many critical variables cannot be estimated with precision. ... The method of campaign analysis that we formalize in this paper is explicitly designed to facilitate valid inference in the face of uncertainty.”
- **On multi-move decision forks (`tecott2021case`, manuscript p. 11):**
  > “Questions that require analysis of many interactions are more difficult to study than short or single move operations, as each decision point creates a fork in the path to an outcome. The more interactions an operation has, the more difficult it will be for the researcher to answer the question with enough confidence to make the effort worthwhile.”

## How `HexCombat` Uses It
- **Slide 5 (`2.5b`):** Establishes that campaign analysis *does* study outcomes—via precise questions—but normally isolates single mission areas rather than full multi-domain operational campaigns.
- **Slides 10–11 (`Slide 3` & `Slide 7`):** HexCombat explicitly borrows Tecott & Halterman's two recommendations as slide banners: *"Recommendation 1 — the model as the contribution"* (Slide 10, presenting the 5 chained simulation mechanics) and *"Recommendation 2 — sensitivity analysis"* (Slide 11, quoting "valid inference in the face of uncertainty" alongside the beach offload throughput sweep finding culmination at ~2,060 t/day).

## Contribution to Chapter 2 (Wargaming Theory)
1. **Bridging campaign analysis and wargaming:** Explains both the power of transparent, outcome-focused campaign models and why traditional campaign analysis stops short of multi-turn operational campaigns (branching decision forks).
2. **Model-as-contribution & sensitivity analysis:** Establishes the methodological standard for treating simulation mechanics transparently and sweeping uncertain parameters to identify tipping points rather than fragile point estimates.
3. **Distinguishing neighboring methods:** Clearly separates wargaming from operations research, DOD M&S (TACWAR/STORM), formal game theory, and net assessment.
