# Wargaming and AI

A book about AI and wargaming that builds toward ZeroDay
(`/var/home/qyfs/Projects/ZeroDay`), a turn-based simulation of a PLA invasion of Taiwan.

## Arc

| # | Chapter | Folder | Main sources |
|---|---|---|---|
| 1 | Introduction | [chapters/01-introduction](chapters/01-introduction) | HexCombat presentation |
| 2 | Wargaming theory | [chapters/02-wargaming-theory](chapters/02-wargaming-theory) | Sources cited in HexCombat; lore library |
| 3 | Background about AI | [chapters/03-ai-background](chapters/03-ai-background) | LLM presentations |
| 4 | AI as architect: building ZeroDay | [chapters/04-ai-as-architect](chapters/04-ai-as-architect) | ZeroDay repo and process |
| 5 | AI as player: the Jarvis trials | [chapters/05-ai-as-player](chapters/05-ai-as-player) | ZeroDay Jarvis trials |
| 6 | AI as trainer: AI adversaries | [chapters/06-ai-as-trainer](chapters/06-ai-as-trainer) | Not yet built |
| 7 | Conclusion | [chapters/07-conclusion](chapters/07-conclusion) | |

## Layout

Each chapter folder holds:

- `outline.md`: the chapter's argument, section by section.
- `sources/`: source summaries, verification records, and chapter bibliography.
- `notes/`: research notes and working material.
- `proposals/`: section proposals written as nested bullet points ([drafting guide](docs/drafting.md)).
- `drafts/`: approved prose drafts.
- `figures/`: images and diagrams.

Other folders and root guides:

- [CLAUDE.md](CLAUDE.md) ([AGENTS.md](AGENTS.md) symlink): repository rules, roles, and quick routing.
- `docs/`: [sourcing guide](docs/sourcing.md) and [drafting workflow](docs/drafting.md).
- `templates/`: [section proposal](templates/proposal.md) and [source note](templates/source-note.md) templates.
- `presentations/`: inventory and extracts from `/var/home/qyfs/GoogleDrive/Presentations`.
- `research/`: cross-chapter research, including [lore setup](research/lore-setup.md).

## Plan

Chapter status and open questions: [PLAN.md](PLAN.md).

## Research tools

The lore MCP server (`.mcp.json`) searches the book library at
`/var/home/qyfs/Projects/lore-library`; see the `lore-research` skill.
