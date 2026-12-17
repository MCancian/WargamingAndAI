# Wargaming and AI — Repository Rules

This repository holds the manuscript, research, proposals, and drafts for *Wargaming and AI*, a book examining how AI reshapes wargaming—from practitioner and social-science theory through building and playing [ZeroDay](/var/home/qyfs/Projects/ZeroDay), a turn-based campaign simulation of a PLA invasion of Taiwan.

## Roles and Authority

- **Author (`USER`) decides and writes.** The author owns the book's argument, chapter structure, prose voice, and publication choices.
- **Agents propose, verify, and support.** Agents search literature, verify quotes and numbers, produce structured section proposals, and check drafts. Do not write or edit chapter prose unless `USER` has approved the proposal or explicitly requested a prose or copy-editing pass.
- **One home per fact.** Keep rules, inventories, and specifications in their canonical file and link rather than restating them elsewhere.

## Repository Layout

| Path | Purpose |
|---|---|
| [README.md](README.md) | Book arc and directory overview |
| [PLAN.md](PLAN.md) | Chapter status, open questions, and project-wide decisions |
| [docs/sourcing.md](docs/sourcing.md) | Finding, verifying, and citing lore, ZeroDay, and presentation sources |
| [docs/drafting.md](docs/drafting.md) | Outline → bullet proposal → approval → prose → review workflow |
| [templates/](templates) | Templates for section proposals ([proposal.md](templates/proposal.md)) and source notes ([source-note.md](templates/source-note.md)) |
| [research/lore-setup.md](research/lore-setup.md) | Local `lore` MCP/CLI setup and GPU `--no-rerank` notes |
| [presentations/](presentations) | Inventory and extracts from author slide decks (`HexCombat`, ZeroDay decks) |
| `chapters/NN-*/` | Per-chapter `outline.md`, `sources/`, `notes/`, `proposals/`, `drafts/`, `figures/` |

## Core Sourcing Rules

1. **Lore first.** Check chapter `sources/` and `/var/home/qyfs/Projects/lore-library` (via `lore` MCP or `lore` CLI; pass `--no-rerank` when GPUs are busy) before relying on web searches or memory. See [docs/sourcing.md](docs/sourcing.md).
2. **Verify directly.** Read the quoted passage, number, or table in the attached source text (or inspect the pinned ZeroDay commit/PR/log) before citing it. Never invent page numbers, quotes, or counts.
3. **Tag uncertainty explicitly.** Mark checked claims **checked**, metadata/secondary/unmapped-page items **`[verify]`**, missing library items **`[acquire]`** (with full metadata), and unchecked claims **`[UNVERIFIED]`**. Never silently ingest into `lore` without `USER` authorization.
4. **Cite with `@citekey` footnotes.** Start every Markdown footnote referencing a lore item with `@citekey` (e.g., `[^1]: @rubel2006epistemology Robert C. Rubel, ...`) in Chicago Notes & Bibliography style.

## Core Drafting Rules

1. **Follow the pipeline:** `outline.md` → `proposals/<nn>-<slug>.md` → `USER` approval → `drafts/<nn>-<slug>.md` → review. See [docs/drafting.md](docs/drafting.md).
2. **Propose work as nested bullets.** Agents write proposed sections using [templates/proposal.md](templates/proposal.md):
   - **Top-level bullet:** one full-sentence paragraph topic sentence (`one bullet = one future paragraph`).
   - **Sub-bullets:** the research, quotes, data, or caveats supporting that paragraph.
   - **Footnotes:** every sub-bullet carrying a sourced claim includes a Markdown footnote (`[^n]`) citing the lore `@citekey` and exact page/locator (or pinned ZeroDay artifact).
3. **Surface contradictions.** If new evidence or ZeroDay results conflict with an outline or earlier note, flag the mismatch for `USER` instead of silently rewriting the chapter's argument.
