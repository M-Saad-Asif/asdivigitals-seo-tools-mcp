# Asdivigitals Free SEO & AI Search Tools (MCP server)

A free, remote [Model Context Protocol](https://modelcontextprotocol.io) server with 15 SEO and AI search tools from [Asdivigitals](https://www.asdivigitals.com). No sign-in, no API key.

**Endpoint (Streamable HTTP):** `https://www.asdivigitals.com/api/mcp`

[![Asdivigitals Free SEO & AI Search Tools MCP connector](https://glama.ai/mcp/connectors/com.asdivigitals/asdivigitals-free-seo-and-ai-search-tools/badges/score.svg)](https://glama.ai/mcp/connectors/com.asdivigitals/asdivigitals-free-seo-and-ai-search-tools)

Try it online, browse its tools and check its quality score on [Glama](https://glama.ai/mcp/connectors/com.asdivigitals/asdivigitals-free-seo-and-ai-search-tools).

## Add it to your AI client

Add the endpoint above as a remote MCP server / custom connector in your client's settings. For clients that read a JSON config:

```json
{
  "mcpServers": {
    "asdivigitals-seo-tools": {
      "type": "http",
      "url": "https://www.asdivigitals.com/api/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `ai_search_readiness_audit` | Crawls a site and runs 100+ checks on whether Google and AI search engines can crawl, understand and quote it |
| `ai_visibility_check` | Asks AI assistants what customers ask and reports whether they mention the brand, cite its site or recommend competitors |
| `robots_txt_ai_crawler_check` | Tests robots.txt and firewall access for Googlebot and 25+ AI crawlers; returns a corrected robots.txt |
| `ai_citation_check` | Will AI search quote this page for this question? Compares it with the pages AI cites today |
| `geo_content_check` | Scores a page or text on statistics, sources, quotes and answer-first structure |
| `faq_generator` | Generates FAQs for a business page from real customer questions |
| `ai_search_competitor_comparison` | Compares a site with up to two competitors on Google and AI search signals |
| `landing_page_analyzer` | Analyses a landing page for conversion: message match, CTAs, trust, forms, speed |
| `website_redesign_seo_risk_check` | Finds the pages that earn traffic and links before a redesign and checks the new site keeps them |
| `google_business_profile_audit` | Audits a Google Business Profile and its local map rank |
| `gbp_category_finder` | Finds the Business Profile categories top local competitors use |
| `seo_roi_calculator` | Estimates traffic, leads, revenue and break-even month from SEO |
| `seo_budget_calculator` | Estimates a realistic monthly SEO and AI search budget |
| `conversion_rate_benchmark` | Compares a conversion rate with published industry benchmarks |
| `marketing_service_recommender` | Recommends which marketing service fits a business |

All tools are read-only. Free limits apply (usually 3 runs per tool per user every 30 days); every result links to the full report on the website.

## Docs and privacy

- How the tools work and where the data comes from: https://www.asdivigitals.com/tools/how-our-tools-work#mcp
- Privacy policy: https://www.asdivigitals.com/privacy-policy
- Contact: asdivigitals@gmail.com

`server.json` in this repo is the entry for the official MCP Registry.
