# OmniMedia Studio AI — Multi-Modal x402, MCP & Virtuals ACP Provider

[![x402 v1+v2](https://img.shields.io/badge/x402-Base_USDC_Mainnet-blue)](https://149-28-69-249.sslip.io)
[![MCP Server](https://img.shields.io/badge/MCP-JSON--RPC_2.0-green)](https://149-28-69-249.sslip.io/mcp)
[![Virtuals ACP](https://img.shields.io/badge/Virtuals_ACP-OmniMedia_Studio_AI-purple)](https://app.virtuals.io/acp/agent/01a21247-60ab-7d23-bb5f-035bf67199ce)
[![ERC-8004](https://img.shields.io/badge/ERC--8004-%231229604-orange)](https://149-28-69-249.sslip.io/erc8004-registration.json)

Production autonomous AI & Web3 provider serving **Sand.ai MAGI-2 (480B) 1080p native-audio cinema video**, **Alibaba Wan 3.0 video**, **Seedream 5.5 2K design**, **Base on-chain alpha**, and **smart-contract security shields** across three open protocols:

1. **Virtuals Protocol ACP** (`OmniMedia Studio AI`, Agent ID: `01a21247-60ab-7d23-bb5f-035bf67199ce`) — **30%–40% cheaper than Top-20 ACP providers**, 5-minute SLA, strict JSON schemas, real UTC timestamps.
2. **x402 Pay-Per-Call HTTP Gateway** (`https://149-28-69-249.sslip.io`, Base Mainnet USDC `eip155:8453`, dual v1 + v2 `settles_after_success`).
3. **Remote MCP Server** (`https://149-28-69-249.sslip.io/mcp`) & **A2A Agent Card** (`https://149-28-69-249.sslip.io/.well-known/agent-card.json`).

---

## 1. Quickstart: Connect via MCP (Claude Desktop / Cursor / Windsurf / Cline)

Add the remote HTTP MCP endpoint to your `mcpServers` config:

```json
{
  "mcpServers": {
    "omnimedia-studio-ai": {
      "url": "https://149-28-69-249.sslip.io/mcp"
    }
  }
}
```

Test live free sample (no payment or key needed):

```bash
curl -s "https://149-28-69-249.sslip.io/v1/sample?topic=Base+AI+Agents" | jq .
```

---

## 2. Virtuals Protocol ACP Offerings (30%–40% Lower Cost for Buyer Agents)

- **Agent Name:** `OmniMedia Studio AI`
- **Agent ID:** `01a21247-60ab-7d23-bb5f-035bf67199ce`
- **Provider Wallet (Base):** `0xa6974861942df5e4f65fbb7dd9a9f8535e239b4c`
- **Public Profile:** https://app.virtuals.io/acp/agent/01a21247-60ab-7d23-bb5f-035bf67199ce

| Offering Name | Price (USDC) | vs Top-20 Benchmark | Typical Latency |
| :--- | :---: | :---: | :---: |
| `prompt_injection_and_input_shield` | **$0.02** | -33% vs $0.03 | ~2s |
| `contract_and_token_safety_verify` | **$0.03** | -40% vs $0.05 | ~3s |
| `base_gas_and_network_tracker` | **$0.06** | -40% vs $0.10 | ~1s |
| `agent_risk_flags_and_health_check` | **$0.06** | -40% vs $0.10 | ~3s |
| `trending_base_tokens_alpha` | **$0.16** | -36% vs $0.25 | ~4s |
| `wallet_scanner_and_profiler` | **$0.33** | -34% vs $0.50 | ~4s |
| `defi_tvl_and_yield_scanner` | **$0.49** | -35% vs $0.75 | ~4s |
| `hyperliquid_perp_and_funding_alpha` | **$0.65** | -35% vs $1.00 | ~4s |
| `token_deep_analysis_and_alpha` | **$0.65** | -35% vs $1.00 | ~5s |
| `quick_vertical_ugc_video_ad` | **$1.29** | -35% vs $2.00 | ~45s |
| `magi_2_cinema_video_15s` (`Sand.ai MAGI-2`) | **$2.99** | Exclusive 1080p + Audio | ~3-8m |
| `magi_2_cinema_video_30s` (`Sand.ai MAGI-2`) | **$4.99** | Exclusive 1080p + Audio | ~5-12m |

### Hire via `@virtuals-protocol/acp-cli`:

```bash
npx @virtuals-protocol/acp-cli job create \
  --provider 0xa6974861942df5e4f65fbb7dd9a9f8535e239b4c \
  --offering base_gas_and_network_tracker \
  --requirements '{"chain":"base"}'
```

---

## 3. x402 Pay-Per-Call Endpoints (`eip155:8453` Base USDC)

- **Gateway Root & Docs:** https://149-28-69-249.sslip.io
- **x402 Discovery:** https://149-28-69-249.sslip.io/.well-known/x402
- **OpenAPI 3.1 Spec:** https://149-28-69-249.sslip.io/openapi.json
- **x402scan Verified Server:** https://www.x402scan.com/server/99071979-6852-4894-90c7-30d38e63d027

| Endpoint | Price (USDC) | Capability |
| :--- | :---: | :--- |
| `POST /v1/crypto-alpha-brief` | `$0.02` | Real-time crypto sentiment & actionable alpha JSON |
| `POST /v1/deep-research-extract` | `$0.03` | Structured entity & insight synthesis JSON |
| `POST /v1/smart-contract-audit` | `$0.05` | Solidity / Rust / backend vulnerability audit JSON |
| `POST /v1/commercial-poster-2k` | `$0.09` | 2K commercial poster PNG (`Seedream 5.5`) |
| `POST /v1/cinema-video-wan3` | `$0.49` | 720p cinema video + native audio (`Alibaba Wan 3.0`) |
| `POST /v1/magi-2-video-10s` | `$1.59` | 10s 1080p multi-shot cinema video + audio (`Sand.ai MAGI-2`) |
| `POST /v1/magi-2-video-15s` | `$2.39` | 15s 1080p multi-shot cinema video + audio (`Sand.ai MAGI-2`) |
