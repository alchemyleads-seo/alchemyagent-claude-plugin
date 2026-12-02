# AlchemyAgent for Claude

AI search tools for Claude Code, from [AlchemyLeads](https://alchemyleads.com). Check whether AI crawlers can reach a site and what they actually read, audit llms.txt and agent readiness, check schema, speed and security headers, and see how a brand shows up in Wikidata and Wikipedia. Every tool is read-only.

## Install

```
/plugin install alchemyagent --marketplace alchemyleads-seo/alchemyagent-claude-plugin
```

The plugin connects Claude Code to AlchemyAgent's hosted connector at `https://mcp.alchemyagent.ai/mcp`. Nothing runs on your computer, and no keys or sign-in are needed. Using Claude Desktop or claude.ai instead? Add the same connector from the Claude directory.

## What's inside

**Tools (hosted MCP connector).** `ai_crawler_check` (AI crawler access and AI-use preferences), `ai_render_check` (what AI crawlers see without JavaScript), `agent_readiness` (llms.txt and agent files), `schema_check`, `pagespeed_check`, `cwv_trend` (Core Web Vitals over time), `security_headers`, `entity_check` (Wikidata), `wikipedia_presence`, `authority_check` (Tranco), `gsc_query_classifier` (paste a Search Console Queries.csv export) and `data_connections`.

**Workflows (MCP prompts).** Full AI search audit, AI crawler fix plan, brand visibility report and competitor AI-readiness comparison.

**Skills.** `ai-search-audit`, `ai-seo-foundation-audit` (59-check audit to run before AI SEO content, then every 6 months), `ai-search-tam` (AI Search market size from Search Console and keyword volumes), `llms-txt-writer`, `robots-ai-policy`.

## Your own data

Search Console, GA4 and Bing Webmaster Tools data need an AlchemyAgent account and the signed-in connector. See [alchemyagent.ai](https://alchemyagent.ai).

## Privacy

Checks run on AlchemyAgent's servers. We receive the website, domain or brand you ask about (and any Search Console CSV text you paste), and cache public-page results for up to 12 hours. See the [connector docs](https://alchemyagent.ai/docs/mcp) and the [privacy policy](https://alchemyleads.com/privacy-policy/#alchemyagent-free-tools).

Support: support@alchemyagent.ai
