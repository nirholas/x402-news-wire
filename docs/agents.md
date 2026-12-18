# For AI agents — x402-news-wire

`x402-news-wire` turns "what is being reported about this right now?" into a
single paid HTTP call. No developer account, no API key rotation, no monitoring
seat — an agent pays $0.003 for a full query or $0.002 for a delta pulse and
gets the articles back in the same response.

## 1. Discover

Two machine-readable descriptions, both free to fetch:

| Where | What it is |
|-------|-----------|
| `GET /.well-known/x402` | The x402 discovery manifest: every resource, its price, its output schema, and both accepted payment rails. |
| [`skill.md`](https://github.com/nirholas/x402-news-wire/blob/main/skill.md) | The agent-facing skill file: prose an LLM can read directly to learn the endpoints, parameters, and payment flow. |
| [`openapi.json`](https://github.com/nirholas/x402-news-wire/blob/main/openapi.json) | OpenAPI 3.1, including the 402 `PaymentRequirements` schema. |

```bash
curl -s http://localhost:4022/.well-known/x402 | jq '.resources[] | {resource, price, networks}'
```

```json
{
  "resource": "GET /query",
  "price": "$0.003",
  "networks": ["eip155:84532", "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1"]
}
```

## 2. Pay — on either rail

**Pay in USDC on Base or Solana; your client picks the rail.** This service
speaks **x402 v2**. An unpaid request returns 402 with the `PaymentRequired`
object, base64-encoded in the `PAYMENT-REQUIRED` header and repeated as the JSON
body. Its `accepts` array has one entry per rail, with CAIP-2 network ids:

```jsonc
{
  "x402Version": 2,
  "resource": { "url": "${BASE}/query", "mimeType": "application/json", "serviceName": "x402-news-wire" },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:84532",          // Base Sepolia; "eip155:8453" on mainnet
      "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",   // USDC
      "payTo": "0x40252CFDF8B20Ed757D61ff157719F33Ec332402",
      "amount": "3000",                    // 6 decimals
      "maxTimeoutSeconds": 120,
      "extra": { "name": "USDC", "version": "2" }   // EIP-712 domain
    },
    {
      "scheme": "exact",
      "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1",  // Devnet; "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp" on mainnet
      "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",  // USDC mint
      "payTo": "WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW",
      "amount": "3000",
      "maxTimeoutSeconds": 120,
      "extra": { "feePayer": "<the facilitator's fee payer>" }  // pays the SOL fee
    }
  ],
  "extensions": { "bazaar": { "info": { "input": { … }, "output": { … } }, "schema": { … } } }
}
```

The `bazaar` extension carries the route schema: `info.input` is the method,
query params and/or JSON body fields the route expects, `info.output` an example
of the paid 200 body, and `schema` the JSON Schema of both. Both are generated from `openapi.json`, so the
challenge you get at runtime and the published spec never disagree. An agent that
hits a 402 cold has everything it needs to construct a valid call without reading
any documentation.

**Protocol version.** v1 clients (`x402-fetch`, `x402-axios` 1.x) send an
`PAYMENT-SIGNATURE` header; this server answers that with a 402 asking for
`PAYMENT-SIGNATURE`. Use a v2 client such as `@x402/fetch`.

**EVM path.** Sign an EIP-3009 `transferWithAuthorization`. Entirely
client-side; no gas from the payer. `@x402/fetch` does it for you:

```ts
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { privateKeyToAccount } from "viem/accounts";

const client = new x402Client().register("eip155:*", new ExactEvmScheme(privateKeyToAccount(KEY)));
const payFetch = wrapFetchWithPayment(fetch, client);
const artifact = await (await payFetch("${BASE}/query?q=semiconductor%20export%20controls&timespan=3d&maxRecords=25")).json();
```

**Solana path.** Register `ExactSvmScheme` from `@x402/svm/exact/client` for
`"solana:*"` on the same client. It builds an SPL `transferChecked` to `payTo`
for `amount`, with `extra.feePayer` as the fee payer, so the buyer needs USDC
only.

Either way the server verifies the payment with the facilitator (one facilitator
settles both rails), runs the route, and settles only if the route succeeded. A
4xx/5xx answer is not charged.

## 3. Read the receipt

Successful responses carry `PAYMENT-RESPONSE`: a base64 x402 v2 `SettleResponse`:

```json
{ "success": true, "transaction": "<tx hash or signature>",
  "network": "eip155:84532", "payer": "<buyer>" }
```

Log it: it is your proof of spend, on whichever chain you used.

## 4. What you get back

- `GET /query` (**$0.003**) — Matching articles (title, URL, domain, language, source country, seen date) and a coverage-volume timeline over the timespan
- `GET /pulse` (**$0.002**) — New articles since the caller's cursor, a `nextCursor` for the following poll, and a `truncated` flag

Nothing is deferred. The artifact is in the body of the 200 you paid for.

## 5. MCP integration

[`examples/mcp-tool.md`](https://github.com/nirholas/x402-news-wire/blob/main/examples/mcp-tool.md)
has a complete MCP server that exposes these routes as Claude tools, including a
spend cap so a runaway loop cannot drain the wallet.

## 6. Listing an instance

Deployed your own? Make it discoverable:

- **[x402scan.com](https://x402scan.com)** — crawls `/.well-known/x402`. Submit
  your base URL; keep the manifest at that exact path.
- **x402 Bazaar** — the facilitator's resource directory. Resources are listed
  from the `bazaar` extension in the 402 challenge (sent on every paid route
  here).
- **[agentic.market](https://agentic.market)** — agent-facing service catalog;
  submit the base URL plus a link to `skill.md`.

Keep `/.well-known/x402`, `skill.md`, and `openapi.json` consistent when you
change prices — indexers read all three.

## Questions

nichxbt@gmail.com · <https://github.com/nirholas/x402-news-wire>
