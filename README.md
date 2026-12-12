# RisingNiches MCP Server

RisingNiches is a daily software market intelligence database for finding profitable app and micro-SaaS ideas across 173,886 indexed products, 1,708 revenue-verified niches, and 15.5M+ scanned store reviews in 15 countries.

This repository packages the registry manifests, client plugin definitions, and connection docs for the hosted RisingNiches remote MCP server (Streamable HTTP, protocol `2025-06-18`).

- Browse the live database: [Profitable App & Micro-SaaS Ideas (1,708 Validated Niches)](https://risingniches.com/w/)
- Get an MCP token and client snippets: [RisingNiches MCP Connect](https://risingniches.com/connect)
- Machine discovery card: [`https://risingniches.com/.well-known/mcp.json`](https://risingniches.com/.well-known/mcp.json)
- Live dataset scope and daily UTC snapshot: [`https://risingniches.com/api/stats.json`](https://risingniches.com/api/stats.json)
- Methodology and verification guide: [About RisingNiches](https://risingniches.com/about)

## Live Data Scope

Data refreshes daily at 08:30 UTC across 10 software platforms (iOS App Store, Google Play, Mac App Store, Web SaaS, Chrome Web Store, Shopify App Store, GitHub, Product Hunt, Hacker News, and verified SaaS listings):

| Metric | Current Verified Count | Source Endpoint |
| :--- | :--- | :--- |
| Indexed software products | 173,886 | `/api/stats.json` |
| Revenue-scored apps | 9,914 | `/api/stats.json` |
| Validated niches tracked | 1,708 (796 published, 742 multi-entrant) | `/w/` |
| Scanned store reviews | 15,529,202 (10,967,693 1-2 star) | `/api/stats.json` |
| Countries tracked | 15 | `/about` |

## Remote Endpoint

No local binary, Docker image, or database clone is required. Issue a personal token at [risingniches.com/connect](https://risingniches.com/connect) and point any Streamable HTTP MCP client to:

```text
https://risingniches.com/mcp/<YOUR_TOKEN>
```

For ChatGPT Deep Research (`search` + `fetch` connector):

```text
https://risingniches.com/mcp/oai/<YOUR_TOKEN>
```

## Quick Setup by Client

### Claude Code

```bash
claude mcp add --transport http risingniches https://risingniches.com/mcp/$RISINGNICHES_MCP_TOKEN
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "risingniches": {
      "type": "http",
      "url": "https://risingniches.com/mcp/${RISINGNICHES_MCP_TOKEN}"
    }
  }
}
```

### OpenAI Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.risingniches]
url = "https://risingniches.com/mcp/<YOUR_TOKEN>"
```

### ChatGPT Deep Research / Connectors

Add a custom MCP connector with URL `https://risingniches.com/mcp/oai/<YOUR_TOKEN>`.

## Available MCP Tools (14)

| Tool | Access | What It Returns |
| :--- | :--- | :--- |
| `feed` | Read-only | Daily breakout products with grade, trigger metric, and product brief |
| `early_apps` | Read-only | Apps launched within 90 days that already earn with no close look-alike |
| `directions` | Read-only | Category tracks ranked by 7-day surge volume, newcomers, and earners |
| `waves` | Read-only | Validated niches with lead revenue, follower lag, survival ratio, and entry angle |
| `search_apps` | Read-only | Multilingual semantic + keyword search across 173,886 software products |
| `list_apps` | Read-only | Multi-filter product leaderboard sorted by revenue, 30-day growth, or age |
| `get_app` | Read-only | Single-app metrics with optional reviews, charts, ads, changelog, and history |
| `compare_apps` | Read-only | Side-by-side matrix of 2 to 4 products including top 1-2 star complaints |
| `research_app` | Read-only | Full evidence packet plus manual verification checklist for one app |
| `plays` | Read-only | Repeatable growth and monetization playbooks backed by real product cases |
| `query_sql` | Read-only | Single DuckDB `SELECT` query for custom counts and distributions (max 50 rows) |
| `publish_board` | Write | Publishes a curated 3 to 30 product shortlist to a shareable web URL |
| `request_research` | Write | Queues a live 2 to 4 minute teardown report for an uncovered app |
| `status` | Read-only | Last UTC build time, row counts, and source confidence limits |

## Pricing and Access

- **Free**: Public web access to [risingniches.com/w/](https://risingniches.com/w/), daily breakouts, Markdown twins, and `/api/stats.json`.
- **30-Day Builder Pass ($19 one-time)**: Full niche teardowns, 1-2 star complaint clusters, and 100 MCP calls/day.
- **Pro ($9.90/month)**: Full database access, live research requests, and 200 MCP calls/day.

## Included Registry Manifests

- `server.json` - Official MCP Registry manifest (`io.github.flyfoxCI/risingniches-mcp`)
- `glama.json` - Glama MCP server schema
- `.mcp.json` - Standard MCP client configuration
- `.cursor-plugin/plugin.json` - Cursor plugin manifest
- `.claude-plugin/plugin.json` - Claude Code plugin manifest
- `gemini-extension.json` - Gemini CLI extension manifest
- `SKILL.md` - Agent skill definition for market research workflows

## Claude Code Marketplace

Install the plugin and remote MCP server directly in Claude Code:

```text
/plugin marketplace add flyfoxCI/risingniches-mcp
/plugin install risingniches@risingniches
```

## License

MIT License — see [LICENSE](LICENSE).

Contact: `supply@risingniches.com` | [risingniches.com/about](https://risingniches.com/about)
