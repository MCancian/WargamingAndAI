---
name: lore-research
description: Answer or research from the user's lore library, or add cited support to a draft; not repository development or archive-model evaluation.
---

# Grounded library research

lore retrieves passages/provenance; clients synthesize/judge support.
`src/lore/mcp_server.py` and CLI help own signatures/results; do not duplicate schemas.

## Scope, retrieve, verify

Prefer project scope: `ask(question, collection=["Naval"])`,
`search(query, tag=["China - PLAN"])`, or `citekeys=["smith2021"]`; scopes union.
CLI: `lore ask "…" --collection Naval`, `lore search "…" --tag "…" --citekeys a,b,c`.

Read coverage/`confidence`. `ask` emits `{confidence, retrieval, claims, grounding}`,
answer, then cited-only evidence. Verification off: `claims=[]`, `grounding=None`;
enabled grounding [0,1]. Zero means all scored claims unsupported or no scored claims;
distinguish `None`, not falsiness.
Scope errors return bare error lists.

Support every fact/number/quotation with `block_id`/page evidence. Inspect `get_content`,
`get_block`, `get_block_crop`; never infer values from retrieval summaries.
`find_blocks(citekey, labels=["Table"], query=…)` supplies layout provenance, not confidence.
Use `find_tables(query, citekey)`, then `get_table(table_id)`; read missing/unresolved
evidence before partial grids. `get_table_crop` selects original member index or PDF
page (all members); default permits three maximum. Table `get_block_crop` shares
metadata/PNG/correction; unavailable ownership: `member=null`. Non-Tables return one
source-display PNG and refuse rotation. Default L4 crops refuse unresolved selections
atomically. With visual evidence, integer `rotation=0|90|180|270` applies uniform absolute
clockwise correction after PDF display rotation. Mixed angles require separate calls;
caller control never proves uprightness.

Unambiguous sideways captions outrank one contradictory cardinal text direction;
internal/multiple-caption ambiguity stays unresolved. Effective orientation differs from
machine `detected_*` angle/basis/reason. `orientation_status`: `inferred`, `user_verified`,
`unresolved`; explicit crops: `caller`. `orientation_review` retains current/stale records;
stale stays unapplied. Current USER records resolve null detection or attest agreeing
angles; resolved disagreement fails. Inference/caller corrections create no USER approval.

Item `extra.table_orientation_reviews` in metadata.yaml owns schema_version=1 records,
keyed by exact item block ID: rotation, reviewer=USER, reviewed_at (timezone), ruling_ref,
source (`pdf_sha256`, `layout_sha256`, 16hex `block_source_hash`, exact `bbox_norm`).
Preview `edit_metadata(..., extra=..., dry_run=True)`; replace the full envelope to
add/change/remove records, null the extra key to remove collection. Extras merge
shallowly; serialize edits. USER asserts approval, not authenticated identity. Live
population requires separate authorization and runtime mutation record.
`member_layout`/`source_block_orientation` consumers pass `orientation_reviews`; omission is detector-only. Crops never write library data;
external cache stores only detection. CLI: `lore search`, `lore ask`, `lore open <citekey>`.

## Thin library and literature review

Disclose low confidence; never invent support. Fetch only with authorization.
Read-only `discover_sources(query=…)`/`resolve_url(url)` find candidates.
For cold needs, use 1–3 `review_literature(query=…, k=10)` queries; compare
`top_relevant`, `top_cited`, `top_recent` (relevance/authority/recency differ), judge
`tldr`/abstract, skip `in_library`,
deduplicate DOI/identifiers, explain recommendations. `related(citekey)` follows citation
neighbors. CLI: `lore discover --query "…"`, `lore review "<need>" --limit 10`, `lore related <citekey>`.

Require USER authorization for `fetch_pdf`, `manual_add`, `add_note`; prior grants persist.
Thinness grants no writes. Follow [runtime](../../.claude/skills/lore-runtime/SKILL.md#library-mutations).
After fetch, inspect status/errors, stage receipts, indexing coverage, collection/tag
membership before re-asking. Never promise immediate answerability/scope membership;
scans may need authorized OCR. CLI: `lore add <doi|arxiv|isbn|url>`.

## Cite into drafts

`cite(block_id)` returns a dict: check `error`, use `citation` for footnotes.
`cite(citekey, style="chicago-bib")` supplies bibliography text. Preserve `@citekey` for
article-scan edges; verify source/page before `[^n]: <citation>`.
CLI: `lore cite <citekey|block_id>`, `lore bib <article.md>`, `lore articles check <article.md>`.
Draft authorization grants no library mutation. Disclose absent support; propose authorized research.
