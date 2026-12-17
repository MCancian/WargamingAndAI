# Drafting Workflow and Proposal Format

This document defines how chapters in *Wargaming and AI* move from outline to reviewed prose, and specifies the **nested-bullet proposal format** required for all agent-proposed work. For source discovery, verification, and footnote formatting, see [sourcing.md](sourcing.md).

## 1. The Pipeline

Every chapter progresses through five stages:

1. **Outline (`chapters/NN-*/outline.md`)**
   Establishes the chapter's thesis, section breakdown, core themes, and candidate sources.
2. **Bullet Proposal (`chapters/NN-*/proposals/<nn>-<slug>.md`)**
   For a given section of `outline.md`, an agent (or author) produces a structured proposal using [templates/proposal.md](../templates/proposal.md). Every future paragraph is represented as one top-level topic-sentence bullet supported by footnoted evidence sub-bullets.
3. **Author Approval (`USER`)**
   The author (`USER`) reviews the proposal, cuts or reorders bullets, resolves open questions, and marks the proposal **approved** (recording decisions in the proposal file). **Agents do not draft or edit prose until `USER` approves the proposal or explicitly requests prose.**
4. **Prose Draft (`chapters/NN-*/drafts/<nn>-<slug>.md`)**
   Once the proposal is approved, `USER` writes the prose—or directs an agent to expand the approved bullets into prose. Every prose paragraph maps 1-to-1 to an approved top-level bullet, opens directly on its topic sentence, and preserves its verified footnotes. Assembled chapter drafts live at `chapters/NN-*/drafts/chapter.md` (when compiled).
5. **Review and Consistency Pass**
   Verify that every claim, quote, figure, and ZeroDay metric in the draft matches `sources/`, `lore-library`, and pinned repo artifacts; check footnote numbering, first-use acronyms, and cross-chapter consistency; and surface any remaining `[verify]` or `[UNVERIFIED]` flags to `USER`. When requested by `USER`, run an independent cross-family review before finalizing a chapter.

### Per-chapter file naming

| Folder / File | Naming convention | Example |
|---|---|---|
| Chapter outline | `outline.md` | `chapters/02-wargaming-theory/outline.md` |
| Source inventory & notes | `sources/bibliography.md`, `sources/<author-year>.md` | `chapters/02-wargaming-theory/sources/rubel-2006.md` |
| Working research notes | `notes/<topic>.md` | `chapters/04-ai-as-architect/notes/orchestration.md` |
| Section proposals | `proposals/<nn>-<slug>.md` (numbered to match `outline.md`) | `chapters/02-wargaming-theory/proposals/01-what-is-a-wargame.md` |
| Section & chapter drafts | `drafts/<nn>-<slug>.md`, `drafts/chapter.md` | `chapters/02-wargaming-theory/drafts/01-what-is-a-wargame.md` |
| Figures & asset log | `figures/README.md` + image files | `chapters/04-ai-as-architect/figures/README.md` |

## 2. The Bullet-Proposal Format (Required)

When proposing work for any section or paragraph, agents **must** write in nested bullet points rather than continuous draft prose:

1. **Top-level bullet = one future paragraph's topic sentence.**
   - Write each top-level bullet as a complete, declarative sentence that states the point of that future paragraph upfront (avoid backing into conclusions or writing shorthand topic labels).
   - Maintain strict **1-to-1 correspondence**: one top-level bullet equals one future paragraph.
2. **Sub-bullets = the research and evidence supporting that topic sentence.**
   - Include specific verified facts, verbatim quotes, empirical or ZeroDay findings, historical cases, or analytical caveats that belong inside that paragraph.
   - Use a third level of nesting only when needed to group sub-evidence cleanly (e.g., contrasting two cases or listing exact parameters).
3. **Footnotes on every sourced sub-bullet.**
   - Every sub-bullet making a factual, textual, or quantitative claim must carry a Markdown footnote (`[^n]`) defined at the bottom of the proposal in `## Footnotes`.
   - Start every lore footnote with `@citekey` and include the exact verified printed page or locator (see [sourcing.md](sourcing.md#4-footnote-and-bibliography-format)).
   - For ZeroDay/code evidence, cite the pinned file path, PR/milestone, or commit SHA in the sub-bullet or note.
   - If a locator or source is not yet confirmed, tag it explicitly (`[verify]`, `[UNVERIFIED]`, or `[acquire]`)—never guess a page number.

## 3. Worked Example (Chapter 2: Wargaming Theory)

The example below uses verified items in `/var/home/qyfs/Projects/lore-library/items/` already inventoried in [chapters/02-wargaming-theory/sources/](../chapters/02-wargaming-theory/sources/bibliography.md). Every quote and printed page below was checked directly in each item's `content.md`.

```markdown
## Proposed Paragraphs

- Traditional wargaming defines itself around human decision-making rather than predictive simulation, producing conditional insights through synthetic experience rather than definitive campaign outcomes.
  - Perla and McGrady characterize wargaming as a "story-living experience" that engages participants in ways "more akin to real-life experience than to reading a novel or watching a video," creating a "synthetic experience" to prepare decision-makers for complex future contingencies.[^1]
  - Robert Rubel argues that wargames yield "indicative" knowledge—illuminating possibilities and potential cause-and-effect linkages rather than proofs—while cautioning that the field remains "still more a craft than a discipline" without shared epistemological standards.[^2]
  - Even as political scientists adopted experimental wargame designs, Lin-Greenberg, Pauly, and Schneider maintained that "the value of wargames is not in determining outcomes, but in shedding light on how decisionmakers arrived at those outcomes."[^3]

- By contrast, quantitative campaign analysis models operational outcomes transparently, yet leaves inter-domain interactions unchained when separate mission scorecards are evaluated in isolation.
  - In their landmark RAND study evaluating ten distinct U.S.–China mission areas, Heginbotham et al. conclude that "perhaps the most direct follow-on to this study would be the creation of a unified model to assess the interrelationships between the different scorecards."[^4]
  - Where computer campaign analyses iterate scenarios at high speed to reduce stochastic variance, Rubel notes that manual Monte Carlo wargames are typically conducted only once rather than across "a hundred or even a thousand iterations," leaving single-playthrough games exposed to outlier die rolls.[^5]

## Footnotes

[^1]: @perla2011wargaming Peter P. Perla and ED McGrady, "Why Wargaming Works," *Naval War College Review* 64, no. 3 (Summer 2011): 112 (PDF p. 3).
[^2]: @rubel2006epistemology Robert C. Rubel, "The Epistemology of War Gaming," *Naval War College Review* 59, no. 2 (Spring 2006): 109, 112 (PDF pp. 3, 6).
[^3]: @lingreenberg2022wargaming Erik Lin-Greenberg, Reid B.C. Pauly, and Jacquelyn G. Schneider, "Wargaming for International Relations research," *European Journal of International Relations* 28, no. 1 (2022): 91 (PDF p. 9), https://doi.org/10.1177/13540661211064090.
[^4]: @heginbotham2015uschina Eric Heginbotham et al., *The U.S.-China Military Scorecard: Forces, Geography, and the Evolving Balance of Power, 1996–2017*, Research Report RR-392-AF (Santa Monica, CA: RAND Corporation, 2015), p. 355 (PDF p. 395), https://www.rand.org/pubs/research_reports/RR392.html.
[^5]: @rubel2006epistemology Rubel, "The Epistemology of War Gaming," 120 (PDF p. 14).
```

*(Note: in final reader-facing prose drafts, parenthetical PDF-page cross-checks such as `(PDF p. 3)` are stripped once printed pages are confirmed, keeping only printed pages in footnotes.)*

## 4. Prose and Editorial Guardrails

When `USER` approves a proposal and asks for prose or copy-editing:

- **Preserve the approved spine:** Keep the 1-to-1 mapping from approved top-level bullets to paragraphs unless `USER` asks to split or merge paragraphs.
- **Topic sentence first:** Open each paragraph directly with the point established by its top-level bullet.
- **Consistent terminology and style:**
  - Spell out acronyms on first use per chapter.
  - Use `U.S.` as an adjective and `United States` as a noun in running prose (unless quoting verbatim).
  - Keep technical terms consistent across chapters (e.g., *detection* vs. *identification*, *rigidly assessed* vs. *freely assessed* adjudication, ZeroDay's *strong* vs. *weak* tiers).
  - When citing quantitative results, include units and consistent rounding matching the source note or ZeroDay sweep output.
- **No silent fixes:** Never leave TODO prose or drop `[verify]` / `[UNVERIFIED]` flags quietly. Resolve them with `USER` or report them explicitly alongside the draft.
- **Update status:** After completing a proposal, approval, or draft, update the chapter's row in [PLAN.md](../PLAN.md) if `USER` asks or when chapter phase changes.
