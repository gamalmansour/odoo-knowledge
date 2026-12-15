# Zero-Install Odoo Notifications (`mail.notification` / `mail.activity`) & Real-Time `base.automation` Webhooks

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `mail.notification`, `mail.activity`, `mail.message`, `base.automation`, `webhook`, `zero-install`, `json-rpc`, `notifications`, `i18n`, `gender`, `hr.employee`, `res.partner.title`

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
5. **Two distinct `mail.activity` streams (CRITICAL for real-time alerts):**
   - **New-Activity Creation Stream (every 15s):** Query `[["user_id", "=", uid], ["id", ">", last_activity_id]]` ordered by `id asc` with **NO `date_deadline` filter** (fields: `id, summary, note, activity_type_id, res_model, res_id, res_name, date_deadline, create_uid, create_date`). Seed `last_activity_id` to `max(id)` on first run (`activity_cursor_initialized=False`) so old backlog never floods. Deduplicate via `("mail_activity", f"act_new:{activity_id}")` and share the **exact same key** with `base.automation` webhooks on `mail.activity` so `<1s` webhook + `15s` poller never double-send.
   - **Daily Due/Overdue Reminder Stream (throttled every ~10m or on local date rollover):** Query `[["user_id", "=", uid], ["date_deadline", "<=", cutoff_date]]` and deduplicate via `act:<activity_id>:<YYYY-MM-DD>`.
   - Mark notifications read via `mail.notification.write([[notif_id], {"is_read": True}])` and complete activities via `mail.activity.action_feedback([[activity_id]], {"feedback": "..."})`.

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

### 4. Gender-Aware 6-Language i18n & ACL-Safe `hr.employee.gender` Extraction

- **ACL-Safe Gender Extraction during Zero-Install Onboarding:**
  - In Odoo 15–19, `hr.employee.gender` is frequently restricted to `hr.group_hr_user`, so fetching `gender` in the same `search_read` call as `name` / `department_id` / `job_title` can crash onboarding with `AccessError`.
  - Always isolate `hr.employee.search_read(..., fields=["gender"])` in its own `try/except` block, and fall back to `res.users.partner_id -> res.partner.title` (`Mrs.`, `Madame`, `Señora`, `Signora`, `Frau`, `أستاذة`, `Mr.`, `Monsieur`, `Señor`, `Signore`, `Herr`, `أستاذ`; ambiguous `Dr.`/`Prof.` -> `""`).
  - Persist `user_links.gender` (`'male'`, `'female'`, or `''` neutral/auto) with conflict-preserving upsert (`CASE WHEN excluded.gender != '' THEN excluded.gender ELSE user_links.gender END`), allow manual override via `/gender [male|female|auto]`, and allow unambiguous first-person self-reference detection (`أنا عايزة`, `estoy segura`, `je suis prête`, `sono sicura`) while ignoring 3rd-person mentions.
- **3-Tier Catalog & Prompt Compaction Survival (`ar`, `en`, `es`, `fr`, `de`, `it`):**
  - Maintain `_CATALOG` (default/masculine), `_CATALOG_FEM` (feminine overrides), and `_CATALOG_NEUTRAL` (gender-neutral overrides when `gender == ""`) with automated 6-language key + `{placeholder}` parity and strict register enforcement (`de`=Sie, `fr`=vous, `es`=tú, `it`=tu).
  - Prefix single-line LLM gender rules with `جنس المستخدم:` (`ar`) / `User Gender:` (non-`ar`) and whitelist both prefixes in `_compact_system_for_local()` so prompt compaction never strips gender instructions.
  - Thread `gender=link.get("gender")` through on-demand `/notifications`, background `NotificationPoller` (instant activity push, inbox alerts, morning digest), and real-time `OdooWebhookNotificationReceiver`.

## ⚠️ Pitfalls

- **Raw HTML & Markdown leakage:** `mail.message.body` and `mail.activity.note` contain HTML tags and entities (`<p>`, `<br/>`, `&amp;`, `&nbsp;`); always strip HTML before sending to Telegram/WhatsApp.
- **Circular imports in Python packages:** Keep notification helper/service packages (`notifications/service.py`) decoupled from multi-tenant routers (`tenant_router.py`), and avoid eagerly importing router-dependent modules inside `notifications/__init__.py`.
- **Cross-user privacy leak on webhooks:** Never broadcast an event to all tenant users when explicit `target_user_ids` or `target_logins` were provided and matched nobody.
- **Backlog masking & future-deadline blind spot on `mail.activity`:** Polling `mail.activity` ONLY with `[["date_deadline", "<=", today]]`, `order="date_deadline asc"`, `limit=15` silently misses BOTH (a) brand-new activities with future deadlines (e.g. a leave approval for next week) AND (b) brand-new activities sitting behind >15 older overdue items! Always use a separate `id > last_activity_id` cursor stream for instant creation alerts.
- **Cross-container RAM memory staleness:** When a separate `notifications` / `portal` container pushes an activity alert and writes `conversation_turns` to PostgreSQL, a bot container holding an in-memory entity cache MUST merge the newest DB-persisted `ent[...]` markers ahead of RAM so immediate user follow-ups ("approve it") resolve the pushed record without extra RPCs.
- **English Odoo UI vs Arabic Chat Language (`en_US` trap):** Most MENA companies keep `res.users.lang = 'en_US'` in Odoo while chatting with the bot in Arabic. Never rely solely on `user_links.lang` for proactive pushes, digests, or button callbacks — persist an adaptive `user_links.chat_lang` inferred from the user's last few real messages (ignoring synthetic `[...]` markers, `/commands`, and Odoo reference codes like `INV/2026/001`), switching immediately when the user writes a multi-word phrase in another language while keeping `user_links.lang` untouched for Odoo RPC `context`.
- **Restricted `hr.employee.gender` field breaking onboarding:** Never bundle `gender` into the main `hr.employee` `search_read` field list; non-HR users will hit `AccessError` and lose `department_id`/`job_title`. Always isolate `gender` in a separate `try/except` and fall back to `res.partner.title`.
- **Prompt compaction stripping gender instructions:** When compacting long system prompts for local/fast models, always whitelist `User Gender:` and `جنس المستخدم:` in `_CRITICAL_SYSTEM_TOKENS` so grammatical-gender instructions survive compaction intact.
- **Back-to-back morning summary collision & midnight due-reminder wakeup:** Running `3A` (new activities) and `3B` (daily overdue reminders) as independent sends inside the same poll cycle sends TWO nearly identical summary cards 250ms apart right after Quiet Hours end (breaking numbered follow-up context `1..N`), while disabling Quiet Hours (`quiet_start == quiet_end`) causes `3B` to fire at `00:00` midnight when `YYYY-MM-DD` rolls over. Always (1) collect `3A` and `3B` before sending and merge them into ONE unified card with contiguous `1..N` numbering (`activity_batch.py`) whenever both have items, (2) gate `3B` behind `resolve_due_reminder_hour()` (`quiet_end` for overnight quiet hours, or `digest_hour` clamped `>= 6` when quiet hours are off) so overdue backlog reminders never fire at midnight while instant new alerts still deliver 24/7, and (3) claim digest-covered due activities as `included_in_digest` so `3B` never repeats right behind the Morning Digest.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_notifications.py -v
```

## References

- `odoo stander v2/secret_voice/core/notifications/service.py`
- `odoo stander v2/secret_voice/core/notifications/activity_batch.py`
- `odoo stander v2/secret_voice/core/notifications/poller.py`
- `odoo stander v2/secret_voice/core/notifications/webhook.py`
