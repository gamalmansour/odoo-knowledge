# Multi-Process Cache Staleness: Admin Kill-Switch / Plan Change Not Reaching Bot Workers

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | All (external multi-tenant services/bots connected to Odoo) |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-18                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `security`, `multi-tenant`, `cache-invalidation`, `kill-switch`, `docker`, `telegram`, `billing`

---

## Problem

The admin panel suspends a tenant or changes its plan/budget/model/API key, but the Telegram/WhatsApp
bot keeps using the old settings until it is restarted. A pending confirmation card can also still be
executed after the tenant was suspended.

## Root Cause

1. Each process (portal, telegram, notifications containers) caches a per-tenant runtime
   (config + Odoo client + LLM routing) in memory. Admin changes evict the cache **only in the process
   that handled the admin request**.
2. Access policy was re-checked on inbound **messages** but not on inline **button callbacks**, so a
   card issued before the suspension stayed executable for the plan TTL.

## Solution ✅

- Re-read the tenant row on each request (one indexed lookup, usually already done for quotas) and
  compare a **SHA-256 fingerprint** of the runtime-relevant columns (status, plan_tier, budget,
  model override, url, db, auth mode, service user/key, lang, tz) with the cached one. Rebuild on mismatch;
  evict when status is not active. Hash the fingerprint so no extra plaintext key copy is kept.
- Run the same access-policy function on button callbacks for **hard denials only** (tenant blocked,
  user blocked, trial expired). Always allow "cancel" buttons.
- Test it with **two router instances sharing one DB** to simulate two containers.

Reference: Secret Voice ERP `secret_voice/core/tenant_router.py` (`_tenant_runtime_fingerprint`,
`get_orchestrator`) and `core/agent/callback_handlers.py` (`_callback_access_denial`).

## ⚠️ Pitfalls

- Testing with a single process/router hides the bug: the eviction happens in the same memory.
- Don't re-apply message quotas on confirmation buttons, or users get blocked from confirming a card
  that was already metered.
- Pub/sub (Postgres LISTEN/NOTIFY, Redis) is an alternative, but adds infrastructure; a per-request
  fingerprint check is simpler and self-healing.

## Verification

```bash
PYTHONPATH=. python -m unittest tests.test_cross_process_tenant_policy -v
```

## References

- Related file: `security/x-forwarded-for-spoofing-bypasses-login-rate-limit.md`
