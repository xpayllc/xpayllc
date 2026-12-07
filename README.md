<div align="center">

<img src="https://github.com/xpayllc.png?size=240" alt="X Pay" width="88" height="88">

# X Pay | x402 Facilitator

### Payments for software. Built around x402.

Pay-per-request APIs and programmable payments for agents, applications, and developers.

[Explore X Pay →](https://x-pay.llc/) &nbsp; · &nbsp; [API catalog](https://www.api-xpay.com/) &nbsp; · &nbsp; [Follow on X](https://x.com/xpayllc)

![x402 v2](https://img.shields.io/badge/x402-v2-111111?style=flat-square)
![Base](https://img.shields.io/badge/Network-Base-0052FF?style=flat-square)
![BNB](https://img.shields.io/badge/Network-BNB_Chain-F0B90B?style=flat-square)
![USDC](https://img.shields.io/badge/Payments-USDC-2775CA?style=flat-square)

</div>

---

### Make every request count

X Pay connects paid API access with on-chain payments. Explore utility and AI endpoints, inspect payment requirements, and build software that can pay for the services it uses.

| Use paid APIs | Integrate payments | Explore the ecosystem |
| --- | --- | --- |
| Discover available resources and request formats. | Inspect the facilitator’s advertised capabilities. | Follow our public integrations and listing records. |
| [Browse APIs →](https://www.api-xpay.com/) | [View capabilities →](https://facilitator-xpay.llc/supported) | [View directory profile →](https://x402blockchains.com/facilitators/xpay) |

### Start building

1 · Discover — Browse the [API catalog](https://www.api-xpay.com/) or read its [OpenAPI specification](https://www.api-xpay.com/openapi.json).

2 · Inspect — Check the resource’s payment requirements and the facilitator’s [supported networks and assets](https://facilitator-xpay.llc/supported).

3 · Get access — Sign in to the [dashboard](https://www.app-xpay.com/dashboard/facilitator), verify your email and generate a dedicated facilitator key.

4 · Integrate — Use an x402-compatible client to authorize payment and request the resource. Check endpoint pricing before making paid requests.

### Payment capabilities

| Interface | Details |
| --- | --- |
| Protocol | x402 v2 · exact scheme |
| Base mainnet | eip155:8453 · USDC · 6 decimals · EIP-3009 |
| BNB mainnet | eip155:56 · Binance-Peg USDC · 18 decimals · Permit2 |
| Facilitator | [facilitator-xpay.llc](https://facilitator-xpay.llc) |
| Service catalog | [api-xpay.com](https://www.api-xpay.com/) |

Check current capabilities for [Base](https://facilitator-xpay.llc/supported) and [BNB](https://facilitator-xpay.llc/bsc/supported) before integrating. Dedicated facilitator API keys are required for verification and settlement; capability endpoints are public. Generate a key through [Dashboard → Facilitator Access](https://www.app-xpay.com/dashboard/facilitator).

[Merchant integration guide →](DEVELOPERS.md) · [Hosted documentation](https://facilitator-xpay.llc/docs) · [Get a facilitator API key](https://www.app-xpay.com/dashboard/facilitator)

The guide covers authentication, network endpoints, payment verification, settlement, error handling and [existing settlement evidence](DEVELOPERS.md#existing-settlement-evidence). The live reference includes token contracts and decimals, Base EIP-3009 and BNB Permit2 request fields, settlement results, receipts and recovery. Keep facilitator keys on your server.

### Open development

- [x-pay-sdk](https://github.com/xpayllc/x-pay-sdk) — JavaScript merchant SDK with setup instructions and tests. The repository update supports current dashboard merchant keys; see its README for installation and the older npm release limitations. Facilitator integration uses the separate guide above.
- [x402scan](https://github.com/xpayllc/x402scan) — Our fork of Merit Systems’ explorer for ecosystem contributions.
- [x402facilitators](https://github.com/xpayllc/x402facilitators) — Our fork of the community facilitator directory.

### Directory listing

X Pay is [approved for Base and BNB mainnet directory inclusion by X402blockchains](https://github.com/X402blockchains/x402blockchain/blob/main/listings/approved/xpay.md). This is a directory listing, not a security audit or certification of payment volume.

Listing status checked on 29 November 2026. A merged submission and a published website entry are separate checks.

| Directory | Current status and evidence |
| --- | --- |
| Official x402 documentation | [Published facilitator entry](https://docs.x402.org/dev-tools/facilitators); [merged PR #3746](https://github.com/x402-foundation/x402/pull/3746) |
| 24K Labs / gold-402 | [Published X Pay listing](https://24klabs.ai/listing/x-pay/); [merged PR #309](https://github.com/Haustorium12/gold-402/pull/309) |
| x402-dev | [PR #150 merged](https://github.com/michielpost/x402-dev/pull/150), but X Pay was not found on the live facilitator page during this check; [publication follow-up](https://github.com/michielpost/x402-dev/pull/150#issuecomment-7253223402) |
| x402scan facilitator directory | [Open PR #1218](https://github.com/Merit-Systems/x402scan/pull/1218); separate from the existing paid API service profile below |
| x402view | [Open PR #9](https://github.com/primer-systems/x402view/pull/9) |
| Awesome Agentic Commerce | [Open PR #783](https://github.com/Merit-Systems/awesome-agentic-commerce/pull/783) |
| Community facilitator directory | [Open PR #20](https://github.com/Swader/x402facilitators/pull/20) |
| x402 List | [Existing Base facilitator listing](https://x402-list.com/facilitators/xpay); check measurement timestamps and coverage on the source |
| x402mpp.sh | Facilitator capabilities URL submitted on 29 November 2026; discovery queue accepted it, publication not yet confirmed |
| Factline | Monitoring inclusion requested by email on 29 November 2026; awaiting review |

Payment activity: the [X Pay paid API service profile on x402scan](https://www.x402scan.com/server/766676c5-56f8-4b05-ba3d-95a8ce6a3561) displays service transactions and payment volume. This service profile does not establish approval of the separate facilitator application. When comparing metrics, match the time window, network, tracked addresses and attribution method; a directory listing does not certify transaction volume.

---

<div align="center">

X Pay LLC · Pay anything. Instantly. Programmatically.

[Website](https://x-pay.llc/) &nbsp; / &nbsp; [Dashboard](https://www.app-xpay.com/dashboard) &nbsp; / &nbsp; [Facilitator guide](https://facilitator-xpay.llc/docs) &nbsp; / &nbsp; [APIs](https://www.api-xpay.com/) &nbsp; / &nbsp; [X](https://x.com/xpayllc) &nbsp; / &nbsp; [Telegram](https://t.me/xpay_llc)

</div>




### Integration readiness

Use the [integration checklist](INTEGRATION-CHECKLIST.md) before enabling a paid resource. It covers chain and token settings, dedicated facilitator keys, payer consent, verification, settlement receipts, duplicate fulfillment prevention and recovery.

Verification, a successful settlement and delivery of the paid resource are separate checks. Keep a redacted record of each stage when reviewing an integration.
