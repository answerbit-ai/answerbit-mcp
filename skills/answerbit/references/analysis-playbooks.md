# Analysis Playbooks

## 1. Executive Visibility Pulse (30-Day Overview)

1. Call `get_brand_context` (skip if context is already loaded).
2. Run in parallel with `scope.compare_previous = true`:
   - `get_brand_visibility(breakdown="brand")`
   - `get_brand_visibility(breakdown="platform")`
   - `get_brand_visibility(breakdown="title")`
   - `get_visibility_trend(metric="visibility_score", scope={granularity: "day", compare_previous: true})`
3. Summarize the headline metrics + deltas first, then call out the strongest/weakest platforms and topic groups.

## 2. Competitor Gap Diagnosis

1. Run `compare_brand_visibility(scope={compare_previous: true})` across core metrics (`visibility_score`, `mention_rate`, `avg_rank`).
2. Locate lagging prompts with `list_prompts(sort_by="exposure", sort_order="asc")`.
3. Inspect representative missed answers using `get_prompt_answers(mention="not_mentioned")` → `get_prompt_answer_detail(task=<handle>)` to see which competitors and citations won.

## 3. Citation & Tracked Content Audit

1. Compare `list_citation_domains()` against `list_citation_domains(official_only=true)` to measure official-site citation share.
2. Drill into top third-party domains via `get_citation_domain` → `list_cited_pages` → `get_cited_page_detail`.
3. Cross-check `list_owned_articles` and `get_prompt_citations` to identify high-priority prompts lacking authoritative owned citations.

## 4. Negative Reputation Root-Cause Drill-Down

1. Call `get_brand_reputation(include=["overview", "trend", "platform_trend", "keywords"], scope={compare_previous: true})` in a single request.
2. When negative share rises or a negative keyword spikes, call `get_brand_reputation(include=["tasks"], reputation="negative", keyword="<keyword>")`.
3. Open representative answer records with `get_prompt_answer_detail(task=<handle>)` to inspect the full AI response, citations, and triggered web search queries.

## 5. Shopping Card & Official-Shop Performance

1. Start with `get_shopping_performance(breakdown="summary", scope={compare_previous: true})`.
2. Drill down as needed:
   - Trend: `breakdown="trend"` (includes per-platform series)
   - Competitors: `breakdown="competitor"`
   - Stores: `breakdown="store"` (optionally `official_shop_only=true` or `shop_query`)
   - Single product: `list_shopping_products` → `get_shopping_product_detail(product=<handle>)`.

## 6. Confirmed Write with Credit Estimate (Example: Triggering AI Answer Collection)

1. Confirm target prompts via `list_prompts` or user input.
2. Call `trigger_prompt_run(action="prepare", brand=..., prompts=[...], platforms=[...], run_count=...)` to obtain `confirmation_summary`, `expected_task_count`, and `confirmation_token`.
3. If cost matters or the batch is large, call `get_billing_rules` to identify the operation key, then `estimate_operation_cost(operation, amount=expected_task_count)` and show the credit estimate alongside the preview.
4. Only after the user explicitly confirms, call `trigger_prompt_run(action="commit", confirmation_token=...)`.
