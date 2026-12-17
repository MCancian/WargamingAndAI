# Drafting

Each chapter has one working file, `chapters/NN-*/chapter.md`, next to its `outline.md`.
For finding and citing sources, see [sourcing.md](sourcing.md).

## One file, two forms

| Form | Who writes it | What it means |
|---|---|---|
| Nested bullets | Agents | A suggestion for `USER` to accept, cut or rewrite |
| Prose paragraphs | `USER` | Settled text |

Agents add suggestions as bullets where they belong in `chapter.md` and leave prose alone,
unless `USER` asks for prose or a copy-edit.
`USER` turns accepted bullets into prose; there is no separate approval step.
A review happens only when `USER` asks for one.

## The bullet format

- **Top-level bullet:** one full-sentence topic sentence for one future paragraph.
- **Sub-bullets:** the research supporting it: quotes, facts, ZeroDay results, caveats.
- **Footnotes:** each sourced sub-bullet ends with a footnote starting with the lore `@citekey`
  and the printed page ([format](sourcing.md#footnotes)); ZeroDay evidence cites a file, PR or commit.
  An unconfirmed locator is tagged, never guessed.

## Example

Quotes checked against the lore text of each item.

```markdown
- Traditional wargaming defines itself around human decision-making rather than predictive simulation.
  - Perla and McGrady call wargaming a "story-living experience," "more akin to real-life experience than to reading a novel or watching a video."[^1]
  - Rubel argues the field remains "still more a craft than a discipline."[^2]
  - Lin-Greenberg, Pauly, and Schneider hold that "the value of wargames is not in determining outcomes, but in shedding light on how decisionmakers arrived at those outcomes."[^3]

- Campaign analysis models outcomes, but scores each mission area in isolation.
  - Heginbotham et al. conclude that "perhaps the most direct follow-on to this study would be the creation of a unified model to assess the interrelationships between the different scorecards."[^4]
  - Rubel notes that manual games are rarely run "a hundred or even a thousand iterations."[^5]

[^1]: @perla2011wargaming Peter P. Perla and ED McGrady, "Why Wargaming Works," *Naval War College Review* 64, no. 3 (Summer 2011): 112.
[^2]: @rubel2006epistemology Robert C. Rubel, "The Epistemology of War Gaming," *Naval War College Review* 59, no. 2 (Spring 2006): 109.
[^3]: @lingreenberg2022wargaming Erik Lin-Greenberg, Reid B. C. Pauly, and Jacquelyn G. Schneider, "Wargaming for International Relations Research," *European Journal of International Relations* 28, no. 1 (2022): 91.
[^4]: @heginbotham2015uschina Eric Heginbotham et al., *The U.S.-China Military Scorecard* (Santa Monica, CA: RAND Corporation, 2015), 355.
[^5]: @rubel2006epistemology Rubel, "Epistemology of War Gaming," 120.
```
