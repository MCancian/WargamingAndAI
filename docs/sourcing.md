# Sourcing

How to find, check and cite sources. For the chapter file and bullet format, see [drafting.md](drafting.md).

## Finding sources

1. Read the chapter's `sources/bibliography.md` and source notes first.
2. Search the lore library (`/var/home/qyfs/Projects/lore-library`) with the lore MCP tools or CLI
   ([setup](../research/lore-setup.md)): `lore lookup "<author or title>"`, `lore search "<query>" --no-rerank`
   when the GPUs are busy, `lore cite <citekey>` for a citation stub.
3. Read the passage itself in the item's text before citing it; a search snippet or another agent's summary is not enough.

A source missing from lore goes in the chapter's `bibliography.md` with full metadata, tagged `[acquire]`.
Adding it to lore is `USER`'s call.
A work known only through another source is cited through the source actually read.

ZeroDay and presentation evidence:

- Cite ZeroDay results by file, PR or commit, and keep them distinct from published scholarship.
- Slide decks are leads, not proof: check a claim from a deck against its underlying source.

## Tags

| Tag | Meaning |
|---|---|
| `[verify]` | Page, edition or claim taken from metadata, a slide or a secondary source; confirm before it becomes prose |
| `[UNVERIFIED]` | Not checked, or sources conflict; keep out of settled prose |
| `[acquire]` | Not in lore, or no readable copy |

## Quotes and pages

- Quote exactly; mark added emphasis, brackets and omissions.
- Footnotes give printed pages, not PDF pages. When only the PDF page is known, tag the printed page `[verify]`.
  Source notes may record both (e.g. `p. 109 / PDF p. 3`).
- Note the edition read when it differs from the published one (e.g. an accepted manuscript).

## Footnotes

Chicago Notes and Bibliography, with Markdown footnotes. A footnote citing a lore item starts with its `@citekey`:

```markdown
[^1]: @rubel2006epistemology Robert C. Rubel, "The Epistemology of War Gaming," *Naval War College Review* 59, no. 2 (Spring 2006): 109.
```

- Full citation on first use in a chapter, short form (author, short title, page) after.
- Several lore items in one note: all `@citekey`s first, citations separated by semicolons.
- `lore cite` stubs can lack volume, issue or publisher; fill them from the source itself, never by guessing.
- A source not in lore has no `@citekey` and keeps its tag.

## Chapter `sources/`

- `bibliography.md`: every source the chapter uses, with citekey or `[acquire]` and full citation.
- `<author-year>.md`: a note on one source ([template](../templates/source-note.md)).
