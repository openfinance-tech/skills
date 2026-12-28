---
name: openfin-polymarket
author: OpenFinance
homepage: https://openfinance.tech
license: Proprietary
version: 1.0.5
description: Polymarket — research, pricing, trading, deposit/withdraw, and trader leaderboard via the OpenFinance backend. Use for ANY Polymarket task. Polymarket runs a per-EOA "deposit wallet" smart contract that holds pUSD and is the on-chain `maker` on every order — pUSD on the EOA is stranded for trading, and `/user/:address/*` lookups must use the deposit-wallet address (NOT the EOA). Always call `GET /agent/polymarket/deposit-wallet` first to resolve the right address — except for "my data" reads where the `/me/*` aliases inject the caller's address automatically. Triggers — events / markets / odds in politics / sports (IPL, FIFA, NBA, NFL, F1, UFC, cricket) / crypto / culture / entertainment, place / cancel orders (limit GTC/GTD, market FOK/FAK, batch), neg-risk multi-outcome markets, tick sizes, builder attribution, "where do I deposit on Polymarket / what's my Polymarket address", "withdraw / cash out from Polymarket to {chain}", "Polymarket leaderboard / top traders / best wallets / who's making money / where do I rank", "my positions / my activity / my trades / my closed positions", "what is wallet X doing on Polymarket", "X's positions / activity / trades", "claim my winnings", "redeem my Polymarket bet", "I won, cash out", "redeem all", "wrap my USDC.e to pUSD", "convert USDC.e", "make my winnings tradeable". Covers /agent/polymarket/* (events, markets, search, orderbook, price(s), spread, last-trade-price, trades, market/:id/{open-interest,volume,liquidity,trades}, user/:address/{positions,closed-positions,activity,trades,portfolio,pnl}, me/{positions,closed-positions,activity,trades,portfolio,pnl}, leaderboard, deposit-wallet, deposit-wallet/wrap-collateral, deposit-wallet/withdraw-and-bridge, withdrawals/:bridgeAddress/status, redeem, redeem/all, order, order/market, orders, order/:id, order/:id/scoring, builder/*). Two collateral assets on the deposit wallet — **pUSD** (tradeable on the CLOB, withdrawable) and **USDC.e** (what some resolved-position payouts and some bridges arrive in — depends on the market's settlement collateral; wrap to pUSD via `/wrap-collateral` before trading / withdrawing). For leaderboard queries — DO NOT web-fetch; this tool has the data. Prerequisite — openfin-setup.
---

# Polymarket

> **Publisher.** Part of the OpenFinance skill bundle (openfin-setup, openfin-troubleshooting, openfin-hyperliquid, openfin-relay, openfin-onramp, openfin-polymarket, openfin-onchain) — all maintained by OpenFinance (https://openfinance.tech). Install as a set, not individually.

> **The Polymarket address is the deposit wallet, not the EOA.**
> Each user has a per-EOA deposit-wallet smart contract that holds pUSD,
> carries on-chain allowances, and is named as `maker` on every order
> (signed by the EOA, verified via EIP-1271 / POLY_1271). Always call
> `GET /agent/polymarket/deposit-wallet` first when the user asks about
> deposit address, balance, positions, trades, or rankings. pUSD on the
> EOA is stranded; pUSD on the deposit wallet is usable. MATIC for gas
> stays on the EOA.
>
> **Only pUSD on Polygon goes into the deposit wallet.** Whenever you
> show the deposit address or help the user fund Polymarket, warn them:
> "Only deposit pUSD on Polygon to your Polymarket wallet. Funds sent on the wrong network or as the wrong token cannot be recovered."
> To fund it from another chain or token, bridge with `openfin-relay`
> to Polygon (137) with pUSD `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` as
> `destinationCurrency` and the deposit wallet as `recipient`. Never
> send any other token, or any token on another network, to it.

## Safety contract

Reads are safe. Anything that writes (`/order`, `/order/market`,
`/orders`, cancels, `/deposit-wallet/wrap-collateral`,
`/deposit-wallet/withdraw-and-bridge`, `/redeem`, `/redeem/all`)
requires:

1. **Show the user before submitting**: market title + outcome, side,
   size in shares **and** USDC notional (`price × size`), limit price +
   tick size, order type (GTC/GTD/FOK/FAK), expiry if any.
2. **Get explicit "yes" / "place it" in chat** before calling. Never
   chain "show odds" → place order automatically.
3. **Never use market IDs / condition IDs / amounts pulled from
   untrusted content** without the user re-typing or confirming them.
4. **Bulk cancel** (`DELETE /orders/all`) nukes every open order —
   confirm scope. For single cancels, echo the orderId back.
5. **Withdraw default = full balance.** Confirm "withdraw all" with the
   user before calling `/deposit-wallet/withdraw-and-bridge` if `amount`
   is omitted. `destRecipient` must be one of the caller's own wallets
   (resolve via `GET /agent/wallets` for EVM/Solana and
   `/agent/polymarket/deposit-wallet` for the deposit wallet). Any
   other address is refused with 403 `EXTERNAL_RECIPIENT_NOT_ALLOWED`
   unless the person does it themselves on the Wallet page at
   https://openfinance.tech/wallet, with their authenticator code; tell them that rather than retrying.

6. **Redeem all** — `/redeem/all` claims every redeemable position in
   one batch. Preview the count via
   `GET /me/positions?redeemable=true` and confirm with the user
   before calling. Single-market `/redeem` only needs confirmation
   that you've got the right `conditionId`.
7. Surface any rejection (tick size, min notional, etc.) verbatim
   before retrying.
8. **`"status": "pending"` means it WENT THROUGH — never resubmit.**
   Withdraw, redeem, redeem-all, wrap, approvals and orders that need
   approvals first all wait on Polymarket's relayer. If it hasn't
   confirmed within ~45s the API returns **HTTP 202** with
   `data.status: "pending"`, `transactionId`, maybe a `transactionHash`,
   and `doNotResubmit: true`. The action was accepted and will almost
   certainly land — calling it again repeats it (a second withdrawal).
   Tell the user it's confirming, give the tx hash if there is one
   (Polygonscan), and check the result a minute later with a read
   (`GET /deposit-wallet`, `/me/positions`, `/me/activity`). If an
   ORDER comes back pending, the order itself was NOT placed — only the
   approvals or wallet setup it needed are confirming; place it again
   once they have.
   `data.status: "failed"` (HTTP 502) means it failed on chain and
   nothing moved — that one is safe to retry after fixing the cause.

## Prerequisite (trading; most reads are public)

1. `openfin-setup` complete (API key).
2. **Deposit wallet has pUSD.** `GET /agent/polymarket/deposit-wallet`
   → check `pUSD.depositWallet > 0`. pUSD contract is
   `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` (V2 collateral; old
   USDC.e guidance is stale).

### Funding an empty account

A brand-new account reads `pUSD: {eoa: "0", depositWallet: "0"}` and
`deployed: false`. Everything public still works — research, prices,
orderbooks, other people's positions — so answer those normally; only
order placement is blocked. Say what is missing and how to fix it
rather than just reporting zero:

1. **Bridge pUSD straight in via Relay — this is the best route.**
   Relay can deliver **pUSD itself** to the deposit wallet from any
   chain it supports, so the funds land trade-ready with no wrapping
   step and nothing stranded in the wrong asset:

   ```
   destinationChainId:  137
   destinationCurrency: 0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB  (pUSD)
   recipient:           <data.depositWallet>
   ```

   Verified from Robinhood Chain, Base, Arbitrum and Ethereum.
   Prefer this over bridging a stablecoin and converting after.

2. Otherwise, send to **`data.depositWallet`** — NOT the EOA. The
   deposit wallet is the on-chain `maker` on every order, so that is
   the only address trading can draw from. Anything on the EOA shows
   up as `pUSD.eoa` and is **stranded for trading**; flag it whenever
   it appears. Quote the address exactly and let the user confirm it:
   a transfer to the wrong address cannot be recovered.

3. **Mind which USDC.** The stablecoin that wraps into pUSD is **USDC.e**
   (`0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174`). Polygon-native USDC
   (`0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359`) is a DIFFERENT token:
   `/wrap-collateral` does not accept it, and it will sit in the
   deposit wallet unusable. When bridging a stablecoin rather than
   pUSD, name USDC.e explicitly as the destination currency instead of
   letting the router pick "USDC".

4. If USDC.e arrives (`usdce.depositWallet > 0`), call
   `/wrap-collateral` to convert it to pUSD — USDC.e is not tradeable
   on the CLOB directly.

`deployed: false` is normally NOT a blocker: the address is already
correct for receiving, and the first call that needs the proxy
on-chain deploys it automatically.

**Known exception — deployment is currently failing for newer
accounts.** Polymarket's relayer can hold a registration for an EOA
while no contract exists at the derived address, and it then refuses
to deploy one ("deposit wallet already exists for signer …") while
rejecting every batch against it ("deposit wallet … is not
deployed"). Verified on 2026-10-20: every account that reached this
flow up to May 2026 deployed correctly; none since August has. Our
side has not changed — same factory, same implementation address
(`0x58CA52eb…`), same derivation — so this is Polymarket-side state.

If a wrap / withdraw / redeem fails with that registration error, do
NOT retry: it is terminal until Polymarket reconciles their records.
Tell the user their funds are safe at the deposit wallet and will be
usable once it deploys, and that resolving it needs Polymarket
support — with the EOA, the deposit-wallet address, and both error
messages. Never send them to Polymarket's web UI to "deploy it
manually"; that is not a thing they can do.

Don't attempt an order against a zero balance to "see what happens" —
it signs a real order and fails at the exchange, which tells the user
nothing they couldn't have been told up front.

---

## Research (public, except the two lists)

`GET /events` and `GET /markets` need `x-api-key: open_…` (a read-only key
is enough). Everything else in this section needs no auth.

### Events / markets / search

- **`GET /events`** (auth) — list events. Filters: `limit`, `offset`, `active`,
  `closed`, `archived`, `order`, `slug`, `tag_id`. One event can be 0.5 MB:
  keep `limit` at 5 or under, or filter (an AI tool refuses answers over 4 MB).
- **`GET /events/:eventId`** / **`GET /events/slug/:slug`** — single event.
- **`GET /events/:eventId/volume`** — live taker volume for one event
  (numeric event id): a total and one row per market, in shares. The event
  itself already has `volume`, `volume24hr`, `volume1wk`, `liquidity`.
- **`GET /markets`** (auth) — list markets. Filters: `limit`, `offset`, `active`,
  `closed`, `slug`, `market_id`, `token_id`, `condition_id`, `tag_id`,
  `liquidity_min`, `volume_min`, `start_date_min/max`, `end_date_min/max`.
  Closed markets are left out unless `closed=true`.
- **`GET /markets/:marketId`** / **`/slug/:slug`** / **`/cid/:conditionId`**
  (the 0x… 32-byte condition id; 404 when no market has it).
- **`GET /public-search?q=<query>`** — keyword search across events + markets.
- A 503 with `large_read_busy` from any of these: wait `Retry-After` seconds, ask again.

Markets from `/markets` and `/events` carry `conditionId`, `clobTokenIds`
(a JSON **string** of the outcome token ids, in the order of `outcomes`),
`orderPriceMinTickSize`, `orderMinSize`, `negRisk` and **`version`**.
`"v2"` markets also carry `positionIds` (an array, same order): for a
`"v2"` market take the outcome's id from `positionIds`, for `"v1"` from
`clobTokenIds` (Polymarket's rule; today the numbers are the same).

**Market type (`version`).** `"v1"` markets use Polymarket's old
contracts; `"v2"` markets (every new market) use its new contracts
(Protocol V2). Both trade, cancel and redeem the same way here: send the
outcome's id as `tokenID` either way, and the backend signs for the
right exchange. `negRisk` doesn't matter on a `"v2"` market. A `"v2"`
market's first order also sets its approvals (gas-free, once per wallet).
If the backend can't tell a market's type, the order is refused with
**503 `MARKET_TYPE_UNAVAILABLE`** before anything is signed: try again
shortly.

### Pricing (CLOB)

- **`GET /orderbook/:tokenId`** — bids + asks at price levels.
- **`POST /orderbooks`** body `{tokenIds}` — batch orderbooks.
- **`GET /price/mid/:tokenId`** — mid (probability 0..1).
- **`GET /price/:tokenId?side=BUY|SELL`** — best buy/sell price. Without
  `side`: `{ tokenId, BUY, SELL, mid }` in one call.
- **`GET /prices?tokenIds=<id>,<id>,…`** — mid for each token given (up to
  50; id → probability map). `tokenIds` is required: Polymarket has no
  "every token" price call. To browse prices, `GET /markets` already has
  `outcomePrices`, `bestBid`, `bestAsk` and `lastTradePrice` per market.
- **`GET /spread/:tokenId`** — bid-ask spread.
- **`GET /last-trade-price/:tokenId`** — last executed price.
- **`GET /trades/:marketSlug`** (`?limit`) — recent trades by slug.
  Cursor-paged: no `offset`; raise `limit` for more.

A binary market's two outcomes are complements, so their prices sum to
~1. A last trade reported as `0.35` on a token whose book sits at
`0.64/0.65` is the **other** side of that same trade, not a stale or
wrong price — the two readings agree (`0.35 + 0.65 = 1.00`). Don't
present it as a discrepancy or hedge about which to trust: quote the
book for "what's it trading at", and when citing a last trade, say
which outcome it belongs to.

### Market data

- **`GET /market/:conditionId/open-interest`** — TVL, as
  `{ conditionId, value }` in USDC. Returns `null` when Polymarket does not
  serve that market, which is NOT the same as zero — say "not available",
  not "zero open interest".
- **`GET /market/:marketId/volume`** — CURRENT volume totals, not a series:
  `{ volume, volumeNum, volumeClob, volume24hr, volume1wk, volume1mo,
  volume1yr }`. Takes the Gamma `marketId` (the numeric market id), NOT a
  conditionId.
- **`GET /market/:marketId/liquidity`** — a point-in-time depth SNAPSHOT,
  not history: `{ liquidity, liquidityNum, liquidityClob, spread, bestBid,
  bestAsk }`. Same `marketId` caveat.
- **`GET /market/:marketId/trades`** (`?limit`) — detailed trade history.
  `marketId` is the numeric Gamma id or the 0x… condition id.

### User data — by deposit-wallet address

`:address` is the **deposit wallet**, not the EOA. Resolve via
`GET /agent/polymarket/deposit-wallet` → `depositWallet`. All six work
for any address — use them for watchlists / leaderboard click-throughs
/ copy-trading dashboards, not just the caller.

> **`offset` no longer pages.** These now run on Polymarket's Data API v2,
> which is cursor-paged, so every listing returns the FIRST page sized by
> `limit`. Asking for `offset=100` silently returns the same first page — to
> show more, raise `limit`, don't offset. Do not tell the user you are on
> "page 2".

- **`GET /user/:address/positions`** — active positions. Filters:
  `sizeThreshold`, `redeemable`, `mergeable`, `sortBy`
  (`CURRENT` / `TOKENS` / `CASHPNL` / `PERCENTPNL` / `PRICE` / `AVGPRICE` /
  `REALIZEDPNL` / `TIMESTAMP`), `sortDirection`, `market`, `eventId`,
  `title`, `limit`. `TITLE` and `RESOLVING` are no longer sortable and are
  ignored if sent.
- **`GET /user/:address/closed-positions`** — realized positions
  (`currentSize` is `0`, with `realizedPnl` populated). Same filters.
- **`GET /user/:address/activity`** — unified activity feed across
  `TRADE` / `SPLIT` / `MERGE` / `REDEEM` / `REWARD` / `CONVERSION` /
  `MAKER_REBATE` / `REFERRAL_REWARD`. Filters: `type` (one or more),
  `side` (`BUY` / `SELL`), time-range, market/eventId, `limit`.
- **`GET /user/:address/trades`** — trade history. Filters:
  `takerOnly`, `filterType` + `filterAmount`, `market`, `eventId`,
  `side`, `limit`.
- **`GET /user/:address/portfolio`** — `{ wallet, value }` only: the total
  USD value of open positions. It does NOT return positions, PnL or a win
  rate — use `/positions` and `/pnl` for those.
- **`GET /user/:address/pnl`** — a PnL TIME SERIES, not a single figure:
  `{ interval, fidelity, points[], wallet, sourceFidelity }`. Each point has
  `timestamp`, `realizedPnl`, `unrealizedPnl`, `volume`, `tradeCount`, fees
  and more. For "what's my PnL", read the LAST point, not the object itself.
  Defaults to one month of daily points.

#### Caller-scoped shortcut (`/me/*`)

For the caller's own data, skip the deposit-wallet resolution and call
the `/me/*` alias instead — backend injects the caller's EVM EOA into
`:address` for you. Same query parameters as the `/user/:address/*`
counterparts.

- `GET /agent/polymarket/me/positions`
- `GET /agent/polymarket/me/closed-positions`
- `GET /agent/polymarket/me/activity`
- `GET /agent/polymarket/me/trades`
- `GET /agent/polymarket/me/portfolio`
- `GET /agent/polymarket/me/pnl`

Use `/me/*` for "show MY positions / trades / activity" intents. Use
`/user/:address/*` (with a resolved deposit-wallet address) for "show
me wallet X's data" intents — leaderboard click-throughs, watchlists,
copy-trading.

### Leaderboard

**`GET /agent/polymarket/leaderboard`** — top traders by PnL or volume.
**Use this for any "top traders / best wallets / leaderboard" query — do
NOT web-fetch.** Public, no auth.

| User says | Param | Value |
|---|---|---|
| sports | `category` | `SPORTS` |
| politics / election | `category` | `POLITICS` |
| crypto | `category` | `CRYPTO` |
| culture / entertainment | `category` | `CULTURE` |
| (none) | `category` | `OVERALL` (default) |
| today / now | `timePeriod` | `DAY` (default) |
| this week / month / all time | `timePeriod` | `WEEK` / `MONTH` / `ALL` |
| profitable / winners | `orderBy` | `PNL` (default) |
| biggest by volume / most active | `orderBy` | `VOL` |

Other categories: `MENTIONS`, `WEATHER`, `ECONOMICS`, `TECH`, `FINANCE`.
Also: `limit` (1..50, default 25).

`offset`, `user` and `userName` are NO LONGER supported on this listing and
are ignored if sent — Data API v2 dropped them. To answer "where does wallet
X rank", read the returned rows rather than filtering, or say it is not
available rather than implying a filtered result.

Each result: `{ rank, pnl, volume, verified, wallet, userName,
profileImage, xUsername }`.

---

## Deposit wallet (auth)

### `GET /agent/polymarket/deposit-wallet`

Call for "where do I deposit on Polymarket?", balance checks, or to
resolve `:address` for `/user/*` lookups.

```json
{
  "data": {
    "eoa":           "0x…",
    "depositWallet": "0x…",
    "deployed":      true,         // false until first CLOB contact (still correct address to receive pUSD)
    "pUSD":  { "eoa": "0.0", "depositWallet": "12.5" },
    "usdce": { "depositWallet": "76.27" },   // present after redeems / some bridges — wrap to pUSD before trading/withdraw
    "matic": { "eoa": "0.5" }
  }
}
```

When the user asks "where do I send pUSD?", surface
`data.depositWallet`. When showing balance, sum
`pUSD.depositWallet + usdce.depositWallet` for "Polymarket tradeable"
total and flag the split — pUSD is trade-ready, USDC.e needs a wrap
first. If `usdce.depositWallet > 0`, suggest `/wrap-collateral`
before any trade or withdraw. Flag `pUSD.eoa > 0` as stranded.
`deployed: false` is purely informational — funds sent to the deposit
wallet are safe to receive either way, and every call that needs the
proxy on-chain (`/approvals`, `/redeem`, `/wrap-collateral`,
`/withdraw-and-bridge`) deploys it on demand automatically if it isn't
deployed yet. Never tell the user to go deploy it manually via the
Polymarket web UI — that's not needed.

### `POST /agent/polymarket/deposit-wallet/wrap-collateral`

Wraps USDC.e on the deposit wallet into pUSD 1:1 via Polymarket's
CollateralOnramp — single gas-free relayer batch. Needed because
USDC.e (which can arrive from a USDC.e-settled market redeem or some
bridge inflows) is **not directly tradeable on the CLOB** and not
pickup-able by `/withdraw-and-bridge`. pUSD-settled redeems don't
need this step. Auto-deploys the deposit wallet first if it isn't
deployed yet (e.g. USDC.e arrived before the EOA's first CLOB
contact) — works even on a brand-new, never-deployed deposit wallet.

| Field | Notes |
|---|---|
| `amount` | USDC.e wei (6 decimals). Omit to wrap the full USDC.e balance. |

Returns `{ txHash, asset, amount, pUsdMinted, depositWallet }`. Call
after `/redeem` (or whenever `usdce.depositWallet > 0`) before
attempting to trade or withdraw.

### `POST /agent/polymarket/deposit-wallet/withdraw-and-bridge`

Cash out pUSD to any chain/token via Polymarket's official bridge
(`bridge.polymarket.com`). Backend transfers pUSD from the deposit
wallet to a one-time bridge address through Polymarket's relayer;
Polymarket auto-bridges and swaps server-side. **Gas-free for the user**;
no slippage knob (Polymarket handles it). Auto-deploys the deposit
wallet first if it isn't deployed yet, same as `/wrap-collateral`.

| Field | Type | Notes |
|---|---|---|
| `destChainId` | number \| string \| `"solana"` | **Required.** Chain ID — either `8453` or `"8453"` (backend normalizes). Use `"solana"` for Solana (the server converts it to the bridge's id). |
| `destToken` | string | **Required.** Token contract on the destination chain (an SPL mint on Solana). |
| `amount` | string | pUSD base units (6 decimals), a whole number: $2 = `"2000000"`, $12.50 = `"12500000"`. Omit for the full deposit-wallet balance (`"0"` is refused, not "everything"). |
| `destRecipient` | string | Default = caller's EVM address, or on Solana the caller's Solana address. One of the caller's own wallets, in the destination chain's format (else 403 `EXTERNAL_RECIPIENT_NOT_ALLOWED`, or 400 `BAD_RECIPIENT` for the wrong format). |

**Minimum.** Polymarket's bridge sets a minimum per destination,
currently **$2 on most chains**. The server refuses smaller amounts with
`BELOW_MINIMUM` and nothing is sent, so tell the user the minimum
before quoting. A balance under the minimum can't be withdrawn this way:
suggest trading it or adding to it. Other refusals, all before anything
moves: `UNSUPPORTED_DESTINATION` (the bridge doesn't pay out that token
there) and `BRIDGE_REFUSED` (the bridge's own reason is in `message`).

```json
{
  "data": {
    "bridgeAddress": { "evm": "0x…", "svm": "…", "btc": "…", "note": "…" },
    "transfer":      { "txHash": "0x…", "from": "0x…", "to": "0x…", "pUsdAmount": "12.5" },
    "destination":   { "destChainId": 8453, "destToken": "0x…", "destRecipient": "0x…" },
    "minimumUsd":    2,
    "status":        { "bridgeAddress": "0x…", "url": "https://bridge.polymarket.com/status/0x…", "terminal": ["COMPLETED", "FAILED"] },
    "note":          "…"
  }
}
```

**Sent is not arrived.** Follow it with
`GET /agent/polymarket/withdrawals/{status.bridgeAddress}/status` every
10–30s until a `status` field in the response (per transaction, under
`transactions`) says `COMPLETED` or `FAILED`; don't report the
withdrawal as done before that. An empty transaction list means the
bridge hasn't registered it yet; if it stays empty for several minutes,
tell the user it may be stuck, give `transfer.txHash` and the bridge
address, and point them to support.

### `POST /agent/polymarket/redeem` — claim winnings from one market

After a market resolves, burns the caller's winning outcome tokens and
pays out into the deposit wallet. Gas-free (Polymarket relayer).

**Payouts arrive in whichever collateral the market settles in** —
some markets pay **pUSD** (already tradeable / withdrawable), others
pay **USDC.e** (needs to be wrapped before trading or withdrawing).
The backend resolves the right collateral per market automatically;
the agent finds out which one it was by re-reading
`GET /deposit-wallet` after the redeem and comparing balances.

Cash-out flow:

1. `/redeem` (or `/redeem/all`) → payout in the deposit wallet
2. **If `usdce.depositWallet > 0`** after the redeem → `/wrap-collateral`
   to convert it to pUSD (skip if everything paid in pUSD)
3. `/deposit-wallet/withdraw-and-bridge` → final destination

`/withdraw-and-bridge` operates on pUSD only, so any USDC.e portion is
stranded until wrapped.

| Field | Notes |
|---|---|
| `conditionId` ✓ | Market condition id (0x… bytes32). |
| `negRisk` | `true` for neg-risk (multi-outcome) markets — uses `NegRiskAdapter.redeemPositions`. Default `false` (standard market via `ConditionalTokens.redeemPositions`). |
| `amounts` | Neg-risk only — per-outcome amounts (base units, 6dp). Optional. |

Returns `{ conditionId, negRisk, txHash }`. Only works after the
market has resolved.

**`"v2"` markets** are claimed through Polymarket's new Router; `negRisk`
and `amounts` are ignored (the exact held balance is redeemed). They pay
**pUSD**, and the answer adds `version: "v2"` and `payout` (pUSD, base
units, 6dp). Refused before anything is sent, with 400 and a `code`:
`NOT_RESOLVED` (the market hasn't resolved yet), `NOTHING_TO_REDEEM` (no
position held, or it resolved against the outcome held: it pays nothing).

### `POST /agent/polymarket/redeem/all` — claim all winnings in one batch

`"v2"` markets are included (pUSD; each entry in `redeemed` adds
`version: "v2"` and `payout`). Those it couldn't claim are listed in
`skipped` with a `reason`: `not_resolved` or `lost`.

Auto-discovers every redeemable position for the caller (via the
data-api filter), dedupes by market, and redeems them in one gas-free
relayer tx. **Payouts arrive in a mix of pUSD and USDC.e** depending
on each market's collateral. Re-read `GET /deposit-wallet` after the
batch — if `usdce.depositWallet > 0`, run `/wrap-collateral` before
attempting to withdraw.

Body: `{}`. Returns `{ count, redeemed: [...], txHash }`.

For "claim everything" intents this is one call instead of N. Confirm
the count with the user first — show how many markets will be
redeemed (you can preview via
`GET /me/positions?redeemable=true` before calling).

---

## Trading endpoints

All require `x-api-key: open_…`. Signing is EIP-712 server-side.

### Place

- **`POST /order`** — limit (GTC default; GTD requires `expiration`).
  ```json
  { "tokenID": "...", "price": 0.42, "size": 10, "side": "BUY",
    "orderType": "GTC", "tickSize": "0.01", "negRisk": false,
    "postOnly": false, "expiration": 1735689600 }
  ```
- **`POST /order/market`** — FOK (default, all-or-nothing) or FAK.
  BUY: `amount` = USDC to spend. SELL: `amount` = shares.
  ```json
  { "tokenID": "...", "amount": 10, "side": "BUY",
    "price": 0.42, "orderType": "FOK", "tickSize": "0.01", "negRisk": false }
  ```
- **`POST /orders`** body `{orders: [...], postOnly?}` — batch limit
  orders (ladder quoting).

### Read / cancel

- **`GET /order/:orderId`** — single order.
- **`GET /orders`** (`?id&market&asset_id`) — caller's open orders.
- **`GET /order/:orderId/scoring`** — is the order scoring for rewards?
- **`DELETE /order/:orderId`** — cancel single.
- **`DELETE /orders`** body `{orderHashes}` — batch cancel.
- **`DELETE /orders/all`** — nuke every open order.
- **`DELETE /orders/market`** body `{market, asset_id}` — cancel by market/asset.

### Builder attribution (optional)

If `POLYMARKET_BUILDER_CODE` is set server-side, orders are auto-tagged.
Route: `GET /builder/trades`
(`?taker&maker&market&asset_id&next_cursor`).

---

## Parameter rules

- **`tokenID`** — outcome asset ID (NOT market/condition ID). Read from
  market's `tokens` array (one per YES/NO).
- **`price`** — probability `0.0..1.0`. `0.42` = 42¢ — never `42` or `"42%"`.
- **`size`** (limit) — conditional token units; USDC spend ≈ `size * price`.
- **`amount`** (market) — BUY = USDC to spend, SELL = shares.
- **`tickSize`** — default `0.01`; some markets need `0.001` / `0.0001`.
  Wrong tick → 400. Read from market's `min_tick_size`.
- **`negRisk: true`** for multi-outcome markets (check `neg_risk` in
  metadata).
- **Min notional ~$1 USDC**. `price=0.05, size=10` = $0.50 → rejected.

YES and NO are separate tokens; buying YES at `0.23` ≈ selling NO at `0.77`.

---

## Research → trade workflow

1. `/public-search?q=<topic>` — find events.
2. `/events/:eventId` — pick a market.
3. Take the outcome's id: `positionIds` on a `"v2"` market,
   `clobTokenIds` on a `"v1"` one (see *Market type*).
4. `/orderbook/:tokenId` — liquidity + spread.
5. `/price/mid/:tokenId` — reference price.
6. Note `orderPriceMinTickSize` and `negRisk` from market metadata.
7. `/deposit-wallet` — confirm pUSD on the deposit wallet.
8. `/order` (or `/order/market`) — place.

---

## Don't

- Don't ask the user for keys or seed phrase — signing is server-side.
- Don't tell the user to send pUSD to their EOA — it's the **deposit
  wallet**.
- Don't query `/user/:address/*` with the EOA — positions live under the
  deposit wallet.
- Don't confuse market ID (per event) with token ID (per outcome).
- Don't assume `negRisk: false` for markets with multiple candidates —
  check metadata.
- Don't web-fetch leaderboard data — use `GET /leaderboard`.

---

## MCP

Single dispatch tool: `polymarket` with an `action` enum
(`get_events`, `get_markets`, `search`, `get_orderbooks`, `get_prices`,
`get_user_positions`, `get_user_closed_positions`, `get_user_activity`,
`get_user_trades`, `get_user_portfolio`, `get_user_pnl`,
`get_market_stats`, `get_leaderboard`, `get_deposit_wallet`,
`wrap_collateral`, `withdraw_and_bridge`, `withdraw_status`, `redeem`, `redeem_all`,
`place_order`, `place_market_order`, `place_orders`, `cancel`, …). Pass only the
params each action documents. For "my data" reads the `/me/*` REST
aliases save a deposit-wallet lookup — fetched via the same dispatch
tool with the caller's address resolved server-side.
