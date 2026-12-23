# Changelog

## 2.6.0

- Added `update_brand` and batch `update_competitor` write tools (36 tools total: 27 read + 9 write), plus expanded brand and competitor profile metadata in `get_brand_context` and `list_brands`.

## 2.5.0

- Standardized setup across all Answerbit deployment regions on standalone MCP endpoint configuration + `npx skills add answerbit-ai/answerbit-mcp`, removing the single-endpoint Claude Code plugin manifest.

## 2.4.1

- Added explicit EN/ZH Answerbit console metric terminology mapping (including `visibility_score` as Prominence Score / 曝光分数 vs `mention_rate` as Mention Rate / 品牌提及率) across `SKILL.md` and `references/metrics.md`.

## 2.4.0

- Added monitoring schedule interpretation guidance (`monitoring_schedule` in brand context and trend metadata) so agents distinguish scheduled sampling cadence (such as twice-weekly runs) from missing data.

## 2.3.0

- Restructured `SKILL.md` around scenario-driven workflows, routing forks, and caliber guardrails, keeping detailed parameter tables and error recovery in `references/`.

## 2.2.0

- Standardized skill instructions and reference guides in English for consistent cross-model execution and lower context overhead.
- Added automated GitHub Actions validation for plugin manifests, skill metadata, and reference links.

## 2.1.0

- Added coverage for `create_title`, `create_competitor`, `get_brand_search_queries`, and `get_cited_page_detail` (34 tools total: 27 read + 7 write).
- Added workspace subscription requirement and expiry handling guidance.

## 2.0.0

- Initial public release of the Answerbit GEO MCP skill covering visibility, competitors, reputation, AI answer analysis & citations, shopping cards, tracked content, credit usage, and confirmed write workflows.
