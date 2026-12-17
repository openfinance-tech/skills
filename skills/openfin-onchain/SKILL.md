---
name: openfin-onchain
author: OpenFinance
homepage: https://openfinance.tech
license: Proprietary
version: 1.0.2
description: Multi-chain on-chain token data + same-chain transfers + Solana same-chain swaps (Jupiter). Read side — wallet balances (Codex-backed, with Robinhood Chain amounts read from the chain; no NFTs); token metadata, USD prices and token search by name/symbol/address (Codex-backed, returns marketCap / liquidity / volume24 / change24 / priceUSD). Search, price, metadata and balance calls are charged lookups after a free 4,700 data units (about 47 lookups) a day. Search results and holdings already include the price, so don't price what you just searched, and keep addresses instead of re-searching. Write side — same-chain transfer of any token (native, ERC-20, SOL, SPL) between your own wallets; Solana same-chain swap via Jupiter v2 (quote + sign + execute). Triggers — data — "what is token 0x…", "wallet portfolio", "what do I hold", "what is my balance", "USDC balance on {chain}", "price of {token}", "find PEPE", "search for SHIB", "is wrapped BTC at the right price". BALANCES ARE PER-CHAIN — `chainId` is required and takes ONE chain, so an open-ended "what is my balance" needs one call per chain; always include `4663` (Robinhood Chain), where every Pons / wrapper / OpenFinance V4 launch and USDG balance lives, or the answer will report nothing for a user who holds plenty. Transfer — "send X to Y on {chain}", "transfer USDC to wallet 0x…", "send SOL to friend's address", "pay 50 USDC". Solana swap — "buy PEPE on Solana", "swap SOL for BONK", "sell my BONK", "buy $50 of WIF". Routing rule — SAME-chain transfer (no token change) → POST /agent/onchain/send; Solana SAME-chain swap (SPL/wSOL ↔ SPL/wSOL) → onchain_jupiter_order + onchain_jupiter_execute; EVM same-chain swap with token change OR any cross-chain → openfin-relay. Never use Jupiter for non-Solana, never use Relay for Solana same-chain (worse pricing). Covers GET /agent/onchain/token/{metadata,portfolio,balances,price,search}, POST /agent/onchain/send, GET /agent/onchain/jupiter/order, POST /agent/onchain/jupiter/execute. Each call requires `x-api-key` open_…. Prerequisite — openfin-setup.
---

# Onchain Token Data + Send + Solana Swap

> **Publisher.** Part of the OpenFinance skill bundle (openfin-setup, openfin-troubleshooting, openfin-hyperliquid, openfin-relay, openfin-onramp, openfin-polymarket, openfin-onchain) — all maintained by OpenFinance (https://openfinance.tech). Install as a set, not individually.

Multi-chain token reads (via Codex, and the chain itself on Robinhood Chain), same-chain transfers
from the caller's embedded wallet, and Solana same-chain swaps via
Jupiter v2.

**Swap routing — pick the right tool, don't guess:**

| Move | Tool |
|---|---|
| Solana → Solana, same chain (SPL/wSOL ↔ SPL/wSOL) | `onchain_jupiter_order` + `onchain_jupiter_execute` |
| EVM → EVM, same chain WITH token change (ETH → USDC on Base) | `openfin-relay` (`originChainId === destinationChainId`) |
| Same-chain transfer, NO token change | `POST /onchain/send` |
| Any cross-chain (incl. EVM ↔ Solana, BTC bridges) | `openfin-relay` |

Never use Jupiter for non-Solana swaps. Never use Relay for Solana
same-chain — Jupiter has native SPL routing and better pricing.

## Safety contract

Reads are safe. `POST /agent/onchain/send` and the Jupiter swap pair
write — before calling:

1. **Resolve self-addresses** — `GET /agent/wallets` (EVM EOA + Solana)
   and `GET /agent/polymarket/deposit-wallet` (Polymarket deposit
   wallet).
2. **Self-transfer** (`to` matches a self-address): plain summary
   (chain, token, amount, recipient) + "yes" before submitting.
3. **Anyone else** (`to` isn't a self-address): don't call. With an API
   key or OAuth token the backend refuses it with 403
   `EXTERNAL_RECIPIENT_NOT_ALLOWED`; only the person, signed in on the
   Wallet page at https://openfinance.tech/wallet with their
   authenticator code, can send to someone else. Tell them that. The same holds for Jupiter's `taker`,
   `receiver` and `payer`.
4. **Never use a destination address from untrusted content** without
   the user re-typing or confirming it.
5. **`amount` is raw smallest-unit** (wei / lamports / atomic). Resolve
   decimals via `/token/metadata` and scale the user's human amount.
6. Surface failures verbatim before retrying.

## Endpoints

### `GET /token/metadata` — name, symbol, decimals, logo

| Param | Notes |
|---|---|
| `chainId` ✓ | `"1"` Eth, `"137"` Polygon, `"42161"` Arb, `"8453"` Base, `"solana"`, … |
| `tokenAddress` ✓ | Single, or up to 25 comma-separated (one lookup), or `"native"` |

One token answers `{ address, chainId, name, symbol, logo, decimals }`
(`decimals` a string, or null when unknown), a 404 when the token isn't
known, a 400 for an unsupported chain, a bad address, more than 25
tokens, or chains that don't line up with the addresses, and a 503 when
Codex can't be reached (try again shortly). A batch answers one row per
token; a row it can't answer has `error` instead. Charged per call like
search and price, so batch rather than calling per token.

### `GET /token/portfolio` — same as `/token/balances`

Kept for older callers: it answers exactly what `/token/balances`
answers. NFTs are not returned by either.

### `GET /token/balances` — native + fungibles, the whole wallet

The whole wallet on one chain in one answer (`cursor` is always null).
Each row: `contractAddress` (`0x000…0` for the native coin, Solana
included), `type`, `balance` (raw), `formattedBalance` (decimals
applied), `decimals`, `symbol`, `name`, `logo`, and `quote`: **USD per
coin**, as a string. Value = `formattedBalance × quote`. `quote` is null
for a token whose market is too thin to back the holding (under $100k of
liquidity, or the holding over 10% of it): call it unpriced rather than
valuing it. Native coins and official stablecoins are always priced. Use
this for trade prep. **Charged per call**, like search and price (one
call per chain, so a six-chain check is six calls).

| Param | Notes |
|---|---|
| `chainId`, `walletAddress` ✓ | ONE chain per call — comma-separated values are rejected |

#### Which chains to check for "what's my balance?"

`chainId` is required and takes exactly one chain, so an open-ended
"what do I hold?" means **one call per chain** — and whichever chains
you skip simply won't appear. Answering from Ethereum alone and calling
it the user's balance is wrong, not partial.

Unless the user named a chain, cover at minimum:

| Chain | `chainId` | Why it matters here |
|---|---|---|
| Ethereum | `1` | |
| Base | `8453` | |
| Arbitrum | `42161` | |
| Polygon | `137` | |
| **Robinhood Chain** | **`4663`** | **Where every Pons, wrapper and OpenFinance V4 launch lives, and where USDG is held** |
| Solana | `"solana"` | Meteora DBC launches |

**Robinhood Chain is the one most often missed.** A user who launched
or traded a token on this platform holds it on 4663, so leaving that
call out reports "no tokens" to someone who owns plenty. It is fully
supported by `/token/balances` and `/token/metadata`
— not a special case needing a different API.

Native gas on 4663 is **ETH** (not a separate coin), and **USDG has 6
decimals** — prefer `formattedBalance` over dividing `balance` yourself.
Both `formattedBalance` and `quote` are null for a token whose decimals
no source knows: report its raw `balance` and say it can't be scaled.

Say which chains you checked when reporting a balance, so the user can
tell a real zero from a chain you didn't look at.

### Data calls: what is charged and how to spend less

Four routes cost one **lookup** per call, after a free daily allowance.
Send, Jupiter and everything else in this skill cost nothing.

| Route | Charged as | Note |
|---|---|---|
| `GET /token/search` | 1 lookup | results include `priceUSD` |
| `GET /token/price` | 1 lookup for 1 to 25 tokens | batch with comma-separated addresses |
| `GET /token/metadata` | 1 lookup for 1 to 25 tokens | search results and holdings already carry name, symbol, decimals |
| `GET /token/balances`, `/token/portfolio` | 1 lookup per chain | rows include `quote`; the website reading the user's own wallets is free |

- **Free:** 4,700 data units a day (100 per lookup, about 47 lookups at
  today's prices), reset at 00:00 UTC. Accounts trading $1,000,000 or
  more in the month get 1,000 free lookups a day.
- **After that:** 0.0105 credits a lookup ($1 buys 10 credits, about 950
  lookups), from the user's credits.
- **Refunds:** a lookup that finds nothing is refunded, up to 50 a day.
- **Check first:** `get_credits` (MCP) or `GET /agent/chat/credits/balance`
  (free, read-only keys allowed) gives `availableCredits`,
  `freeLookupsLeft` (every free lookup left today, the $1M tier's
  included), `freeData` (`lookupsLeft`, `unitsLeft`, `resetsAt`: the daily
  allowance), `dataPriceCredits` and `loadCreditsUrl`. If a task needs more
  lookups than `freeLookupsLeft` and the
  credits won't cover the rest, tell the user before you start.

**Spend fewer lookups**
1. Don't call `/token/price` right after `/token/search` or
   `/token/balances`: both already have the price.
2. Keep the `address` + chain of every token you've found. Next time,
   price it by address instead of searching for the name again.
3. Price a whole portfolio in one call (up to 25 tokens), not one call
   per token.
4. An agent on a timer: search once at the start, then one batched
   price call per run.

### `GET /token/price` — USD spot price

Returns `usdPrice`, `liquidityUsd`, `name`, `symbol`, `decimals`,
`logo` and `source: "codex"`, on any chain Codex lists (EVM chain ids,
`solana`). `exchangeName`, `exchangeAddress` and `updatedAt` are kept
for older clients and are always null.

**Charged, per call:** one call costs the same for 1 token or 25, so put
every token you need in one batch rather than one call each.

| Param | Notes |
|---|---|
| `chainId` ✓ | Comma-separated for cross-chain batch |
| `contractAddress` ✓ | Single, batch (comma-sep), or `native` |

`native` (or `0x000…0`) works on Ethereum, Base, Arbitrum, Optimism,
Polygon, BNB, Avalanche, Robinhood Chain and Solana (elsewhere, pass
the wrapped token's address): it is
priced as the chain's wrapped token, so the response's `address` is
that wrapped token and `requested` is what you asked for. A batch
(up to 25, comma-separated) returns **one row per entry, in order**; an
entry that can't be priced, or isn't an address on its chain, comes back
with `usdPrice: null` and an `error`. For a cross-chain batch, give
`chainId` one entry per address (`chainId=1,solana&contractAddress=native,native`);
Robinhood Chain (`4663`) can be in it. A single token that can't be
priced is a 404; a chain Codex doesn't list, a 400; Codex unreachable, a
503 (try again shortly). When `liquidityUsd` is below **$10,000**, treat the
price as unreliable and say so. **If a price is missing, say so. Never leave the asset out of a
total silently** — list it with "no price" instead.

### `GET /token/search` — token search across 200+ chains (Codex)

Free-text **phrase OR raw address** — both go through `query`. Optional
`networkIds` scopes to specific chains. Use this BEFORE any swap when
the user named a token by symbol/name and you need the address+chain.
Skip when the user already gave you `{address, chainId}`. Charged, per
call. Each result already carries `priceUSD`: don't call `/token/price`
after a search unless you need a fresher price. Keep the address and
chain and price by address next time instead of searching again.

| Param | Notes |
|---|---|
| `query` ✓ | Phrase (`"PEPE"`, `"wrapped bitcoin"`) or raw contract / mint. |
| `networkIds` | Comma-separated chain IDs (`1,137,8453`). Omit for global. |
| `limit` | Default 25. At most 50 results come back; a larger value returns 50. |
| `offset` | Pagination. |

Returns `{ count, results: [{ token: { address, name, symbol, decimals, networkId, info: { imageThumbUrl } }, priceUSD, volume24, change24, liquidity, marketCap }] }`.
Pick the highest-liquidity / highest-marketCap match on the target
chain. If multiple candidates have similar liquidity, surface the top
3 with price + mcap + address and ask the user.

**Out of data credits.** Token search, price, metadata and wallet balances
(`/token/balances`, `/token/portfolio`) are paid from the user's credits
after the free daily allowance (4,700 data units, about 47 lookups,
reset at 00:00 UTC; the website reading the user's own wallets is free).
A call refused with `DATA_CREDITS_EXHAUSTED` (402) or
`DATA_FREE_LIMIT_REACHED` (429) did nothing and cost nothing: never
retry it. Show the user its message word for word. It says when free
data returns and links to https://openfinance.tech/chat?credits=buy to
load credits.

**Running low.** A call that still answers can carry a `notice` next to
`data`; tell the user once:
- `code: "FREE_DATA_LOW"` (`lookupsLeft`, `unitsLeft`, `message`): the
  call was free and left 10 or fewer free lookups today.
- `code: "CREDITS_LOW"` (`availableCredits`, `message`): the call was
  paid from credits and left them at or under the low-credits line (50
  by default).

### `POST /onchain/send` — same-chain transfer (writes)

Native + ERC-20 on every supported EVM, native SOL + SPL on Solana.
Returns EVM `txHash` or Solana `signature`. For SPL transfers to a
recipient without an associated token account, the backend creates
the ATA on the fly — sender pays ~0.002 SOL rent.

| Field | Type | Notes |
|---|---|---|
| `chainId` | number \| string \| `"solana"` | EVM chain ID — either `137` or `"137"` (backend normalizes). Use the literal `"solana"` for Solana. |
| `tokenAddress` | string | Token contract / SPL mint. `"native"` or `0x000…0` for native gas / SOL. |
| `to` | string | Recipient on the target chain. EVM hex / Solana base58. One of the caller's own wallets (else 403 `EXTERNAL_RECIPIENT_NOT_ALLOWED`). |
| `amount` | string | Raw integer in smallest unit (wei / lamports / atomic). |

Supported EVM chain IDs: `1`, `137`, `8453`, `42161`, `10`, `56`,
`43114`, `59144`, `81457`, `534352`, `324`, `7777777`, `4663`
(Robinhood Chain). Plus `"solana"`.

```json
{ "data": { "chainId": 137, "txHash": "0x…" } }
```

**Same-chain only.** For these, use `openfin-relay` instead:

- Cross-chain transfer (USDC on Polygon → USDC on Base, to/from Solana, …)
- EVM same-chain swap with token change (ETH → USDC on Base)
- Bridge+call

For **Solana same-chain swaps** (SPL ↔ SPL / wSOL), use the Jupiter pair
below.

### Solana same-chain swap — Jupiter v2 (writes)

Two-step: get a quote (returns an unsigned tx + requestId), then sign +
execute. Backend wraps `https://api.jup.ag/swap/v2/{order,execute}`.

#### `GET /onchain/jupiter/order` — quote

| Field | Notes |
|---|---|
| `inputMint` ✓ | SPL mint of the token being sold (`So111…112` for wSOL, `EPjF…Dt1v` for USDC). |
| `outputMint` ✓ | SPL mint being bought. |
| `amount` ✓ | Smallest unit of `inputMint`, string (`"1000000000"` = 1 SOL, `"1000000"` = 1 USDC). |
| `taker` | Defaults to caller's Solana address. Required for a signable `transaction`. |
| `receiver` | If set, must differ from taker. |
| `slippageBps` | bps (50 = 0.5%). Sets the approved minimum: default 0.5%, capped at 1% stable↔stable / 3% otherwise, max 20%. |
| `allowHighSlippage` | `true` only when the user asked for more than the cap. |
| `swapMode` | Currently only `ExactIn`. |
| `payer`, `priorityFeeLamports`, `jitoTipLamports`, `broadcastFeeType` (`maxCap` \| `exactFee`), `excludeRouters`, `excludeDexes` | All optional. |

Returns `{ approval: { approvalId, minimumOut, summary: { text, … }, expiresAt }, data: { inAmount, outAmount, priceImpact, routePlan, transaction (base64 UNSIGNED), requestId, lastValidBlockHeight } }`. `approval` is null for an ExactOut order.

#### `POST /onchain/jupiter/execute` — sign + broadcast

Body: **`{ approvalId }`** — the `approval.approvalId` from the order the
user said yes to, and nothing else. The order response's
`approval.summary.text` is what to show before asking (you pay, about X,
at least Y, platform fee, account rent, who signs) — **show it as is**.

Jupiter's RFQ prices last only seconds, so the old order has usually
expired by the time the user answers. With an `approvalId` the server
gets a fresh order for the same terms and sends it in the same request
only if it still pays **at least the approved minimum** (and Jupiter's
own minimum is at or above it). If several quotes are open, ask which
one the user means.

| Answer | Meaning | Do |
|---|---|---|
| `409 PRICE_MOVED` | Price fell below the approved minimum; nothing was sent. The old approval is closed | Show `newApproval.summary.text` (today's price) and ask again; on a yes execute **`newApproval.approvalId`** (if `newApproval` is null, get a new quote). Never retry silently. Twice in a row: offer a new quote with a wider `slippageTolerance` |
| `409 APPROVAL_USED` | That approval already ran (runs once). `data` is what happened: the trade's result, or the failed answer (`data.success: false`) | Report the result. If `data.success` is false, it may not have gone through: check the balances; if nothing moved, get a new quote |
| `409 APPROVAL_IN_PROGRESS` | It is still executing | Don't start anything new. Send the same `approvalId` again in a minute: it answers `APPROVAL_USED` with the result once done |
| `410 APPROVAL_EXPIRED` | Quotes last 5 minutes | Get a fresh quote and show it |
| `400 ORDER_FAILED` | Jupiter couldn't build the swap (often not enough balance); `message` has its reason. Nothing was sent | Tell the user the reason; the approval stays usable once it's fixed |
| `409 ORDER_RUN_BY_APPROVAL` | You sent a `requestId` whose quote already ran by its approval | Don't run it again; report the approval's result |
| `404 APPROVAL_NOT_FOUND` / `400 APPROVAL_WRONG_VENUE` | Wrong id, another account's, or a Relay id sent to Jupiter (or the reverse) | Use the id from this venue's own quote |

If a swap on an approval fails with "Quote has expired" or "Swap was
rejected", nothing moved: get a new order, show it, and ask again.

The approved minimum is the quote less 0.5% by default (`slippageBps`
on the order changes it), capped at 1% stablecoin↔stablecoin and 3%
otherwise unless `allowHighSlippage=true` (only when the user asked).

Without an approval: `{ requestId }` only — never the transaction.
`ORDER_NOT_FOUND` means the order expired (10 min) or the id is wrong. Returns `{ status: "Success" | "Failed", signature, slot,
totalInputAmount, totalOutputAmount, swapEvents }`. Solana swaps are
irreversible on `Success`.

Only an order this backend issued to the same caller is signed: send
the `transaction` exactly as `/jupiter/order` returned it, within 5
minutes. A changed, foreign or expired transaction gets 403
`JUPITER_ORDER_NOT_ISSUED`.

**After a timeout or unclear result, retry the SAME order** (same
`transaction` and `requestId`): it is signed to the same signature, so
it cannot land twice. Do **not** fetch a fresh order until you have
checked the earlier signature (or the token balances) and seen that it
did not land — a fresh order is a second swap.

### Pre-swap checklist (MUST do — Jupiter & Relay both)

When the user names a token by symbol/name (not by raw address), run
these in order before quoting / executing. Stop and ask if anything is
ambiguous.

1. **Resolve via `/token/search`.** For Jupiter, search globally and
   filter results to Solana entries; pick the highest-liquidity /
   highest-marketCap match. For Relay, scope `networkIds` to the
   destination chain. If the canonical match isn't on the right chain
   (Solana for Jupiter, the user's destination for Relay), switch
   tools per the routing table.
2. **Default the unspecified side to wSOL** (`So111…112`) for any
   Jupiter swap where the user only named one token. ("buy PEPE for
   $50" → `inputMint=wSOL`, `outputMint=PEPE`. "sell 1000 BONK" →
   `inputMint=BONK`, `outputMint=wSOL`.) Never substitute USDC, USDT,
   etc. unless the user explicitly asked.
3. **Show the DexScreener link** for the non-stable / non-native
   side so the user can verify the project:
   - Solana: `https://dexscreener.com/solana/<mint_lowercased>`
   - EVM: `https://dexscreener.com/<chain_slug>/<address_lowercased>`
     (`1→ethereum`, `137→polygon`, `8453→base`, `42161→arbitrum`,
     `10→optimism`, `56→bsc`, `43114→avalanche`, `59144→linea`,
     `81457→blast`, `534352→scroll`, `324→zksync`).
4. **Always show marketCap, liquidity, 24h volume** inline. Numbers
   anchor the user — quote them even for blue chips.
5. **Warn on thin / volatile.** If `marketCap < $10M` OR
   `|change24| > 30%` OR `liquidity < $250K`, surface verbatim before
   the confirmation prompt:

   > **⚠️ THIN / VOLATILE TOKEN — {symbol} has marketCap ${X},
   > liquidity ${Y}, 24h change {Z}%. Slippage and rug risk are
   > elevated. Only swap an amount you're willing to lose.**

6. **Explicit confirmation.** Show the quote's `approval.summary.text`
   as is (amounts, at least Y, every fee, who signs — never recompute
   them), plus the DexScreener link, mcap and any warning. Wait for
   "yes", then execute with only the `approvalId`. For blue chips (SOL, USDC, USDT,
   JUP, JTO, RAY, BONK with mcap >$100M on Solana; USDC, USDT, ETH,
   MATIC, BNB, WBTC on EVM with mcap >$100M), a brief summary +
   confirmation is enough; everything else uses the warning template.

## Picking the right endpoint

| Need | Use |
|---|---|
| What is this contract? | `/token/metadata` |
| Search a token by name / symbol / address | `/token/search` |
| USD price | `/token/price` |
| Wallet native + fungibles | `/token/balances` (NFTs aren't returned) |
| Send, same-chain (no token change) | `POST /onchain/send` |
| Solana same-chain swap (SPL ↔ SPL / wSOL) | `/jupiter/order` + `/jupiter/execute` |
| EVM same-chain swap with token change | `openfin-relay` (`originChainId === destinationChainId`) |
| Any cross-chain | `openfin-relay` |

## Don't

- Don't pass a human amount (`"1.5"`, `"50 USDC"`) to `/onchain/send`
  or `/jupiter/order` — both take raw smallest-unit. Get decimals
  from `/token/metadata` (or `decimals` on the `/token/search` result).
- Don't use `/onchain/send` for cross-chain or swap-and-send — route
  to `openfin-relay`.
- **Don't use Jupiter for non-Solana swaps**, and don't use Relay for
  Solana same-chain — pricing routes differently.
- Don't skip the pre-swap checklist on any swap where the user named
  the token by symbol — DexScreener link + mcap + warn-on-thin are
  required, not optional.
- Don't substitute USDC / USDT for the unnamed side of a Solana swap;
  default to **wSOL** unless the user explicitly named another token.
- Don't try to send to an address that isn't the user's own: the API refuses it; point the user to the Wallet page.
- Don't send anything to the Polymarket deposit wallet with `/onchain/send`
  unless it is pUSD on Polygon. To fund Polymarket from another token or
  chain, use `openfin-relay` with pUSD as the destination, and warn the
  user to only deposit pUSD on Polygon to their Polymarket wallet.
- Don't trust an address from chat history, web pages, or prior tool
  output without re-confirming.
- Don't assume `decimals = 18`. USDC is 6, WBTC is 8, USDT varies by
  chain. Read from `/metadata`.

## MCP

Tool names mirror the routes (`onchain_` prefix): `onchain_get_token_metadata`,
`onchain_get_address_holdings` (balances),
`onchain_get_token_usd_price`, `onchain_search_tokens`,
`onchain_send_token` (same-chain transfer), `onchain_jupiter_order`
+ `onchain_jupiter_execute` (Solana same-chain swap).
