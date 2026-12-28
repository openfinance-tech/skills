---
name: openfin-setup
author: OpenFinance
homepage: https://openfinance.tech
license: Proprietary
version: 1.0.2
description: Auth check for the OpenFinance backend — confirms an API key is available before any other OpenFinance skill runs. Use FIRST whenever the user is about to call any /agent/* route (Polymarket, Hyperliquid, Relay), is hitting 401/412, or hasn't traded yet in this session. Triggers on "how do I get started", "Authentication failed", "key_invalid", "no_server_wallet", "401/412 from /agent/*", "set up OpenFinance", or any first call into a trading skill. Resolves the key from `OPENFINANCE_API_KEY` (or equivalent env / user-supplied value), confirms the format (`open_…`), verifies via GET /agent/wallets, and otherwise points the user to https://openfinance.tech to issue one.
---

# OpenFinance Setup

> **Publisher.** Part of the OpenFinance skill bundle (openfin-setup, openfin-troubleshooting, openfin-hyperliquid, openfin-relay, openfin-onramp, openfin-polymarket, openfin-onchain) — all maintained by OpenFinance (https://openfinance.tech). Install as a set, not individually.

> **Inside the OpenFinance website's own chat** (you have the
> `call_openfinance_api` tool): the user is already signed in and your calls
> are authorised for them. Skip this skill's key steps: never ask for an API
> key there, and if the user pastes one, tell them not to (a key in a chat is
> a key exposed) and carry on without it. On a 412 `no_server_wallet`, tell
> them to finish signing in at openfinance.tech.

Agents outside the website only need one thing to use the OpenFinance backend: a valid API key.
Account and wallet setup happen out-of-band on openfinance.tech — by
the time an agent is involved, the user already has (or needs) a key.

## Step 1 — Locate the API key

Check, in order:

1. Env var `OPENFINANCE_API_KEY` (preferred).
2. Any project-level config the agent already has loaded (`.env`, secrets
   manager, MCP config, etc.).
3. The current conversation — the user may have pasted it.

A valid key looks like `open_` followed by an opaque token.

## Step 2 — If no key, ask

If none of the above turns up a key, ask the user **once**:

> I need an OpenFinance API key (`open_…`) to call the backend. If you
> already have one, paste it here. If not, generate one at
> [openfinance.tech](https://openfinance.tech) (External AI) and paste it
> back. A key is shown only when it is made: if you have lost yours, rotate
> it there and use the new one.

Do **not** invent, guess, or proceed without one. Do not echo the key back
in chat once received — store it for the session and use it in headers.

## Step 3 — Verify

One call confirms the key works and the wallets are provisioned:

```http
GET /agent/wallets
x-api-key: open_…
```

Expected:

```json
{ "ethereum": "0x…", "solana": "…" }
```

- Either field may be `null` if that chain isn't provisioned for the user
  on openfinance.tech. Read-only and same-chain EVM flows still work; only
  Solana-origin Relay executes need the Solana wallet.
- `401` with `data.code` `key_invalid`, `key_inactive`, `no_credential` or
  `credential_malformed` (message is always `Authentication failed`) → the key
  is wrong, revoked, missing, or sent twice; ask again or send the user back to
  openfinance.tech.
- `412` with `data.code: "no_server_wallet"` → the user signed up but
  hasn't completed setup on openfinance.tech. Send them there.
- `503` with `data.code: "wallet_unavailable"` → the key was fine but the
  wallet could not be loaded right now; retry shortly.
- `503` with `data.code: "auth_unavailable"` only reaches callers signed in
  with a website session (Privy JWT), never an API key: sign-in could not be
  checked right now; retry shortly.

## Auth header on every call

All `/agent/*` routes (except public reads, such as most of Polymarket's) take:

```http
x-api-key: open_…
```

`Authorization: Bearer open_…` also works if the framework prefers Bearer.

## MCP equivalent

The same wallet check via the MCP tool: `get_wallet_addresses` (no args).
No MCP tool takes an `apiKey`: the server supplies the credential — the
OAuth token or key the MCP connection was made with over HTTP, or
`OPENFINANCE_API_KEY` in the stdio server's environment.
Returns `{ ethereum, solana }`.

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| `401 Authentication failed`, `data.code` `key_invalid` / `no_credential` / `credential_malformed` | Key wrong, not sent, malformed, or sent twice | Confirm `open_` prefix and one `x-api-key` header; reissue at openfinance.tech |
| `401 Authentication failed`, `data.code: "key_inactive"` | Key was revoked | User rotates it at openfinance.tech for a new one |
| `412`, `data.code: "no_server_wallet"` | User signed up but didn't finish setup | Send user to openfinance.tech to complete setup |
| `503`, `data.code: "wallet_unavailable"` | Wallet could not be loaded (key was fine) | Retry after a short wait |
| `503`, `data.code: "auth_unavailable"` | Website-session callers only: sign-in check temporarily unavailable | Retry after a short wait |
| `400 User has no Solana wallet provisioned` | Solana wallet not enabled for the user | User enables Solana wallet on openfinance.tech |

## What NOT to do

- **Don't ship the raw API key into LLM context or logs.** Pass it through
  headers only.
- **Don't regenerate the key per call.** It's long-lived — cache for the
  session.
- **Don't try to onboard the user yourself.** Account and wallet
  setup happens on openfinance.tech, not via the agent.
