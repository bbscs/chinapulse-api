# ChinaPulse API & MCP Server

[![mcptry](https://mcptry.com/badge/cn.cnpulse.pulse/chinapulse)](https://mcptry.com/servers/cn.cnpulse.pulse/chinapulse) [![Run in Postman](https://run.pstmn.io/button.svg)](https://www.postman.com/xiaoliyang74-9050642/cnpulse-china-a-share-filings-supply-chain-real-time-news-apis/overview)

Clean, deduplicated, **English-translated Chinese Tech, Finance, Open-Source, Trending & Official Ministry Policy Intelligence API** with **AI Sentiment & Policy Stance Scoring (`-1.0` to `+1.0`)** and native **Model Context Protocol (MCP)** support.

Built for AI Agents (**Cursor, Claude, Windsurf, Dify, n8n**) and global developers who need reliable, low-token Chinese public market, tech, and regulatory policy intelligence.

- **Live Demo & Console**: https://pulse.cnpulse.cn
- **RapidAPI Marketplace**: https://rapidapi.com/liyangxiao/api/chinapulse-bilingual-china-tech-finance-sentiment-api
- **Interactive OpenAPI Docs**: https://pulse.cnpulse.cn/docs
- **Postman Public Workspace**: [Try live in Postman](https://www.postman.com/xiaoliyang74-9050642/cnpulse-china-a-share-filings-supply-chain-real-time-news-apis/overview) | [Direct Collection JSON](https://pulse.cnpulse.cn/postman_collection.json)

## Key Features

- **China Policy & Regulatory Pulse (Official Ministries)**:
  - Direct feeds from the **State Council**, **Central Ministries** (NDRC, MIIT, PBOC, MOFCOM, MOF, NFRA, SAMR, NEA), and **CSRC** (`gov.cn` / `csrc.gov.cn`)
  - Wall Street-style English headlines, policy stance (`supportive` / `restrictive` / `neutral` / `mixed`), numeric `stance_score` (`-1.0` to `+1.0`), and standardized `affected_sectors` tags (`semiconductors`, `ai_tech`, `ev_auto`, `finance_capital`, `private_economy`, `trade_tariffs`, `clean_energy`, `macro_fiscal`)
  - On-demand full-text AI strategy brief (`/v1/policy/analyze` & `analyze_china_policy`) with beneficiary themes, regulatory headwinds, concrete policy measures, and enforcement timelines
- **6 High-Signal Chinese Public News Sources** (auto-refreshed every 15 minutes):
  - **Finance**: WallstreetCN 7x24, EastMoney Flash
  - **Tech**: ITHome, SSPai
  - **Dev**: OSChina
  - **Trending**: Baidu Realtime Hot
- **AI Bilingual, Signal Denoising & Sentiment Pipeline**:
  - Automatic idiomatic English headlines (`title_en`) and crisp 1-sentence summaries (`summary_en`)
  - **1-5 AI Signal Quality Scoring (`signal_score`)** with deterministic URL & cross-source deduplication — default `min_signal=3` filters out entertainment gossip, shopping promos, and ephemeral intraday tick noise (pass `min_signal=1` for raw firehose, or `min_signal=4` for high-impact catalysts only)
  - Market & tech sentiment classification (`bullish` / `neutral` / `bearish`) + numeric `sentiment_score` (`-1.0` to `+1.0`)
  - Low-token Markdown output (`?format=markdown`)
- **Dual Protocol**:
  - REST API (`/v1/pulse`, `/v1/search`, `/v1/digest`, `/v1/policy`, `/v1/policy/analyze`, `/v1/sources`, `/v1/usage`) with `lang=both|en|zh`, `min_signal=1..5`, `sentiment`, `ministry`, and `sector` filters
  - Native Streamable HTTP **MCP Server** at `POST /mcp` with 6 tools: `get_china_pulse`, `search_china_pulse`, `get_daily_digest`, `list_pulse_sources`, `get_china_policy_pulse`, `analyze_china_policy`

## Quick Start (MCP Server)

Add this to **Cursor**, **Claude Desktop**, or any MCP-compatible AI Agent using the public demo key (`100 req/day per IP`):

```json
{
  "mcpServers": {
    "chinapulse": {
      "url": "https://pulse.cnpulse.cn/mcp",
      "headers": {
        "X-API-Key": "cp_demo_public_readonly"
      }
    }
  }
}
```

## Quick Start (REST API)

```bash
curl -H "X-API-Key: cp_demo_public_readonly" \
  "https://pulse.cnpulse.cn/v1/pulse?category=finance&min_signal=3&lang=both&limit=5"

curl -H "X-API-Key: cp_demo_public_readonly" \
  "https://pulse.cnpulse.cn/v1/policy?ministry=all&limit=10"

curl -H "X-API-Key: cp_demo_public_readonly" \
  "https://pulse.cnpulse.cn/v1/policy?q=semiconductor&days=180&limit=5"

curl -H "X-API-Key: cp_demo_public_readonly" \
  "https://pulse.cnpulse.cn/v1/policy/analyze?policy_id=<POLICY_ID>"
```

## MCP Tools

| Tool | Description |
| :--- | :--- |
| `get_china_pulse` | Fetch clean, deduplicated, real-time Chinese tech, finance, developer, and trending news with AI English translation, 1-5 signal denoising (`min_signal`), & sentiment |
| `search_china_pulse` | Search cleaned Chinese tech, finance, developer, and trending news by Chinese or English keyword (supports optional `min_signal`) |
| `get_daily_digest` | Generate a compact, categorized Markdown briefing of today's top high-signal Chinese tech, finance, dev, and trending stories (`min_signal` default 3) |
| `list_pulse_sources` | List all active Chinese data sources, categories, stored item counts, and freshness timestamps |
| `get_china_policy_pulse` | Query official State Council, Central Ministry (NDRC/MIIT/PBOC/MOFCOM/MOF/NFRA/SAMR/NEA) & CSRC policies with Wall Street English headlines, stance scores, and affected sector tags |
| `analyze_china_policy` | Fetch full official Chinese ministry policy text and generate a structured Wall Street English impact brief (beneficiary/headwind themes, concrete measures, enforcement timeline) |

## REST API Endpoints

| Endpoint | Description |
| :--- | :--- |
| `GET /v1/pulse` | Real-time cleaned Chinese finance, tech, dev & trending news with AI English translation, `signal_score` (1-5), `min_signal` filter (default `3`), and sentiment scoring |
| `GET /v1/search` | Search cleaned news items by Chinese or English keyword (supports optional `min_signal`) |
| `GET /v1/digest` | Categorized daily briefing across finance, tech, dev & trending (`json` or `markdown`, `min_signal` default `3`) |
| `GET /v1/policy` | Official Chinese State Council, Central Ministry & CSRC policy documents with English headlines, stance (`supportive\|restrictive\|neutral\|mixed`), `stance_score`, and affected sector tags. Params: `ministry`, `sector`, `stance`, `q` (EN/ZH with aliases), `days`, `limit`, `format=json\|markdown` |
| `GET /v1/policy/analyze` | Full-text Wall Street English strategy brief for an official Chinese policy document (beneficiary themes, headwinds, concrete measures, enforcement timeline). Params: `policy_id`, `url`, `format=json\|markdown` |
| `GET /v1/sources` | List active data sources and collector freshness status |

Need higher quotas? Subscribe on [RapidAPI](https://rapidapi.com/liyangxiao/api/chinapulse-bilingual-china-tech-finance-sentiment-api).
