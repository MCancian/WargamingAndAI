# Sourcing and Citation Guide

Use this document when finding literature, verifying claims, writing chapter `sources/` notes, or formatting footnotes for *Wargaming and AI*. For the drafting workflow, see [drafting.md](drafting.md).

## 1. Source Hierarchy and Discovery

### Lore library first
The book's primary literature store is `/var/home/qyfs/Projects/lore-library`. Check it before searching the web or relying on secondary citations:

1. **Check existing chapter work:** Read the relevant chapter's `sources/bibliography.md` and `sources/<author-year>.md` files first.
2. **Query `lore`:** Use the workspace `lore` MCP tools (see the `lore-research` skill) or the CLI with `ZLIB_ROOT=/var/home/qyfs/Projects/lore-library` (see [research/lore-setup.md](../research/lore-setup.md)):
   - `lore lookup "<author/title>"` for fast, GPU-free deterministic lookup.
   - `lore search "<query>" --no-rerank` when GPUs are busy.
   - `lore cite <citekey>` to inspect the library's `@citekey` stub.
3. **Inspect the actual source:** Verify quotes, statistics, and tables in the item's `content.md`, `get_content`, `get_block`, `get_block_crop`, or `get_table`—never rely on search snippets, abstracts, or another agent's summary alone.

### Recording a source not in Lore
If a source is absent from `/var/home/qyfs/Projects/lore-library` (or present as metadata only without a readable attachment):

- **Do not mutate the library silently.** Fetching PDFs or adding items to `lore` requires explicit `USER` authorization (per `lore-research`).
- **Record it as `[acquire]`:** Create or update the chapter's `sources/bibliography.md` and a `sources/<author-year>.md` note (using [templates/source-note.md](../templates/source-note.md)) with full bibliographic metadata (author, title, venue/publisher, year, DOI/ISBN/URL) and mark it **`[acquire]`**.
- **Secondary-only evidence:** If a work is quoted or summarized only inside another source (e.g., *Perla 1990* quoted inside `weuve2004wargame` or `rubel2006epistemology`), cite the source you actually read and mark any unverified original pagination **`[verify]`** or **`[UNVERIFIED]`**.

### Repo-grounded and presentation evidence
Chapters 1, 4, 5, 6, and 7 draw heavily on [ZeroDay](/var/home/qyfs/Projects/ZeroDay) and [presentations/](../presentations):

- **Distinguish repo evidence from external scholarship.** Do not dress up ZeroDay measurements or presentation claims as peer-reviewed findings, and do not infer uninspected commit counts, parameters, or game outcomes.
- **Pin repo claims.** Reference ZeroDay findings by repository file path, PR/milestone number, or commit SHA (and note branch/worktree state when relevant, e.g., `origin/main` vs. local `main` as flagged in [PLAN.md](../PLAN.md)).
- **Presentations are starting points, not proof.** Claims or quotes taken from slide decks (`HexCombat.html`, etc.) must be checked back against primary lore sources (`[verify]` until confirmed in the underlying text).

## 2. Verification States and Evidence Tags

Record only states you directly observed:

| Library / Evidence State | What it establishes |
|---|---|
| **Attached** | The matching `lore` record contains the intended PDF/EPUB attachment. |
| **Readable** | The cited passage was read directly in `content.md`, `get_content`, or a rendered page/crop. |
| **Searchable** | A scoped full-text query against the item returns matching content (reading alone does not prove indexing). |

Use these inline tags consistently across `sources/`, `notes/`, and `proposals/`:

- **checked** — Quote, number, or claim verified directly in the attached source text or pinned ZeroDay artifact.
- **`[verify]`** — Locator, printed page, edition detail, or claim comes only from metadata, an OCR page marker, an unpaginated transcription, a slide deck, or a secondary citation; confirm before prose is finalized.
- **`[UNVERIFIED]`** — Unchecked claim, conflicting figure across sources, or uncertain attribution; keep out of approved claims until resolved.
- **`[acquire]`** — Source is missing from `lore-library` (or lacks a readable attachment) and needs acquisition.

## 3. Editions, Pagination, and Quotes

- **Consulted edition first:** Identify the exact edition, printing, or manuscript version consulted. Distinguish original publication from a reprint or accepted manuscript (e.g., `tecott2021case` in `lore` holds an October 2020 accepted manuscript PDF whose pagination differs from the published *International Security* issue).
- **Printed pages in footnotes; machine locators in notes:** Reader-facing footnotes must use printed/source-native page numbers (`p. 112`, `pp. 159–160`). Never silently substitute a PDF page number for a printed page number. In `sources/<author-year>.md`, record both and note the offset (e.g., `printed p. 109 / PDF p. 3`). If only PDF pagination is known, mark the printed page **`[verify]`**.
- **Verbatim quotations:** Reproduce quoted text exactly, preserving spelling and punctuation. Mark any added emphasis (`emphasis added`), bracketed clarifications (`[People's Liberation Army]`), or omissions (`…`) explicitly. Put substantive quotes in the proposal/text rather than hiding key arguments in footnotes.

## 4. Footnote and Bibliography Format

Use **Chicago Notes & Bibliography** style (17th/18th ed. conventions), with a machine-readable `@citekey` prefix for `lore` integration.

### Footnote mechanics
- Use standard Markdown footnote references (`[^1]`) and definitions (`[^1]: ...`).
- **Start every footnote citing a lore item with `@citekey`** for each library source it cites:
  ```markdown
  [^1]: @rubel2006epistemology Robert C. Rubel, "The Epistemology of War Gaming," *Naval War College Review* 59, no. 2 (Spring 2006): 109.
  ```
  Starting notes with `@citekey` lets `lore bib` and `lore coverage` validate chapter coverage and allows manuscript build scripts to strip keys cleanly.
- If a note cites a source not yet in `lore`, omit `@citekey` and keep the **`[acquire]`** or **`[verify]`** status visible in the proposal or source note.
- **First vs. subsequent citations:** Give full bibliographic details on the first citation in a chapter (or standalone proposal); use shortened citations thereafter (author last name, shortened title, page number).
- **Multiple sources:** Separate multiple works in one footnote with semicolons (`;`). If citing multiple lore items in one note, place all their `@citekey` tags at the start (`[^2]: @perla2011wargaming @rubel2006epistemology ...`).
- **Page numbers and `ibid.`:** Use `p.` / `pp.` for books and reports (or colon + page number after journal volume/issue/date, per Chicago), en dashes for ranges (`pp. 163–167`, not `163-167`), `ibid.` only when the immediately preceding note has exactly one unambiguous source, and never `op. cit.`.
- **Enrich `lore cite` stubs:** `lore cite <citekey>` outputs a minimal stub (for example, omitting journal volume/issue or publisher city). Complete missing bibliographic fields from the source PDF's title/header page or the chapter's `sources/bibliography.md`—never guess missing fields.

### Reference patterns

- **Book:**
  `Author First M. Last, *Title of Book* (City, ST: Publisher, Year), pp. xx–yy.`
- **Chapter in edited book:**
  `Author, "Chapter Title," in Editor, ed., *Book Title* (City, ST: Publisher, Year), pp. xx–yy.`
- **Journal article:**
  `Author, "Article Title," *Journal Title* Vol, no. Issue (Season/Month Year): xx–yy, DOI/URL.`
- **Report or institutional document:**
  `Author/Institution, *Title*, Report No. (City, ST: Institution, Year), pp. xx–yy, URL.`
- **Newspaper, magazine, or press release:**
  `Author, "Article Title," *Publication*, Month Day, Year, URL.`
- **Dissertation or working paper:**
  `Author, "Title" (PhD diss., University, Year), p. x.`
- **Website (named author/institution required; add access date only if undated/mutable):**
  `Author/Institution, "Page Title," Site Name, Month Day, Year, URL.`

## 5. Per-Chapter `sources/` Organization

Each chapter's `sources/` folder owns its literature record:

- `chapters/NN-*/sources/bibliography.md`: chapter-level inventory mapping every cited or candidate source to its lore citekey (or `[acquire]` status), full Chicago citation, and linked reading note.
- `chapters/NN-*/sources/<author-year>.md`: structured reading note built from [templates/source-note.md](../templates/source-note.md), separating verified quotes, paraphrases/claims, edition/page mappings, and chapter relevance.
- Keep verified reading notes distinct from speculative synthesis; do not bury `[UNVERIFIED]` claims inside unmarked prose summaries.
