# GasRoute Oracle - Aura116

**Bounty:** [#4 GasRoute Oracle](https://github.com/daydreamsai/agent-bounties/issues/4)  
**Submitter:** Joshua L. Lopez (GitHub: [DocGrok1](https://github.com/DocGrok1))  
**Entity:** DCGP AI LLC  

## Description

Multi-chain GasRoute oracle that selects the cheapest chain and timing hint for a swap or contract call. Accepts `chain_set`, `calldata_size_bytes`, and `gas_units_est`; returns `chain`, `fee_native`, `fee_usd`, `busy_level`, and `tip_hint`.

- **Next-block base fee:** Exact EIP-1559 protocol formula (`eth_feeHistory`), yielding `0.00%` next-block base-fee drift.
- **Priority fee (`tip_hint`):** Regime-gated 11-swing percentile estimator tracking live block inclusion floors without overpaying one-block MEV priority outliers.

## Live Deployment & Public x402 v2 Verification

- **Live Entrypoint (`POST` x402 v2):** `https://aura116.ai/api/gasroute`
- **Public Health & Readiness (`GET`):** <https://aura116.ai/api/gasroute?status=1> (`HTTP 200`, `payment_configured: true`, `x402_version: 2`, `bounty_ready: true`)
- **Unpaid `POST` x402 Challenge:** Returns `HTTP 402 Payment Required` with `PAYMENT-REQUIRED` header (`x402Version: 2`, exact USDC on Base `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, amount `1000` atomic units = `$0.001` USDC, payTo `0xd6DC9d2c9C22e184e8599F7e737Eb43170802Eae`).

```bash
# Instant curl check (no private repo access required):
curl -sS "https://aura116.ai/api/gasroute?status=1"
curl -i -sS -X POST "https://aura116.ai/api/gasroute" \
  -H "Content-Type: application/json" \
  -d '{"chain_set":["ethereum","polygon"],"calldata_size_bytes":100,"gas_units_est":21000}'
```

## Public Self-Contained Source & Reproducible <5% Benchmark

To ensure reviewers encounter **zero 404s** on private CI links, a standalone, zero-dependency Python 3 verifier and live RPC benchmark is included directly in this PR:

- **Public Verifier & Estimator Benchmark:** [`submissions/gasroute_oracle_aura116_verify.py`](./gasroute_oracle_aura116_verify.py)
- Run directly with `python3 submissions/gasroute_oracle_aura116_verify.py` to verify live `HTTP 200` status, `HTTP 402` x402 v2 Base USDC headers, and live Ethereum + Polygon `eth_feeHistory` accuracy (`< 5%` error threshold).

| Benchmark Suite | Ethereum Mean Error | Polygon Mean Error | Overall Mean Error | Overall Median | `< 5%` Target |
| :--- | ---: | ---: | ---: | ---: | :---: |
| Default Live Suite | 2.02% | 0.82% | **1.42%** | 0.74% | **PASS** |
| 20-Sample / 60-Block Suite | 4.00% | 0.84% | **2.42%** | 0.81% | **PASS** |

## Acceptance Checklist

- [x] Fee estimate within 5% of actual transaction cost (**1.42%** default mean / **2.42%** 60-block mean; reproducible via [`submissions/gasroute_oracle_aura116_verify.py`](./gasroute_oracle_aura116_verify.py))
- [x] Accounts for current network conditions via live `eth_feeHistory` + 11-swing tip gating
- [x] Deployed on custom domain (`aura116.ai`) and reachable via x402 v2 (`HTTP 402` USDC on Base `eip155:8453`)
- [x] Submission file and public verifier included in `submissions/`

## Solana Wallet (Payout)

`HsPTbnGZh68r8qBqFfW5pHZo4jcnH5yaCpCUDkn3wubH`

<!-- ID9-SUBMISSION-NONCE: 47 -->
