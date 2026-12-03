# SEO + GEO MCP Server

> One Model Context Protocol server that gives Claude (and other MCP clients) both Google Search Console data and AI-visibility data, so you can ask "which pages lost Google clicks *and* AI citations this month?" in plain English.

**Status:** 🚧 Building in public (started Dec 2026). This README is the design. Code is added as each roadmap item works.

---

## The problem

Good open-source MCP servers already exist for Google Search Console. But SEO and AI-search data live in separate tools, so answering "is this page losing on Google, in AI answers, or both?" still means exporting and joining spreadsheets.

## My approach

- **Two data sources, one server:** Search Console (Search Analytics API) and the results database from my [ai-visibility-tracker](https://github.com/NishantK11/ai-visibility-tracker).
- **Small, focused tools** instead of one generic "query anything" tool, so the model picks the right one and the results stay small:

| Tool | What it returns |
|---|---|
| `gsc_top_pages` | Pages by clicks/impressions for a date range |
| `gsc_compare_periods` | Pages with the biggest change between two periods |
| `gsc_page_queries` | Queries driving one page |
| `ai_visibility_for_page` | How often a page is cited by AI engines |
| `seo_vs_ai_report` | Pages joined across both sources, with a simple diagnosis |

- **Read-only.** The server never changes anything in Search Console.

## How it will work

```mermaid
flowchart LR
    U[You] --> C[Claude Desktop / Claude Code / Cursor]
    C <-->|MCP| S[seo-geo-mcp-server]
    S --> G[Search Console API]
    S --> V[(AI visibility DB)]
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Official MCP Python SDK | Standard, works with any MCP client | — |
| Service account added as a user on the GSC property | No browser login needed for scheduled use | Setup step for each property |
| Return summaries, cap rows | Large tables waste the model's context | User asks follow-ups for detail |
| Note GSC's 2–3 day data delay in every response | Avoids wrong "today" conclusions | — |

## Tech stack (planned)

Python 3.11 · MCP Python SDK · google-api-python-client · SQLite (shared with ai-visibility-tracker)

## Roadmap

- [ ] MCP server skeleton with one GSC tool
- [ ] Period comparison + page-query tools
- [ ] AI visibility tools from the tracker database
- [ ] Combined SEO-vs-AI report tool
- [ ] Setup guide for Claude Desktop and Claude Code

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT — see [LICENSE](LICENSE).
