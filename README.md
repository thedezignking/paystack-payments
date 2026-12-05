# paystack-payments

A Claude skill that builds Paystack payments into your app the safe way, so a payment can't be faked, changed or counted twice. It explains each step in plain words and proves it works with tests before a single real naira moves.

> **It builds with test keys only.** Real payments, refunds and going live are yours to do, and it walks you through each one.

## Why

Payments are where AI-written code goes wrong most expensively. The classic bug: the app says "Payment successful!" because the customer landed on the success page, without anyone asking Paystack, so anyone who types that address gets your product free. Other common ones:

- the browser sets the price, so ₦50,000 becomes ₦50
- the webhook trusts any request, so anyone can mark an order paid
- a payment is recorded twice, so a customer gets two of everything
- an amount in naira is sent as kobo, so ₦5,000 is charged as ₦50

This skill builds the version that can't be fooled.

## How it works

**Your server** creates the payment, with the price from your database. The customer pays on **Paystack's** checkout. When they come back, your **return page** asks your server to confirm; Paystack's **webhook** tells your server too, in the background. Both call one **`confirmPayment`** function. It asks Paystack whether the payment succeeded, checks the amount and currency, and records it **once**, however many times it's called. Nothing is given before that.

## What it builds

1. **The data**: a payments table with a unique reference and the amount in kobo as a whole number, access rules on, and one database function that records a verified payment exactly once (safe even when the return page and the webhook arrive together).
2. **Keys**: the secret key on the server only, and a guard that refuses a live key anywhere but production.
3. **Checkout**: started on the server, redirecting to Paystack (or using the popup).
4. **`confirmPayment`**: verifies with Paystack and records the payment once.
5. **The return page**, with clear states: confirming, paid, failed with "try again", and "still confirming, we'll email you".
6. **The webhook**, which:
   - checks Paystack's signature before anything else
   - verifies the payment again with Paystack
   - stores each event once, but only after handling it, so a failed attempt is retried and not lost
   - responds quickly
7. **What payment unlocks** (access, a booking, credits, a receipt), granted once, only after confirmation.
8. **Unit tests**: signature, amount mismatch, recording twice, unfinished payments, the live-key guard.

It also covers **deposits and balances**, **subscriptions** (renewals left to Paystack, access updated only from verified webhooks) and **refunds** (undoing what was unlocked, the way you decide).

Already have Paystack code? It reviews it against the same rules, lists what's wrong with the file and line, and fixes one issue at a time.

## The eight tests

Before going live, it gives you these to run with test keys and Paystack's test cards (and runs what it can itself):

1. A successful payment is marked paid, once.
2. A failed payment leaves it unpaid, with a clear message.
3. Closing the tab after paying: the webhook still marks it paid.
4. Opening the success page without paying marks nothing paid.
5. The same webhook twice records one payment.
6. Changing the amount in the browser is ignored.
7. A fake webhook without a valid signature is rejected.
8. Live keys only on production; test keys everywhere else.

## What it never does

- Handle card details. Customers pay on Paystack's own checkout.
- Trust the browser for the price, or a success page for the payment.
- Use live keys, charge real cards, send refunds or transfers during the build.
- Make up prices: if a price isn't decided, the code reads it from a setting you fill in.

## Install

Install with the [Skills CLI](https://skills.sh/), which works with Claude Code and the other agents that support skills.

### Everywhere (recommended)

Installs globally, so the skill is available in every project:

```bash
npx skills add thedezignking/paystack-payments -g
```

### One project only

Run from the project's root folder. The skill is added to that project and can be committed with it, so your team gets it too:

```bash
npx skills add thedezignking/paystack-payments
```

### Manual install (Claude Code)

If you'd rather not use the CLI, clone the repository into your skills folder.

macOS or Linux:

```bash
git clone https://github.com/thedezignking/paystack-payments.git ~/.claude/skills/paystack-payments
```

Windows (PowerShell):

```powershell
git clone https://github.com/thedezignking/paystack-payments.git "$env:USERPROFILE\.claude\skills\paystack-payments"
```

### Claude apps (web and desktop)

Download this repository as a ZIP (green **Code** button → **Download ZIP**) and upload it as a custom skill in Claude's settings.

### Update

```bash
npx skills update
```

Start a new session after installing or updating so the agent picks up the skill.

## Use

Open your project with your agent and ask in your own words, for example:

- "Add Paystack payments for the Pro plan."
- "Let customers pay a 30% deposit when they book."
- "Set up the Paystack webhook."
- "Check my Paystack code. Orders are showing as paid when they aren't."
- "Add monthly subscriptions with Paystack."
- "Help me go live with Paystack."

It looks at your project, asks what's being paid for, shows you a plan and waits for your OK, then builds in order and tests as it goes.

Works well with [prd-writer](https://github.com/thedezignking/prd-writer) (plan what's being sold first), [ship-check](https://github.com/thedezignking/ship-check) (after each step) and [app-security-review](https://github.com/thedezignking/app-security-review) (before launch).

## Files

```
paystack-payments/
├── SKILL.md                          # the design, the rules and the build order
└── references/
    ├── flow.md                       # Paystack's API, checkout, confirmPayment, return page, webhook
    ├── data.md                       # the payments table and the record-once function
    ├── testing.md                    # unit tests, the eight payment tests, local webhooks
    ├── subscriptions-and-refunds.md  # plans, renewals, refunds, split payments
    └── go-live.md                    # the go-live checklist
```
