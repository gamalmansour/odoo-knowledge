# Zero-Install Odoo Notifications (`mail.notification` / `mail.activity`) & Real-Time `base.automation` Webhooks

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-09                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `mail.notification`, `mail.activity`, `mail.message`, `base.automation`, `webhook`, `zero-install`, `json-rpc`, `notifications`

---

## Problem

When building an external assistant or messaging bridge (Telegram / WhatsApp) that integrates with **Odoo Online, Odoo.sh, or VPS (v15–v19)** without installing a custom Odoo addon, developers frequently run into three traps when trying to surface Odoo notifications:

1. Querying `mail.notification` by `user_id` fails because `mail.notification` links to `res_partner_id` (not `res.users.id`).
2. Non-admin Odoo users may hit an `AccessError` reading `mail.notification` directly, breaking inbox polling if no fallback exists.
3. Polling without a cursor or deduplication floods users with hundreds of historical unread notifications or repeats overdue `mail.activity` alerts on every cycle, while Odoo 17–19 `base.automation` Webhook actions typically send a static header/Bearer token rather than custom Python HMAC signatures.

## Root Cause

- In Odoo's `mail` architecture (`v15–v19`):
  - **Inbox / Chatter notifications (`mail.notification`)** are keyed by `res_partner_id` (`res.users.partner_id`), `is_read = False`, and `notification_type = 'inbox'`, with message content stored on `mail_message_id` (`mail.message`) as raw HTML (`body`).
  - **Scheduled Activities (`mail.activity`)** are keyed by `user_id` (`res.users.id`) and `date_deadline`, and are completed via `action_feedback([activity_id], feedback=...)`.
  - **Odoo 17–19 Automated Actions (`base.automation`)** include a native **Send Webhook Notification** action that pushes JSON payloads (`_model`, `_id`, `display_name`, `state`, `amount_total`, `partner_id`, `user_id`) in real time with zero RPC polling load.

## Solution ✅

### 1. Zero-Install Inbox & Activity Reading (v15–v19)

1. Resolve and cache `partner_id` from `res.users.search_read([['id', '=', uid]], fields=['partner_id'])`.
2. Query `mail.notification` with:
   ```python
   domain = [
       ["res_partner_id", "=", partner_id],
       ["is_read", "=", False],
       ["notification_type", "=", "inbox"],
   ]
   if since_id > 0:
       domain.append(["id", ">", since_id])
   ```
3. Batch-fetch unique `mail_message_id` records from `mail.message` in ONE RPC (`fields=["id", "subject", "body", "author_id", "model", "res_id", "record_name", "date"]`) and sanitize HTML into clean plain text.
4. If `mail.notification` raises `AccessError`, fall back gracefully to `mail.message.search_read([["needaction", "=", True]])`.
5. Query `mail.activity` with `[["user_id", "=", uid], ["date_deadline", "<=", cutoff_date]]`. Mark notifications read via `mail.notification.write([[notif_id], {"is_read": True}])` and complete activities via `mail.activity.action_feedback([[activity_id]], {"feedback": "..."})`.

### 2. Safe Incremental Polling & Deduplication

- Persist a per-user cursor (`last_notif_id`, `cursor_initialized`) and an atomic delivery log with `UNIQUE(tenant_id, channel, channel_user_id, source_type, external_id)`.
- On the first poll (`cursor_initialized=False`), cap initial delivery (e.g., `max_initial_backfill=3`) and advance `last_notif_id` to the highest seen ID.
- Deduplicate overdue/today `mail.activity` reminders per local calendar day (`act:<activity_id>:<YYYY-MM-DD>`).
- Enforce per-tenant RPC headroom (e.g., skip polling when >70% of `minute_rpc_budget` is consumed) and per-user Quiet Hours in `ZoneInfo(user.tz)`.
- On **Meta WhatsApp Cloud API**, track `last_inbound_at` and enforce the 24-hour customer-service window (free-form/interactive inside 24h; approved Utility Template outside 24h).

### 3. Real-Time Odoo Webhook Receiver (Two-Pass Auth)

- Accept `POST /webhook/odoo/{tenant_id}`.
- Apply **Two-Pass Compatibility**:
  - When a tenant/global webhook secret is configured: verify either HMAC-SHA256 (`X-Secret-Voice-Signature` / `X-Hub-Signature-256`) OR constant-time token (`X-Odoo-Webhook-Secret` / `Authorization: Bearer <secret>`).
  - When no secret is configured yet: log a warning and run in compatible fallback mode so live channels never break with 401.
- Enforce strict tenant isolation: if explicit `target_user_ids` / `target_logins` match no linked user in that tenant, deliver to `0` recipients — never fall back to broadcasting to other employees.

## ⚠️ Pitfalls

- **Raw HTML & Markdown leakage:** `mail.message.body` and `mail.activity.note` contain HTML tags and entities (`<p>`, `<br/>`, `&amp;`, `&nbsp;`); always strip HTML before sending to Telegram/WhatsApp.
- **Circular imports in Python packages:** Keep notification helper/service packages (`notifications/service.py`) decoupled from multi-tenant routers (`tenant_router.py`), and avoid eagerly importing router-dependent modules inside `notifications/__init__.py`.
- **Cross-user privacy leak on webhooks:** Never broadcast an event to all tenant users when explicit `target_user_ids` or `target_logins` were provided and matched nobody.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_notifications.py -v
```

## References

- `odoo stander v2/secret_voice/core/notifications/service.py`
- `odoo stander v2/secret_voice/core/notifications/poller.py`
- `odoo stander v2/secret_voice/core/notifications/webhook.py`
