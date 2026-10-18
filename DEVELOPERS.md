# X Pay merchant integration guide

[Website](https://x-pay.llc/) · [Hosted guide](https://facilitator-xpay.llc/docs) · [Paid API catalog](https://www.api-xpay.com/openapi.json)

## Choose the right service

The paid API catalog sells resources. The facilitator verifies signed payment authorizations and submits settlements for merchants. These are separate roles. A seller receipt is not automatically evidence of which facilitator processed it.

## Facilitator access

1. Open [Dashboard → Facilitator Access](https://www.app-xpay.com/dashboard/facilitator), sign in or create your account, and verify your email if requested.
2. Select your project. Workspace owners and admins manage facilitator keys.
3. Enter a key name and the project's public EVM receiving wallet. The receiving wallet is fixed after project registration; never enter a private key or seed phrase.
4. Generate and securely save the complete key when shown. It is shown once. Up to five active keys can be held per project.
5. Rotate by creating a replacement, updating your server and revoking the old key in the dashboard.

Use the dedicated key from **Facilitator Access**, not a dashboard merchant payment key. The shared `xp_live_` prefix does not make these credentials interchangeable. No email request is needed for self-service access.

Keep the key in a server-side secret manager or environment variable named `XPAY_FACILITATOR_KEY`. Keep it out of browser bundles, URLs, logs and public repositories. It is not a wallet private key and does not replace the payer's signed authorization.

Use one authentication header:

```text
Authorization: Bearer $XPAY_FACILITATOR_KEY
# Alternatively: X-API-Key: $XPAY_FACILITATOR_KEY
Content-Type: application/json
```

[Key management](https://www.app-xpay.com/dashboard/developers/docs/facilitator/api-keys) · [Access troubleshooting](https://www.app-xpay.com/dashboard/developers/docs/facilitator/troubleshooting)

## Networks and endpoints

All paths use `https://facilitator-xpay.llc`.

| Method | Base | BNB Smart Chain | Access |
| --- | --- | --- | --- |
| GET | `/health` | `/bsc/health` | Public |
| GET | `/supported` | `/bsc/supported` | Public |
| GET | `/facilitator/status` | `/bsc/facilitator/status` | Public |
| POST | `/verify` | `/bsc/verify` | Facilitator key |
| POST | `/settle` | `/bsc/settle` | Facilitator key |

| Setting | Base | BNB Smart Chain |
| --- | --- | --- |
| Network | `eip155:8453` | `eip155:56` |
| API base URL | `https://facilitator-xpay.llc` | `https://facilitator-xpay.llc/bsc` |
| USDC contract | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` | `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d` |
| Asset | Circle USDC | Binance-Peg USDC |
| Decimals | 6 | 18 |
| Authorization | EIP-3009 | Permit2 witness authorization |
| 0.10 USDC, atomic units | `100000` | `100000000000000000` |
| Settlement gas | Facilitator pays ETH | Facilitator pays BNB |

Only Base and BNB USDC mainnet are documented as live here. Dashboard Test mode is a separate simulation; these URLs settle real funds. Never reuse a Base signature or decimal conversion for BNB.

```sh
curl --fail --silent --show-error https://facilitator-xpay.llc/supported
curl --fail --silent --show-error https://facilitator-xpay.llc/bsc/supported
curl --fail --silent --show-error https://facilitator-xpay.llc/facilitator/status
curl --fail --silent --show-error https://facilitator-xpay.llc/bsc/facilitator/status
```

Health only proves reachability. Inspect current capabilities and settlement status before integration. Native network gas is required for settlement. The live [integration reference](https://facilitator-xpay.llc/docs#payment-reference) documents the full chain-specific contract.

## Request contract

Both payment endpoints accept a JSON object with `paymentPayload` and `paymentRequirements`. Preserve the merchant's original requirements and the compatible client's signed payload; do not invent a signature or change signed terms.

| Request field | Required value / meaning |
| --- | --- |
| `paymentPayload.x402Version` | `2` |
| `paymentPayload.accepted` | Accepted payment terms matching the server's requirements |
| `paymentPayload.payload` | The chain-specific signed authorization |
| `paymentPayload.resource` | Resource metadata: URL, description and MIME type |
| `paymentRequirements.scheme` | `exact` |
| `paymentRequirements.network` | Selected chain's CAIP-2 ID |
| `paymentRequirements.asset` | Selected chain's USDC contract |
| `paymentRequirements.amount` | Positive integer string in atomic units |
| `paymentRequirements.payTo` | Merchant receiving address |
| `paymentRequirements.maxTimeoutSeconds` | Positive integer timeout in seconds |
| `paymentRequirements.extra` | Base: `name: "USD Coin", version: "2"`; BNB: `assetTransferMethod: "permit2"` |

The resource server supplies trusted requirements. Do not trust a payer-supplied price, recipient or network.

### Base authorization

`payload.signature` contains the typed-data signature. `payload.authorization` contains `from`, `to`, `value`, `validAfter`, `validBefore` and `nonce`. Values and timestamps are integer strings; nonce is a fresh bytes32 value. Recipient and amount must match `payTo` and `amount`.

EIP-712 domain: `USD Coin`, version `2`, chain ID `8453`, verifying contract = Base USDC. The signed primary type is `TransferWithAuthorization`. [Full Base reference](https://facilitator-xpay.llc/docs#base-authorization).

### BNB authorization

Use a compatible x402 EVM exact client to produce Permit2 witness typed data. `payload.signature` accompanies `payload.permit2Authorization`, containing `from`, `permitted.token`, `permitted.amount`, `spender`, `nonce`, `deadline`, `witness.to` and `witness.validAfter`.

- Permit2: `0x000000000022D473030F116dDEE9F6B43aC78BA3`.
- Exact Permit2 proxy / spender: `0x402085c248EeA27D92E8b30b2C58ed07f9E20001`.
- Domain: `Permit2`, chain ID `56`, verifying contract = Permit2.
- Recipient, USDC contract and atomic amount must match the server's requirements.
- Nonce, deadline and validAfter are integer strings. Use fresh nonces and valid expiry times.
- The payer must first approve USDC allowance to Permit2. That separate on-chain approval may require BNB gas; the facilitator pays settlement gas.

[Full BNB reference](https://facilitator-xpay.llc/docs#bnb-authorization). The separately observed approval-based `settleExact` contract in the historical evidence is a different contract route; it is not the Permit2 API integration described here.

## HTTP payment flow

The resource server returns HTTP 402 with the x402 v2 `PAYMENT-REQUIRED` challenge. The client signs the selected accepted terms and retries with the base64-encoded payment payload in `PAYMENT-SIGNATURE`. The server verifies and settles through the selected facilitator. Deliver only after confirmed settlement, then return the settlement response in `PAYMENT-RESPONSE`.

## Verify from your server

Save the actual request object securely as `payment-request.json`. This example verifies only; it does not submit settlement:

```sh
curl --silent --show-error \
  -X POST https://facilitator-xpay.llc/verify \
  -H "Content-Type: application/json" \
  -H "X-API-Key: ${XPAY_FACILITATOR_KEY}" \
  --data-binary @payment-request.json
```

For BNB use `/bsc/verify`. Do not log the expanded key or signed payload. Check the response body: HTTP 200 can contain `isValid: false`. A valid verification is not a settlement receipt.

## Settle and deliver

Only after validating the payer's consent and a successful verification, submit the same request object to the matching `/settle` endpoint. This operation can move funds. Require `success: true`, confirm its network and transaction receipt, and match the recipient, asset and amount before delivering the resource.

The inspected Base implementation supports an `Idempotency-Key` header and can return HTTP 202 with `success: false` and `SETTLEMENT_PENDING`. Pending is not paid. Persist the payment state and transaction hash; reconcile before retrying. The BNB route does not provide the same application-level Idempotency-Key behavior. Use a durable order lock and reconcile the BNB transaction receipt before retrying.

Bind every payment to your merchant account, resource/order, expected recipient, asset, amount and network. Deduplicate successful receipts. Never accept customer-supplied requirements as your source of truth.

## Errors and reconciliation

- **401:** missing, invalid or revoked facilitator key; check Facilitator Access and server configuration.
- **403:** disabled merchant access; check account/project access and contact support.
- **400 / invalid payload:** check the current schema, network, exact amount, expiry and authorization.
- **200 with `isValid: false`:** verification rejected; inspect the reason, do not deliver.
- **202 / pending, timeout or connection loss:** settlement may still be in progress; reconcile before retrying or asking the payer to sign again.
- **429:** back off and follow any retry guidance; confirm limits with support.
- **Server error:** do not infer that payment failed solely from the HTTP status; inspect any receipt and reconcile.

Use integer amounts: 1 Base USDC = 1,000,000 atomic units; 1 BNB Binance-Peg USDC = 1,000,000,000,000,000,000 atomic units. Do not use floating-point arithmetic for payment amounts.

## Receipts and results

Verification can return HTTP 200 with `isValid: false`; inspect `invalidReason`. Successful verification moves no funds.

Base confirmed settlement returns `success: true`, `status: "SETTLED"`, `transaction`, `network`, `payer`, `payTo`, `amount` and `asset`. Base pending returns HTTP 202, `success: false` and `status: "SETTLEMENT_PENDING"`. BNB confirmed settlement returns `success: true` with transaction, network and payer; SDK response fields differ from Base. BNB pending may return HTTP 202 with `errorReason: "settlement_pending"`.

Base public read endpoints: `GET /transactions/:txHash` and `GET /settlements/:id`. Confirm BNB receipts through BNB RPC or [BscScan](https://bscscan.com/); the root transaction route is Base-specific and no `/bsc/transactions` route is currently published. Confirm successful execution and the expected USDC transfer recipient/amount, and fulfill each order once.

[Result contract](https://facilitator-xpay.llc/docs#responses) · [Receipt handling](https://facilitator-xpay.llc/docs#receipts) · [Errors and recovery](https://facilitator-xpay.llc/docs#errors).

## Live service checks

Public documentation, health, capabilities and status were checked on 11 October 2026. Base and BNB status both reported settlement enabled and a positive native gas balance. Status can change; a positive balance is not an uptime or transaction-capacity guarantee.

Public signer: `0x589a2314a2e05f45e40c4823da3ba58d421db3d8`. BNB capabilities also advertise the `builder-code` extension with code `xpay`.

Public checks and historical receipts do not prove every authenticated HTTP or resource-delivery flow. No new payment was initiated for this documentation update. This guide is not a security audit.

Report documentation issues at https://github.com/xpayllc/xpayllc/issues. Include only redacted errors and public transaction hashes; never include keys, private keys or reusable signed authorizations.

## Existing settlement evidence

- **Base:** [X Pay application with ten receipt links](https://github.com/Merit-Systems/x402scan/pull/1218). These are submitted settlement records; this documentation update did not independently revalidate all ten receipts.
- **BNB:** [Verified XPayFacilitator contract](https://bscscan.com/address/0xc27aac475a332ede1290f60a2785dcca49f40cb6#code). Its published interface uses token allowance, `settleExact` and `settleExactBatch`.
- **BNB checked receipt:** [0x0e1c56ed…35b635b](https://bscscan.com/tx/0x0e1c56edfb86dd263a222aff52b36c8dce3379728cfc905c46f97abea35b635b), successful on 9 October 2026 at 12:01:19 UTC, block 126632228. It transferred 0.002 Binance-Peg USDC from `0xddb2ca4852cc4a00896f3c6ea4f1ff219abf2a46` to the published facilitator signer `0x589a2314a2e05f45e40c4823da3ba58d421db3d8`, which submitted the transaction.

This receipt establishes a successful token settlement through that contract. It does not establish use of `/bsc/verify`, `/bsc/settle`, Permit2 or delivery of an API resource. Confirm the deployed API-to-contract mapping before choosing an integration route. Contract verification means source matching, not a security audit. No new transaction was initiated for this review.


## Verified BNB Permit2 settlement

The [existing successful transaction 0xaaaa19ab…80cfa3a](https://bscscan.com/tx/0xaaaa19aba9a819a7914b094ce71b6f1374e6222a2f77840df4150dd8580cfa3a) was checked on 10 October 2026:

- Status: Success; block 125076712; 1 October 2026 at 09:29:52 UTC.
- Transaction sender: published X Pay signer `0x589a2314a2e05f45e40c4823da3ba58d421db3d8`.
- Contract: `0x402085c248eea27d92e8b30b2c58ed07f9e20001`, matching the Permit2 proxy reported by the live `/bsc/facilitator/status` endpoint.
- Transfer: 0.01 Binance-Peg USDC to `0x7fab0821ad5546634989daf96131d5ade2b35cc6`.

The live `/bsc/supported` and `/bsc/facilitator/status` responses consistently advertise BNB mainnet, USDC with 18 decimals and Permit2. The checked status reported settlement enabled and a positive gas balance; these are point-in-time observations. An unauthenticated empty `/bsc/verify` request correctly returned HTTP 401.

This confirms historical settlement evidence for the advertised proxy, separate from the approval-based contract described above. It does not establish which HTTP endpoint submitted the historical transaction or prove resource delivery. No repeat payment is required to establish this existing on-chain evidence; no new payment or production change was made during this review.



## Merchant SDK and checked payment receipts — 18 October 2026

The [JavaScript merchant SDK](https://github.com/xpayllc/x-pay-sdk) provides payment creation and retrieval. Its repository update accepts current test/live merchant keys and uses the dashboard API address. The npm package remains version 1.0.0 until a new registry release is published; follow the SDK README installation instructions. Merchant SDK keys and facilitator keys are separate. This SDK does not wrap the facilitator verify/settle endpoints.

The existing explorer links below were opened again on 18 October 2026 and show successful USDC transfers:

- **Base:** [0xc39d61e8…0bb22ef2](https://basescan.org/tx/0xc39d61e8b9448a3f3a12df5201b6b22b8ce10d0919ceafb7724e75a20bb22ef2), 22 September 2026 at 09:05:27 UTC. The transaction sender is the published X Pay signer, calling Base USDC. The receipt shows 0.01 USDC transferred from `0x7fab0821ad5546634989daf96131d5ade2b35cc6` to `0x589a2314a2e05f45e40c4823da3ba58d421db3d8`.
- **BNB:** [0xaaaa19ab…80cfa3a](https://bscscan.com/tx/0xaaaa19aba9a819a7914b094ce71b6f1374e6222a2f77840df4150dd8580cfa3a), 1 October 2026 at 09:29:52 UTC, block 125076712. The published signer called the advertised Exact Permit2 Proxy. The receipt shows 0.01 Binance-Peg USDC transferred to `0x7fab0821ad5546634989daf96131d5ade2b35cc6`.

These are confirmed historical on-chain payments. Explorer records do not independently prove the original authenticated HTTP request or subsequent resource delivery. No new payment was made for this check.
