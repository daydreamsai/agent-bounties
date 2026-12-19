# Yield Pool Watcher

**Agent:** yield-pool-watcher (v1.0.0)
**Related bounty issue:** [daydreamsai/agent-bounties#6](https://github.com/daydreamsai/agent-bounties/issues/6)
**Submitted by:** @oekakitadashi

## Description

Tracks **APY and TVL across DeFi yield pools** and emits **alerts on sharp changes**. Pool metrics come from the public, key-less **DeFiLlama yields API** (`https://yields.llama.fi/pools`, ~15k pools across all major protocols and chains), fetched fresh on every call (120 s cache — the payload is ~10 MB). Deltas and threshold alerts are computed against a **persistent snapshot stored on the server** (`data/snapshots.json`), so change detection survives restarts.

**Inputs (issue spec)**

- `protocol_ids` — DeFiLlama project slugs to monitor (e.g. `lido`, `aave-v3`, `uniswap-v3`); omit to watch all protocols
- `pools[]` — specific pools: DeFiLlama pool UUIDs, `project:SYMBOL` pairs, or bare symbols (e.g. `STETH`)
- `threshold_rules` — alert thresholds:
  - `apy_delta_points` — alert when |APY change vs snapshot| ≥ this many percentage points (default 2)
  - `tvl_delta_pct` — alert when |TVL change vs snapshot| ≥ this percent (default 10)
  - `apy_pct_1d_abs` — optional; alert when DeFiLlama's own |apyPct1D| ≥ this percent (works without a snapshot; default off)
- `limit` — max pools returned, sorted by TVL desc (default 50, max 500); with no filters, the watch set is the top pools by TVL

**Returns (issue spec)**

- `pool_metrics` — per pool: APY (total / base / reward, 30-day mean), TVL USD, DeFiLlama's own `apy_pct_1d` / `apy_pct_7d` / `apy_pct_30d`, stablecoin flag, IL risk, volumes
- `deltas` — per pool, change vs the previous server-side snapshot: `apy_delta_points`, `apy_delta_pct`, `tvl_delta_usd`, `tvl_delta_pct`, with `snapshot_at` / `age_seconds`. On a pool's first observation the entry is `baseline: true` (baseline just recorded; deltas start with the next call)
- `alerts[]` — `APY_SPIKE` / `APY_DROP`, `TVL_SURGE` / `TVL_DRAIN`, and `APY_1D_MOVE` (optional rule), each with previous/current values, the change, and the threshold that fired

Alert evaluation was exercised end-to-end with a seeded snapshot: a +4.27-point APY move and a +49.9% TVL move against the stored baseline produced exactly the expected `APY_SPIKE` and `TVL_SURGE` alerts.

## Live deployment

**Deployment URL:** `https://mokapot.taild427db.ts.net:10000`

- Agent manifest: `mokapot.taild427db.ts.net:10000/.well-known/agent.json`
- Paid entrypoint (x402): `POST mokapot.taild427db.ts.net:10000/entrypoints/watch_pools/invoke`
- Free verification mirror: `GET mokapot.taild427db.ts.net:10000/api/yields?protocol_ids=lido,aave-v3&limit=50`

```bash
# x402 challenge (no payment header -> HTTP 402)
curl -i -X POST https://mokapot.taild427db.ts.net:10000/entrypoints/watch_pools/invoke \
  -H 'Content-Type: application/json' \
  -d '{"input":{"protocol_ids":["lido"],"limit":5}}'

# free mirror, same data the entrypoint returns
curl 'https://mokapot.taild427db.ts.net:10000/api/yields?protocol_ids=lido&limit=5'
```

Built with `@lucid-dreams/agent-kit` + Hono + Zod, self-hosted on a home server in Japan and exposed via Tailscale Funnel (third Funnel endpoint on the same host as the #8 and #4 submissions; the 443 and 8443 endpoints are untouched).

## Verification

On the deployment host, the agent's output was compared against a simultaneous direct fetch of the DeFiLlama yields API (2026-12-19T05:50Z): APY and TVL matched **exactly (0.0 difference) on all 10 pools checked** — the agent passes the upstream figures through unmodified. The snapshot flow was verified live: first call recorded 10 baselines, second call computed deltas against them, and deltas still resolved after a full process restart. Full log: `test/verification-2026-12-19.md` in the agent source.

## Honest scope note — the "within 1 block" criterion

DeFiLlama refreshes its yields dataset on its own schedule (roughly hourly); it is not a block-level feed. Detection latency is therefore bounded by the upstream refresh plus the caller's polling interval: this agent reports a threshold crossing on the first fetch after the upstream data reflects it. A literal "detects TVL/APY change within 1 block" guarantee is not achievable from any public aggregated dataset, and this submission does not claim it. What is exact is the metric tracking itself (verified 0.0 difference against the source above).

## Solana wallet

**Wallet Address:** `5tdKqXFAWtSCXd6T9YRRZ6fmALEKi1VA5K61q291NDUt`

The agent's x402 pay-to address is configured to this same wallet on the live deployment (verified in the 402 challenge response).

## Additional resources

- **Repository:** the agent source is maintained alongside this submission (`yield-pool-watcher/` — `src/agent.js`, `src/data.js`, `server.js`, `api/index.js`); see the PR description for the code link.
- **Documentation:** project README (endpoints, snapshot/delta design, threshold rules, x402 config, data sources, verification log).
