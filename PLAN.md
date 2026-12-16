# Book Plan

Working status of each chapter. The arc and layout live in [README.md](README.md).

| Ch | Status | Outline | Research in place | Next step |
|---|---|---|---|---|
| 1 Introduction | Stub | [outline](chapters/01-introduction/outline.md) | HexCombat slides 1–2, 14, 16 | Draft after Ch 2 and Ch 4 settle |
| 2 Wargaming theory | Outlined | [outline](chapters/02-wargaming-theory/outline.md) | [bibliography](chapters/02-wargaming-theory/sources/bibliography.md); 13 source summaries; 10 of 12 HexCombat citations in lore | Pull Perla 1990 and Allis 1994 into lore; widen beyond HexCombat citations |
| 3 AI background | Stub | [outline](chapters/03-ai-background/outline.md) | LLM decks in [presentations](presentations/inventory.md) | Gather AI-in-games sources from lore |
| 4 AI as architect | Outlined | [outline](chapters/04-ai-as-architect/outline.md) | [process](chapters/04-ai-as-architect/notes/zeroday-process.md), [timeline](chapters/04-ai-as-architect/notes/zeroday-timeline.md), [anecdotes](chapters/04-ai-as-architect/notes/lessons-and-anecdotes.md) | Decide on model-attribution counts and figures |
| 5 AI as player | Outlined | [outline](chapters/05-ai-as-player/outline.md) | [status](chapters/05-ai-as-player/notes/jarvis-status.md), [method](chapters/05-ai-as-player/notes/jarvis-method.md), [results](chapters/05-ai-as-player/notes/results-so-far.md) | Refresh when PR #1278 merges and #1279 traces arrive |
| 6 AI as trainer | Stub | [outline](chapters/06-ai-as-trainer/outline.md) | None; work not yet done in ZeroDay | Start when ZeroDay adversary work begins |
| 7 Conclusion | Stub | [outline](chapters/07-conclusion/outline.md) | HexCombat slides 14–16 | Draft last |

## Open questions for USER

1. Ch 4: count which models wrote ZeroDay exactly (from PR bodies) or describe the split qualitatively?
2. Ch 5: report day-31 campaign outcomes from the M66 games, or keep to order activity, as M66 does?
3. Ch 5: is the PLA side never issuing `march` a prompt artifact or a model choice? (unverified; #1279 traces may tell)
4. Figures: export slides from the ZeroDay sweeps and Jarvis decks into chapter `figures/`?

## Research notes

- Research notes were written by weak-tier (Hydrogen) agents; figures and citations are spot-checked
  (ZeroDay commit count and dates, Jarvis PR SHAs, lore item ids), not proofread line by line.
- The ZeroDay working tree's `main` is behind `origin/main`; the Jarvis code (`tools/workflows/llm_match/`) is on `origin/main`.
- `lore search` needs `--no-rerank` while the GPUs are full; see [lore-setup](research/lore-setup.md).
