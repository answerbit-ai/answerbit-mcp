# Answerbit MCP Tool Reference (36 Tools)

## Common Parameters

- `workspace` *(optional)*: Workspace name or handle. Omit to use the default workspace bound to the current OAuth grant.
- `brand` *(required for brand-scoped tools)*: Brand name, alias, or handle.
- `scope`: `{ date_range: { start: "YYYY-MM-DD", end: "YYYY-MM-DD" }, platforms: [...], granularity: "day"|"week", compare_previous: bool }` (see per-tool notes for `compare_previous` support).
- `filter`: `{ titles, tags, prompts, prompt_query, prompt_status: "active"|"archived"|"all" }`. **OR within a field, AND across fields.**
- `page`: `{ limit: 1..100, cursor: "<next_cursor>" }`. Keep the same `limit`, `scope`, and `filter` when paginating.

---

## 1. Context & Catalog (7)

| Tool | Required | Key optional params | Notes |
| --- | --- | --- | --- |
| `get_brand_context` | — | `workspace` | Returns current workspace, brand summaries (`websites`, `description`, `shop_keywords`, `website_auto_trace`, `shopping_card_enabled`, and competitor profiles), available platforms, timezone, metric definitions, and write capabilities |
| `list_workspaces` | — | `query`, `page` | Lists workspaces accessible to the current token (returns only the bound workspace under a single-workspace grant) |
| `list_brands` | — | `workspace`, `query`, `note`, `page` | Lists brands with `note`, `websites`, `description`, `shop_keywords`, parent/child hierarchy, and competitor summaries; `query` matches name/alias/note, `note` filters by note |
| `list_titles` | `brand` | `workspace`, `query`, `page` | Lists prompt groups (titles) under the brand |
| `list_prompts` | `brand` | `workspace`, `scope`, `filter`, `sort_by(avg_rank\|exposure\|time)`, `sort_order(asc\|desc)`, `page` | Lists monitoring prompts with window metrics; ideal for locating weak prompts |
| `get_prompt_detail` | `brand`, `prompt` | `workspace`, `scope` | `prompt` must be a handle returned by `list_prompts`; returns full prompt config and metrics |
| `update_brand` | `action(prepare\|commit)`, `brand` | `workspace`, `confirmation_token`, `name`, `alias`, `websites[]`, `description`, `note`, `shop_keywords[]`, `website_auto_trace` | Patch-updates brand profile metadata (0 credits; omitted fields stay unchanged); warns if `shop_keywords` is set while shopping card monitoring is disabled; requires prepare → confirm → commit |

---

## 2. Visibility, Trends & Competitors (5)

| Tool | Required | Key optional params | Notes |
| --- | --- | --- | --- |
| `get_brand_visibility` | `brand` | `workspace`, `scope`(incl. `compare_previous`), `filter`, `breakdown(brand\|platform\|title)`, `include_article_summary` | `brand` returns 6 core metrics (set `include_article_summary=true` to also return `article_summary`); `platform` splits by AI platform; `title` ranks topic groups (`title` applies only title/tag filters) |
| `get_visibility_trend` | `brand` | `workspace`, `scope`(incl. `compare_previous`, `day\|week`), `filter`, `metric(visibility_score\|mention_rate\|avg_rank\|citation_count)`, `breakdown(brand\|platform)` | Time-series curve; `citation_count` aggregates tracked articles and ignores prompt-level filters |
| `compare_brand_visibility` | `brand` | `workspace`, `competitors[]`, `scope`(incl. `compare_previous`), `filter`, `metric(visibility_score\|mention_rate\|avg_rank\|first_recommendation_rate\|top3_rate)` | Omit `competitors` to benchmark all configured competitors (parent brands automatically exclude child-family competitors) |
| `create_competitor` | `action(prepare\|commit)`, `brand`, `names[]` | `workspace`, `confirmation_token` | Adds 1–10 tracked competitors (0 credits; skips already-tracked names and the own brand); requires prepare → confirm → commit |
| `update_competitor` | `action(prepare\|commit)`, `brand`, `items[]` | `workspace`, `confirmation_token` | Batch patch-updates 1–10 tracked competitors (`competitor`, `name`, `alias`, `websites[]`, `description`, `shop_keywords[]`; 0 credits; omitted fields stay unchanged); warns if `shop_keywords` is set while shopping card monitoring is disabled; requires prepare → confirm → commit |

---

## 3. Brand Reputation (1)

| Tool | Required | Key optional params | Notes |
| --- | --- | --- | --- |
| `get_brand_reputation` | `brand` | `workspace`, `scope`(incl. `compare_previous`), `filter`, `include[]`, `reputation(positive\|negative\|mixed\|neutral)`, `keyword`, `keyword_sentiment(positive\|negative)`, `page` | `include` accepts `overview`, `trend`, `platform_trend`, `keywords`, `tasks` (default `["overview"]`); sentiment/keyword filters affect only `keywords` and `tasks`; counts only answers mentioning the own brand |

---

## 4. AI Answers & Citation Evidence (8)

| Tool | Required | Key optional params | Notes |
| --- | --- | --- | --- |
| `get_prompt_answers` | `brand` | `workspace`, `scope`, `filter`, `mention(any\|mentioned\|not_mentioned)`, `brand_reputation`, `has_product_card`, `url`, `official_only`, `include(summary\|answer)`, `page` | Paginated AI answer records; defaults to lightweight summaries — use the returned `task` handle with `get_prompt_answer_detail` for full text and citations |
| `get_prompt_answer_detail` | `brand`, `task` | `workspace` | `task` handle from `get_prompt_answers` or `get_brand_reputation(tasks)`; returns full answer text, analysis, citations, `search_queries`, `recommended_queries`, `shopping`, `videos`, and language/region |
| `get_brand_search_queries` | `brand` | `workspace`, `scope`, `filter`, `query`, `limit(1..100)` | Ranks web search queries triggered by AI models in the window with share, prompt coverage, and platform distribution |
| `get_prompt_citations` | `brand` | `workspace`, `scope`, `filter`, `page` | Paginated per-prompt citation summaries |
| `list_citation_domains` | `brand` | `workspace`, `scope`, `filter`, `query`, `official_only`, `page` | Ranked citation domains |
| `get_citation_domain` | `brand`, `domain` | `workspace`, `scope`, `filter` | Single-domain citation overview and platform split |
| `list_cited_pages` | `brand`, `domain` | `workspace`, `scope`, `filter`, `tracked_only`, `official_only`, `page` | Cited pages under a domain with tracking status |
| `get_cited_page_detail` | `brand`, `url` | `workspace`, `scope`, `filter` | Single cited URL metadata, platform citation split, top related prompts, and representative answer samples |

---

## 5. Shopping Cards (3)

| Tool | Required | Key optional params | Notes |
| --- | --- | --- | --- |
| `list_shopping_products` | `brand` | `workspace`, `scope`, `filter`, `channels[]`, `shop_query`, `official_shop_only`, `favorited_only`, `ownership(all\|own\|own_and_competitor)`, `sort_by(last_cited_at\|citation_count)`, `page` | Paginated shopping product catalog with product handles, stores, price ranges, citation counts, and ownership |
| `get_shopping_performance` | `brand` | `workspace`, `scope`(incl. `compare_previous`), `filter`, `channels[]`, `breakdown(summary\|platform\|product\|store\|trend\|competitor)`, `shop_query`, `official_shop_only`, `rank_by_product_count`, `page` | `summary`: trigger/mention/rank/share/official-shop rates; `platform`: per-platform split; `product`: top 50 products; `store`: paginated store ranking with period delta; `trend`: daily & per-platform series; `competitor`: own/child/competitor ranking |
| `get_shopping_product_detail` | `brand`, `product` | `workspace`, `scope`, `filter`, `channels[]` | `product` handle from `list_shopping_products`; returns daily trend, top prompts, co-occurring competitors, and store ranking |

---

## 6. Tracked Content (3)

| Tool | Required | Key optional params | Notes |
| --- | --- | --- | --- |
| `list_owned_articles` | `brand` | `workspace`, `scope`, `title`, `tags[]`, `languages[]`, `statuses[]`, `sources[]`, `page` | Paginated catalog of tracked brand articles and citation performance |
| `get_owned_article_detail` | `brand`, `article` | `workspace` | `article` handle from `list_owned_articles`; returns summary, body text (UTF-8 bounded), tracked URLs, and metadata |
| `create_tracked_article` | `action(prepare\|commit)` | `workspace`, `brand`, `title`, `urls[]`, `content`, `tags[]`, `language`, `confirmation_token` | Provide either `urls` (URL crawl tracking) or `content` (direct text import, requires `title`) — mutually exclusive; requires prepare → confirm → commit |

---

## 7. Prompt Management & AI Answer Collection (5, Confirmed Writes)

| Tool | Required on `prepare` | Key optional params | Notes |
| --- | --- | --- | --- |
| `create_title` | `action="prepare"`, `brand`, `name` | `workspace`, `description` | Creates a prompt group under the brand (0 credits; validates duplicate names) |
| `create_prompts` | `action="prepare"`, `brand`, `items[{text, title}]` | `workspace`, `items[].tags`, `items[].monitor_models`, `items[].active(default true)` | Up to 50 items per batch; omitting `monitor_models` binds all enabled models on the brand |
| `archive_prompts` | `action="prepare"`, `brand`, `prompts[]` | `workspace`, `restore(default false)` | Archives or restores prompts (accepts prompt text or handles) |
| `update_prompt_metadata` | `action="prepare"`, `brand`, `prompts[{prompt}]` | `workspace`, `prompts[].title`, `prompts[].tags`(full replace), `prompts[].active` | Batch-updates group, tags, or active status; each item must change at least one field |
| `trigger_prompt_run` | `action="prepare"`, `brand`, `prompts[]` | `workspace`, `platforms[]`, `run_count(1..20)` | Triggers immediate AI answer collection; preview includes `expected_task_count` (`prompts × platforms × run_count`) |

---

## 8. Credits & Billing (4)

| Tool | Required | Key optional params | Notes |
| --- | --- | --- | --- |
| `get_credit_context` | — | `workspace`, `brand`, `scope` | Omit `brand` for team wallet balance and cycle usage; pass `brand` for brand-level spend attribution |
| `list_credit_usage` | — | `workspace`, `brand`, `scope`, `operation`, `status(reserved\|confirmed\|released\|expired)`, `page` | Paginated credit ledger entries |
| `get_billing_rules` | — | `workspace` | Current and previous billing rules with per-operation unit credit costs |
| `estimate_operation_cost` | `operation`, `amount` | `workspace` | Calculates estimated credit cost under active billing rules |
