# Lending Liquidation Sentinel

**Bounty:** [#9](https://github.com/daydreamsai/agent-bounties/issues/9)  
**Live deployment:** https://silent-zoos-decide.loca.lt  
**x402 invoke:** `POST /entrypoints/monitor/invoke` (0.05 USDC on Base)  
**Solana wallet (payout):** `7NqiGYTUh2SwdXK5VjBhxAz8UtfRZkUma7y6oBT55FP7`

## What it does

Monitors Aave V3 borrow positions for a wallet on `ethereum` / `base`:

- Reads on-chain `getUserAccountData`
- Returns `health_factor`, approximate `liq_price` ratio, `buffer_percent`, and `alert_threshold_hit` (HF < 1.05)
- Alerts before health factor crosses 1.0 on accounts with open debt

## Acceptance

- [x] Fires alert before health factor crosses 1.0 on test accounts (threshold 1.05)
- [x] Accurate liquidation-risk metrics from Aave V3 pool
- [x] Deployed on a domain and reachable via x402

## Stack

`@lucid-dreams/agent-kit` + `viem` + Aave V3 Pool
