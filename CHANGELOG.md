# Changelog

Notable changes to the OpenFinance skills. Dates are UTC. The skills track the hosted API at `https://api.openfinance.tech/agent`, so most entries follow a backend release.

## 1.2.1 (2026-12-28)

Synced with the API changes live on 28 Dec 2026 (backend main `a0864b2`).

- **Hyperliquid:** `GET /agent/trading/orders` and `/orders/details` always answer a plain list (the `{ orders, missingDexes, note }` answer is gone). One request takes at most 100 orders or 100 cancels; more is refused with `400` before anything is sent. A `503 HYPERLIQUID_BUSY` says how long to wait in `retryAfter` and the `Retry-After` header.
- **Polymarket:** `GET /events` and `GET /markets` need `x-api-key` (a read-only key is enough); search and single events or markets stay public. Keep `limit` at 5 or under on `/events`; a busy large read answers `503 large_read_busy` with `Retry-After`. Markets carry `version` (`"v1"` or `"v2"`); `"v2"` markets take the outcome's id from `positionIds`, redeem to pUSD, and refuse with `NOT_RESOLVED` or `NOTHING_TO_REDEEM` before anything is sent.
- **Setup:** wording for which reads are public.

## 1.2.0 (2026-12-18)

Synced with the API changes live since 30 Nov 2026 (backend main `eb2fd66`).

- **Data calls cost credits after a free daily allowance.** Token search, price, metadata and wallet balances are one lookup each (about 47 free a day, reset 00:00 UTC). Check `get_credits` before a big task. New errors: `DATA_CREDITS_EXHAUSTED` (402), `DATA_FREE_LIMIT_REACHED` (429), `BILLING_UNAVAILABLE` (503).
- **On-chain reads come from Codex.** Uniblock and the `provider` / `includeRaw` / `exchange` options are gone; metadata and price take up to 25 tokens in one call; `/token/portfolio` now answers the same as `/token/balances` (no NFTs). Sends, and Jupiter's `taker`, `receiver` and `payer`, go only to the user's own wallets.
- **Hyperliquid:** the account snapshot is keyed by dex (`clearinghouseState.native` for the main dex); the server rounds spot sizes too; open orders cover every dex; batch reads take 1 to 5 wallets; new `503 HYPERLIQUID_BUSY` when the request limit is used up.
- **Polymarket:** USDC.e is what wraps into pUSD; `/prices` needs `tokenIds` (up to 50); trade lists are cursor-paged (no `offset`); clearer event volume, condition-id and price lookups.
- **Relay:** an `EXACT_OUTPUT` / `EXPECTED_OUTPUT` execute (no approval) holds `slippageTolerance` to at most 300 bps (3%); quote fields with `EXACT_INPUT` on execute are refused with `400 APPROVAL_REQUIRED` (execute those with `{ approvalId }` only).
- **On-ramp:** `currencyCode=sol` goes to the caller's Solana address.
- **Setup and errors:** auth failures return `401` with a `data.code` (`key_invalid`, `key_inactive`, `no_credential`, `credential_malformed`); new `503 wallet_unavailable`; a key is shown only once, so a lost key is rotated. MCP tools take no `apiKey` argument.
- Kept: only deposit pUSD on Polygon to the Polymarket deposit wallet (in `openfin-polymarket`, and in `openfin-onchain`'s "What NOT to do").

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
