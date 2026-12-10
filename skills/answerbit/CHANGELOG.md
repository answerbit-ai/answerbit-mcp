# Changelog

## 2.3.0

- Rewrote `SKILL.md` as a scenario-driven agent runbook instead of a compressed reference table: organized around pre-flight orientation, task-flow routing, write guardrails, and high-frequency caliber pitfalls while keeping protocol details in `references/`.

## 2.2.0

- Rewrote `SKILL.md` and all four `references/` documents in concise, idiomatic English for stronger cross-model instruction following and lower token overhead (while replying in the user's language).
- Moved protocol-level details out of `SKILL.md` into `references/` and cleaned up non-standard frontmatter fields.
- Added automated GitHub Actions validation for plugin manifests, skill frontmatter, references, and sanitization checks.

## 2.1.0

- Aligned `allowed-tools` frontmatter with all 34 registered Answerbit MCP tools (27 read + 7 write), adding `create_title`, `create_competitor`, `get_brand_search_queries`, and `get_cited_page_detail`.
- Documented the active workspace subscription prerequisite and expiry error recovery guidance.

## 2.0.0

- Initial public release of the Answerbit GEO MCP skill covering visibility, competitors, reputation, AI answer analysis & citations, shopping cards, tracked content, credit usage, and confirmed write workflows.
