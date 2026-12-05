# Testing payments

## Unit tests (write these with the build)

Using the project's test runner:

1. **Signature**: a body signed with the secret key passes; a changed body, a missing header, a wrong key and a header of the wrong length all fail.
2. **Confirm, success**: a verified `success` with the right amount and currency returns `recorded`; calling again returns `already`, and nothing is granted twice.
3. **Confirm, mismatch**: a verified `success` with a different amount, or a different currency, returns `mismatch` and records nothing.
4. **Confirm, not finished**: `failed` and `abandoned` return `failed`; `ongoing`, `pending`, `processing` and `queued` return `pending`.
5. **Unknown reference**: a reference that isn't ours, or isn't in the database, records nothing.
6. **Live-key guard**: a `sk_live_` key outside production throws.

Mock the Paystack calls in unit tests; never call Paystack's live API from tests. If the project has integration tests against a local database, add one for the record function (twice in a row, and a mismatch).

## The eight payment tests (with test keys)

Run these against the app with **test keys** and Paystack's **test cards** (listed in Paystack's docs under testing). Every one must pass before going live:

1. **Success**: pay with a successful test card. The payment is marked paid, once, and the customer gets what they paid for.
2. **Failure**: pay with a failing test card. Nothing is marked paid; the customer sees a clear message and can try again.
3. **Closed the tab**: pay, then close the tab before returning. The webhook still marks it paid.
4. **Fake success page**: open the return page with a made-up or unpaid reference. Nothing is marked paid.
5. **Webhook twice**: resend the same webhook (Paystack's dashboard can resend, or replay it locally). One payment recorded.
6. **Changed amount**: change the amount or product in the request that starts checkout (browser dev tools). The server ignores it and charges the database price.
7. **Fake webhook**: send a webhook without a valid signature (e.g. `curl` with a made-up body). It's rejected with 401 and nothing is stored.
8. **Keys**: live keys only on production; test keys on development and previews.

## Receiving webhooks while developing

Paystack needs a public HTTPS address to send webhooks to:

- a **preview deployment** (e.g. Vercel) with test keys, with its webhook URL set in the test-mode dashboard; or
- a **tunnel** to the local app (for example `cloudflared tunnel --url http://localhost:3000` or ngrok), with that URL set as the test-mode webhook URL. Change it back when done.

Test mode and live mode have separate keys and separate webhook URLs in the dashboard.
