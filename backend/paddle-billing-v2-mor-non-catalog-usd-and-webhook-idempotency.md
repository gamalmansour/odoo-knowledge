# Paddle Billing v2 SaaS Integration: Non-Catalog Dynamic USD Pricing, Fail-Closed Webhooks & Double-Credit Prevention

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | All                                        |
| Severity      | 🔴 Critical                                |
| Last Verified | 2027-01-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `paddle`, `billing`, `mor`, `webhook`, `hmac-sha256`, `idempotency`, `saas`, `non-catalog`, `csp`, `usd`, `fastapi`

---

## Problem

> Integrating Paddle Billing v2 (Merchant of Record) with a multi-market SaaS platform (displaying local EGP/SAR/AED/USD prices plus an interactive per-seat volume calculator) introduces four common production traps:
> 1. Attempting to bill `EGP`, `SAR`, or `AED` directly fails because Paddle Billing does not support those currencies at checkout.
> 2. Creating static Catalog Price IDs for every seat band, billing cycle, usage tier, and market explodes into 100+ fragile Price IDs.
> 3. Fulfilling one-time credit top-ups on both `transaction.paid` and `transaction.completed` (or without `transaction_id` deduplication) causes **double credit grants** because Paddle emits distinct `event_id` values for each lifecycle step of the same transaction.
> 4. Strict CSP headers (`default-src 'self'`) silently block Paddle.js overlay checkouts (`sandbox-buy.paddle.com` / `buy.paddle.com`).

---

## Root Cause

- **Currency Support:** Paddle Billing settles in ~30 supported currencies (including `USD`, `EUR`, `GBP`) and excludes `EGP`, `SAR`, and `AED`.
- **Dynamic Seat Pricing:** Client-side price selection cannot be trusted; dynamic quotes must be created server-side via `POST /transactions` using inline non-catalog `price` objects linked to a small fixed set of Catalog `product_id`s.
- **Webhook Delivery Semantics:** Paddle retries webhooks on timeouts and fires separate events (`transaction.paid` then `transaction.completed`) for the same payment.

---

## Solution ✅

### 1. Convert Local Prices to Integer USD Cents Server-Side (`Decimal ROUND_HALF_UP`)
```python
from decimal import Decimal, ROUND_HALF_UP

def convert_local_to_usd_cents(local_amount: float, rate_per_usd: float) -> int:
    usd_val = Decimal(str(local_amount)) / Decimal(str(rate_per_usd))
    cents = int((usd_val * Decimal("100")).quantize(Decimal("1"), rounding=ROUND_HALF_UP))
    return max(100, cents)
```

### 2. Use 3 Catalog Products + Server-Side Non-Catalog `POST /transactions`
Create only 3 Products (`Solo`, `Company`, `AI Top-Up`, `tax_category="saas"`), then call `POST /transactions` server-side with inline `price` (`tax_mode: "external"`, `unit_price: {"amount": str(unit_usd_cents), "currency_code": "USD"}`, optional `billing_cycle`) and signed `custom_data` (`sv_sig` HMAC tag). Return the resulting `txn_...` ID to `Paddle.Checkout.open({ transactionId })`.

### 3. Fail-Closed `Paddle-Signature` Verification, Server-Authoritative Intent & Retryable Idempotency
```python
# Verify raw bytes against ts=<unix>;h1=<hex> (reject non-ASCII/oversized headers with 401, never 500)
signed_payload = f"{ts_str}:".encode("utf-8") + raw_body
expected = hmac.new(webhook_secret.encode("utf-8"), signed_payload, hashlib.sha256).hexdigest().lower()
ok = any(hmac.compare_digest(expected, cand) for cand in h1_signatures)
```
- **Never fall back to `signed_custom_data` for untracked transactions (Anti-Substitution):** A buyer can open a `$60` draft transaction, read its legitimately server-signed `sv_sig` `custom_data` from Paddle's checkout API response, and paste that valid `custom_data` onto a new `$5` browser-created transaction! Therefore, NEVER accept untracked `transaction_id`s on `transaction.completed` (`rejected:untracked_transaction`), and on `subscription.activated` resolve strictly via a single-use server `paddle_transactions` row (`transaction_id` or `checkout_nonce`) AND verify `items[].price.unit_price.amount * quantity >= expected_amount_cents`.
- **Lock `price.quantity` AND verify paid amounts:** Set inline `price.quantity = {"minimum": N, "maximum": N}` in `POST /transactions` (verified live on Paddle Sandbox: Paddle rejects quantity downgrades with `400 transaction_item_quantity_out_of_range`), AND verify `currency == "USD"`, `paid_qty >= expected_quantity`, and `paid_subtotal_cents >= expected_amount_cents` before granting seats or credits.
- **Single-Transaction Top-Up Credit + Crash-Safe HTTP 503 Webhook Claim:** Update `paddle_transactions.topup_usd_granted` AND insert into `usage_ledger` inside ONE atomic SQL transaction (`claim_and_credit_paddle_topup`) so a mid-flight failure never loses paid credits on retry. In `claim_paddle_webhook_event_status`, distinguish `'in_progress'` (`status='processing'` not yet stale) from `'duplicate'` (`processed`/`ignored`/`rejected`) and return **`HTTP 503`** (`Retry-After: 60`) for `'in_progress'` (NEVER `200 duplicate`, which stops Paddle's 1-minute retry after a worker crash!), reclaiming stale crashed rows after `120s`.
- **Schema Migration Order (CRITICAL for Production Upgrades):** ALWAYS execute `CREATE TABLE IF NOT EXISTS` → `ALTER TABLE ADD COLUMN` migrations → `CREATE INDEX IF NOT EXISTS` in that strict order (`paddle_schema.py`). Running `CREATE INDEX` on a newly added column (`checkout_nonce`) BEFORE `_migrate_paddle_columns()` passes on fresh in-memory test DBs but crashes startup (`no such column`) on every pre-existing production DB! Always add an automated legacy-schema upgrade test.
- **Apply Policy BEFORE Persisting Subscription + Explicit Block Flags:** Always call `update_tenant_policy()` BEFORE `upsert_paddle_subscription()` so a transient DB error during an upgrade/downgrade never poisons `existing_sub` before retry. Store admin/dispute bans in explicit DB boolean flags (`admin_blocked`, `dispute_blocked`) rather than parsing `block_reason` text.
- **Authoritative Customer Portal Email Ownership (`paddle_portal_auth.py`):** Count shared `paddle_customer_id` across BOTH `paddle_subscriptions` AND `paddle_transactions` (`UNION`); fetch Paddle's live `customer.email` via `GET /customers/{id}` **strictly fail-closed** (NEVER fall back to self-entered B2B form `customer_email`, and NEVER bypass OTP via self-hosted `odoo_login` which an attacker controls); use an atomic single-statement SQL OTP attempt counter (`consume_portal_otp_attempt` with `WHERE portal_otp_attempts < 5`) + per-tenant rate limits to stop 30-thread brute-force races; hide the portal button when `SV_SMTP_HOST` is unconfigured; strip internal auth/flag fields from `/api/billing/status` JSON.
- **Refund Cancel Durability & Dashboard Seat Adjustments:** On approved full subscription refund, check `has_newer_completed_subscription_tx()` so refunding an old invoice does not kill a newer paid month; mark `paddle_status='refunded'`, set `paddle_cancel_pending=1`, and re-raise transient Paddle `cancel_subscription` errors (`HTTP 500`) so Paddle retries until confirmed canceled. Enforce strict `server_tx` amount/quantity verification on initial checkouts while allowing Paddle Dashboard seat adjustments (`12 -> 10` / `10 -> 15`) on already-tracked `tracked_sub` updates, and auto-cancel superseded active subscriptions if two checkout tabs are paid concurrently.

### 4. Required CSP & Domain Approval Wording
- Allow `https://cdn.paddle.com`, `https://sandbox-cdn.paddle.com` (required for Sandbox `paddle.css`!), `https://public.profitwell.com`, `https://*.paddle.com`, `https://buy.paddle.com`, `https://sandbox-buy.paddle.com`, and `https://*.profitwell.com` on `/billing`.
- Include explicit Paddle.com Merchant of Record disclosure in `/terms` and `/privacy` plus a visible 14-day `/refund` page before submitting the domain under Paddle **My account → Settings → Payments → Website approval**.

---

## ⚠️ Pitfalls

- **Browser `Paddle.Checkout.updateCheckout` Tampering (CRITICAL):** Paddle intentionally lets client JS overwrite `customData` on draft transactions. Relying on `custom_data` without server-stored `paddle_transactions` intent or mandatory HMAC verification lets a buyer pay `$10` for a Solo plan and activate a 49-seat Company plan or hijack another `tenant_id`.
- **Unbounded Inline `price.quantity`:** Omitting `quantity: {"minimum": N, "maximum": N}` on inline non-catalog prices lets buyers edit seat quantity down to `1` in checkout while retaining original `custom_data`.
- **Swallowing Failed Webhooks as Duplicates:** Inserting `event_id` into `paddle_webhook_events` before processing without allowing re-claim on `status='error'` causes permanent payment loss whenever a transient DB lock occurs during webhook delivery.
- **Pre-Payment Customer Lookup by Unverified Email:** Calling `GET /customers?email=...` and attaching `POST /customers/{id}/businesses` before payment lets an unauthenticated buyer mutate another customer's Paddle business/tax record and inherit their Customer Portal session.
- **Never pass float amounts to Paddle Billing v2:** `unit_price.amount` MUST be a string of integer minor units (`"1333"` for `$13.33`), never `"13.33"` or `13.33`.
- **Sandbox `paddle.css` CSP block:** In Sandbox mode (`Paddle.Environment.set("sandbox")`), Paddle.js dynamically injects `https://sandbox-cdn.paddle.com/paddle/v2/assets/css/paddle.css`; omitting `https://sandbox-cdn.paddle.com` from `style-src` blocks checkout styles.
- **Stale cross-environment `customer_id`:** After cutting over from Sandbox to Production, a stored Sandbox `ctm_...` causes `POST /transactions` to fail with `HTTP 400 bad_request`. Auto-retry once without `customer_id` when Paddle returns `400/404`.
- **Never parse JSON before verifying `Paddle-Signature`:** Always read exact raw HTTP request bytes first, and guard `.isascii()` so non-ASCII headers/tokens return `401` rather than crashing `hmac`/HTTP handling with `500`.
- **B2B Tax ID Pre-fill in Egypt/KSA/UAE (B2C-Only VAT):** Paddle charges `14%` (EG), `15%` (SA), `5%` (AE), and `10%` (BH) on B2C only. Reject all-identical dummy IDs (`000000000`). Pre-fill via Paddle.js `Paddle.Checkout.open({ transactionId, customer: { email, address: { countryCode }, business: { name, taxIdentifier } } })` without mutating existing Paddle customer records pre-payment.

---

## Verification

- Verified live against `https://developer.paddle.com/concepts/sell/supported-currencies`, `https://developer.paddle.com/webhooks/signature-verification`, and live Paddle Sandbox (`POST /transactions` with `price.quantity = {minimum: 12, maximum: 12}` rejecting `PATCH` downgrade to `1` with `HTTP 400 transaction_item_quantity_out_of_range`).
- Covered by unit, FastAPI HTTP, concurrency, and red-team security regression suites in `odoo stander v2/tests/test_paddle_billing.py` and `odoo stander v2/tests/test_paddle_security_audit.py`.
