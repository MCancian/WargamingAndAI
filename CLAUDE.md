# Wargaming and AI — Repository Rules

The manuscript and research for *Wargaming and AI*, a book on how AI reshapes wargaming, building toward
[ZeroDay](/var/home/qyfs/Projects/ZeroDay), a turn-based simulation of a PLA invasion of Taiwan.

## Roles

- **`USER` decides and writes.** The argument, structure, voice and prose are the author's.
- **Agents suggest and verify.** They find and check sources and suggest work as nested bullets;
  they write or edit prose only when `USER` asks.
- **One home per fact.** Link to a fact's file rather than restating it.

## Layout

| Path | Purpose |
|---|---|
| [README.md](README.md) | Book arc and folders |
| [PLAN.md](PLAN.md) | Chapter status, decisions, open questions |
| [docs/sourcing.md](docs/sourcing.md) | Finding, checking and citing sources |
| [docs/drafting.md](docs/drafting.md) | The chapter file and the bullet format, with an example |
| `chapters/NN-*/` | `outline.md`, `chapter.md`, `notes/`, `sources/`, `figures/` |
| [presentations/](presentations) | Author slide decks and extracts |

## Sourcing

1. **Lore first.** Check the chapter's `sources/` and the lore library before the web or memory.
2. **Verify directly.** Read the passage, number or ZeroDay artifact before citing it; never invent a page, quote or count.
3. **Tag what isn't checked:** `[verify]`, `[UNVERIFIED]`, `[acquire]` ([meanings](docs/sourcing.md#tags)).
   Add nothing to lore without `USER`'s say-so.
4. **Cite in Chicago notes** with footnotes that start with the lore `@citekey`.

## Drafting

- Each chapter has one file, `chapter.md`: nested bullets are agent suggestions, prose paragraphs are `USER`'s settled text.
- A suggestion is one top-level bullet per future paragraph, written as its topic sentence,
  with sub-bullets of supporting research, each footnoted to lore ([example](docs/drafting.md#example)).
- If new evidence conflicts with an outline or settled prose, flag it for `USER`; don't rewrite the argument.
- Review only when `USER` asks.
