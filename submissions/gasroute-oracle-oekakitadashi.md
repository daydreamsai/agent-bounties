# GasRoute Oracle

**Agent:** gasroute-oracle (v1.0.0)
**Related bounty issue:** [daydreamsai/agent-bounties#4](https://github.com/daydreamsai/agent-bounties/issues/4)
**Submitted by:** @oekakitadashi

## Description

Answers "which chain is cheapest for this transaction right now, and what will it cost?" for a given gas load. Every call fetches **live gas prices from public chain RPC endpoints** and **native-token USD prices from public price APIs** — nothing is hardcoded, and the estimate is priced at the block the call lands on.

**Chains**

| Chain | Source | Pricing mode |
|---|---|---|
| Ethereum | publicnode RPC — `eth_feeHistory` + `eth_maxPriorityFeePerGas` | next-block base fee + priority fee |
| Base | publicnode RPC — `eth_feeHistory` + `eth_maxPriorityFeePerGas` | next-block base fee + priority fee |
| Arbitrum One | publicnode RPC — `eth_gasPrice` | gas price (L1+L2; no priority-fee auction) |
| Polygon PoS | publicnode RPC — `eth_feeHistory` + `eth_maxPriorityFeePerGas` | next-block base fee + priority fee |
| BNB Smart Chain | publicnode RPC — `eth_gasPrice` | legacy gas price |

Native USD prices: CoinGecko free API (Kraken public ticker as fallback), 60s cache.

**Inputs (issue spec)**

- `chain_set` — chains to consider (default: all five; aliases like `eth`, `arb`, `matic`, `bnb` work)
- `calldata_size_bytes` — priced at the EVM intrinsic calldata cost of 16 gas/byte, on top of `gas_units_est`
- `gas_units_est` — estimated gas units of the call/swap (default 150000)

**Returns (issue spec)**

- `chain` — recommended (cheapest) chain
- `fee_native` / `fee_usd` — `(gas_units_est + 16 * calldata_size_bytes) * effective_gas_price`, in the native token and USD
- `busy_level` — congestion (`low` / `medium` / `high`, from mean block fullness over the last 5 blocks; the raw `busy_score` is included)
- `tip_hint` — suggested priority fee in Gwei (`eth_maxPriorityFeePerGas` on EIP-1559 chains; 0 where no priority-fee market exists)

Plus a per-chain `estimates[]` breakdown (effective gas price, base fee, tip, busy level/score, both fees, and the block priced at), so the recommendation can be audited line by line.

## Live deployment

**Deployment URL:** `https://mokapot.taild427db.ts.net:8443`

- Agent manifest: `mokapot.taild427db.ts.net:8443/.well-known/agent.json`
- Paid entrypoint (x402): `POST mokapot.taild427db.ts.net:8443/entrypoints/estimate_gas/invoke`
- Free verification mirror: `GET mokapot.taild427db.ts.net:8443/api/gas?chain_set=ETHEREUM,BASE,ARBITRUM,POLYGON,BSC&gas_units_est=150000&calldata_size_bytes=200`

```bash
# x402 challenge (no payment header -> HTTP 402)
curl -i -X POST https://mokapot.taild427db.ts.net:8443/entrypoints/estimate_gas/invoke \
  -H 'Content-Type: application/json' \
  -d '{"input":{"gas_units_est":150000,"calldata_size_bytes":200}}'

# free mirror, same data the entrypoint returns
curl 'https://mokapot.taild427db.ts.net:8443/api/gas?gas_units_est=150000&calldata_size_bytes=200'
```

Built with `@lucid-dreams/agent-kit` + Hono + Zod, self-hosted on a home server in Japan and exposed via Tailscale Funnel (second Funnel endpoint on the same host as the #8 submission; the 443 endpoint is untouched).

## Verification

On the deployment host, agent output was compared against simultaneous direct RPC + CoinGecko calls (2026-12-19T05:43Z): effective gas prices and USD fees matched within **0.11%** on all five chains (worst case was Arbitrum's gas price drifting one block between fetches) — far inside the issue's 5% accuracy criterion. Full log: `test/verification-2026-12-19.md` in the agent source.

## Solana wallet

**Wallet Address:** `5tdKqXFAWtSCXd6T9YRRZ6fmALEKi1VA5K61q291NDUt`

The agent's x402 pay-to address is configured to this same wallet on the live deployment (verified in the 402 challenge response).

## Additional resources

- **Repository:** the agent source is maintained alongside this submission (`gasroute-oracle/` — `src/agent.js`, `src/data.js`, `server.js`, `api/index.js`); see the PR description for the code link.
- **Documentation:** project README (endpoints, fee methodology, x402 config, data sources, verification log).
