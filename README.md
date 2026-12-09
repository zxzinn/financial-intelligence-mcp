<div align="center">
  <img src="assets/icon.png" alt="Financial Intelligence MCP icon" width="120" />
  <h1>Financial Intelligence &amp; Alt-Data MCP Server</h1>
  <p>
    <strong>24 deterministic tools over remote Streamable HTTP</strong> covering S&amp;P 500 SEC EDGAR XBRL, Form 4 insider trading, ATS hiring velocity, USASpending/FDA catalysts, YC startups, 13F superinvestors, US Macro/FRED, Shopify tech stacks, App Store reviews, remote jobs, Substack/Podcasts, KYB/OFAC sanctions &amp; Crypto/DeFi yields.
  </p>
  <p>
    <a href="https://apify.com/zxzinn/stock-intelligence-dossier-mcp"><img src="https://img.shields.io/badge/Apify%20Store-Standby%20MCP-00AAFF?logo=apify" alt="Apify Store" /></a>
    <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=financial-intelligence-mcp"><img src="https://img.shields.io/badge/MCP%20Registry-io.github.zxzinn-111827" alt="Official MCP Registry" /></a>
    <a href="https://glama.ai/mcp/servers/zxzinn/financial-intelligence-mcp"><img src="https://glama.ai/mcp/servers/zxzinn/financial-intelligence-mcp/badges/score.svg" alt="Glama MCP Server" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License" /></a>
  </p>
</div>

---

## Overview

`financial-intelligence-mcp` gives AI assistants (Claude Code, Cursor, VS Code Copilot, Claude Desktop, Windsurf, Cline) instant, normalized JSON access to **24 pre-scraped financial, corporate, commercial, and alternative-data tools** via a hosted **Streamable HTTP MCP** endpoint on Apify (`zxzinn/stock-intelligence-dossier-mcp`).

- **Zero local database, zero browser setup, zero anti-bot proxies required** — backed by continuously updated regulatory & public-data pipelines.
- **Official MCP Endpoint**: `https://zxzinn--stock-intelligence-dossier-mcp.apify.actor/mcp`
- **Apify Store Page**: [`https://apify.com/zxzinn/stock-intelligence-dossier-mcp`](https://apify.com/zxzinn/stock-intelligence-dossier-mcp)
- **Official MCP Registry ID**: `io.github.zxzinn/financial-intelligence-mcp`

### Free Tier & Pricing

Any free Apify account includes **$5/month in free platform credit** with no credit card required:

1. Create or sign in to an Apify account and copy your API token at [`https://console.apify.com/settings/integrations`](https://console.apify.com/settings/integrations).
2. Handshake requests (`initialize`, `tools/list`) are **free**.
3. Successful `tools/call` requests are billed via Apify Pay-Per-Event (`$0.003` on Free tier, down to `$0.0018` on higher tiers) — roughly **~1,600 free tool calls/month** on the $5 free tier.

---

## Client Setup

Export `APIFY_TOKEN` in your shell/environment (or paste your token directly into the config header).

### Claude Code

```bash
claude mcp add --transport http financial-intelligence \
  https://zxzinn--stock-intelligence-dossier-mcp.apify.actor/mcp \
  --header "Authorization: Bearer ${APIFY_TOKEN}"
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "financial-intelligence": {
      "url": "https://zxzinn--stock-intelligence-dossier-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "inputs": [
    {
      "id": "apify-token",
      "type": "promptString",
      "description": "Apify Personal API Token (free $5/mo at console.apify.com/settings/integrations)",
      "password": true
    }
  ],
  "servers": {
    "financial-intelligence": {
      "type": "http",
      "url": "https://zxzinn--stock-intelligence-dossier-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apify-token}"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

Uses `mcp-remote` (requires Node.js):

```json
{
  "mcpServers": {
    "financial-intelligence": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://zxzinn--stock-intelligence-dossier-mcp.apify.actor/mcp",
        "--header",
        "Authorization:Bearer ${APIFY_TOKEN}"
      ]
    }
  }
}
```

### Cline (`cline_mcp_settings.json`)

This is a **remote Streamable HTTP MCP server** (no local cloning, build, or Python runtime needed). Add the following entry to Cline's `cline_mcp_settings.json` (replace `<YOUR_APIFY_TOKEN>` with your token from `https://console.apify.com/settings/integrations`):

```json
{
  "mcpServers": {
    "financial-intelligence": {
      "type": "streamableHttp",
      "url": "https://zxzinn--stock-intelligence-dossier-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "financial-intelligence": {
      "serverUrl": "https://zxzinn--stock-intelligence-dossier-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Apify Hosted MCP Gateway

If you prefer connecting through Apify's central OAuth MCP gateway:

```text
https://mcp.apify.com/?actors=zxzinn/stock-intelligence-dossier-mcp
```

---

## Complete 24-Tool Catalog

### 1. Equity, Regulatory & Insider Intelligence (5 tools)

| Tool | Parameters | Description |
| --- | --- | --- |
| `get_stock_dossier` | `ticker: str`, `mode: str = "compact"` | Get a unified 5-pillar equity intelligence dossier from pre-scraped cache (`compact` or `full`). |
| `get_sec_fundamentals` | `ticker: str` | Get normalized XBRL fundamentals (annual & single-quarter GAAP metrics) and latest filings. |
| `get_insider_trades_10b5_1` | `ticker: str`, `exclude_10b5_1: bool = False` | Get Form 4 insider transactions including exact `aff10b5One` planned-sale flag. |
| `get_ir_updates` | `ticker: str` | Get official Investor Relations releases, transcripts, or SEC 8-K Item 2.02 fallback. |
| `get_gov_fda_catalysts` | `ticker: str`, `verified_only: bool = True` | Get USASpending prime contracts (with entity crosswalk), ClinicalTrials v2, openFDA & prediction proxies. |

### 2. Workforce, Startup & Institutional Macro Signals (8 tools)

| Tool | Parameters | Description |
| --- | --- | --- |
| `get_ats_hiring_velocity` | `company: str`, `since: str \| None = None` | Get active ATS hiring counts, department mix, and incremental new/removed diffs (S&P 500 + 100 AI unicorns). |
| `get_sec_form_d_fundraising` | `industry: str \| None = None`, `min_sold: float \| None = None`, `limit: int = 25` | Get recent SEC Form D private startup fundraising offerings and capital sold. |
| `search_yc_startups` | `query: str \| None = None`, `batch: str \| None = None`, `hiring_only: bool = False`, `limit: int = 25` | Search Y Combinator's 6,400+ company registry filtered by batch, hiring status, or topic. |
| `get_ai_rd_momentum` | `org: str \| None = None`, `source: str \| None = None` | Get Hugging Face downloads, GitHub AI activity, npm MCP / PyPI metrics, ArXiv cs.AI, and Hacker News signals. |
| `get_institutional_13f_holdings` | `manager: str \| None = None`, `issuer: str \| None = None`, `limit: int = 30` | Get top quarterly SEC Form 13F holdings across major institutional hedge funds & superinvestors. |
| `get_institutional_13f_changes` | `manager: str \| None = None`, `issuer: str \| None = None`, `change_type: str \| None = None`, `limit: int = 30` | Get quarter-over-quarter SEC 13F position changes (`new`/`increased`/`decreased`/`exited`) across superinvestors. |
| `get_activist_13d_filings` | `query: str \| None = None`, `limit: int = 25` | Get recent SEC Schedule 13D activist investor stake filings. |
| `get_us_macro_treasury_rates` | *(none)* | Get daily US Treasury Fiscal Data (Debt-to-Penny, TGA cash flows) and FRED yields/macro series. |

### 3. E-Commerce, Web Tech Stack & Mobile Apps (5 tools)

| Tool | Parameters | Description |
| --- | --- | --- |
| `search_shopify_tech_leads` | `shopify_only: bool = False`, `technology: str \| None = None`, `email_provider: str \| None = None`, `query: str \| None = None`, `limit: int = 30` | Search pre-indexed websites & Shopify stores filtered by detected SaaS/tech stack or DNS email provider. |
| `inspect_website_tech_stack` | `domains: list[str]`, `include_shopify_products: bool = True` | Inspect up to 25 websites using zero-browser HTTP fingerprinting, DNS-over-HTTPS, RDAP & Shopify catalog. |
| `get_shopify_store_products` | `domain: str`, `query: str \| None = None`, `available_only: bool = False`, `limit: int = 30` | Get normalized Shopify store products (prices, variants, availability) with live catalog fallback. |
| `search_mobile_apps` | `query: str \| None = None`, `store: str \| None = None`, `country: str = "us"`, `limit: int = 25` | Search cached & live Apple App Store and Google Play apps, charts, ratings & developer contacts. |
| `get_app_store_reviews` | `app_id: str`, `country: str = "us"`, `rating_max: int \| None = None`, `limit: int = 30` | Get Apple App Store customer reviews (filterable by max star rating) with live RSS fallback. |

### 4. Remote Jobs & Creator Media Intelligence (3 tools)

| Tool | Parameters | Description |
| --- | --- | --- |
| `search_remote_jobs` | `query: str \| None = None`, `source: str \| None = None`, `min_salary: float \| None = None`, `include_ats: bool = True`, `limit: int = 30` | Search deduplicated remote jobs across 6 public boards plus S&P 500 & Unicorn ATS feeds. |
| `search_substack_creators` | `category: str \| None = None`, `query: str \| None = None`, `limit: int = 30` | Search Substack top leaderboard newsletters & author profiles by category or topic. |
| `search_podcasts_directory` | `query: str \| None = None`, `has_email: bool = False`, `limit: int = 30` | Search Apple Podcasts top charts & directory with RSS creator contact email filter. |

### 5. Global KYB/Sanctions & Crypto/DeFi Quant (3 tools)

| Tool | Parameters | Description |
| --- | --- | --- |
| `screen_entity_kyb_sanctions` | `query: str`, `include_uk: bool = True`, `include_lei: bool = True`, `include_sanctions: bool = True`, `limit: int = 25` | Screen a company across UK Companies House, GLEIF LEI, OFAC SDN sanctions, SEC & Form D registries. |
| `get_crypto_funding_arbitrage` | `base_asset: str \| None = None`, `min_spread_8h_pct: float = 0.0`, `limit: int = 30` | Get cross-exchange crypto perpetual funding rate arbitrage spreads (Binance, Hyperliquid, OKX, Deribit). |
| `search_defi_yields` | `chain: str \| None = None`, `project: str \| None = None`, `min_tvl_usd: float = 1000000.0`, `stablecoin_only: bool = False`, `limit: int = 30` | Search pre-indexed DeFiLlama liquidity yield pools filtered by chain, protocol, TVL & stablecoin status. |

---

## Example Prompts

- *"Build a research memo on **NVDA** using its 5-pillar stock dossier, non-10b5-1 insider trades, and active ATS hiring velocity."*
- *"Check **LLY** federal contracts, FDA/ClinicalTrials catalysts, and compare superinvestor 13F position changes in Eli Lilly."*
- *"Find Shopify stores using **Klaviyo**, inspect `allbirds.com` DNS/RDAP & products, and search Apple Podcasts creators with public contact emails."*
- *"Run KYB/OFAC screening for **Stripe**, check US Treasury TGA/yield macro rates, and find the widest perpetual funding arbitrage spreads."*

---

## Companion Public Batch Apify Actors

Need bulk dataset exports for ETL, n8n, or scheduled pipelines? Dedicated single-purpose batch Actors are published on Apify Store:

| Actor | Focus | Apify Store |
| --- | --- | --- |
| **Stock Intelligence Dossier & MCP** | 5-Pillar Batch Dossiers + 24-Tool Standby MCP | [`zxzinn/stock-intelligence-dossier-mcp`](https://apify.com/zxzinn/stock-intelligence-dossier-mcp) |
| **ATS Hiring Velocity API** | S&P 500 + 100 AI Unicorns (Greenhouse, Lever, Ashby, Workday) | [`zxzinn/ats-hiring-velocity-api`](https://apify.com/zxzinn/ats-hiring-velocity-api) |
| **SEC EDGAR, XBRL & Form 4** | SEC Filings, XBRL & Form 4 10b5-1 Insider Trades | [`zxzinn/sec-ir-insider-10b5-1-api`](https://apify.com/zxzinn/sec-ir-insider-10b5-1-api) |
| **Corporate Catalysts (Gov & FDA)** | USASpending Prime Contracts, ClinicalTrials.gov & openFDA | [`zxzinn/corporate-catalysts-gov-fda-api`](https://apify.com/zxzinn/corporate-catalysts-gov-fda-api) |
| **Startup, VC Form D & AI Radar** | YC 6,400+ Startups, SEC Form D & AI R&D Momentum | [`zxzinn/startup-vc-funding-ai-radar`](https://apify.com/zxzinn/startup-vc-funding-ai-radar) |
| **Shopify & Website Tech Stack** | Zero-Browser Tech Stack, DNS/RDAP & Shopify Catalog | [`zxzinn/shopify-products-tech-stack-api`](https://apify.com/zxzinn/shopify-products-tech-stack-api) |
| **App Store & Google Play API** | Charts, Rank Diffs, Star-Filtered Reviews & Dev Emails | [`zxzinn/app-store-google-play-reviews-api`](https://apify.com/zxzinn/app-store-google-play-reviews-api) |
| **Remote Jobs Aggregator API** | 6 Public Remote Job Boards + ATS Remote Feed | [`zxzinn/remote-jobs-aggregator-api`](https://apify.com/zxzinn/remote-jobs-aggregator-api) |
| **Substack & Podcasts Intel API** | Substack Leaderboards/Posts + Apple Podcasts RSS Emails | [`zxzinn/substack-podcasts-creator-intel-api`](https://apify.com/zxzinn/substack-podcasts-creator-intel-api) |

---

## Glama MCP Directory

[![Financial Intelligence MCP server](https://glama.ai/mcp/servers/zxzinn/financial-intelligence-mcp/badges/score.svg)](https://glama.ai/mcp/servers/zxzinn/financial-intelligence-mcp)

Browse server metadata, inspect tool schemas, and review client compatibility on [Glama MCP Server Listing](https://glama.ai/mcp/servers/zxzinn/financial-intelligence-mcp) and the [Glama Hosted Connector (`io.github.zxzinn/financial-intelligence-mcp`)](https://glama.ai/mcp/connectors/io.github.zxzinn/financial-intelligence-mcp).

---

## Security & Privacy

- All data served by these tools comes strictly from public regulatory filings, official government registries, and public web sources.
- Your `APIFY_TOKEN` authenticates your Standby Actor call through Apify's platform — never commit tokens to source control.
