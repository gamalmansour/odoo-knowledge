# Odoo 20: `BinaryValueAttachment` Breaks `base64.b64decode()` on HTTP Controllers & `session_store()` Callable

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 20.0                                       |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-02                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo20`, `binary`, `attachment`, `ir.binary`, `controller`, `session_store`, `http`, `images`

---

## Problem

When migrating or writing custom HTTP controllers and shell scripts on **Odoo 20.0**, two silent breaking changes appear:

1. Calling `base64.b64decode(record.image)` on a `fields.Binary(..., attachment=True)` or `fields.Image` field inside an HTTP controller returns ~350 bytes of corrupted garbage (broken image icon in browser), or raises:

```
TypeError: object of type 'BinaryValueAttachment' has no len()
```

Passing `att.raw` directly into `request.make_response(att.raw)` also triggers `ChunkedEncodingError: Response ended prematurely`.

2. Accessing `odoo.http.root.session_store` (for non-destructive multi-role session generation in shell/testing scripts) fails with:

```
AttributeError: module 'odoo.http' has no attribute 'root'
AttributeError: 'Application' object has no attribute 'session_store'
AttributeError: 'functools._lru_cache_wrapper' object has no attribute 'new'
```

## Root Cause

- In Odoo 20, reading an `attachment=True` binary field returns a lazy `BinaryValueAttachment` wrapper object rather than raw base64 `bytes`. Decoding it directly via `base64.b64decode()` fails to stream the underlying filestore payload.
- In Odoo 20, `session_store` moved to `odoo.http.session.session_store` and is exposed as an `@lru_cache`-wrapped **callable function** (`odoo.http.session.session_store()`), not an attribute on `odoo.http.root`.

## Solution ✅

### 1. Stream Images/Binaries via `ir.binary` in HTTP Controllers

Always use Odoo's native `ir.binary` streaming API instead of manual `base64.b64decode()`:

```python
@http.route('/my_module/photo/<int:photo_id>', type='http', auth='public', csrf=False)
def serve_photo(self, photo_id: int, **kwargs):
    photo = request.env['my.photo'].sudo().browse(photo_id)
    if not photo.exists() or not photo.image:
        return request.make_response(b'', status=404)
    stream = request.env['ir.binary'].sudo()._get_image_stream_from(photo, field_name='image')
    return stream.get_response()
```

### 2. Access Session Store Safely in Odoo 20 Shell Scripts

```python
from odoo.http import session as odoo_sess

store = odoo_sess.session_store()  # Must be called () in Odoo 20
sess = store.new()
sess.db = env.cr.dbname
sess.uid = user.id
sess.login = user.login
sess.context = dict(env['res.users'].with_user(user).context_get())
sess.session_token = user._compute_session_token(sess.sid)
store.save(sess)
```

## ⚠️ Pitfalls

- Do not assume `HTTP 200 OK` on an image endpoint means the image rendered — always verify `Content-Type: image/jpeg` (or `image/png`) AND real byte length (`> 10 KB`) or inspect visually in Headless Chrome.
- Do not call `base64.b64decode(record.binary_field)` in Odoo 20 controllers when `attachment=True` is set on the field.

## Verification

```bash
curl -s -D - -o /tmp/test_photo.jpg http://localhost:2021/lmb/track/LMB-REP-78DC62AD/photo/15 | head -n 10
file /tmp/test_photo.jpg && wc -c /tmp/test_photo.jpg
# Expected: HTTP/1.1 200 OK, Content-Type: image/jpeg, full filestore byte count
```

## References

- Related project fix: `custom/lmb_repair/controllers/tracking.py`
