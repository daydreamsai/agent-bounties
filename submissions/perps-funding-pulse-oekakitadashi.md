# Perps Funding Pulse

**Agent:** perps-funding-pulse (v1.0.0)
**Related bounty issue:** [daydreamsai/agent-bounties#8](https://github.com/daydreamsai/agent-bounties/issues/8)
**Submitted by:** @oekakitadashi

## Description

Fetches live perpetuals funding data — **funding rate, time to next funding, open interest, and long/short skew** — from the major perps venues and returns it as one aggregated JSON response. Every call hits the venues' official public APIs directly (the same data the venue UIs display); nothing is cached beyond a few seconds and no API keys are required.

**Venues**

| Venue | Source | Funding interval |
|---|---|---|
| Binance USDⓈ-M Futures | `fapi.binance.com` — premiumIndex + openInterest + globalLongShortAccountRatio | 8h |
| Bybit v5 | `api.bybit.com/v5/market/tickers` + instruments-info | 8h (per-symbol) |
| Hyperliquid | `api.hyperliquid.xyz/info` — metaAndAssetCtxs | 1h |

**Returns (per venue × market)**

- `funding_rate` — current funding rate for the venue's interval (plus `%` and annualized forms)
- `time_to_next` — `time_to_next_ms` + `time_to_next_human` until the next funding payment, and `next_funding_time`
- `open_interest` — total open interest in base units and USD
- `skew` — long/short skew (Binance global long/short account ratio; `null` where a venue doesn't publish one)

Inputs follow the issue spec: `venue_ids` and `markets[]` (defaults: all three venues; BTC, ETH, SOL).

## Live deployment

**Deployment URL:** `https://mokapot.taild427db.ts.net`

- Agent manifest: `mokapot.taild427db.ts.net/.well-known/agent.json`
- Paid entrypoint (x402): `POST mokapot.taild427db.ts.net/entrypoints/fetch_funding/invoke`
- Free verification mirror: `GET mokapot.taild427db.ts.net/api/funding?venues=BINANCE,BYBIT,HYPERLIQUID&markets=BTC,ETH,SOL`

```bash
# x402 challenge (no payment header -> HTTP 402)
curl -i -X POST mokapot.taild427db.ts.net/entrypoints/fetch_funding/invoke \
  -H 'Content-Type: application/json' \
  -d '{"input":{"markets":["BTC"]}}'

# free mirror, same data the entrypoint returns
curl 'mokapot.taild427db.ts.net/api/funding?markets=BTC'
```

Built with `@lucid-dreams/agent-kit` + Hono + Zod, self-hosted on a home server in Japan and exposed via Tailscale Funnel (a Japan IP, so Binance/Bybit geo-blocks on US IPs do not apply).

## Solana wallet

**Wallet Address:** `5tdKqXFAWtSCXd6T9YRRZ6fmALEKi1VA5K61q291NDUt`

The agent's x402 pay-to address is configured to this same wallet on the live deployment (verified in the 402 challenge response).

## Additional resources

- **Repository:** the agent source is maintained alongside this submission (`perps-funding-pulse/` — `src/agent.js`, `src/data.js`, `api/index.js`); see the PR description for the code link.
- **Documentation:** project README (endpoints, x402 config, data sources, verification log).
