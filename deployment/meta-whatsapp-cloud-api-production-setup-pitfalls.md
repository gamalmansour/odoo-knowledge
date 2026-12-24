# Meta WhatsApp Cloud API Production Setup Pitfalls (`subscribed_apps`, `PENDING` Test Number Registration & System User Naming)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | deployment                                 |
| Odoo Versions | All                                        |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-24                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `whatsapp`, `meta_cloud_api`, `webhook`, `subscribed_apps`, `system_user`, `deployment`

---

## Problem

When integrating an Odoo/FastAPI backend with **Meta WhatsApp Cloud API** (`v21.0+`):
1. Clicking **Verify and save** on the App Dashboard webhook (`GET /webhook/whatsapp`) and clicking **Test** succeeds (`HTTP 200 OK`), **yet real WhatsApp messages sent from a user's phone NEVER reach the webhook** (zero `POST /webhook/whatsapp` logs).
2. Creating a Permanent **System User** in Meta Business Settings fails with:
```
Name Not Allowed: You choose an invalid System User name. Please choose another.
```
3. A brand-new Meta Cloud API phone number (including the free `+1 555-...` Test Number) appears verified in the dashboard, yet Graph API reports `"status": "PENDING"` and `"platform_type": "NOT_APPLICABLE"`, silently dropping inbound messages.

## Root Cause

Meta separates **App-level webhook configuration**, **WABA-level app subscription**, and **Phone Number Cloud API registration** into three independent layers:
1. Configuring Callback URL + subscribing `messages` on `developers.facebook.com` only binds the App (`GET /{APP_ID}/subscriptions`). It does **not** automatically subscribe the WhatsApp Business Account (`WABA`) to the App (`GET /{WABA_ID}/subscribed_apps` only shows Meta's internal `WA DevX Webhook Events 1P App`).
2. A new Cloud API phone number remains in `status: "PENDING"` / `platform_type: "NOT_APPLICABLE"` until explicitly registered via `POST /{PHONE_NUMBER_ID}/register` with a 6-digit PIN.
3. Meta enforces Facebook name-policy filters on Business Settings System User names, rejecting words such as `Bot`, `Secret`, `Admin`, `Official`, or `WhatsApp`.

## Solution ✅

### 1. Audit Business Portfolios First & Use a Neutral System User Name
- Before creating the Meta App, audit all Business Portfolios (`business.facebook.com/settings`) for verified domain/website, active payment method, Pages, and existing WABAs to avoid attaching the App to an empty duplicate portfolio.
- Create an **Admin** System User with a clean neutral name (e.g., `TSS Cloud Gateway`), assign Full Control on both the **App** and the **WABA**, and generate a **Never-expiring** token with `whatsapp_business_management` and `whatsapp_business_messaging`.

### 2. Explicitly Subscribe the WABA to the App
```bash
# Check current WABA app subscriptions
curl -s "https://graph.facebook.com/v21.0/${WABA_ID}/subscribed_apps" \
  -H "Authorization: Bearer ${WHATSAPP_ACCESS_TOKEN}"

# Subscribe your App to the WABA (required for real inbound webhooks!)
curl -s -X POST "https://graph.facebook.com/v21.0/${WABA_ID}/subscribed_apps" \
  -H "Authorization: Bearer ${WHATSAPP_ACCESS_TOKEN}"
# Expected: {"success":true}
```

### 3. Activate the Phone Number (`PENDING` -> `CONNECTED` / `CLOUD_API`)
```bash
# Check current status & webhook binding
curl -s "https://graph.facebook.com/v21.0/${PHONE_NUMBER_ID}?fields=display_phone_number,status,platform_type,quality_rating,webhook_configuration" \
  -H "Authorization: Bearer ${WHATSAPP_ACCESS_TOKEN}"

# Register on Cloud API (moves status from PENDING -> CONNECTED, platform_type -> CLOUD_API)
curl -s -X POST "https://graph.facebook.com/v21.0/${PHONE_NUMBER_ID}/register" \
  -H "Authorization: Bearer ${WHATSAPP_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"messaging_product":"whatsapp","pin":"123456"}'
```

### 4. Publish the App & Initiate the First Test Thread
- Fill **App Domains**, **Privacy Policy URL**, **Terms of Service URL**, **Data Deletion URL**, and **Category** in **App Settings -> Basic**, then click **Publish** (unpublished apps only deliver dashboard test webhooks).
- For Meta's free `+1 555-...` Test Number, whitelist the recipient phone in **API Setup -> To -> Manage phone number list** (5-digit OTP) and send the `hello_world` template via `POST /{PHONE_NUMBER_ID}/messages` to open the chat thread; replying inside that thread delivers real inbound `POST /webhook/whatsapp` events immediately.

## ⚠️ Pitfalls

- **Dashboard "Test" button false confidence:** Meta's `Send to server` button tests the App callback URL directly and bypasses BOTH `/{WABA_ID}/subscribed_apps` and phone `status == CONNECTED`. Always verify all three via Graph API.
- **Short HTTP timeout on `/register`:** Meta's first-time `POST /{PHONE_NUMBER_ID}/register` call can take 10–15 seconds; use a `>= 30s` client timeout and re-query `GET /{PHONE_NUMBER_ID}?fields=status,platform_type` if a timeout occurs.
- **Strict HMAC-SHA256 (`SV_STRICT_WEBHOOK_AUTH=1`):** Never forget `WHATSAPP_APP_SECRET` in `.env` when strict webhook auth is enabled, and recreate containers (`docker compose up -d --force-recreate`) so updated `.env` values load into running workers.
- **Multi-worker `wamid` dedup & RAM OOM trap:** Meta retries webhooks with at-least-once delivery; in-memory `wamid` caches fail across multiple Uvicorn workers (`SV_PORTAL_WORKERS > 1`). Use a shared DB table (`PRIMARY KEY (channel, message_id)` with `ON CONFLICT DO NOTHING` + periodic TTL prune), and skip eager `faster-whisper` (~500 MB/worker) startup preload when cloud STT is primary.
- **Hard Meta Interactive & Template payload limits (`HTTP 400`):** Reply button titles are capped at **20 chars** and MUST be unique within the same message (duplicates trigger HTTP 400); upgrade `> 3` options to Interactive Lists (`type: "list"`, max 10 rows, 24-char title + 72-char description); interactive body caps at 1024 chars; template parameters forbid `\n`, `\t`, and `4+` consecutive spaces (`code=132018`), and unapproved template language codes fail with `code=132001`.
- **24-hour Customer Service Window freshness:** Any user-initiated inbound interaction — including initial OTP linking (`SV-XXXXXX`) AND interactive button/list replies — opens/refreshes Meta's 24h window; always call `touch_user_inbound_activity()` on both message handlers and callback handlers, and always read `HTTPError.read()` JSON body + log `value.statuses` with `status == "failed"` to surface real Meta error codes (`131047`, `190`, `132001`, `132018`).

## Verification

1. `GET /v21.0/{WABA_ID}/subscribed_apps` lists your App ID.
2. `GET /v21.0/{PHONE_NUMBER_ID}?fields=status,platform_type,quality_rating,webhook_configuration` returns `"status": "CONNECTED"`, `"platform_type": "CLOUD_API"`, `"quality_rating": "GREEN"`, and your HTTPS callback URL.
3. Sending `hello_world` returns `HTTP 200` + triggers `POST /webhook/whatsapp` `200 OK` status callbacks (`sent`/`delivered`/`read`), and replying from WhatsApp triggers live inbound processing + bot reply with zero errors.
