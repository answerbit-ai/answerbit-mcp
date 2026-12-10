# Answerbit MCP 工具参考（34 工具）

所有工具共享以下通用参数结构：
- `workspace`：可选，工作区名称或 handle；省略时使用当前授权绑定的默认工作区。
- `brand`：品牌级工具必填，支持品牌名称、别名或 handle。
- `scope`：`{ date_range: { start: "YYYY-MM-DD", end: "YYYY-MM-DD" }, platforms: [...], granularity: "day"|"week", compare_previous: bool }`（是否支持 `compare_previous` 以各工具说明为准）。
- `filter`：`{ titles, tags, prompts, prompt_query, prompt_status: "active"|"archived"|"all" }`；**同字段内部 OR，跨字段之间 AND**。
- `page`：`{ limit: 1..100, cursor: "<next_cursor>" }`；翻页时原样传 `next_cursor` 并保持同一 `limit` 与筛选条件。

---

## 1. 上下文与目录（6）

| 工具 | 必填参数 | 核心可选参数 | 说明 |
|---|---|---|---|
| `get_brand_context` | 无 | `workspace` | 返回当前工作区、品牌摘要、可用平台、时区、指标定义与写能力 |
| `list_workspaces` | 无 | `query`, `page` | 分页列出当前凭证可访问的工作区（单工作区授权下仅返回已绑定的工作区） |
| `list_brands` | 无 | `workspace`, `query`, `note`, `page` | 分页列出品牌（含备注 `note`、官网域名 `websites`、父子品牌结构与竞品摘要）；`query` 同时匹配名称/别名/备注，`note` 按备注筛选 |
| `list_titles` | `brand` | `workspace`, `query`, `page` | 分页列出品牌下的提问分组（Title） |
| `list_prompts` | `brand` | `workspace`, `scope`, `filter`, `sort_by(avg_rank\|exposure\|time)`, `sort_order(asc\|desc)`, `page` | 分页列出监测提问及区间指标；用于定位薄弱提问 |
| `get_prompt_detail` | `brand`, `prompt` | `workspace`, `scope` | `prompt` 必须为 `list_prompts` 返回的 handle；返回单条提问完整配置与指标 |

---

## 2. 可见度、趋势与竞品管理（4）

| 工具 | 必填参数 | 核心可选参数 | 说明 |
|---|---|---|---|
| `get_brand_visibility` | `brand` | `workspace`, `scope`(含环比), `filter`, `breakdown(brand\|platform\|title)` | `brand` 返回 6 项核心指标 + `article_summary`；`platform` 返回分平台指标；`title` 返回按主题分组排行（`title` 仅应用 title/tag 筛选） |
| `get_visibility_trend` | `brand` | `workspace`, `scope`(含环比、day\|week), `filter`, `metric(visibility_score\|mention_rate\|avg_rank\|citation_count)`, `breakdown(brand\|platform)` | 返回时间序列曲线；`citation_count` 按品牌追踪文章汇总，忽略 prompt 级筛选 |
| `compare_brand_visibility` | `brand` | `workspace`, `competitors[]`, `scope`(含环比), `filter`, `metric(visibility_score\|mention_rate\|avg_rank\|first_recommendation_rate\|top3_rate\|citation_rate)` | 省略 `competitors` 时对比全部已配置竞品（父品牌自动过滤子品牌族内竞品）；不支持 `citation_count` |
| `create_competitor` | `action(prepare\|commit)`, `brand`, `names[]` | `workspace`, `confirmation_token` | 批量新增 1–10 个跟踪竞品（0 积分，自动跳过已跟踪与本品牌），严格走 prepare → 确认 → commit |

---

## 3. 品牌口碑（1）

| 工具 | 必填参数 | 核心可选参数 | 说明 |
|---|---|---|---|
| `get_brand_reputation` | `brand` | `workspace`, `scope`(含环比), `filter`, `include[]`, `reputation(positive\|negative\|mixed\|neutral)`, `keyword`, `keyword_sentiment(positive\|negative)`, `page` | `include` 支持 `overview`、`trend`、`platform_trend`、`keywords`、`tasks`（默认 `["overview"]`）；口碑与关键词筛选仅作用于 `keywords`/`tasks`；仅统计已提及本品牌的回答 |

---

## 4. 回答与引用证据（8）

| 工具 | 必填参数 | 核心可选参数 | 说明 |
|---|---|---|---|
| `get_prompt_answers` | `brand` | `workspace`, `scope`, `filter`, `mention(any\|mentioned\|not_mentioned)`, `brand_reputation`, `has_product_card`, `url`, `official_only`, `include(summary\|answer)`, `page` | 分页查询回答记录；默认轻量摘要，需要单条完整正文与引用链接时用返回的 `task` handle 调 detail |
| `get_prompt_answer_detail` | `brand`, `task` | `workspace` | `task` 来自 `get_prompt_answers` 或 `get_brand_reputation(tasks)` 的回答记录 handle；返回完整回答正文、回答分析、引用链接、AI 检索词（`search_queries`）、推荐追问（`recommended_queries`）、商品卡（`shopping`）、视频卡（`videos`）与语言/地区 |
| `get_brand_search_queries` | `brand` | `workspace`, `scope`, `filter`, `query`, `limit(1..100)` | 汇总窗口内大模型回答实际触发的联网搜索词高频排行、占比、覆盖提问数与平台分布 |
| `get_prompt_citations` | `brand` | `workspace`, `scope`, `filter`, `page` | 分页返回各提问的引用汇总指标 |
| `list_citation_domains` | `brand` | `workspace`, `scope`, `filter`, `query`, `official_only`, `page` | 分页返回引用域名排行 |
| `get_citation_domain` | `brand`, `domain` | `workspace`, `scope`, `filter` | 查看单个域名的引用概览与分平台分布 |
| `list_cited_pages` | `brand`, `domain` | `workspace`, `scope`, `filter`, `tracked_only`, `official_only`, `page` | 分页返回指定域名下被引用的具体页面与追踪状态 |
| `get_cited_page_detail` | `brand`, `url` | `workspace`, `scope`, `filter` | 下钻单篇被引用页面的元信息、分平台引用分布、关联提问排行与代表回答样本 |

---

## 5. 商品卡分析（3）

| 工具 | 必填参数 | 核心可选参数 | 说明 |
|---|---|---|---|
| `list_shopping_products` | `brand` | `workspace`, `scope`, `filter`, `channels[]`, `shop_query`, `official_shop_only`, `favorited_only`, `ownership(all\|own\|own_and_competitor)`, `sort_by(last_cited_at\|citation_count)`, `page` | 分页查询商品卡目录，返回商品 handle、店铺、价格区间、出现次数与竞品归属 |
| `get_shopping_performance` | `brand` | `workspace`, `scope`(含环比), `filter`, `channels[]`, `breakdown(summary\|platform\|product\|store\|trend\|competitor)`, `shop_query`, `official_shop_only`, `rank_by_product_count`, `page` | `summary` 返回触发率/提及率/均排/商品数占比/官旗提及率；`platform` 按平台拆分；`product` 返回头部 50 商品；`store` 分页返回品牌级店铺曝光排行及环比；`trend` 返回触发率/提及率/均排日曲线与分平台曲线；`competitor` 返回本品/子品牌/竞品商品卡提及率与均排排行 |
| `get_shopping_product_detail` | `brand`, `product` | `workspace`, `scope`, `filter`, `channels[]` | `product` 为 `list_shopping_products` 返回的 handle；返回单商品日趋势、高频提问、共现竞品与店铺排行 |

---

## 6. 内容追踪（3）

| 工具 | 必填参数 | 核心可选参数 | 说明 |
|---|---|---|---|
| `list_owned_articles` | `brand` | `workspace`, `scope`, `title`, `tags[]`, `languages[]`, `statuses[]`, `sources[]`, `page` | 分页查询品牌已追踪文章目录与引用表现 |
| `get_owned_article_detail` | `brand`, `article` | `workspace` | `article` 必须为 `list_owned_articles` 返回的 handle；返回文章摘要、正文（UTF-8 截断）、追踪链接与元数据 |
| `create_tracked_article` | `action(prepare\|commit)` | `workspace`, `brand`, `title`, `urls[]`, `content`, `tags[]`, `language`, `confirmation_token` | `urls`（URL 抓取追踪）与 `content`（正文直接导入，需提供 `title`）二选一；写操作严格走 prepare → 确认 → commit |

---

## 7. 监测提问管理与回答采集（5，均走预览确认）

| 工具 | prepare 必填 | 核心可选参数 | 说明 |
|---|---|---|---|
| `create_title` | `action="prepare"`, `brand`, `name` | `workspace`, `description` | 在指定品牌下新建提示词分组（0 积分，自动校验重名） |
| `create_prompts` | `action="prepare"`, `brand`, `items[{text, title}]` | `workspace`, `items[].tags`, `items[].monitor_models`, `items[].active(默认 true)` | 最多 50 条/批；未传 `monitor_models` 时默认绑定品牌全部已开启模型 |
| `archive_prompts` | `action="prepare"`, `brand`, `prompts[]` | `workspace`, `restore(默认 false)` | 归档或恢复指定监测提问（支持正文或 handle） |
| `update_prompt_metadata` | `action="prepare"`, `brand`, `prompts[{prompt}]` | `workspace`, `prompts[].title`, `prompts[].tags`(全量替换), `prompts[].active` | 批量更新提问分组、标签或启停状态；每项至少修改一个字段 |
| `trigger_prompt_run` | `action="prepare"`, `brand`, `prompts[]` | `workspace`, `platforms[]`, `run_count(1..20)` | 立即发起大模型回答采集；prepare 预览包含预计采集次数 `expected_task_count`（提问数 × 平台数 × 采集轮次） |

---

## 8. 计费与成本估算（4）

| 工具 | 必填参数 | 核心可选参数 | 说明 |
|---|---|---|---|
| `get_credit_context` | 无 | `workspace`, `brand`, `scope` | 省略 `brand` 返回团队钱包余额与周期用量；传入 `brand` 返回品牌消费归因 |
| `list_credit_usage` | 无 | `workspace`, `brand`, `scope`, `operation`, `status(reserved\|confirmed\|released\|expired)`, `page` | 分页查询积分消费明细 |
| `get_billing_rules` | 无 | `workspace` | 返回当前与上一版本计费规则及各项操作的单位积分成本 |
| `estimate_operation_cost` | `operation`, `amount` | `workspace` | 按当前生效计费规则计算指定操作数量对应的预计积分消耗 |
