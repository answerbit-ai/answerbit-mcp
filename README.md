# Answerbit MCP & Agent Skills

Official agent skills and Claude Code plugin for the **[Answerbit](https://answerbit.qq.com)** GEO (Generative Engine Optimization) MCP server.

Answerbit tracks how brands are mentioned, ranked, and cited across AI answer engines. Connecting your AI agent to the Answerbit MCP server together with this skill helps it choose the right tools across all **34 MCP tools** (27 read + 7 confirmed write), follow metric calibers accurately, and enforce the `prepare → confirm → commit` protocol for write operations.

## Prerequisites

- An active **Answerbit** workspace subscription (required for workspace data queries and write operations).
- OAuth sign-in is triggered automatically on first connection — no static token needs to be pasted.

## Install

### Option 1: Install the Agent Skill via `skills` CLI (Cursor, Claude Code, Codex, Antigravity, etc.)

```bash
npx skills add answerbit-ai/answerbit-mcp
```

Then add the remote Answerbit MCP server to your client configuration:

```json
{
  "mcpServers": {
    "answerbit": {
      "type": "http",
      "url": "https://answerbit.qq.com/mcp"
    }
  }
}
```

> Client config keys vary slightly by editor (for example, Cursor / Claude Code use `mcpServers`, VS Code uses `servers`).

### Option 2: Install as a Claude Code Plugin (MCP + Skill bundled)

In Claude Code:

```text
/plugin marketplace add answerbit-ai/answerbit-mcp
/plugin install answerbit@answerbit-mcp
```

This registers both the remote Answerbit MCP server (`https://answerbit.qq.com/mcp`) and the `answerbit` agent skill in one step.

## Included Skills

| Skill | Description |
| --- | --- |
| [`answerbit`](skills/answerbit/SKILL.md) | Official Answerbit GEO MCP guide: context & handle handling, 34-tool routing table, metric calibers, analysis playbooks, confirmed write workflows, and error recovery. |

### Capability Coverage (34 Tools)

- **Workspace & Catalog (6)**: `get_brand_context`, `list_workspaces`, `list_brands`, `list_titles`, `list_prompts`, `get_prompt_detail`
- **Visibility & Competitors (4)**: `get_brand_visibility`, `get_visibility_trend`, `compare_brand_visibility`, `create_competitor`
- **Brand Reputation (1)**: `get_brand_reputation`
- **AI Answers & Citations (8)**: `get_prompt_answers`, `get_prompt_answer_detail`, `get_brand_search_queries`, `get_prompt_citations`, `list_citation_domains`, `get_citation_domain`, `list_cited_pages`, `get_cited_page_detail`
- **Shopping Cards (3)**: `list_shopping_products`, `get_shopping_performance`, `get_shopping_product_detail`
- **Tracked Content (3)**: `list_owned_articles`, `get_owned_article_detail`, `create_tracked_article`
- **Prompt Management & Runs (5)**: `create_title`, `create_prompts`, `archive_prompts`, `update_prompt_metadata`, `trigger_prompt_run`
- **Credits & Billing (4)**: `get_credit_context`, `list_credit_usage`, `get_billing_rules`, `estimate_operation_cost`

## License

[MIT](LICENSE)
