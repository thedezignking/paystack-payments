# Subscriptions and refunds

## Subscriptions

Monthly plans are harder than one-off payments: renewals, failed cards, cancellations, upgrades. Build one-off payments first and get the eight tests passing.

Then, with Paystack's subscriptions (check the current docs for the endpoints and events):

- Create the **plan** in Paystack (amount, interval). Store its plan code in the app's database or config; the price lives in Paystack's plan and the app's record of it, never in the browser.
- Start the first payment with the plan, the same way as a one-off: server-side initialize, then `confirmPayment`.
- **Let Paystack run the renewal schedule.** Don't build a cron job that charges cards.
- **Update access only from verified webhooks**: subscription created, charge succeeded (renewal), payment failed, subscription disabled or not renewing. Store each event once.
- Decide with the person what a failed renewal does: how many days of grace, what the customer sees, when access ends. Write it down; don't guess.
- Give customers a way to cancel (Paystack provides a manage-subscription link), and show the next renewal date.

Store: the customer code, subscription code, plan, status, current period end. Access is "active until the current period end".

## Refunds

- Refunds are started from the Paystack dashboard or the refund endpoint, by the business. During the build, don't start real refunds; describe how the person does it.
- When Paystack confirms a refund (`refund.processed` webhook, verified and stored once), mark the payment refunded and undo what it unlocked, according to the person's rules (remove access, cancel the booking, take back credits).
- A partial refund may not undo everything; ask the person what it should do.
- Keep the payment row; never delete payment history.

## Split payments and payouts

Subaccounts (splitting a payment between businesses) and transfers (paying money out) move real money to other people. They're out of scope unless the person asks; if they do, follow Paystack's current docs closely, keep the same verification rules, and never send a live transfer during the build.
