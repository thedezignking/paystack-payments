# The payment flow, in code

Shapes in TypeScript for a Next.js App Router project; adapt names and structure to the project's own conventions (where it keeps server code, how it reads env vars, its error style). Check Paystack's current docs for exact fields.

## Paystack's API in brief

- Base URL `https://api.paystack.co`, header `Authorization: Bearer <secret key>`.
- **Initialize**: `POST /transaction/initialize` with `email`, `amount` (in the currency's subunit: kobo for NGN), optional `currency`, `reference`, `callback_url`, `metadata`. Returns `authorization_url`, `access_code`, `reference`.
- **Verify**: `GET /transaction/verify/:reference`. Returns the transaction: `status` (`success`, `failed`, `abandoned`, `ongoing`, `pending`, `processing`, `queued`, `reversed`), `amount`, `currency`, `reference`, `id`, `paid_at`, `channel`, `metadata`, `domain` (`test` or `live`).
- **Webhooks**: Paystack `POST`s events (for example `charge.success`, `refund.processed`, subscription events) to the URL set in the dashboard. Each request is signed: `x-paystack-signature` is the HMAC SHA512 of the raw request body, keyed with the secret key, as hex. If the dashboard offers a separate webhook signing secret with a timestamped signature header, follow the current docs for that scheme. Paystack retries deliveries that don't get a `200`.

## A small client

```ts
// lib/paystack.ts (server only)
import "server-only";

const BASE = "https://api.paystack.co";

async function paystack<T>(path: string, init?: { method?: string; body?: unknown }): Promise<T> {
  const key = process.env.PAYSTACK_SECRET_KEY; // read through the project's env helper if it has one
  if (!key) throw new Error("Paystack isn't configured");
  const res = await fetch(`${BASE}${path}`, {
    method: init?.method ?? "GET",
    headers: { Authorization: `Bearer ${key}`, "Content-Type": "application/json" },
    body: init?.body ? JSON.stringify(init.body) : undefined,
    cache: "no-store",
    signal: AbortSignal.timeout(20_000),
  });
  const json = await res.json().catch(() => null);
  if (!res.ok || !json?.status) throw new Error(`Paystack ${path} failed (${res.status})`);
  return json.data as T;
}

export const initialize = (body: {
  email: string; amount: number; currency: string; reference: string;
  callback_url: string; metadata?: Record<string, unknown>;
}) => paystack<{ authorization_url: string; access_code: string; reference: string }>(
  "/transaction/initialize", { method: "POST", body });

export const verify = (reference: string) =>
  paystack<{ id: number; status: string; amount: number; currency: string; reference: string; paid_at: string | null }>(
    `/transaction/verify/${encodeURIComponent(reference)}`);
```

## The live-key guard

```ts
// Run at startup or wherever env is validated.
const key = process.env.PAYSTACK_SECRET_KEY ?? "";
if (key.startsWith("sk_live_") && process.env.APP_ENV !== "production") {
  throw new Error("A live Paystack key is set outside production. Use a test key (sk_test_).");
}
```

Use whatever the project uses to tell production apart (an `APP_ENV`, `VERCEL_ENV === "production"`); don't rely on `NODE_ENV` alone, since previews also build as production.

## Starting checkout (server)

```ts
"use server";
import { randomUUID } from "node:crypto";

export async function startCheckout(productId: string) {
  const user = await requireUser();                       // the project's auth check
  const product = await db.products.find(productId);      // the price comes from here
  if (!product) return { error: "That product isn't available." };

  const reference = `ord_${randomUUID().replace(/-/g, "")}`;
  await db.payments.insert({                              // pending first, so confirm can match it
    reference, user_id: user.id, product_id: product.id,
    amount_kobo: product.price_kobo, currency: "NGN", status: "pending",
  });

  const { authorization_url } = await initialize({
    email: user.email, amount: product.price_kobo, currency: "NGN", reference,
    callback_url: `${siteUrl()}/payment/return`,          // Paystack adds ?reference=...
    metadata: { payment_reference: reference },
  });
  redirect(authorization_url);
}
```

For the popup (`@paystack/inline-js`), initialize on the server the same way and give the popup the `access_code`; the popup's success callback only tells the page to call `confirmPayment`, it never marks anything paid.

## confirmPayment (the one place a payment counts)

```ts
type Confirm = "recorded" | "already" | "pending" | "failed" | "mismatch" | "unknown" | "error";

const STILL_GOING = new Set(["ongoing", "pending", "processing", "queued"]);

export async function confirmPayment(reference: string): Promise<Confirm> {
  if (!/^ord_[a-f0-9]{32}$/.test(reference)) return "unknown";   // only our own references
  let tx;
  try { tx = await verify(reference); } catch { return "error"; }

  if (tx.status !== "success") return STILL_GOING.has(tx.status) ? "pending" : "failed";

  // The database function checks amount, currency and reference against the
  // pending row and records it once. It returns 'recorded', 'already' or 'mismatch'.
  const { data, error } = await db.rpc("record_payment", {
    p_reference: tx.reference, p_amount_kobo: tx.amount, p_currency: tx.currency,
    p_transaction_id: String(tx.id), p_paid_at: tx.paid_at,
  });
  if (error) return "error";
  return data as Confirm;
}
```

Whatever payment unlocks (access, a booking, credits, a receipt email) happens only when the result is `recorded`, so it happens once. `already` means it was done before.

## The return page

```tsx
// app/payment/return/page.tsx — reads ?reference=, calls confirmPayment, shows a state.
// recorded / already → "Payment received" and the next step.
// pending → "We're still confirming your payment. This page will update; we'll also email you."
// failed → "The payment didn't go through. You haven't been charged." + Try again.
// mismatch / unknown / error → a calm message and how to get help, never "paid".
```

Make the page safe to refresh and to open twice. If the project uses Cache Components or static rendering, keep this page dynamic.

## The webhook

```ts
// app/api/paystack/webhook/route.ts
import { createHmac, timingSafeEqual } from "node:crypto";

const MAX_BYTES = 256 * 1024;

export async function POST(request: Request) {
  const raw = await request.text();                     // the raw body: needed for the signature
  if (raw.length > MAX_BYTES) return new Response("Too large", { status: 413 });

  const signature = request.headers.get("x-paystack-signature") ?? "";
  const expected = createHmac("sha512", process.env.PAYSTACK_SECRET_KEY!).update(raw).digest("hex");
  const valid = signature.length === expected.length &&
    timingSafeEqual(Buffer.from(signature), Buffer.from(expected));
  if (!valid) return new Response("Invalid signature", { status: 401 });   // before parsing or saving anything

  const event = JSON.parse(raw) as { event: string; data: { id?: number; reference?: string } };

  const key = { event: event.event, providerId: String(event.data.id ?? "") };
  if (await db.webhookEvents.exists(key)) return new Response("ok");   // handled before: acknowledge

  if (event.event === "charge.success" && event.data.reference) {
    const result = await confirmPayment(event.data.reference);         // verifies with Paystack again
    if (result === "error") return new Response("Try again", { status: 503 }); // Paystack retries
  }
  if (event.event === "refund.processed") {
    // mark the payment refunded and undo what it unlocked, per the person's rules,
    // written so running it twice changes nothing the second time
  }

  await db.webhookEvents.insertIgnoringDuplicates(key);  // only once it's handled
  return new Response("ok");                             // 200 quickly; do slow work after
}
```

- Read the body with `request.text()` once; don't parse JSON before the signature check (re-serialised JSON won't match).
- Store an event as handled **after** handling it, never before: if handling fails and you've already stored it, Paystack's retry is skipped and the payment is lost. Because the record function and the refund handler are idempotent, two copies arriving at once are harmless.
- Return `200` for events you don't handle, so Paystack stops retrying them.
- If `confirmPayment` errors, return a `5xx` so Paystack retries later.
- The webhook route must not require sign-in, and must be excluded from any middleware or proxy redirect.

## Deposits and balances

Treat each part as its own payment with its own reference and amount, linked to one order. The order is "deposit paid" after the first is recorded and "paid in full" after the second. The balance amount comes from the order, never the browser.
