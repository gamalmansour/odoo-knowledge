# Safe Internal Odoo Chatter Log Notes (`mail.mt_note`) vs. Blocking Raw `message_post`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | 15, 16, 17, 18, 19, 20                     |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-31                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `security`, `chatter`, `message_post`, `mail.mt_note`, `log-note`, `rpc`

---

## Problem

AI agents / external RPC integrations that block `message_post` globally alongside `send_mail` to prevent accidental customer/vendor emails also break everyday internal **Chatter Log Notes** (e.g., logging `"لا يوجد مورد لهذا الصنف"` on `purchase.request` / `sale.order` / `account.move`). Conversely, unblocking raw `message_post` as a generic workflow method allows prompt injection or LLM mistakes to pass `subtype_xmlid="mail.mt_comment"` and `partner_ids=[...]` and dispatch real external emails.

## Root Cause

- `mail.thread.message_post()` serves two security domains: **external customer/follower emails** (`subtype_xmlid="mail.mt_comment"`) and **internal-only Log Notes** (`subtype_xmlid="mail.mt_note"`).
- In Odoo 16–20 JSON-RPC, passing HTML strings like `<p>...</p>` to `message_post(body=...)` without `Markup` gets HTML-escaped by MarkupSafe and renders literal `<p>` tags in the Chatter UI (while `body_is_html=True` is not supported on Odoo 15).

## Solution ✅

1. **Keep raw `message_post`, `send_mail`, and `action_send_mail` strictly blocked** in `SAFETY_BLOCKED_METHODS` for generic `workflow_button` calls.
2. **Expose a dedicated internal-only `action="log_note"`** (`secret_voice/core/safety/chatter_note.py`) with hardcoded server-side parameters:
   - Verify `"message_ids" in fields_meta` (proving the model inherits `mail.thread`), verify `res_id` exists in the user's company scope, and check `write` ACL + `read_only_mode`.
   - Extract ONLY plain text (`body` / `note` / `message`), strip any `<...>` HTML tags so plain text renders cleanly across Odoo v15–v20 without literal `<p>` leakage or XSS, and ignore all other LLM keys (`subtype_xmlid`, `partner_ids`, `email_from`, `attachment_ids`).
   - Require explicit human confirmation card before posting (`ℹ️ ملاحظة داخلية في الشاتر فقط — لن يتم إرسال أي بريد خارجي`).
   - Execute strictly with hardcoded internal-only kwargs:

```python
client.execute_kw(
    model,
    "message_post",
    [[res_id]],
    {
        "body": plain_note_body,
        "message_type": "comment",
        "subtype_xmlid": "mail.mt_note",
    },
    user_link=session.user_link,
    context=session.context,
)
```

## ⚠️ Pitfalls

- **Never wrap `body` in `<p>...</p>` over JSON-RPC for Odoo 16–19:** MarkupSafe escapes raw string inputs, printing literal `<p>` tags in Chatter; pass clean stripped plain text instead.
- **Never allow `subtype_xmlid` or `partner_ids` from tool inputs:** Always hardcode `subtype_xmlid="mail.mt_note"` in Python at execution time.
- **Normalize `message_post` return shapes:** Odoo JSON-RPC / JSON-2 may return `int`, `[int]`, or `{"id": int}`.

## Verification

```bash
cd "odoo stander v2"
./scripts/release_gate.sh
```

## References

- Related file: `security/odoo-rpc-chatter-note-safety.md` (this entry)
