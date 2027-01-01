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

### 3. Fail-Closed `Paddle-Signature` Verification + Dual Idempotency
```python
# Verify raw bytes against ts=<unix>;h1=<hex> (supports multiple h1 values during key rotation)
signed_payload = f"{ts_str}:".encode("utf-8") + raw_body
expected = hmac.new(webhook_secret.encode("utf-8"), signed_payload, hashlib.sha256).hexdigest().lower()
ok = any(hmac.compare_digest(expected, cand) for cand in h1_signatures)
```
- Fail closed: return `HTTP 503` if `PADDLE_WEBHOOK_SECRET` is unset, `HTTP 401` on invalid/expired timestamp (`> 300s`).
- Fulfill Top-Ups ONLY on `transaction.completed` (NOT `transaction.paid`).
- Enforce BOTH atomic `paddle_webhook_events(event_id PRIMARY KEY)` claim (`INSERT ... ON CONFLICT DO NOTHING`) AND a per-`(tenant_id, transaction_id)` check (`topup_usd_granted > 0`) before granting credits.
- Guard out-of-order subscription webhooks by comparing `occurred_at < last_event_at`, and NEVER downgrade/suspend admin VIP `plan_tier='exempt'` tenants.

### 4. Required CSP & Domain Approval Wording
- Allow `https://cdn.paddle.com`, `https://sandbox-cdn.paddle.com` (required for Sandbox `paddle.css`!), `https://public.profitwell.com`, `https://*.paddle.com`, `https://buy.paddle.com`, `https://sandbox-buy.paddle.com`, and `https://*.profitwell.com` on `/billing`.
- Include explicit Paddle.com Merchant of Record disclosure in `/terms` and `/privacy` plus a visible 14-day `/refund` page before submitting the domain under Paddle **My account → Settings → Payments → Website approval**.

---

## ⚠️ Pitfalls

- **Never pass float amounts to Paddle Billing v2:** `unit_price.amount` MUST be a string of integer minor units (`"1333"` for `$13.33`), never `"13.33"` or `13.33`.
- **Sandbox `paddle.css` CSP block:** In Sandbox mode (`Paddle.Environment.set("sandbox")`), Paddle.js dynamically injects `https://sandbox-cdn.paddle.com/paddle/v2/assets/css/paddle.css`; omitting `https://sandbox-cdn.paddle.com` from `style-src` blocks checkout styles.
- **Stale cross-environment `customer_id`:** After cutting over from Sandbox to Production, a stored Sandbox `ctm_...` causes `POST /transactions` to fail with `HTTP 400 bad_request`. Auto-retry once without `customer_id` when Paddle returns `400/404`.
- **Never parse JSON before verifying `Paddle-Signature`:** Always read exact raw HTTP request bytes first.
- **Avoid the "Locked-Out Buyer" Deadlock:** Keep `/billing` / `/upgrade` commands reachable even after `trial_expired` or Paddle cancellation suspension so customers can pay and immediately reactivate.
- **B2B Tax ID Pre-fill in Egypt/KSA/UAE (B2C-Only VAT):** Paddle charges `14%` (EG), `15%` (SA), `5%` (AE), and `10%` (BH) on B2C only. To pre-fill B2B Tax IDs (`9` digits EG, `15` digits SA/AE/BH) in `Paddle.Checkout.open({ transactionId, customer })`, nest `business: { name, taxIdentifier }` **inside** `customer` alongside `email` and `address: { countryCode }`, and omit `customer_id` on the draft transaction whenever falling back from server-side `POST /customers/{id}/businesses` (`403`).

---

## Verification

- Verified live against `https://developer.paddle.com/concepts/sell/supported-currencies` and `https://developer.paddle.com/webhooks/signature-verification` (`HTTP 200 OK`).
- Covered by unit + FastAPI HTTP integration tests in `odoo stander v2/tests/test_paddle_billing.py`.
