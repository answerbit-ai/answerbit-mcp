# Metric Calibers & Semantic Rules

## 1. Metric Status (`MetricStatus`)

| `status` | Meaning | How to report |
| --- | --- | --- |
| `available` | Valid samples exist and value is non-zero | Report value, rank, and period-over-period delta normally |
| `zero` | Valid samples exist and computed value is `0` | State clearly that samples exist and the measured value is `0` |
| `no_sample` | No valid answer records in the window/filter | **Never report as `0` or `0%`**; suggest widening `date_range` or relaxing filters |
| `unavailable` | Metric is not supported for this entity/dimension (e.g., parent-brand industry rank/competitors) | State that the metric is unavailable; do not extrapolate |

- **Direction**: `avg_rank` / `average_rank` is **lower is better** (negative delta = rank improved). All other core metrics are **higher is better**.
- **No recalculation**: Always trust server-returned rates, averages, ranks, and deltas.
- **Scheduled monitoring cadence**: `get_brand_context`, `list_brands`, and trend responses (`meta.monitoring_schedule`) expose each brand's active monitoring schedule (`source`, `summary`, per-platform `frequency_count` / `frequency_unit`). Sparse dates in a daily trend (e.g., 2 dates in a 7-day window for a 2/week brand) reflect normal scheduled collection rather than missing data; if `summary` reports `"scheduled monitoring paused"`, state that scheduled runs are paused.

---

## 2. Visibility Metrics (`visibility`)

Always report metrics using official Answerbit console names (English names for English replies; Chinese names for Chinese replies). Note that `visibility_score` maps to **Prominence Score** (**曝光分数**), distinct from `mention_rate` (**Mention Rate** / **品牌提及率**, which parts of the English console also label *AI Visibility Score*).

| Metric key | Console Name (EN) | Console Name (ZH) | Unit | Direction | Definition |
| --- | --- | --- | --- | --- | --- |
| `visibility_score` | **Prominence Score** | **曝光效果分数 / 曝光分数** | score (0-100) | Higher is better | Composite score weighting brand mention, ranking position, and sentiment (unmentioned answers score 0) |
| `mention_rate` | **Mention Rate** *(AI Visibility Score)* | **品牌提及率 / 提及率** | % | Higher is better | Share of completed AI answers mentioning the target brand |
| `avg_rank` | **Average Rank** *(Brand Mention Ranking)* | **平均排名** | rank | Lower is better | Mean ranking position across mentioned answers with valid rank samples (unmentioned answers excluded) |
| `first_recommendation_rate` | **First-Recommendation Rate** | **首推率** | % | Higher is better | Share of completed answers where the brand's best rank is #1 |
| `top3_rate` | **Top-3 Mention Rate** | **TOP3 提及率** | % | Higher is better | Share of completed answers where the brand's best rank is within top 3 |
| `citation_rate` | **Official Website Citation Rate** | **品牌官网引用率** | % | Higher is better | Share of completed answers citing the brand's official domain or subdomain |
| `citation_count` | **Tracked Article Citations** | **追踪文章引用次数** | count | Higher is better | Citations of the brand's tracked articles (trend-only; ignores prompt-level filters) |

- `get_brand_visibility(breakdown="brand", include_article_summary=true)` also returns `article_summary` (omitted by default; newly added & total tracked articles, citation count, effective rate, longest citation streak, and related article handle).
- `get_brand_visibility(breakdown="title")` applies only `filter.titles` and `filter.tags`, ignoring `filter.prompts` and `filter.prompt_query` (flagged in `meta.warnings`).

---

## 3. Brand Reputation (`reputation`)

- Counts **only AI answers that mention the own brand and have completed reputation evaluation**; competitor reputation is not included.
- Sentiments: `positive`, `negative`, `mixed`, `neutral`.
- `reputation`, `keyword`, and `keyword_sentiment` filters apply only to `keywords` and `tasks` — they do not alter `overview`, `trend`, or `platform_trend`.
- With `compare_previous=true`, `previous_total`, `previous_count`, `previous_rate`, and `rate_delta` are returned only when the previous window has valid samples (`previous_total > 0`).

---

## 4. Shopping Cards (`shopping`)

| Metric key | Definition |
| --- | --- |
| `trigger_rate` | Share of collected AI answers that triggered shopping cards |
| `mention_rate` | Own-brand shopping card mention rate across collected answers |
| `average_rank` | Own-brand average shopping card rank (lower is better) |
| `product_count_share` | Own-brand deduplicated product count divided by total deduplicated products |
| `official_shop_mention_rate` | Mention rate of official-flagship products (primary own-brand cards for single brands; deduplicated answers for parent brands) |

- **Never sum per-platform deduplicated product counts across platforms.**
- `breakdown="product"` returns at most the top 50 products; use `list_shopping_products` for full paginated browsing.

---

## 5. Credits & Billing (`billing`)

- `get_credit_context` **without `brand`** returns the **team wallet balance** (available, reserved, granted this cycle, consumed this cycle, expiring soon).
- `get_credit_context` **with `brand`** returns **that brand's spend attribution**, not an independent brand wallet.
- To estimate credits, call `get_billing_rules` to confirm the exact `operation` key, then call `estimate_operation_cost(operation, amount)`.
