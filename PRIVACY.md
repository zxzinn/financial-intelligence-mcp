# Privacy Policy — Financial Intelligence MCP

_Last updated: 2026-12-09_

This Privacy Policy describes how **Financial Intelligence & 24-Tool Alt-Data MCP** (`io.github.zxzinn/financial-intelligence-mcp`, hosted via Apify Standby Actor `zxzinn/stock-intelligence-dossier-mcp`) handles request data.

## 1. Public Data Sources Only

All financial, corporate, hiring, mobile app, creator media, KYB/sanctions, and crypto/DeFi datasets returned by this MCP server come strictly from public regulatory filings (including SEC EDGAR, USASpending, ClinicalTrials.gov, openFDA, UK Companies House, GLEIF, OFAC SDN, US Treasury Fiscal Data, and FRED) and public web registries. This server does not sell or scrape private consumer accounts.

## 2. Authentication and Apify API Tokens

- Users authenticate with their own Apify API token via `Authorization: Bearer <APIFY_TOKEN>`.
- Token validation, rate limits, and Pay-Per-Event metering are handled by the Apify Platform.
- The underlying MCP backend verifies only an internal service credential injected by Apify runtime and **never stores user Apify API tokens, never logs user tokens in routine operational logs, and never builds user profiles**.

## 3. Request Handling & Data Retention

- The MCP endpoint operates over **stateless Streamable HTTP** (`json_response`, `stateless_http=True`). Tool arguments (such as stock tickers, company names, domains, or filter parameters) are used solely in memory to query pre-indexed databases or execute requested live lookups and return the response.
- This server does not require end-user accounts, cookies, or persistent session profiles on the MCP backend. Standard cloud platform infrastructure metrics/logs may record aggregate request status codes and latency for reliability monitoring, excluding user `APIFY_TOKEN` credentials.

## 4. Support & Privacy Inquiries

For privacy questions, takedown requests, or bug reports, please open an issue at:

- https://github.com/zxzinn/financial-intelligence-mcp/issues
