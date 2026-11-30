# Portal `/web/image/<attachment_id>` Silently Returns Grey Placeholder Without `access_token`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | 17, 18, 19                                 |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-11-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `portal`, `ir.attachment`, `access_token`, `web/image`, `placeholder`, `security`, `odoo19`

---

## Problem

Portal users (`base.group_portal`) viewing custom portal pages that render attached images via `/web/image/#{att.id}` or `/web/content/#{att.id}` see Odoo's **grey camera placeholder icon** instead of the actual uploaded photo, even though:
- Internal users (`base.group_user`) see the real image properly on the exact same page.
- The browser receives `HTTP 200 OK` (making Playwright `naturalWidth > 0` and HTTP status checks pass silently!).

Server log shows:
```
INFO <db> odoo.addons.base.models.ir_model: Access Denied by ACLs for operation: read, uid: <portal_uid>, model: ir.attachment
INFO <db> werkzeug: "GET /web/image/24637 HTTP/1.1" 200 -
```

## Root Cause

In `odoo/addons/base/models/ir_attachment.py` (`_can_return_content`), Odoo checks:
1. If `access_token` is supplied and matches `attachment_sudo.access_token` via `consteq(...)` → returns `True`.
2. Else if `attachment_sudo.public` → returns `True`.
3. Else for portal users (`self.env.user._is_portal()`), it runs `self.check_access('read')`, which fails if the portal user lacks read ACL on `ir.attachment` (or record-rule access on the linked model).

When `/web/image/<id>` catches `AccessError`, it falls back to serving `placeholder.png` with `HTTP 200`, hiding the failure behind a grey camera icon.

## Solution ✅

Never set `public=True` on private business attachments (delivery notes, invoices, IDs — that causes IDOR). Instead, generate a per-attachment `access_token` and pass it in the portal QWeb URLs:

1. **In the portal controller** (both on upload AND lazily on detail GET for legacy attachments):
```python
# On upload
att = request.env['ir.attachment'].sudo().create({
    'name': photo.filename,
    'datas': base64_data,
    'res_model': 'sale.visit',
    'res_id': visit.id,
    'mimetype': safe_mimetype,
})
att.generate_access_token()

# On detail view GET (covers existing historical attachments)
attachments = request.env['ir.attachment'].sudo().search([
    ('res_model', '=', 'sale.visit'),
    ('res_id', '=', visit.id),
    ('mimetype', 'like', 'image/'),
])
attachments_missing_token = attachments.filtered(lambda a: not a.access_token)
if attachments_missing_token:
    attachments_missing_token.generate_access_token()
```

2. **In the portal QWeb template:**
```xml
<a t-attf-href="/web/content/#{att.id}?access_token=#{att.access_token}&amp;download=false" target="_blank">
    <img t-attf-src="/web/image/#{att.id}?access_token=#{att.access_token}" class="img-fluid"/>
</a>
```

## ⚠️ Pitfalls

- **Never rely only on HTTP 200 or `img.naturalWidth > 0` in tests:** Odoo's `placeholder.png` is a valid PNG returning HTTP 200 with `naturalWidth > 0`! In `HttpCase` tests, assert `resp.content == expected_png_bytes` as a portal user, AND assert the bare URL without `?access_token=` does NOT return the private image bytes.
- **Do NOT mark private documents `public=True`:** Using `generate_access_token()` keeps attachments private against sequential ID enumeration while granting authorized portal viewers instant access.

## Verification

Tested on Odoo 19 (`sale_visit 19.0.1.3.13`):
- `GET /web/image/<id>?access_token=<uuid>` as a `base.group_portal` user returns HTTP 200 with exact uploaded PNG bytes and zero `Access Denied` log lines.
- `GET /web/image/<id>` without token does not leak private bytes.
