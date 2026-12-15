# Cheeroo Remote MCP Servers (Production Standby on Apify)

Production-ready **Streamable HTTP** [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers connecting AI agents (**Claude Desktop**, **Claude Code**, **Cursor**, **Windsurf**, **VS Code**, **n8n**, **LangGraph**) directly to official financial, regulatory, healthcare, procurement, prediction market, and hiring APIs — **zero local setup, zero scraping proxies, sub-second responses**.

> **Free tier included:** Every server uses transparent Pay-Per-Event billing (`$0.01–$0.025` per tool call). A free [Apify account](https://apify.com) includes `$5/month` of free credit (**200 to 500 live MCP tool calls/month** with no credit card required).

---

## Live Remote MCP Servers

| Server | Official MCP Registry ID | Live Streamable HTTP Endpoint | Tools | Pricing (PPE) | Apify Store |
|---|---|---|---|---|---|
| **SEC EDGAR MCP Server** | `io.github.cheeroo/sec-edgar-mcp-server` | `https://cheeroo--sec-edgar-mcp-server.apify.actor/mcp` | 6 tools (CIK, 10-K/10-Q/8-K, XBRL financials, EFTS search, Form 4 insider trades, peer comparison) | `$0.01` read · `$0.02` analytics | [Store page](https://apify.com/cheeroo/sec-edgar-mcp-server) |
| **EU & UK Company Registry KYB MCP** | `io.github.cheeroo/eu-company-registry-mcp-server` | `https://cheeroo--eu-company-registry-mcp-server.apify.actor/mcp` | 6 tools (France INSEE SIRENE, BODACC legal notices, UK Companies House, GLEIF LEI, EU VIES VAT, full KYB check) | `$0.01` read · `$0.025` KYB | [Store page](https://apify.com/cheeroo/eu-company-registry-mcp-server) |
| **ClinicalTrials.gov & OpenFDA MCP** | `io.github.cheeroo/clinical-trials-openfda-mcp-server` | `https://cheeroo--clinical-trials-openfda-mcp-server.apify.actor/mcp` | 6 tools (ClinicalTrials v2 search & protocols, FDA drug labels, FAERS adverse events, approvals & recalls, drug dossier) | `$0.01` read · `$0.025` dossier | [Store page](https://apify.com/cheeroo/clinical-trials-openfda-mcp-server) |
| **Polymarket & Kalshi Prediction Markets MCP** | `io.github.cheeroo/prediction-markets-mcp-server` | `https://cheeroo--prediction-markets-mcp-server.apify.actor/mcp` | 6 tools (trending markets, cross-venue search, market details, event breakdowns, live CLOB/Kalshi orderbooks, spread comparison) | `$0.01` read · `$0.02` analytics | [Store page](https://apify.com/cheeroo/prediction-markets-mcp-server) |
| **ATS Jobs MCP Server** | `io.github.cheeroo/ats-jobs-mcp-server` | `https://cheeroo--ats-jobs-mcp-server.apify.actor/mcp` | 5 tools (58+ curated tech/AI boards on Greenhouse, Lever, Ashby, SmartRecruiters, live job search, job details, hiring velocity & salaries) | `$0.01` read · `$0.02` analytics | [Store page](https://apify.com/cheeroo/ats-jobs-mcp-server) |
| **Government Tenders & RFPs MCP** | `io.github.cheeroo/gov-tenders-mcp-server` | `https://cheeroo--gov-tenders-mcp-server.apify.actor/mcp` | 5 tools (US SAM.gov, USAspending federal awards, UK Contracts Finder OCDS, EU TED v3, France BOAMP, cross-portal market summary) | `$0.01` read · `$0.02` analytics | [Store page](https://apify.com/cheeroo/gov-tenders-mcp-server) |

---

## Quick Setup (60 Seconds)

1. Get your free personal API token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).
2. Add one or more servers below to your MCP client using **Streamable HTTP** and the `Authorization: Bearer <APIFY_TOKEN>` header.

### Claude Code (CLI)

```bash
claude mcp add --transport http sec-edgar https://cheeroo--sec-edgar-mcp-server.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"

claude mcp add --transport http eu-company-registry https://cheeroo--eu-company-registry-mcp-server.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

### Cursor / Windsurf / VS Code (`mcp.json`)

```json
{
  "mcpServers": {
    "sec-edgar": {
      "url": "https://cheeroo--sec-edgar-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "eu-company-registry": {
      "url": "https://cheeroo--eu-company-registry-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "clinical-trials-openfda": {
      "url": "https://cheeroo--clinical-trials-openfda-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "prediction-markets": {
      "url": "https://cheeroo--prediction-markets-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "ats-jobs": {
      "url": "https://cheeroo--ats-jobs-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "gov-tenders": {
      "url": "https://cheeroo--gov-tenders-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Desktop (via `mcp-remote`)

```json
{
  "mcpServers": {
    "sec-edgar": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://cheeroo--sec-edgar-mcp-server.apify.actor/mcp",
        "--header",
        "Authorization:Bearer YOUR_APIFY_TOKEN"
      ]
    }
  }
}
```

---

## Example Agent Prompts

- **SEC EDGAR:** *"Compare NVIDIA, AMD, and Intel annual revenue, R&D spend, and net income over the last 3 fiscal years, plus any Form 4 insider sales in the last 30 days."*
- **EU & UK Company Registry:** *"Run a full KYB check on Mistral AI (France) including SIRENE status, executives, BODACC legal notices, GLEIF LEI, and EU VAT validation."*
- **ClinicalTrials & OpenFDA:** *"Build a regulatory dossier for semaglutide: active Phase 3 oncology/metabolic trials, top FAERS adverse events, FDA drug approvals, and recent recalls."*
- **Prediction Markets:** *"Compare Polymarket vs Kalshi live implied probabilities and orderbook depth on Bitcoin price targets and the next Federal Reserve rate decision."*
- **ATS Jobs:** *"Analyze hiring velocity and salary ranges across OpenAI, Anthropic, and Stripe engineering roles this week."*
- **Gov Tenders:** *"Find active US SAM.gov, UK Contracts Finder, EU TED, and France BOAMP cybersecurity & cloud tenders published in the last 14 days."*

---

## Companion Bulk Scrapers (Batch CSV/JSON/n8n)

Need scheduled bulk exports into Google Sheets, Slack, or data warehouses? See our companion pure-HTTP Apify scrapers:

- [ATS Jobs Fast Scraper](https://apify.com/cheeroo/ats-jobs-fast-scraper) (`$1.20 / 1,000 jobs`)
- [Gov Tenders & Public Procurement Scraper](https://apify.com/cheeroo/gov-tenders-procurement-scraper) (`$2.00 / 1,000 notices`)
- [Google Patents Fast Scraper](https://apify.com/cheeroo/google-patents-fast-scraper) (`$1.20 / 1,000 patents`)
- [Website Tech Stack, RDAP, Sitemap & SSL Intel Scraper](https://apify.com/cheeroo/website-techstack-rdap-sitemap-intel) (`$2.00 / 1,000 domains`)

---

## Registry Manifests

Every server in `servers/<name>/server.json` conforms to the official MCP Registry schema (`https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json`).
