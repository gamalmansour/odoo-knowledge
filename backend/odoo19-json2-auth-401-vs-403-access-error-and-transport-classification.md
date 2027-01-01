# Odoo 19+ `/json/2` & `/jsonrpc` Live Auth Verification: Separating HTTP 401 Auth Revocation from HTTP 403 `AccessError`, Timeouts, and Rate-Budget Errors

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 15, 16, 17, 18, 19, 20                     |
| Severity      | 🔴 Critical                                |
| Last Verified | 2027-01-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `json2`, `jsonrpc`, `authentication`, `http-401`, `http-403`, `AccessError`, `fail-closed`, `zero-trust`

---

## Problem

When an external Zero-Install integration (e.g., chat/voice assistant or API gateway) runs a live Zero-Trust session check against Odoo (`common.authenticate` on v15–v18 `/jsonrpc`, `res.users/context_get` on v19+ `/json/2`, or `search_read` on `res.users`/`hr.employee` via a service account) and catches all failures with a broad `except Exception:`, **Odoo server outages (timeouts/5xx), client-side per-minute RPC rate limits (`QuotaExceededError`), and HTTP 403 `AccessError`/WAF blocks are all misreported to users as "account disabled / API key revoked" (`auth_error`)**.

```text
TimeoutError("timed out") / QuotaExceededError("Tenant per-minute RPC budget exceeded.")
  -> caught by bare `except Exception:`
  -> user sees: "Your Odoo account may be disabled or API key revoked — reconnect"
  -> QA/SLO telemetry falsely logs `auth_error` instead of `error` or `quota`
```

## Root Cause

1. **Broad exception swallowing:** Live verification treated every exception identically to an authentication refusal.
2. **HTTP 401 vs. HTTP 403 confusion on Odoo 19+ `/json/2`:**
   - Invalid/revoked API keys or archived/disabled users return **HTTP `401`** (`werkzeug.exceptions.Unauthorized` / `"Invalid apikey"`), or on `/jsonrpc` `common.authenticate` returns `False` (mapped to `code=401`) or raises `AccessDenied`.
   - **HTTP `403`** on Odoo 19+ `/json/2` represents **`odoo.exceptions.AccessError`** (missing model read rights, e.g., service account lacks read ACL on `hr.employee`) — or an upstream WAF/Cloudflare block — NOT a disabled account or revoked key.
3. **Service-account double timeout:** Falling back from a failed service-account `search_read` to personal `authenticate()` even when the first call failed with a transport timeout or RPC quota hit doubles user wait latency (30–60s) with zero chance of succeeding.

## Solution ✅

Keep verification strictly **fail-closed** (never grant access when verification fails), but classify the exception explicitly into `auth_error`, `quota`, or `error`:

```python
def _classify_verify_exception(exc: Exception, lang: str) -> tuple[str, str]:
    if isinstance(exc, QuotaExceededError) or any(
        k in str(exc).lower() for k in ("quota", "rate limit", "budget")
    ):
        return "quota", humanize_odoo_error(exc, lang=lang)

    is_rpc = isinstance(exc, OdooRPCError)
    is_transport = bool(getattr(exc, "is_transport", False))
    code = int(getattr(exc, "code", 0) or 0) if is_rpc else 0
    low = str(exc or "").lower()
    auth_markers = (
        "authentication failed",
        "invalid odoo credentials",
        "invalid apikey",
        "user not authenticated",
        "access denied",
        "accessdenied",
    )
    if not is_transport and (code == 401 or (is_rpc and any(m in low for m in auth_markers))):
        return "auth_error", t("id.auth_revoked", lang, ...)
    return "error", humanize_odoo_error(exc, lang=lang)
```

- **Short-circuit service-account fallback on transient/quota errors:** If `execute_service_kw` fails with `QuotaExceededError`, `TimeoutError`, `ConnectionError`, `OdooRPCError(is_transport=True)`, or HTTP `5xx`, return immediately without calling personal `authenticate()`.
- **Propagate structured failure status (`auth_error` / `quota` / `error`) AND a secret-redacted diagnostic note** to caller telemetry (`conversation_qa_logs.error_note`) and server `WARNING` logs (e.g., thread-local `last_verify_status` + `last_verify_error_note`, always reset at the start of every `verify_session_detailed()` call so sequential turns never bleed). Strip any raw API keys before storing, and ensure QA status classifiers do not let a diagnostic `error_note` overwrite an explicit `quota` or `auth_error` status when a user-facing response was returned.
- **Resolve pre-auth error language from `user_link.chat_lang` before `tenant.default_lang`:** On punctuation-only or neutral messages (e.g., `.`) or inline callbacks while credentials are revoked, check the stored `user_link.chat_lang` / `user_link.lang` first so Arabic users on `en_US` Odoo databases still receive Arabic reconnect instructions.
- **Reuse existing individual workspaces on `/connect` key rotation (fail-closed):** After live Odoo authentication confirms `(odoo_url, odoo_db, odoo_login, odoo_user_id)`, reuse the existing active individual tenant instead of spawning duplicate tenants (preserving `exempt`/`paid` tiers, rules, and history), keep the Zero-Trust `SV-XXXXXX` channel ceremony before updating `user_links.odoo_api_key`, and fail closed if the matched tenant or link is `blocked` or `suspended`.

## ⚠️ Pitfalls

- **Never treat HTTP `403` blindly as "account disabled"**: Odoo 19 `/json/2` returns `403` for `AccessError`, and reverse proxies/WAFs return `403` during bot/rate blocks.
- **Odoo 19 API Key Duration auto-expiry**: Odoo 19 asks for a Duration when generating a personal API Key — explicitly instruct users (both in `/connect` and in `id.auth_revoked` messages) to select **Persistent Key** so keys do not silently expire and return HTTP `401 Invalid apikey`.
- **Never fail open on outages or blocks**: changing the user-facing error message, telemetry status, or reconnect reuse flow must NEVER bypass the Zero-Trust gate or allow a `blocked`/`suspended` workspace to reactivate via `/connect`.
- **Check Layer-1 fast-path catch blocks too**: swallowing `QuotaExceededError` or transport `OdooRPCError` into `return None` inside a Layer-1 engine causes the orchestrator to escalate to a paid cloud LLM on an already-down or over-quota Odoo instance.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_closed_world_and_verify_errors.py tests/test_auth_error_slo_isolation.py tests/test_auth_diagnostics_and_reconnect.py
```

## References

- Related implementation: `odoo stander v2/secret_voice/core/odoo/identity.py`
- Related protocol parser: `odoo stander v2/secret_voice/core/odoo/json2_transport.py`
