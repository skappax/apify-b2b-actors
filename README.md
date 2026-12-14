# Apify B2B, SEO, E-Commerce & Intelligence Actors (Pure HTTP/DNS, MCP & n8n Ready)

A suite of fast, zero-browser, Pay-Per-Event [Apify Actors](https://apify.com/skappax) built for **n8n**, **Make**, **Clay**, and **AI Agents (MCP)**.

Because every Actor runs on pure async HTTP/DNS or official public JSON/RSS feeds (no headless Chrome overhead), runs finish in seconds with predictable Pay-Per-Event pricing.

## Live Actors on Apify Store

| Actor | What it extracts | Pricing (PPE) | Store Link |
|---|---|---|---|
| **Website Contact Extractor + Verified Emails + Tech Stack** | Emails (MX/SPF/DMARC verified), phones, socials, EU VAT IDs, 20+ tech stack signals | `$0.003` / domain (`$3/1k`) | [Run on Apify](https://apify.com/skappax/website-contact-verifier) |
| **Bulk Email Deliverability Verifier (DNS)** | Syntax, DNS MX, SPF, DMARC policy, provider (Google/M365), typo suggestions, disposable & role checks | `$0.001` / email (`$1/1k`) | [Run on Apify](https://apify.com/skappax/bulk-email-deliverability-verifier) |
| **Technical SEO & AI-Readiness (GEO) Audit** | On-page SEO, `llms.txt`, `GPTBot`/`ClaudeBot`/`PerplexityBot` rules, JSON-LD, broken links, security headers | `$0.004` / site (`$4/1k`) | [Run on Apify](https://apify.com/skappax/technical-seo-geo-audit) |
| **Shopify Store Catalog, Apps & Tech Analyzer** | Catalog stats (min/avg/max price), collections, theme, 20+ installed Shopify apps, contacts | `$0.005` / store (`$5/1k`) | [Run on Apify](https://apify.com/skappax/shopify-store-catalog-analyzer) |
| **App Store Reviews & Ratings Extractor (iOS)** | Multi-country iOS reviews, star ratings, app versions, metadata via official Apple JSON/RSS API | `$0.001` / review (`$1/1k`) | [Run on Apify](https://apify.com/skappax/app-store-reviews-extractor) |
| **Podcast RSS, Episodes & Creator Emails Extractor** | Podcast search, RSS episodes, **creator/owner emails** for sponsorships & PR, audio URLs, show notes & links | `$0.002` / episode (`$2/1k`) | [Run on Apify](https://apify.com/skappax/podcast-feed-intelligence) |

## Quick Start (REST API / cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/skappax~website-contact-verifier/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["apify.com", "stripe.com"], "maxPagesPerDomain": 4}'
```

## Use with AI Agents (MCP) & n8n

- **MCP (Claude Desktop / Cursor / Antigravity):** connect the official [Apify MCP Server](https://mcp.apify.com) and call any `skappax/*` Actor directly as a tool.
- **n8n / Make:** use the native Apify node -> *Run an Actor* -> pass your domain, email, app ID, or podcast query list.
