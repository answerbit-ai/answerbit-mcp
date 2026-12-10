# 典型分析组合剧本

按用户问题选择最小工具链路，所有并行或串联查询尽量保持同一 `scope`（日期、平台、时区）与 `filter`。

## 1. 团队/品牌总览看板（Overview Dashboard）

1. `get_brand_context`：获取默认工作区、品牌列表与可用平台（品牌多时用 `list_brands`）。
2. 对目标品牌并行调用：
   - `get_brand_visibility(breakdown="brand", scope={compare_previous: true})`（6 项核心指标 + `article_summary`）
   - `get_brand_visibility(breakdown="platform", scope={compare_previous: true})`（平台强弱分布）
   - `get_brand_visibility(breakdown="title", scope={compare_previous: true})`（主题分组强弱排行）
3. 如需趋势补充，调用 `get_visibility_trend(metric="visibility_score", breakdown="brand", scope={granularity: "day", compare_previous: true})`。

## 2. 竞品差距诊断

1. `compare_brand_visibility(metric="visibility_score", scope={compare_previous: true})` 识别领先竞品。
2. 按需补查 `compare_brand_visibility` 的 `mention_rate` / `first_recommendation_rate` / `top3_rate` / `citation_rate` 定位差距环节（是没提及、排位靠后还是官网未被引用）。
3. `list_prompts(sort_by="exposure", sort_order="asc")` 找出提及率最低的重点提问。
4. `get_prompt_answers(filter={prompts: [...]})` + `get_prompt_answer_detail(task=...)` 抽样核验大模型为何优先推荐竞品。

## 3. 引用来源与内容优化审计

1. `list_citation_domains` 查看高权重引用域名，再用 `list_citation_domains(official_only=true)` 对比官网被引用占比。
2. 对头部第三方域名调用 `get_citation_domain` 和 `list_cited_pages` 找到高频被引页面。
3. 调用 `list_owned_articles` 核对品牌已追踪内容的被引效果，结合 `get_prompt_citations` 找出缺少高权威引用的薄弱提问。

## 4. 品牌口碑负面根因下钻

1. `get_brand_reputation(include=["overview", "trend", "platform_trend", "keywords"], scope={compare_previous: true})` 一次获取口碑分布、总趋势、分平台曲线与高频评价词。
2. 发现负向占比上升或特定负面词突出时，调用 `get_brand_reputation(include=["tasks"], reputation="negative", keyword="<词>")` 定位关联回答记录。
3. 使用返回的 `task` handle 调用 `get_prompt_answer_detail` 查看原始 AI 回答分析、引用来源与 AI 检索词。

## 5. 商品卡与官旗表现分析

1. `get_shopping_performance(breakdown="summary", scope={compare_previous: true})` 查看触发率、提及率、均排、商品数占比与官旗提及率。
2. 按需拆分：
   - 走势：`breakdown="trend"`（含分平台曲线）
   - 竞品对比：`breakdown="competitor"`
   - 店铺分布：`breakdown="store"`（可配合 `official_shop_only=true` / `shop_query`）
   - 单品下钻：`list_shopping_products` → `get_shopping_product_detail(product=<handle>)`。

## 6. 受控写操作 + 积分预估（以立即采集大模型回答为例）

1. 先用 `list_prompts` 或用户输入确认目标监测提问列表。
2. 调用 `trigger_prompt_run(action="prepare", brand=..., prompts=[...], platforms=[...], run_count=...)`，拿到 `confirmation_summary`、预计采集次数（`expected_task_count`）和 `confirmation_token`。
3. 如用户关心费用或采集规模较大，调用 `get_billing_rules` 找到对应操作项，再用 `estimate_operation_cost(operation, amount=expected_task_count)` 计算预计积分消耗，与预览一并呈现给用户。
4. 用户明确确认后，仅传 `action="commit"` 和原样 `confirmation_token` 提交执行。
