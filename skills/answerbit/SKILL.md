---
name: answerbit
description: "Use when analyzing or managing brand GEO (Generative Engine Optimization) performance through the Answerbit MCP server: AI visibility, mention rate, rank, trends, competitor benchmarking, brand reputation, AI answer analysis, web search queries, citations, shopping cards, tracked content, credit usage, and confirmed write actions for prompts, competitors, titles, answer collection runs, and tracked articles. Do not use for forecasting, causal attribution, or unconfirmed mutations."
allowed-tools: get_brand_context, list_workspaces, list_brands, list_titles, list_prompts, get_prompt_detail, update_brand, get_brand_visibility, get_visibility_trend, compare_brand_visibility, create_competitor, update_competitor, get_brand_reputation, get_prompt_answers, get_prompt_answer_detail, get_brand_search_queries, get_prompt_citations, list_citation_domains, get_citation_domain, list_cited_pages, get_cited_page_detail, list_shopping_products, get_shopping_performance, get_shopping_product_detail, list_owned_articles, get_owned_article_detail, create_tracked_article, create_title, create_prompts, archive_prompts, update_prompt_metadata, trigger_prompt_run, get_credit_context, list_credit_usage, get_billing_rules, estimate_operation_cost
metadata:
  author: Answerbit
  version: "2.6.0"
---

# Answerbit GEO

[Answerbit](https://answerbit.qq.com) monitors how brands appear, rank, and get cited across AI answer engines. The MCP server provides **36 tools** (27 read, 9 write) whose schemas already describe every parameter.

The numbers coming back from the server are authoritative. **Almost every mistake an agent makes is either a flow mistake** (calling brand tools before resolving which brand, using the competitor tool to compare two owned brands, or pulling full answer bodies in bulk) **or a caliber mistake** (reading "no sample" as `0%`, flipping rank direction, or treating brand spend as a separate credit balance).

Always reply in the **user's language** using natural product terms (workspace, prompt group, monitoring prompt, AI answer, AI answer collection, credit usage). Never expose internal IDs or backend jargon in prose.

## 1. Pre-Flight: Orient Before Pulling Data

- **Establish context once.** If you do not yet know the active workspace, brand list, enabled AI platforms, or timezone, start with `get_brand_context`. Do not repeat it once fresh context is already in the conversation.
- **Check workspace access cleanly.** Use `list_workspaces` when the user asks to inspect or switch workspaces. If the current authorization is bound to a single workspace and the user asks for another, tell them to reconnect and select the target workspace.
- **Watch for same-name brands.** A workspace can hold multiple brands with the same display name distinguished by `note` (e.g., regional or product-line variants). Call `list_brands` first, pass the server-issued identifier verbatim in subsequent calls, and keep the `note` visible in your summary so the user knows which brand each number belongs to.
- **Respect active subscriptions.** Workspace queries and writes require an active Answerbit subscription. If the server reports an expired or missing plan, say so plainly and direct the user to the Answerbit console — do not retry.
- **Never fabricate identifiers.** Reuse server-returned identifiers and pagination cursors verbatim.

## 2. How to Approach Common Questions

Pull only the minimum data needed to answer the question, and drill down in stages rather than dumping raw records upfront.

### Visibility, Trends & Competitors
- Start with `get_brand_visibility` for a brand overview, platform split, or topic-group ranking, and `get_visibility_trend` for daily/weekly trajectories.
- **Critical fork — owned brands vs. competitors:**
  - To compare your brand against **tracked competitors**, use `compare_brand_visibility`.
  - To compare multiple **owned brands** (such as same-name brands with different `note`s), call `list_brands` and then run `get_brand_visibility` in parallel for each brand. Never feed owned brands into `compare_brand_visibility`.
- To find which prompts are dragging down visibility, sort `list_prompts` by exposure or rank and inspect specific ones with `get_prompt_detail`.

### Reputation & AI Answer Evidence
- Use `get_brand_reputation` to inspect sentiment distribution, trends, and top keywords in one call. Remember it covers **only answers that mention the own brand** — never claim it reflects competitor sentiment.
- **Drill down in two steps, never all at once:** first narrow down relevant answers with `get_prompt_answers` (lightweight summaries) or `get_brand_reputation`, then call `get_prompt_answer_detail` only on the few representative records worth quoting.
- Use `get_brand_search_queries` when the user wants to know what web search queries AI models are actually running behind the scenes.

### Citations & Tracked Content
- Start at the domain level (`list_citation_domains`, comparing all domains vs. official-site citations) before drilling down via `get_citation_domain`, `list_cited_pages`, and `get_cited_page_detail`.
- Cross-check owned content performance with `list_owned_articles` and read a specific article with `get_owned_article_detail`.

### Shopping Cards
- Start with `get_shopping_performance` for headline rates, trends, store rankings, or competitor shopping comparisons.
- When the user wants to browse beyond the top products or inspect a specific item's trend and co-occurring competitors, switch to `list_shopping_products` followed by `get_shopping_product_detail`.

### Credits & Cost Estimation
- Call `get_credit_context` **without** a brand to see the team's wallet balance and cycle usage; call it **with** a brand to see that brand's spend attribution.
- Use `list_credit_usage` for itemized spend history, and pair `get_billing_rules` + `estimate_operation_cost` before any credit-consuming action.

## 3. Before Changing Anything (Write Guardrails)

All **9 write tools** (`update_brand`, `create_title`, `create_competitor`, `update_competitor`, `create_prompts`, `archive_prompts`, `update_prompt_metadata`, `trigger_prompt_run`, `create_tracked_article`) follow a strict two-step **preview → confirm → commit** contract:

1. **Always preview first.** Never commit directly, even if the user's initial prompt sounds decisive.
2. **Stop on ambiguity or conflicts.** If the preview flags missing inputs, duplicate names, or URL conflicts, ask the user how to resolve them instead of guessing.
3. **Make the impact unmistakable.** Before asking for confirmation, summarize what will change (brand, item count, target group/models/URLs, and expected AI answer collection count). If credits will be consumed, show the estimated credit cost alongside the preview.
4. **Commit only after explicit approval.** If the user changes scope or the preview expires, generate a fresh preview before committing.

## 4. Caliber Pitfalls That Trip Agents Up

- **Use official console metric names — never conflate Prominence Score with Mention Rate.** `visibility_score` is Answerbit's **Prominence Score** (0–100; Chinese console: **曝光分数** / **曝光效果分数**), whereas `mention_rate` is **Mention Rate** (Chinese console: **品牌提及率** / **提及率**; parts of the English console also label Mention Rate as *AI Visibility Score*). Always report metrics using the user's console terminology (see [references/metrics.md](references/metrics.md)).
- **Distinguish scheduled cadence from missing data.** Brands run on configurable schedules (for example, twice per week rather than daily). Always check `monitoring_schedule` from `get_brand_context`, `list_brands`, or the trend response `meta` before calling sparse trend dates "missing data". Two sample dates in a 7-day window under a twice-weekly schedule is complete coverage — explain it in terms of the brand's schedule instead of warning about missing daily points.
- **Do not report "no sample" as `0%`.** When no answers exist in the window, say there is no sample and suggest widening the date range or relaxing filters. Only report `0%` when valid samples exist and the measured value is zero.
- **Do not flip rank direction.** Lower `avg_rank` / `average_rank` is **better** (a negative change means rank improved). All other core metrics are higher is better.
- **Do not recalculate server metrics.** Trust server-returned percentages, averages, ranks, and deltas as-is. Never sum per-platform deduplicated product counts across platforms.
- **Do not confuse brand spend with a brand wallet.** Credits live in the team wallet; passing a brand to `get_credit_context` shows attribution, not a separate balance.
- **Do not overclaim.** Report observed window data only — never forecast future visibility, invent causal explanations, or hide truncated/partial results.

## 5. Reference Docs (Load Only When Needed)

Keep this file as your primary guide; read a reference file only when the task calls for exact details (at most once per session):

- **[references/tool-guide.md](references/tool-guide.md)** — Exact parameter tables, filter semantics, pagination rules, and return notes for all 36 tools.
- **[references/metrics.md](references/metrics.md)** — Formal metric definitions, status semantics, and cross-module caliber boundaries.
- **[references/analysis-playbooks.md](references/analysis-playbooks.md)** — End-to-end recipes for executive pulses, competitor gaps, citation audits, reputation drill-downs, shopping cards, and confirmed writes.
- **[references/error-recovery.md](references/error-recovery.md)** — Handling ambiguous names, empty filters, expired cursors, write-state conflicts, and auth/subscription errors.
