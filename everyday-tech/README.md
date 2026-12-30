# Everyday tech, explained

How the tech you use every day works behind the scenes, each with a one-page cheat sheet.

| Topic | Keyword | PDF |
|---|---|---|
| Tap to pay: where your $6 actually goes | TOKEN | [01-tap-to-pay.pdf](01-tap-to-pay.pdf) |
| Charged $18, but no order: how apps avoid double charges | KEY | [02-charged-no-order.pdf](02-charged-no-order.pdf) |
| One grey tick, friend offline: where's your message? | OFFLINE | [03-whatsapp-ticks.pdf](03-whatsapp-ticks.pdf) |

## Tap to pay: where your $6 actually goes

Keyword from the video: **TOKEN** · Cheat sheet: [01-tap-to-pay.pdf](01-tap-to-pay.pdf)

What really happens in the few seconds after you tap your phone at a card machine, and why the store gets paid days later.

What the sheet covers:

- Why your phone sends a token and a one-time code instead of your card number
- The trip from the store's bank to the card network to your bank
- Authorization (a hold) versus clearing and settlement (the money actually moving)
- Words to know: token, issuer, acquirer, interchange

Say this in your interview: *Tap to pay is authorization now, settlement later.*

Sources:

- [Apple Pay security and privacy overview](https://support.apple.com/101554)
- [Google Wallet, keep your payment info safe](https://support.google.com/wallet/answer/7643925)
- [Visa, journey through tokenization](https://usa.visa.com/content/dam/VCOM/regional/na/us/Solutions/documents/visas-journey-through-tokenization.pdf)
- [Federal Reserve Bank of Philadelphia, clearing and settlement of card transactions](https://www.philadelphiafed.org/consumer-finance/payment-systems/clearing-and-settlement-of-interbank-card-transactions)

## Charged $18, but no order: how apps avoid double charges

Keyword from the video: **KEY** · Cheat sheet: [02-charged-no-order.pdf](02-charged-no-order.pdf)

Why a payment can go through while the order never shows up, and how apps make retries safe.

What the sheet covers:

- Payment and order as two separate steps that can fail on their own
- The retry trap that leads to a second charge
- Idempotency keys, webhooks and refunds
- The interview line: make payments idempotent, so a retry is safe

Say this in your interview: *Make payments idempotent, so a retry is safe.*

Sources:

- [Stripe API, idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe docs, fulfill orders](https://docs.stripe.com/checkout/fulfillment)
- [Stripe docs, refund and cancel payments](https://docs.stripe.com/refunds)
- [Stripe blog, designing robust and predictable APIs with idempotency](https://stripe.com/gb/blog/idempotency)
- [IETF draft, the Idempotency-Key HTTP header field](https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-09.html)

## One grey tick, friend offline: where's your message?

Keyword from the video: **OFFLINE** · Cheat sheet: [03-whatsapp-ticks.pdf](03-whatsapp-ticks.pdf)

Where a chat message waits when the other phone is off, and what each tick actually means.

What the sheet covers:

- One grey tick, two grey ticks and blue ticks, step by step
- Store and forward: the server holds the message until the friend reconnects
- End-to-end encryption, so the server can't read what it holds
- The 30-day limit on undelivered messages

Say this in your interview: *The server stores messages for offline users, and forwards them when they reconnect.*

Sources:

- [WhatsApp Help Center, how to check read receipts](https://whatsapp.com/faq/en/iphone/28041116)
- [WhatsApp Help Center, about end-to-end encryption](https://whatsapp.com/faq/general/28030015)
- [WhatsApp Privacy Policy, undelivered messages](https://www.whatsapp.com/legal/privacy-policy?lang=en)

Simplified for short videos. Details vary by company and product.
