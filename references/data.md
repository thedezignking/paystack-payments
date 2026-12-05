# The data

Postgres / Supabase shapes. Adapt names to the project (an `orders` table may already exist). Every change goes through a migration.

## Tables

```sql
create table public.payments (
  id              uuid primary key default gen_random_uuid(),
  reference       text not null unique,                 -- ours, sent to Paystack
  user_id         uuid references auth.users (id) on delete set null,
  order_id        uuid,                                  -- or product_id / booking_id: what is being paid for
  amount_kobo     bigint not null check (amount_kobo > 0),   -- whole kobo, never a decimal
  currency        text not null default 'NGN' check (currency in ('NGN')),
  status          text not null default 'pending'
                  check (status in ('pending', 'paid', 'failed', 'refunded')),
  transaction_id  text unique,                           -- Paystack's id, once paid
  paid_at         timestamptz,
  created_at      timestamptz not null default now()
);

create table public.payment_events (                      -- each webhook event, once
  event           text not null,
  provider_id     text not null,
  received_at     timestamptz not null default now(),
  primary key (event, provider_id)
);

alter table public.payments       enable row level security;
alter table public.payment_events enable row level security;
```

Access rules: the server writes through the service role. If customers read their own payments from the browser, add only a `select` policy on `payments` for `user_id = (select auth.uid())`. No insert, update or delete policies for users: payments change only on the server.

Add the other currencies to the check only if the person sells in them (USD, GHS and others are in their own subunit, e.g. cents).

## The record function

One function decides, in one transaction, whether a verified payment counts. Idempotent: calling it twice with the same payment changes nothing the second time.

```sql
create or replace function public.record_payment(
  p_reference text, p_amount_kobo bigint, p_currency text,
  p_transaction_id text, p_paid_at timestamptz
) returns text
language plpgsql
security definer
set search_path = ''
as $$
declare
  v public.payments;
begin
  select * into v from public.payments where reference = p_reference for update;
  if not found then return 'unknown'; end if;
  if v.status = 'paid' then return 'already'; end if;
  if v.amount_kobo <> p_amount_kobo or v.currency <> p_currency then return 'mismatch'; end if;

  update public.payments
     set status = 'paid', transaction_id = p_transaction_id, paid_at = coalesce(p_paid_at, now())
   where id = v.id;

  -- Grant what the payment unlocks here, in the same transaction, if it's a database change
  -- (e.g. update orders set status = 'paid' where id = v.order_id).

  return 'recorded';
end;
$$;

revoke execute on function public.record_payment(text, bigint, text, text, timestamptz) from public, anon, authenticated;
grant execute on function public.record_payment(text, bigint, text, text, timestamptz) to service_role;
```

- `for update` locks the row, so the return page and the webhook arriving together can't both record it.
- A `mismatch` is never recorded as paid; log it (without personal data) and tell the person: it means someone paid a different amount than the order.
- The grants mean only the server can call it.

Without Supabase, do the same in the project's database layer: one transaction, lock the row, check, update, return the outcome.
