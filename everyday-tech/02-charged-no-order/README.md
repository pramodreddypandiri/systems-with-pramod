# Charged $18, but no order: how apps avoid double charges

Keyword from the video: **KEY**

Why a payment can go through while the order never shows up, and how apps make retries safe.

**Cheat sheet:** [charged-no-order-cheat-sheet.pdf](charged-no-order-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Payment and order as two separate steps that can fail on their own
- The retry trap that leads to a second charge
- Idempotency keys, webhooks and refunds
- The interview line: make payments idempotent, so a retry is safe

## Say this in your interview

> Make payments idempotent, so a retry is safe.

## Sources

- [Stripe API, idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe docs, fulfill orders](https://docs.stripe.com/checkout/fulfillment)
- [Stripe docs, refund and cancel payments](https://docs.stripe.com/refunds)
- [Stripe blog, designing robust and predictable APIs with idempotency](https://stripe.com/gb/blog/idempotency)
- [IETF draft, the Idempotency-Key HTTP header field](https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-09.html)

Simplified for a short video. Details vary by company and product.
