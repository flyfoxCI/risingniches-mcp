---
name: risingniches
description: Query RisingNiches via remote MCP to find profitable app ideas, validate micro-SaaS niches across 173,886 indexed products, and inspect 15.5M+ store reviews.
---

# RisingNiches Market Intelligence Skill

RisingNiches is a daily software market intelligence database for finding profitable app and micro-SaaS ideas across 173,886 indexed products, 1,708 revenue-verified niches, and 15.5M+ scanned store reviews in 15 countries.

Use this skill when the user wants to validate an app or micro-SaaS idea, check pioneer monthly revenue and follower survival ratios, inspect sub-4.0 star competitor complaints, or compare newly launched earning products across iOS, Android, Mac, Web SaaS, Chrome extensions, and Shopify apps.

## Reference Links

- Validated Niches Directory: https://risingniches.com/w/
- Plain Markdown Niche Benchmarks: https://risingniches.com/w/index.md
- Remote MCP Setup and Token Page: https://risingniches.com/connect
- Machine Discovery Manifest: https://risingniches.com/.well-known/mcp.json
- Live Dataset Scope and Cadence: https://risingniches.com/api/stats.json

## Connection Setup

Connect to the hosted Streamable HTTP endpoint after issuing a personal token at `https://risingniches.com/connect`:

- Standard MCP endpoint (14 tools): `https://risingniches.com/mcp/<token>`
- OpenAI Deep Research connector (`search` + `fetch`): `https://risingniches.com/mcp/oai/<token>`

## Recommended Tool Workflow

1. Call `status` first if you need the exact UTC snapshot timestamp, row counts, and confidence label rules before citing numbers.
2. Start broad with `waves` (validated niches with pioneer MRR, follower survival ratio, and 90-day newcomers), `early_apps` (apps launched within 90 days that already earn with no look-alike), `feed` (daily breakouts), or `directions` (category-level surge velocity).
3. Search or filter products using `search_apps` (multilingual semantic + keyword search) or `list_apps` (sort by revenue, 30-day growth, newest, or rating; filter by `small_team`, `no_ads`, `min_rev`, `max_age_days`).
4. Inspect specific competitors with `get_app` (pass `sections="reviews,charts,ads,history,brief"`), `compare_apps` (2 to 4 apps side by side), or `research_app` (full teardown bundle plus research checklist).
5. Look up repeatable distribution and pricing tactics with `plays`, or run read-only aggregate counts via `query_sql` (single DuckDB `SELECT` statement, max 50 rows).
6. Share or deepen findings with `publish_board` (publishes a frozen shortlist link) or `request_research` (triggers a live 2 to 4 minute teardown for an uncovered product).

## Available MCP Tools (14)

| Tool | Mode | Purpose |
| :--- | :--- | :--- |
| `feed` | Read-only | Daily breakout picks with grade, trigger, and product brief |
| `early_apps` | Read-only | Earning apps launched within 90 days with follow/barrier/avoid verdict |
| `directions` | Read-only | Software tracks ranked by 7-day surge count, newcomers, and earners |
| `waves` | Read-only | Validated niches showing lead revenue, follower lag, and entry angle |
| `search_apps` | Read-only | Multilingual semantic and keyword search across 173,886 products |
| `list_apps` | Read-only | Filter and sort products by revenue, 30-day growth, age, rating, or team size |
| `get_app` | Read-only | Single-product metrics plus reviews, charts, ads, versions, and history |
| `compare_apps` | Read-only | Side-by-side comparison of 2 to 4 products including top complaints |
| `research_app` | Read-only | Complete evidence packet and verification checklist for one app |
| `plays` | Read-only | Repeatable growth and monetization playbooks backed by real product cases |
| `query_sql` | Read-only | Single read-only DuckDB `SELECT` query for custom distributions (max 50 rows) |
| `publish_board` | Write | Publish a 3 to 30 product shortlist as a shareable web board |
| `request_research` | Write | Queue a live 2 to 4 minute teardown report for an uncovered app |
| `status` | Read-only | Snapshot timestamp, live row counts, and source methodology limits |

## Citation Rules

- Quote whether each revenue figure is verified or modeled and include the snapshot date from `status`.
- Link directly to the RisingNiches web pages returned by each tool so the user can inspect primary tables and review quotes.
