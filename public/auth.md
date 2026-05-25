# zlurp Authentication Guide

zlurp uses x402 micropayments on Base for API access. No accounts, API keys, or OAuth flows required. Any agent with a funded Base wallet can call the API immediately.

## Discover

zlurp is a zero-auth API. Authentication is handled via x402 micropayments on the Base blockchain.

- OpenAPI spec: https://zlurp.ai/openapi.json
- Agent card: https://zlurp.ai/.well-known/agent-card.json
- Discovery: https://zlurp.ai/discovery/resources

## Pick a method

zlurp supports one authentication method: **x402 micropayments**.
## Register

No registration required. Obtain USDC on Base mainnet:

1. Set up a Base wallet (Coinbase Wallet, MetaMask, or any EVM wallet)
2. Bridge or buy USDC on Base mainnet
3. Fund your wallet with at least $0.01 USDC to get started

## Claim

No credential claim required. Payment is made automatically per request via x402.
## Use the credential

Use an x402-compatible HTTP client to make requests:

```javascript
import { x402Client, wrapFetchWithPayment } from "@x402/fetch"
import { ExactEvmScheme } from "@x402/evm/exact/client"
import { privateKeyToAccount } from "viem/accounts"

const signer = privateKeyToAccount(process.env.EVM_PRIVATE_KEY)
const client = new x402Client().register("eip155:*", new ExactEvmScheme(signer))
const fetchWithPayment = wrapFetchWithPayment(fetch, client)

const res = await fetchWithPayment("https://zlurp.ai/scrape", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ url: "https://example.com" }),
})
```

## Errors

| Code | Meaning | Retryable |
|------|---------|-----------|
| 402 | Payment required or failed | Yes |
| 400 | Invalid request | No |
| 403 | Blocked by robots.txt | No |
| 422 | No extractable content | Yes |
| 429 | Rate limited | Yes (see Retry-After) |
| 500 | Server error | Yes |

## Revocation

No revocation required. Each request is independently authorized via blockchain payment. To stop access, simply stop sending payments.

## Free Demo

Test without payment using the demo endpoint:
Supports: example.com, wikipedia.org, news.ycombinator.com, github.com
