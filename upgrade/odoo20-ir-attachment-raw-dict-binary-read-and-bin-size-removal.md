# Odoo 20 `ir.attachment` Replaces `datas` with `raw` Dict `{content, size, filename}` and Removes `bin_size`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | upgrade                                    |
| Odoo Versions | 15, 16, 17, 18, 19, 20                     |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo20`, `ir.attachment`, `raw`, `datas`, `bin_size`, `fields.Binary`, `json-rpc`, `json2`

---

## Problem

External integrations and RPC/JSON-2 clients reading binary attachments from `ir.attachment` via `search_read`/`read` with `fields=['datas']` (or passing `context={'bin_size': True}`) fail or break on Odoo 20.0:

```
Invalid field 'datas' on model 'ir.attachment'
```

Even after switching the requested field name to `raw`, code that expects a plain base64 `str` crashes with `TypeError: expected str/bytes, got dict` because Odoo 20's `fields.Binary.convert_to_read()` returns a structured dictionary instead of a raw base64 string.

## Root Cause

In Odoo 20.0 (`odoo/addons/base/models/ir_attachment.py` and `odoo/orm/fields_binary.py`):
1. `ir.attachment.datas` was removed; binary content is exposed via `raw = fields.Binary(...)`.
2. `Binary.convert_to_read()` (lines 134–146 in `odoo/orm/fields_binary.py`) now returns:
   ```python
   {
       "filename": filename,   # omitted if empty or equal to field name
       "content": value.to_base64(),
       "size": value.size,
   }
   ```
   (or `False` when empty), and `bin_size=True` context behavior is no longer used.

## Solution ✅

1. **Always run a two-stage metadata-first query** (`fields=['id', 'name', 'mimetype', 'file_size', 'checksum', 'create_date']`) with `('res_field', '=', False)` to avoid downloading avatar thumbnails or oversized files before checking `file_size`.
2. **Isolate the v15–v19 (`datas`) vs v20+ (`raw`) field and decoder inside a version adapter** with automatic cross-field fallback for BOTH `read` and `create` (in Odoo 20 `Binary.convert_to_cache` lines 90–106 accepts a base64 ASCII `str` directly in `raw` over JSON-RPC/JSON-2, as well as `{"filename": ..., "content": "<b64>"}`):

```python
import base64
from typing import Any, Tuple


def decode_attachment_binary(raw_val: Any) -> bytes:
    """Decode Odoo v15–v19 base64 `datas` or Odoo v20+ `raw` dict to raw bytes."""
    if not raw_val:
        return b""
    if isinstance(raw_val, dict):
        raw_val = raw_val.get("content")
        if not raw_val:
            return b""
    if isinstance(raw_val, (bytes, bytearray)):
        return bytes(raw_val)
    if isinstance(raw_val, str):
        return base64.b64decode(raw_val.strip())
    return b""


def fetch_attachment_binary(execute_kw, attachment_id: int, major: int, ctx: dict) -> Tuple[bytes, str]:
    primary = "raw" if major >= 20 else "datas"
    fallback = "datas" if primary == "raw" else "raw"
    for field_name in (primary, fallback):
        try:
            rows = execute_kw("ir.attachment", "read", [[attachment_id]], {"fields": [field_name], "context": ctx})
            if isinstance(rows, list) and rows:
                val = rows[0].get(field_name)
                decoded = decode_attachment_binary(val)
                if decoded or val in (False, None, ""):
                    return decoded, field_name
        except Exception:
            continue
    return b"", primary
```

## ⚠️ Pitfalls

- **Do NOT try `base64.b64decode()` on Python `bytes` indiscriminately:** 4-character ASCII bytes like `b"TEST"` pass strict base64 validation and silently corrupt into garbage bytes; only base64-decode `str` values returned by JSON-RPC/JSON-2.
- **Filter `('res_field', '=', False)` on `ir.attachment`:** Without this filter, querying attachments on `res.partner`, `product.template`, or `hr.employee` returns auto-generated `image_128`..`image_1920` thumbnails alongside Chatter documents.
- **Never double-fence XML tags inside JSON tool outputs:** Wrapping extracted attachment text in `<attachment_untrusted>` inside a dict that is subsequently passed to `fence_untrusted_odoo_data()` triggers false-positive `[DATA_TEXT_FILTERED]` replacements on the inner tag; fence once at the outer wire boundary with `include_nonce=True`.

## Verification

Verified directly against local Odoo 20.0 source (`odoo/addons/base/models/ir_attachment.py:644` and `odoo/orm/fields_binary.py:134-146`) and covered by automated unit tests (`tests/test_record_attachments.py`: `test_odoo20_raw_dict_and_v19_datas_version_adapter`).

## References

- Related file: `upgrade/odoo19-to-odoo20-migration-cookbook-code-replacements.md`
