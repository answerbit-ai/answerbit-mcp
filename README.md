# Answerbit MCP & Agent Skills

Official agent skills for the **[Answerbit](https://answerbit.qq.com)** GEO (Generative Engine Optimization) MCP server.

Answerbit tracks how brands are mentioned, ranked, cited, and featured across AI answer engines. Pairing your Answerbit environment's remote MCP endpoint (for example `https://answerbit.qq.com/mcp`, or your regional deployment's `/mcp` URL) with this skill equips your AI agent to route across all **36 MCP tools** (27 read + 9 confirmed write), quote metrics with console-identical calibers, and enforce preview-before-commit guardrails on every write.

## Prerequisites

- An active **Answerbit** workspace subscription (or free trial).
- Authentication uses **OAuth 2.1 + PKCE** in your browser on first connection — no static API key required.

---

## Client Setup

> Replace `https://answerbit.qq.com/mcp` with your own Answerbit deployment's `/mcp` endpoint URL if you are using a regional / overseas edition.

### Claude Code

1. Register the remote MCP server and install the official skill:

```bash
claude mcp add --transport http answerbit https://answerbit.qq.com/mcp
```

```bash
npx skills add answerbit-ai/answerbit-mcp
```

2. Run `/mcp` inside Claude Code, select `answerbit`, and complete browser OAuth sign-in.

---

### Cursor

1. Open **Settings → MCP** (or edit `~/.cursor/mcp.json`) and add:

```json
{
  "mcpServers": {
    "answerbit": {
      "url": "https://answerbit.qq.com/mcp"
    }
  }
}
```

2. Install the official agent skill:

```bash
npx skills add answerbit-ai/answerbit-mcp
```

3. Click **Connect / Needs Login** in Cursor's MCP panel to complete browser OAuth sign-in.

---

### Antigravity

1. Add `answerbit` to your global MCP config (`~/.gemini/config/mcp_config.json`):

```json
{
  "mcpServers": {
    "answerbit": {
      "url": "https://answerbit.qq.com/mcp"
    }
  }
}
```

2. Install the official agent skill:

```bash
npx skills add answerbit-ai/answerbit-mcp
```

Browser OAuth sign-in starts automatically on first tool use.

---

### Codex

1. Register the remote MCP server and install the skill:

```bash
codex mcp add answerbit --url https://answerbit.qq.com/mcp
```

```bash
npx skills add answerbit-ai/answerbit-mcp
```

2. Sign in via browser OAuth:

```bash
codex mcp login answerbit
```

---

### Other MCP Clients

Any client supporting **Streamable HTTP** and **OAuth 2.1 + PKCE** can connect to `https://answerbit.qq.com/mcp` (config keys vary by client, e.g. `mcpServers` or `servers`), and install the skill via:

```bash
npx skills add answerbit-ai/answerbit-mcp
```

---

## First Prompts to Try

Once connected, verify your setup with any of these prompts (Answerbit replies in your language):

- `"Show the brands, competitors, and AI platforms available in my workspace."`
- `"Summarize this brand's 30-day GEO visibility by platform and compare against competitors."`
- `"Analyze recent negative reputation trends and show representative AI answers."`
- `"Prepare to create these monitoring prompts and estimate the credit cost before I confirm."`

---

## Included Skills

| Skill | Description |
| --- | --- |
| [`answerbit`](skills/answerbit/SKILL.md) | Official Answerbit GEO runbook: pre-flight context & brand disambiguation, scenario-driven routing across all 36 tools, confirmed write guardrails, caliber pitfalls, and on-demand reference docs. |

### Capability Coverage (36 Tools)

- **Workspace & Catalog (7)**: `get_brand_context`, `list_workspaces`, `list_brands`, `list_titles`, `list_prompts`, `get_prompt_detail`, `update_brand`
- **Visibility & Competitors (5)**: `get_brand_visibility`, `get_visibility_trend`, `compare_brand_visibility`, `create_competitor`, `update_competitor`
- **Brand Reputation (1)**: `get_brand_reputation`
- **AI Answers & Citations (8)**: `get_prompt_answers`, `get_prompt_answer_detail`, `get_brand_search_queries`, `get_prompt_citations`, `list_citation_domains`, `get_citation_domain`, `list_cited_pages`, `get_cited_page_detail`
- **Shopping Cards (3)**: `list_shopping_products`, `get_shopping_performance`, `get_shopping_product_detail`
- **Tracked Content (3)**: `list_owned_articles`, `get_owned_article_detail`, `create_tracked_article`
- **Prompt Management & Runs (5)**: `create_title`, `create_prompts`, `archive_prompts`, `update_prompt_metadata`, `trigger_prompt_run`
- **Credits & Billing (4)**: `get_credit_context`, `list_credit_usage`, `get_billing_rules`, `estimate_operation_cost`

## License

[MIT](LICENSE)
