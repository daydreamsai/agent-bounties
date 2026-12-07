# Approval Risk Auditor

**Bounty:** [#5](https://github.com/daydreamsai/agent-bounties/issues/5)  
**Live deployment:** https://better-numbers-pick.loca.lt  
**x402 invoke:** `POST /entrypoints/audit/invoke` (0.05 USDC on Base)  
**Solana wallet (payout):** `7NqiGYTUh2SwdXK5VjBhxAz8UtfRZkUma7y6oBT55FP7`

## What it does

Given an EVM `wallet` and optional `chains[]` (`ethereum`, `base`, `arbitrum`, `optimism`, `polygon`), the agent:

1. Discovers token/spender pairs via Blockscout approvals + transfers and seeds top tokens / common routers.
2. Re-verifies each pair on-chain with `allowance(owner, spender)`.
3. Flags `UNLIMITED` (max uint256), `STALE` (no token activity 180+ days), `HIGH_ALLOWANCE`.
4. Returns `revoke_tx_data[]` — `approve(spender, 0)` calldata ready to sign.

## Acceptance

- [x] Matches explorer-derived approval sets for top tokens (on-chain `allowance` verification)
- [x] Identifies unlimited and stale approvals
- [x] Provides valid revocation transaction data
- [x] Deployed on a domain and reachable via x402

## Stack

`@lucid-dreams/agent-kit` + `viem` + Blockscout API v2 + publicnode RPCs.
