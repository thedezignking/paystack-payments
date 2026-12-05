---
name: paystack-payments
description: Builds Paystack payments the safe way in a web app, so a payment can't be faked, changed or counted twice. The server sets the amount from the database in kobo, starts the checkout, and confirms every payment with Paystack before giving anything; the webhook checks Paystack's signature, verifies again and records each payment once; test keys stay out of production. Covers one-off payments, deposits and balances, subscriptions and refunds, the data model, the return page states, unit tests, the eight payment tests and the go-live checklist. Use this whenever someone wants to take payments with Paystack, add checkout, deposits, a "pay now" button or subscriptions to an app, fix or review existing Paystack code, set up a Paystack webhook, or asks why payments show as paid when they aren't. Works with Next.js and Supabase first, and any server-side stack. Never handles card details or uses live keys outside production.
---

# Paystack payments

The person wants their app to take money with Paystack. This is where AI-written code is most often wrong and most costly: the classic bug is an app that shows "Payment successful!" because the customer landed on the success page, without anyone asking Paystack. Anyone who types the success address gets the product free. Others: the browser sets the price, the webhook trusts any request, a payment is counted twice, ₦5,000 is charged as ₦50.

Your job is to build payments that can't be fooled, explain the design in plain words, and prove it works with tests before a single real naira moves.

## The design in one paragraph

The **server** creates the payment: it reads the price from the database, creates a unique reference and saves a pending payment. The customer pays on **Paystack's** checkout. When they come back, the **return page** asks the server to confirm; in the background, Paystack's **webhook** also tells the server. Both call one **`confirmPayment(reference)`** function, which asks Paystack whether the payment succeeded, checks the amount and currency match the pending payment, and records it, **once**, no matter how many times it's called. Nothing is given before that.

## Rules (never break these)

- **The amount comes from the server**, read from the database. Never from the request body, form, URL or browser code.
- **Only a server-side verification counts.** A success page, a `?status=success`, the popup's callback or a webhook body on its own proves nothing; `confirmPayment` asks Paystack.
- **Check status, amount, currency and reference** against the pending payment, every time.
- **Webhooks are signed.** Reject anything without a valid signature, before reading it as data.
- **Recorded once.** The reference is unique in the database; recording is idempotent (a second call changes nothing and reports "already recorded").
- **Money is whole numbers in kobo** (₦5,000 is `500000`), stored as integers. Never floats.
- **Secret key on the server only.** The public key may be in the browser; the secret key never is.
- **Test keys everywhere except production.** Add a check that refuses a live key (`sk_live_`) outside production.
- **Never handle card details.** Customers pay on Paystack's checkout page or popup; card numbers never touch the app.
- **Follow Paystack's current docs.** If you can read the web, check the endpoint and webhook details at paystack.com/docs before writing them; APIs change. Don't invent fields.
- **Don't move real money.** No live keys, no real charges, refunds or transfers during the build. Real payments are the person's to make, at go-live.

## Process

### 1. Look first

Read the stack (framework, database, auth), any existing payment code, the env files and the data model. If payments already exist, you're in **review-and-fix** mode: check the existing code against the rules and `references/flow.md`, list what's wrong (file and line, what could go wrong in plain words, the fix), and fix one issue at a time on the person's say-so. For a wider security check of the whole app, suggest the `app-security-review` skill.

### 2. Ask what's being paid for

Ask only what the code and PRD don't answer:

- **What** is bought, and what happens after paying (unlock a course, confirm a booking, add credits, mark an order paid)?
- **One-off, deposit and balance, or subscription?** Subscriptions are harder; build one-off first (see `references/subscriptions-and-refunds.md`).
- **Price**: where it lives (a products or plans table, a fixed config), and in which currency. Never invent a price; if it isn't decided, the code reads it from a setting the person fills in.
- **Who pays**: a signed-in user, or a guest with an email?
- **Refunds**: will they happen, and what should a refund undo?

### 3. Plan, then wait

Write a short plan: the data (tables and the record function), the files (server actions or API routes, the return page, the webhook route, the confirm function), the environment variables, the states the customer sees, and the tests. Show it and wait for the person's OK before changing files.

### 4. Build, in this order

Use `references/flow.md` for the code shapes and `references/data.md` for the tables.

1. **Data**: a `payments` table (or the project's equivalent) with a unique reference, amount in kobo as an integer, currency, status, the link to the user or order, and Paystack's transaction id; access rules on; and one database function that records a verified payment idempotently. Through a migration.
2. **Keys and config**: `PAYSTACK_SECRET_KEY` server-only, read through the project's env handling; the live-key guard; `.env.example` updated with names only.
3. **Start checkout** (server): read the price, create the reference and the pending payment, call Paystack's initialize endpoint, redirect to the `authorization_url` (or hand the `access_code` to the popup).
4. **`confirmPayment(reference)`**: verify with Paystack, check status, amount, currency and reference, then call the record function. Returns recorded, already recorded, pending, failed or mismatch.
5. **Return page**: calls `confirmPayment` and shows clear states: confirming, paid, failed (with "try again"), and "still confirming, we'll email you" when Paystack hasn't settled yet. It never grants anything on its own.
6. **Webhook**: raw body, size limit, signature check first, then for `charge.success` call `confirmPayment` (which verifies again); store each event once; respond `200` quickly. Handle `refund.processed` if refunds matter.
7. **What payment unlocks**: grant access, send the receipt, etc., only after `confirmPayment` says recorded, and only once.
8. **Tests**: the unit tests in `references/testing.md` (signature, mismatch, idempotency, live-key guard).

Commit after each step that works, if the person agrees.

### 5. Prove it

Run the unit tests and report the real output. Then give the person the **eight payment tests** from `references/testing.md` to run with test keys and Paystack's test cards, including how to receive webhooks locally (a tunnel) or on a preview deployment. Run any you can yourself against the local app.

### 6. Go live

Walk through `references/go-live.md` with the person: business activation, live keys on production only, the webhook URL in the live dashboard, one small real payment they make themselves, and a refund of it.

## Finish

Summarise in plain words: how a payment flows, which files do what, the environment variables to set where, what the tests showed, and what's left before going live. If a decision is still open (refund rules, what a failed renewal does), list it.
