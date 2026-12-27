# Hypnotic Assembly — Apify Store Recipes & MCP Servers

Ready-to-import **Clay recipes**, **n8n workflows**, and **MCP server configs** for Hypnotic Assembly's zero-bloat Go Apify Store Actors.

Every Actor is compiled to a static Go binary (~256 MB RAM, zero headless browsers) with strict **$0.00 zero-charge guards** on errors, blocks, 404s, and unchanged deltas—plus **no `apify-actor-start` fee**.

## Live Apify Store Actors (5 Public · 4 Standby MCP · 74 Tools)

| Actor | Mode | Pay-Per-Event (Base) | Ready Template |
| :--- | :---: | :---: | :--- |
| [AI Search GEO/AEO, llms.txt & AI Bot Readiness Auditor](https://apify.com/hypnotic_assembly/ai-geo-llms-txt-auditor) | Batch + Standby + **MCP** (16 tools) | From `$3.00 / 1,000` sites *(packs 2×)* | [`recipes/clay-ai-geo-llms-txt.json`](./recipes/clay-ai-geo-llms-txt.json) |
| [SaaS Trust Center, SOC 2 & AI Subprocessor Monitor](https://apify.com/hypnotic_assembly/saas-trust-center-monitor) | Batch + Standby + **MCP** (21 tools) | From `$5.00 / 1,000` portals *(packs 2×)* | [`recipes/clay-saas-trust-center.json`](./recipes/clay-saas-trust-center.json) |
| [Bulk Email DNS, DMARC, SPF, DKIM & Tech-Stack Auditor](https://apify.com/hypnotic_assembly/email-dns-deliverability-mcp) | Batch + Standby + **MCP** (16 tools) | From `$1.50 / 1,000` domains *(packs 3×)* | [`mcp/mcp-servers.json`](./mcp/mcp-servers.json) |
| [SEC EDGAR, Sanctions, Federal & Privacy Super-MCP (21 Tools)](https://apify.com/hypnotic_assembly/fed-procurement-delta) | Batch + Standby + **MCP** (21 tools) | From `$4.00 / 1,000` signals *(delta up to 10×)* | [`recipes/n8n-fed-procurement-delta.json`](./recipes/n8n-fed-procurement-delta.json) |
| [Shopify & WooCommerce Tech-Stack & Inventory Delta Leads](https://apify.com/hypnotic_assembly/ecom-stack-delta) | Batch HTTP Scanner | `$2.50 / 1,000` stores | Zero-browser 30-app catalog + MX |

## Connect to Claude / Cursor / Codex via MCP

Copy [`mcp/mcp-servers.json`](./mcp/mcp-servers.json) into your MCP client config and replace `YOUR_APIFY_API_TOKEN` with your Apify token (`https://console.apify.com/settings/integrations`).

> **Note:** Apify Store pages use `hypnotic_assembly` (underscore), while Apify Standby HTTPS hostnames use RFC-1123 hyphens (`https://hypnotic-assembly--<actor>.apify.actor/mcp`).
