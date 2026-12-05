# Going live

The person does these themselves; the skill walks them through and checks what it can in the code.

- [ ] All eight payment tests pass with test keys.
- [ ] The business is **activated** on Paystack (they'll ask for business documents). Until then, live mode can't take payments.
- [ ] **Live keys only on production**: `PAYSTACK_SECRET_KEY=sk_live_…` set in the production environment of the host, not in any file, not on previews or laptops. The live-key guard is in place.
- [ ] The **live webhook URL** is set in the dashboard (live mode has its own setting): `https://<domain>/api/paystack/webhook` (or the project's route).
- [ ] The **callback URL** uses the production domain, not localhost or a preview address.
- [ ] Prices in the database are right, in kobo.
- [ ] **One small real payment**, made by the person with their own card, goes through: marked paid once, the customer gets what they paid for, the receipt arrives.
- [ ] **Refund it** from the Paystack dashboard, and check the app handles the refund as decided.
- [ ] Payment errors are logged where the person will see them (without card details or secret keys).
- [ ] Two-step verification is on for the Paystack account, and the person knows who else has access to it.
- [ ] The privacy policy mentions payments are processed by Paystack.

If anything fails, switch back to test keys on production until it's fixed.
