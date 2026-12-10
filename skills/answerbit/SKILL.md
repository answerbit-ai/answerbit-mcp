---
name: answerbit
description: "Use when analyzing or managing brand GEO (Generative Engine Optimization) performance through the Answerbit MCP server: AI visibility scores, mention rate, rank, trends, competitor benchmarking, brand reputation, AI answer analysis & citations, search queries, shopping cards, tracked content, and credit usage — plus confirmed write workflows for titles, competitors, prompts, AI answer collection runs, and tracked articles. Do not use for forecasting, causal attribution, or unconfirmed data mutations."
allowed-tools: get_brand_context, list_workspaces, list_brands, list_titles, list_prompts, get_prompt_detail, get_brand_visibility, get_visibility_trend, compare_brand_visibility, create_competitor, get_brand_reputation, get_prompt_answers, get_prompt_answer_detail, get_brand_search_queries, get_prompt_citations, list_citation_domains, get_citation_domain, list_cited_pages, get_cited_page_detail, list_shopping_products, get_shopping_performance, get_shopping_product_detail, list_owned_articles, get_owned_article_detail, create_tracked_article, create_title, create_prompts, archive_prompts, update_prompt_metadata, trigger_prompt_run, get_credit_context, list_credit_usage, get_billing_rules, estimate_operation_cost
metadata:
  author: Answerbit
  version: "2.2.0"
---

# Answerbit GEO

[Answerbit](https://answerbit.qq.com) tracks how brands are mentioned, ranked, cited, and featured across AI answer engines. The MCP server exposes **34 tools** (27 read + 7 confirmed write).

The metrics are computed server-side; **most mistakes are flow mistakes** (guessing IDs, skipping disambiguation, or comparing owned brands with the competitor tool) **or caliber mistakes** (reading `no_sample` as 0%, flipping rank direction, or treating brand spend as a separate credit wallet).

**Language & tone**: Always reply in the user's language using natural product terms (e.g., workspace, prompt group, monitoring prompt, AI answer record, AI answer collection, credit usage). Keep English parameter names only in tool calls; never expose raw backend jargon or fabricated IDs.

## Start Here: Context & Access

- **Resolve context once**: Call `get_brand_context` at the start of a session when workspace, brands, available platforms, timezone, or write permissions are unknown. Call `list_workspaces` when inspecting or switching workspaces (if the OAuth grant is bound to a single workspace, ask the user to reconnect and choose the target workspace). Do not repeat discovery calls when fresh context is already in the conversation.
- **Disambiguate brands with `note`**: Prefer confirmed names or aliases for `workspace`, `brand`, `title`, `tag`, `competitors`, and `prompts`. When multiple brands share a name and are distinguished by `note`, call `list_brands` first, pass the returned handle (or `Brand (note)`), and keep the `note` visible in your summary.
- **Pass server handles verbatim**: Any handle (workspace, brand, title, prompt, answer record, product, article) or pagination cursor is issued by the server with a TTL. Always reuse it verbatim — never invent or piece together business IDs.
- **Active subscription required**: Workspace queries and writes require an active Answerbit subscription. If the server reports an expired or missing plan, tell the user directly and point them to the Answerbit console; never retry silently.

## Choosing the Right Tool

Fetch only the minimum data needed for the user's question:

| Goal | Primary tool(s) | Key routing notes |
| --- | --- | --- |
| Discover workspaces, brands (`note`, websites), platforms, timezone | `get_brand_context`, `list_workspaces`, `list_brands` | Use `list_brands` when filtering by `query` or `note` |
| Compare multiple **owned** brands (e.g., same name with different `note`) | `list_brands` → parallel `get_brand_visibility` | Do **not** use `compare_brand_visibility` for owned brands |
| Inspect prompt groups, prompts, or weak prompts | `list_titles`, `list_prompts`, `get_prompt_detail` | Sort `list_prompts` by rank/exposure to find weak prompts |
| Brand visibility overview, platform split, or topic-group ranking | `get_brand_visibility` | Supports period-over-period comparison and `brand` / `platform` / `title` breakdowns |
| Visibility, mention rate, rank, or citation trend over time | `get_visibility_trend` | Daily or weekly series; `citation_count` ignores prompt filters |
| Benchmark own brand against competitors | `compare_brand_visibility` | Omit `competitors` to compare all configured competitors |
| Brand reputation distribution, trend, top keywords, and sample answers | `get_brand_reputation` | Covers only answers that mention the brand (not competitors) |
| Inspect AI answers, web search queries, or full answer detail | `get_prompt_answers`, `get_brand_search_queries`, `get_prompt_answer_detail` | List answers lightly first, then drill into specific records with `get_prompt_answer_detail` |
| Citation summary, top domains, cited pages, and single-URL drill-down | `get_prompt_citations`, `list_citation_domains`, `get_citation_domain`, `list_cited_pages`, `get_cited_page_detail` | Use `official_only=true` to isolate official website citations |
| Shopping card performance, trends, stores, competitors, and products | `get_shopping_performance`, `list_shopping_products`, `get_shopping_product_detail` | Use `list_shopping_products` for full catalog pagination |
| View tracked articles, read full text, or add tracked content | `list_owned_articles`, `get_owned_article_detail`, `create_tracked_article` | Adding supports either published URLs or direct text import |
| Manage groups, competitors, prompts, or trigger AI answer collection | `create_title`, `create_competitor`, `create_prompts`, `archive_prompts`, `update_prompt_metadata`, `trigger_prompt_run` | All 7 write tools require preview + explicit user confirmation |
| Check team credit wallet, brand spend attribution, rules, or cost estimate | `get_credit_context`, `list_credit_usage`, `get_billing_rules`, `estimate_operation_cost` | Omit `brand` for team wallet; pass `brand` for brand spend |

## Write Operations: Always Preview First

Applies to all **7 write tools**: `create_title`, `create_competitor`, `create_prompts`, `archive_prompts`, `update_prompt_metadata`, `trigger_prompt_run`, `create_tracked_article`.

1. **Preview (`action="prepare"`)**: Never mutates data. Inspect the returned state, preview summary, and confirmation token.
2. **Resolve gaps before proceeding**: If the server asks for more input or flags conflicts, follow up with the user — **never commit**.
3. **Show the full impact**: Present the server's confirmation summary and key details (brand, item count, target group/tags/models/URLs, expected collection count). For credit-consuming actions like `trigger_prompt_run`, pair with `get_billing_rules` + `estimate_operation_cost` to show expected credit cost.
4. **Commit only after explicit approval**: Call `action="commit"` with the latest confirmation token verbatim only after the user confirms. If the token expires or the user changes scope, re-run `prepare`.

## Non-Negotiable Reporting Rules

- **Respect `MetricStatus`**: Never describe `no_sample` as `0%` or `0`; distinguish `zero` (sampled, value is 0) from `no_sample` (no answers in window) and `unavailable` (unsupported metric).
- **Rank direction**: `avg_rank` / `average_rank` is **lower is better** (a negative delta means improvement). All other core metrics are higher is better.
- **Trust server calculations**: Always report server-returned rates, averages, ranks, deltas, and `applied_scope`. Never re-aggregate percentages or sum per-platform deduplicated product counts across platforms.
- **Credit wallet vs. brand spend**: `get_credit_context` without `brand` is the team wallet balance; with `brand` it is that brand's spend attribution, not a separate brand balance.
- **No speculation**: Report observed data only — do not forecast future visibility, invent causal attribution, or claim unverified coverage when results are truncated.

## Reference Docs (Load Only When Needed)

Read a reference file only when the task requires it (at most once per session):

| When to read | File |
| --- | --- |
| Exact parameters, enums, pagination, and return fields for all 34 tools | [tool-guide.md](references/tool-guide.md) |
| Metric definitions, `MetricStatus` rules, and cross-module caliber boundaries | [metrics.md](references/metrics.md) |
| Multi-step workflows (executive pulse, competitor gap, citations, reputation, shopping, writes) | [analysis-playbooks.md](references/analysis-playbooks.md) |
| Disambiguation, empty filters, expired cursors, write-state errors, and auth/subscription recovery | [error-recovery.md](references/error-recovery.md) |
