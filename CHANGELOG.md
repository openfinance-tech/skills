# Changelog

Notable changes to the OpenFinance skills. Dates are UTC. The skills track the hosted API at `https://api.openfinance.tech/agent`, so most entries follow a backend release.

## 1.1.0 (2026-11-30)

Synced with the API changes live since 29 Nov 2026.

- **Approve a minimum, not a transaction.** `/relay/quote` and `/onchain/jupiter/order` return an `approval` with an `approvalId`, the minimum the user gets and a ready-to-show summary with fees. Execute takes only `{ approvalId }`, runs only if the fresh price still meets that minimum, and otherwise returns `PRICE_MOVED` with nothing sent. Slippage is capped at 1% between stablecoins and 3% otherwise unless the user asks for more.
- **Jupiter:** execute needs only the `approvalId` (or the order's `requestId`), never the base64 transaction.
- **Hyperliquid:** orders, cancels, TWAP, leverage and margin take the market name in `coin`; the server finds the asset id. The `xyz:NVDA` example id is corrected to 110002.
- **Polymarket:** withdrawals check the bridge's minimum ($2 on most chains) before anything moves; Solana withdrawals work; new `withdraw_status`.
- **Prices:** `native` prices as the wrapped token on every chain; Robinhood Chain (4663) balances are part of a full balance check.
- Kept: only deposit pUSD on Polygon to the Polymarket deposit wallet.

## Earlier

- **2026-11-27:** Hyperliquid funding goes through Relay to chain 1337 (Perps USDC), not to a deposit address on Arbitrum.
- **2026-11-25:** MIT licence, install command, CONTRIBUTING, AGENTS.md.
- **2026-11-24:** Funds move only between the user's own wallets; pUSD-only Polymarket deposits.
- **2026-05 to 2026-09:** Skills for Hyperliquid, Polymarket, Relay, on-chain data and Jupiter swaps, on-ramp, launchpad and Pons (Robinhood Chain).
