# 指标口径与语义约束

## 1. 通用指标状态（`MetricStatus`）

| `status` | 含义 | 解释规则 |
|---|---|---|
| `available` | 有有效样本且值非零 | 正常展示数值、排名与环比变化 |
| `zero` | 有有效样本且计算结果为 0 | 明确表示为“有监测样本但表现值为 0”，与无样本区分 |
| `no_sample` | 范围内无有效监测样本 | 不得说成 0，提示扩大日期范围或检查筛选条件 |
| `unavailable` | 该维度或实体不支持该指标（如父品牌不支持行业排名/竞品） | 如实说明该口径不可用，不自行推算 |

- **指标方向**：`avg_rank` / `average_rank` 为**越低越好**（负向 delta 代表排名提升）；其余核心指标均为**越高越好**。
- **不重复计算**：占比、均值、排名、环比差值均以服务端返回为准。

---

## 2. 可见度核心指标（`visibility`）

| 指标 Key | 单位 | 方向 | 口径说明 |
|---|---|---|---|
| `visibility_score` | score | 越高越好 | Answerbit 品牌可见度综合评分 |
| `mention_rate` | % | 越高越好 | 有效回答中提及目标品牌的比例 |
| `avg_rank` | rank | 越低越好 | 存在有效排名样本时的平均出现位置 |
| `first_recommendation_rate` | % | 越高越好 | 有效回答中目标品牌排名第 1（首推）的比例 |
| `top3_rate` | % | 越高越好 | 有效回答中目标品牌进入前 3 名的比例 |
| `citation_rate` | % | 越高越好 | 有效回答中引用品牌官网的比例 |
| `citation_count` | count | 越高越好 | 品牌追踪文章在回答中的被引用次数（仅用于趋势，忽略 prompt 级筛选） |

- `get_brand_visibility(breakdown=brand)` 额外返回 `article_summary`（区间新增/累计追踪文章数、被引次数、有效率、最长被引天数及对应文章 handle）。
- `get_brand_visibility(breakdown=title)` 仅应用 `filter.titles` 与 `filter.tags`，忽略 `filter.prompts` / `filter.prompt_query`（响应 `meta.warnings` 会提示）。

---

## 3. 品牌口碑口径（`reputation`）

- 仅统计**已提及当前品牌且已完成口碑评价**的 AI 回答，不涵盖竞品口碑。
- 口碑极性分为 `positive`（正向）、`negative`（负向）、`mixed`（混合）、`neutral`（中立）。
- `reputation`、`keyword`、`keyword_sentiment` 筛选仅影响 `keywords` 与 `tasks`，不影响 `overview` / `trend` / `platform_trend`。
- `compare_previous=true` 时，仅当上一周期存在有效样本（`previous_total > 0`）才返回 `previous_total`、`previous_count`、`previous_rate` 与 `rate_delta`。

---

## 4. 商品卡口径（`shopping`）

| 指标 Key | 口径说明 |
|---|---|
| `trigger_rate` | 触发商品卡的回答数占已采集回答总数的比例 |
| `mention_rate` | 本品牌商品卡提及率（按已采集回答数计算） |
| `average_rank` | 本品牌商品卡平均展示排名（越低越好） |
| `product_count_share` | 本品牌商品数占全部商品数的比例（按去重商品数计算） |
| `official_shop_mention_rate` | 本品牌官旗商品提及率（单品牌按一级本品商品卡计，父品牌按去重回答数计） |

- **重要约束**：平台维度的去重商品数**不可跨平台直接相加**；`breakdown=product` 仅返回前 50 个商品，全量浏览请使用 `list_shopping_products` 分页。

---

## 5. 计费口径（`billing`）

- `get_credit_context` **不传 `brand`** 返回团队级钱包余额（可用、冻结、当期发放、当期消耗、即将过期）；**传入 `brand`** 返回该品牌的消费归因，不是品牌独立钱包余额。
- 预估积分时通过 `get_billing_rules` 确认 `operation` 名称，再调用 `estimate_operation_cost(operation, amount)` 计算预计消耗。
