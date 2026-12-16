# Lore Setup for WargamingAndAI

`lore` connects this repository to the local research library at `/var/home/qyfs/Projects/lore-library`.

## What Was Installed Where

No global or user-level configuration files were modified. Only repository-local files were created:

- **`.mcp.json`**: Claude Code / VS Code MCP configuration defining the `lore` stdio server (`command: "lore"`, `args: ["serve"]`, `env.ZLIB_ROOT: "/var/home/qyfs/Projects/lore-library"`), matching `/var/home/qyfs/Projects/lore/.mcp.json`.
- **`.claude/skills/lore-research/SKILL.md`**: `lore-research` skill copied from `/var/home/qyfs/Projects/lore/skills/lore-research/SKILL.md` (the source directory contained only `SKILL.md`) for Claude Code.
- **`.agents/skills/lore-research/SKILL.md`**: `lore-research` skill copied for Antigravity workspace skill discovery.
- **`.agents/plugins/lore/plugin.json` & `.agents/plugins/lore/mcp_config.json`**: Antigravity project-level plugin exposing the `lore` MCP server (Antigravity loads MCP configs from `~/.gemini/config/mcp_config.json` globally or from `.agents/plugins/<name>/mcp_config.json` at the workspace level).

## How to Use It

### From Claude Code or Antigravity (MCP)

Both agents discover the `lore` MCP server and the `lore-research` skill automatically in this workspace. Typical workflow:

1. Search or ask with project scope when possible (`search`, `ask`, `find_blocks`, `find_tables`).
2. Verify quotes, numbers, and tables with provenance tools (`get_content`, `get_block`, `get_block_crop`, `get_table`, `get_table_crop`) before citing.
3. Format citations and bibliographies with `cite`.

### From the CLI

Set `ZLIB_ROOT=/var/home/qyfs/Projects/lore-library` when invoking `lore` outside the library directory:

```bash
# Library counts and indexing status
ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore status

# Fast deterministic citation/title lookup (no GPU or embeddings)
ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore lookup "Perla 2011"

# Hybrid search (add --no-rerank if GPU VRAM is full and CPU fallback is slow)
ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore search "wargaming" --no-rerank
ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore search "wargaming" --tag "..." --citekeys a,b

# RAG question answering and citations
ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore ask "How do these sources define wargaming?"
ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore cite cancian2023first
ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore open cancian2023first
```

## Smoke-Test Results

Tested on this machine after installation:

- **`which lore`**: `/var/home/qyfs/.local/bin/lore`
- **`lore version`**: `lore 0.1.0`
- **`lore --help`**: exited 0; confirmed subcommands including `search`, `ask`, `serve`, `lookup`, `cite`, `status`, `discover`, `review`, and `related`.
- **`ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore status`**: exited 0 (`7150` items, `4747` attachments, `548` tags, `72` collections, `4333` `ocr_done`, `5337` `enrich_done`, `5339` `index_done`, `191` `structure_done`).
- **`ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore lookup "wargaming"`**: exited 0 immediately; returned near misses including `dcdc2017wargaming` (*Wargaming Handbook (2017)*), `development2017wargaming`, and `perla2011wargaming` (*Why Wargaming Works (2011) — Perla, McGrady*).
- **`ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore search "wargaming"`**:
  - **Note on GPU VRAM / reranking**: Both GPUs had under 700 MiB free VRAM (`97271 MiB` and `97189 MiB` used out of `97887 MiB`), below `min_free_vram_mb = 3500` in `/var/home/qyfs/Projects/lore-library/config.toml`, causing `Nemotron-3-Embed-8B-BF16` and `BAAI/bge-reranker-v2-m3` to fall back to CPU. With default reranking enabled, the query had not finished after ~2m20s and was cancelled.
  - **With `--no-rerank`** (`ZLIB_ROOT=/var/home/qyfs/Projects/lore-library lore search "wargaming" --no-rerank`): exited 0 on CPU fallback (`confidence: medium (top 0.5063, 5 candidates)`), returning:
    1. `cancian2023first` — `OCR Result > The First Battle of the Next War` (`0.025`): *"Wargaming a Chinese Invasion of Taiwan"*
    2. `dcdc2017wargaming` (`dcdc2017wargaming#p15.b6`) — `Caption (p16)` (`0.016`): *"US Navy wargaming"*
    3. `alkire2025expansion` — `OCR Result > Factors That Could Affect the Risk of Escalating Warfare to the Space Domain` (`0.016`)
    4. `williams1989chronology` — `OCR Result > Index` (`0.016`)
    5. `alkire2025expansion` — `OCR Result > Factors That Could Affect the Risk of Escalating Warfare to the Space Domain` (`0.016`)
