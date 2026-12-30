# Split-Brain Daily Quota Toggle: Disabling Daily Message Caps Leaves Daily Token Budget Blocking Beta Trials

| Field         | Value                                                      |
|---------------|------------------------------------------------------------|
| Category      | security                                                   |
| Odoo Versions | All (external multi-tenant AI/bot services connected to Odoo) |
| Severity      | 🔴 Critical                                                |
| Last Verified | 2026-12-30                                                 |
| Author        | ENG/Gamal Mansour                                          |

**Tags:** `security`, `quota`, `billing`, `trial`, `token-budget`, `multi-tenant`, `split-brain`

---

## Problem

> Admins disable daily trial limits globally (`trial_daily_limit_enabled = False`) so beta testers can evaluate the bot freely, yet trial users still get blocked mid-session with a daily quota error after ~20 minutes of multi-step tool use:

```text
⏳ تم استهلاك الحد اليومي لاستعلامات الذكاء الاصطناعي لحسابك. جرّب غداً أو تواصل مع الإدارة لرفع الحد.
🔄 يتجدد الحد اليومي تلقائياً الساعة 03:00 (Asia/Riyadh) — بعد 23 ساعة و9 دقيقة.
```

Even setting `SV_TRIAL_DAILY_TOKENS=0` or `SV_DAILY_TOKEN_BUDGET=0` in `.env` fails to disable the cap because config parsing clamps values upward (`max(5_000, ...)` / `max(10_000, ...)` / `max(1000, ...)`).

## Root Cause

Two separate daily limits exist across different layers of the stack:
1. **Access Policy Layer (`evaluate_access_policy`)**: checks `max_daily_messages` and `max_total_messages`, gated by `trial_daily_limit_enabled` / `trial_total_limit_enabled`.
2. **LLM Provider Layer (`GeminiProvider.check_token_budget`)**: independently checks `daily_token_budget` (default `1,000,000` gross tokens/day per trial user) without consulting `store.get_trial_daily_limit_enabled()`.

With multi-step tool calling (60%–92% cached prompt tokens counted in gross `llm_tokens`), a single active tester consumes `1,000,000` gross tokens in ~20–25 minutes while actual cached cloud cost is only ~$0.12 USD.

## Solution ✅

1. **Unify trial daily enforcement under the live DB switch (`provider.py`):**
   Inside `check_token_budget()`, when `plan_tier == "trial"`, check `store.get_trial_daily_limit_enabled()` live from the shared DB (multi-process safe). Bypass `daily_token_budget` when disabled, while keeping:
   - `paid` tenant explicit `daily_token_budget` caps strictly enforced.
   - `trial_global_daily_usd_cap` strictly enforced in `evaluate_access_policy()` as the global COGS safety ceiling.

```python
def check_token_budget(self, user_key: str = "", quota_exempt: bool = False) -> bool:
    if self.store is None or quota_exempt:
        return True
    plan_tier = (getattr(self.tenant, "plan_tier", "paid") or "").strip().lower()
    if plan_tier == "exempt":
        return True
    if plan_tier == "trial":
        daily_limit_fn = getattr(self.store, "get_trial_daily_limit_enabled", None)
        if callable(daily_limit_fn) and not daily_limit_fn():
            return True
    budget = int(getattr(self.tenant, "daily_token_budget", 0) or 0)
    if budget <= 0:
        return True
    used = self.store.get_usage_total(self.tenant.tenant_id, "llm_tokens", window="day", user_key=user_key)
    return used < budget
```

2. **Allow `0` (unlimited) without upward clamping (`config.py` & `trial_policy.py`):**
   Replace `max(10_000, ...)` / `max(5_000, ...)` / `max(1000, ...)` with `max(0, ...)` so `0` cleanly means unlimited.

3. **Keep Admin UI labels honest (`admin_panel.html`):**
   State explicitly that the trial limit toggle controls **both** daily messages and daily token limits (while the Global Trial Daily USD cap remains active).

## ⚠️ Pitfalls

- **Never bypass `paid` tenant token caps** when `trial_daily_limit_enabled` is `False` — scope the bypass strictly to `plan_tier == "trial"`.
- **Never cache the global toggle in memory** inside the LLM provider — query the shared `server_settings` table so toggling in the `portal` container takes effect immediately in `telegram` and `notifications` workers.
- **Keep `trial_global_daily_usd_cap` always active** as the non-bypassable COGS ceiling even when per-trial daily limits are OFF.

## Verification

```bash
PYTHONPATH=. python -m unittest tests.test_trial_guardrails -v
```

## References

- Related file: `security/multi-process-cache-staleness-admin-kill-switch.md`
