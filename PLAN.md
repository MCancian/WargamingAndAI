# Book Plan

Working status of each chapter. The arc and layout live in [README.md](README.md).

| Ch | Status | Outline | Research in place | Next step |
|---|---|---|---|---|
| 1 Introduction | Stub | [outline](chapters/01-introduction/outline.md) | HexCombat slides 1–2, 14, 16 | Draft after Ch 2 and Ch 4 settle |
| 2 Wargaming theory | Outlined | [outline](chapters/02-wargaming-theory/outline.md) | [bibliography](chapters/02-wargaming-theory/sources/bibliography.md); 13 source summaries; 10 of 12 HexCombat citations in lore | Pull Perla 1990 and Allis 1994 into lore; widen beyond HexCombat citations |
| 3 AI background | Stub | [outline](chapters/03-ai-background/outline.md) | LLM decks in [presentations](presentations/inventory.md) | Gather AI-in-games sources from lore |
| 4 AI as architect | Outlined | [outline](chapters/04-ai-as-architect/outline.md) | [orchestration](chapters/04-ai-as-architect/notes/orchestration.md), [process](chapters/04-ai-as-architect/notes/zeroday-process.md), [timeline](chapters/04-ai-as-architect/notes/zeroday-timeline.md), [anecdotes](chapters/04-ai-as-architect/notes/lessons-and-anecdotes.md), [figures](chapters/04-ai-as-architect/figures/README.md) | Draft around orchestration and cross-family review; clear flagged figure rights |
| 5 AI as player | Outlined | [outline](chapters/05-ai-as-player/outline.md) | [status](chapters/05-ai-as-player/notes/jarvis-status.md), [method](chapters/05-ai-as-player/notes/jarvis-method.md), [results](chapters/05-ai-as-player/notes/results-so-far.md), [outcomes](chapters/05-ai-as-player/notes/outcomes.md), [doctrine model](chapters/05-ai-as-player/notes/doctrine-model.md), [Chinese corpora](chapters/05-ai-as-player/notes/chinese-corpora.md), [decision models](chapters/05-ai-as-player/notes/decision-models.md), [figures](chapters/05-ai-as-player/figures/README.md) | Append outcomes as new game batches land; refresh when #1278 merges and #1279 traces arrive |
| 6 AI as trainer | Stub | [outline](chapters/06-ai-as-trainer/outline.md) | None; work not yet done in ZeroDay | Start when ZeroDay adversary work begins |
| 7 Conclusion | Stub | [outline](chapters/07-conclusion/outline.md) | HexCombat slides 14–16 | Draft last |

## Decisions

- Ch 4: model attribution in general terms; the chapter's spine is orchestration and cross-family review.
- Ch 5: report campaign outcomes, framed as preliminary; more games are coming.
- Drafting: one `chapter.md` per chapter; agent suggestions in bullets, USER's settled text in prose; Chicago notes; review only on request ([drafting](docs/drafting.md)).
- Figures: deck slides are exported as PNGs into chapter `figures/`; flagged photos need rights clearance before publication.

## Open questions for USER

1. Ch 5: is the PLA side never issuing `march` a prompt artifact or a model choice? (unverified; #1279 traces may tell)

## Research notes

- Research notes were written by weak-tier (Hydrogen) agents; figures and citations are spot-checked
  (ZeroDay commit count and dates, Jarvis PR SHAs, lore item ids), not proofread line by line.
- The ZeroDay working tree's `main` is behind `origin/main`; the Jarvis code (`tools/workflows/llm_match/`) is on `origin/main`.
- `lore search` needs `--no-rerank` while the GPUs are full; see [lore-setup](research/lore-setup.md).
