# XPay integration readiness checklist

Use this checklist with the [merchant integration guide](DEVELOPERS.md) before enabling a paid resource. These are steps for each integration, not a claim that every deployment has passed them.

## Confirm the network and asset

- [ ] Read the current [Base capabilities](https://facilitator-xpay.llc/supported) or [BNB capabilities](https://facilitator-xpay.llc/bsc/supported). Confirm the advertised x402 version, scheme, network and token.
- [ ] Keep Base and BNB configuration separate. Base USDC uses 6 decimals; the documented Binance-Peg USDC on BNB uses 18. Calculate atomic amounts with integers.
- [ ] Confirm the receiving address and price against the resource server configuration. Never let client-supplied requirements override them.

## Configure access and payment consent

- [ ] Obtain a dedicated facilitator key through Dashboard > Facilitator Access. A merchant SDK key is a different credential.
- [ ] Keep facilitator keys on the server and out of browser code, URLs, screenshots and logs.
- [ ] Show the payer the network, token, amount and recipient before signing. Use an authorization that matches the selected chain and the original payment requirements.
- [ ] For an automated client, configure an explicit per-request and overall spending limit in the client application.

## Verify, settle and deliver

- [ ] Check the verification response body. HTTP 200 alone does not mean the authorization is valid, and verification does not transfer funds.
- [ ] Submit settlement only with payer authorization. Mainnet settlement can move real funds; a public capability check is not a paid test.
- [ ] Treat a pending response, timeout or connection failure as an unresolved state. Preserve the order and transaction reference, then reconcile before requesting another payment.
- [ ] Confirm successful execution, network, token, recipient and amount in the settlement receipt. Fulfill each order once.
- [ ] Record resource delivery separately from the payment receipt. A transfer by itself does not establish that the API returned the promised result.

## Recheck recovery and support

- [ ] Handle rejected, expired or replayed authorizations without releasing the paid resource.
- [ ] Confirm the chain-specific retry behavior in the integration guide. Do not assume Base idempotency behavior also applies to BNB.
- [ ] Document how the merchant handles a paid request whose resource delivery fails.
- [ ] For a support report, provide the public endpoint, network, approximate UTC time, redacted error and public transaction hash when available. Never include API keys, wallet secrets or reusable signed authorizations.

## Integration evidence to retain

Keep a private record of the configuration checked, the consented test amount, the settlement result and the delivered resource. Publicly shared evidence should exclude credentials and customer data. Health checks, successful settlement and successful resource delivery are separate checks.

[Full integration guide](DEVELOPERS.md) · [Hosted documentation](https://facilitator-xpay.llc/docs) · [Report a documentation issue](https://github.com/xpayllc/xpayllc/issues)
