# Odoo 19 & 20 External JSON-2 API (`/json/2`) Migration, Contract Differences & Pitfalls

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 19, 20                                     |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `json2`, `jsonrpc`, `external-api`, `bearer`, `odoo19`, `odoo20`, `deprecation`, `api-keys`

---

## Problem

Starting in **Odoo 19** (and continued in **Odoo 20**), calling `/jsonrpc`, `/xmlrpc`, or `/xmlrpc/2` emits a server `WARNING` on every request (`addons/rpc/controllers/__init__.py`):

```
The /xmlrpc, /xmlrpc/2 and /jsonrpc endpoints are deprecated in Odoo 19
and scheduled for removal in Odoo 22. Please report the problem to the
client making the request.
```

Migrating external integrations from `POST /jsonrpc` (`object.execute_kw`) to `POST /json/2/<model>/<method>` breaks silently or returns `401` / `404` / `422` / `TypeError` if legacy XML-RPC/JSON-RPC assumptions are carried over unchanged.

## Root Cause

Verified directly against Odoo 19.0 & 20.0 source (`addons/rpc/controllers/json2.py`, `addons/rpc/controllers/__init__.py`, `odoo/addons/base/models/ir_http.py`, `addons/web/models/ir_http.py`):

1. **Named parameters only (`signature.bind(records, **kwargs)`):** Positional `args` arrays do not exist on `/json/2`. Passing `ids` to any `@api.model` method raises `HTTP 422 UnprocessableEntity: cannot call <model>.<method> with ids`.
2. **`create` always returns `list[int]` (not `int`):** `WebJson2Controller` converts any `BaseModel` return value via `result = result.ids`. Legacy callers expecting `int` from `execute_kw(model, "create", [vals_dict])` crash on `int([new_id])`.
3. **Stateless Bearer auth leaves `request.session.uid == None`:** `POST /json/2/ir.http/session_info` sets `"uid": None` (even though `self.env.user` is authenticated via `_auth_method_bearer` -> `request.update_env(user=uid)`). Calling `POST /json/2/res.users/context_get` returns `{"lang": ..., "tz": ..., "uid": self.env.uid}` reliably.
4. **Regular user passwords fail `/json/2` with `HTTP 401 Invalid apikey`:** `_auth_method_bearer` validates solely against `res.users.apikeys._check_credentials(scope='rpc', key=token)` (Odoo 20 adds `bearer_scope='rpc'` on the route).
5. **Version discovery keys differ:** `GET /web/version` (and `/json/version`) in Odoo 19/20 returns `{"version": "19.0+e", "version_info": [19, 0, ...]}` — NOT `server_version` / `server_version_info` from `common.version()`.
6. **Multi-DB & proxy 404s return `text/html`:** Missing or invalid `X-Odoo-Database` on a multi-DB server returns `HTTP 404 text/html` (`URL was not found in the server-wide controllers`), whereas missing models/methods return `HTTP 404 application/json` (`serialize_exception`).

## Solution ✅

Build a **Hybrid Transport** (`GET /web/version` + `POST /json/2/<model>/<method>` for Odoo 19/20+, keeping `/jsonrpc` for Odoo v15–v18 and automatic fallback):

```python
# 1. Version detection (zero auth, zero deprecation warning on Odoo 19/20+)
# GET https://company.odoo.com/web/version
# -> {"version": "19.0+e", "version_info": [19, 0, 0, "final", 0, ""]}
# Parse BOTH `server_version`/`version` and `server_version_info`/`version_info`.

# 2. Direct Bearer ORM call (NO `common.authenticate` round-trip required!)
# POST https://company.odoo.com/json/2/res.partner/search_read
# Headers:
#   Authorization: bearer <API_KEY>
#   X-Odoo-Database: <db>
#   Content-Type: application/json; charset=utf-8
#   User-Agent: MyClient/1.0
# Body:
{"domain": [["is_company", "=", True]], "fields": ["name", "email"], "context": {"lang": "ar_001"}}

# 3. Resolving `uid` + verifying login ownership during onboarding
# POST /json/2/res.users/context_get -> {"uid": 7, "lang": "ar_001", "tz": "Africa/Cairo"}
# POST /json/2/res.users/read {"ids": [7], "fields": ["login"]}  # `login` is in SELF_READABLE_FIELDS!

# 4. Translating single-dict `create` cleanly for backward compatibility
# Request:  POST /json/2/res.partner/create  {"vals_list": [{"name": "Acme"}]}
# Response: [1042]  -> unwrap `[1042]` to `1042` when caller passed a single dict.
```

## ⚠️ Pitfalls

- **Never rely on `/json/2/ir.http/session_info` for `uid`:** Under Bearer auth (`save_session=False`), `request.session.uid` is `None`. Use `res.users/context_get` for `uid` (and `session_info` only for `db` discovery).
- **Never emit `ids` on `@api.model` methods:** `search_read`, `search_count`, `search`, `formatted_read_group`, `fields_get`, `default_get`, `get_view`, `create`, and `context_get` reject non-empty `ids` with `HTTP 422`.
- **Keep `X-Odoo-Database` header on every call:** Omitting it works only on single-DB / `dbfilter` servers and fails with `404 HTML` on multi-DB servers.
- **Verify `login` ownership on onboarding:** Bearer auth authenticates purely by API key; check `res.users/read` `["login"]` if your UI collects both email and API key so mismatched pairs are rejected just like `common.authenticate`.
- **Fallback for self-hosted passwords & proxies:** In `auto` mode, if `/json/2` returns `401 Invalid apikey` or non-JSON `404`/`405` HTML, probing `/jsonrpc` once preserves backward compatibility for self-hosted Odoo 19/20 instances using passwords or restrictive reverse proxies.
- **Note the actual removal timeline:** Verified in Odoo 20.0 source (`addons/rpc/controllers/__init__.py`) — `/jsonrpc` still exists in Odoo 20.0 (deprecated) and is scheduled for removal in **Odoo 22** (self-hosted/Odoo.sh) and earlier on Odoo Online SaaS (`21.1`).
- **Stale Keep-Alive sockets on pooled `/json/2` clients (read-only 1-retry rule):** Pooled `httpx`/`urllib` Keep-Alive connections closed by Nginx/Odoo raise `RemoteDisconnected`, `RemoteProtocolError`, `ECONNRESET`, `EPIPE`, or macOS `EPROTOTYPE`. Retry **once** with `Connection: close` ONLY for strict read-only methods (`GET /web/version`, `search_read`, `read`, `search`, `search_count`, `fields_get`, `read_group`, `formatted_read_group`, `name_search`, `default_get`, `get_view`, `context_get`, `has_access`) — **never** retry `create`/`write`/`unlink`/`action_post` or `TimeoutError` to prevent accounting double-posting.

## Verification

```bash
# Verify /web/version on Odoo 19+
curl -fsS https://your-odoo19-host/web/version

# Verify Bearer /json/2 uid resolution
curl -fsS -X POST https://your-odoo19-host/json/2/res.users/context_get \
  -H "Authorization: bearer YOUR_API_KEY" \
  -H "X-Odoo-Database: YOUR_DB" \
  -H "Content-Type: application/json" \
  -d '{}'
```

## References

- Odoo 19.0 / 20.0 source: `addons/rpc/controllers/json2.py`, `addons/rpc/controllers/__init__.py`, `odoo/addons/test_http/tests/test_webjson2.py`
- Related file: `upgrade/odoo19-to-odoo20-migration-cookbook-code-replacements.md`
