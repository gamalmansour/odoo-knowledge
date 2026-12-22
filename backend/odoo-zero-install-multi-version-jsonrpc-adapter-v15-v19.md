# Zero-Install Multi-Version Odoo JSON-RPC Adapter (v15–v19) & Empty `formatted_read_group` Fallback Trap

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-22                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `jsonrpc`, `multi-version`, `formatted_read_group`, `read_group`, `get_view`, `has_access`, `odoo-online`, `zero-install`

---

## Problem

External integrations and AI agents connecting to Odoo over `/jsonrpc` without installing a custom addon (Zero-Install / Odoo Online mode) break across Odoo versions (v15 → v19) due to four recurring ORM API changes, plus a subtle empty-result fallback trap on Odoo 19:

1. **Form View XML Introspection:** `get_view(view_type='form')` fails on Odoo 15 (which uses `fields_view_get`).
2. **Aggregations (`read_group` vs `formatted_read_group`):** Odoo 19 introduces `formatted_read_group(domain, groupby=[...], aggregates=[...])` and deprecates legacy `read_group`. Checking `if not rows:` to trigger a fallback to `read_group` **mistakenly falls back when `formatted_read_group` legitimately returns `[]` (zero matching records)**.
3. **Access Checks:** Odoo 18+ favors `has_access(operation)` while Odoo 15–17 uses `check_access_rights(operation, raise_exception=False)`.
4. **Analytic Accounting:** Odoo 16+ uses `analytic_distribution` (JSON dict) instead of Odoo 15's `analytic_account_id` (Many2one).

## Root Cause

External RPC clients hardcode one Odoo version's ORM signatures instead of inspecting `common.version()` at connection time and tracking whether the v19 API succeeded separately from whether the query returned non-empty rows.

## Solution ✅

Probe `common.version()` once per tenant, parse `(major, minor)`, and dispatch through an `OdooVersionAdapter` that tracks `used_v19_api` explicitly:

```python
used_v19_api = False
if self.version.major >= 19:
    aggregates = ["__count"] + ([f"{sum_field}:sum"] if sum_field else [])
    try:
        raw = execute_kw(
            model,
            "formatted_read_group",
            [domain],
            {"groupby": groupby_list, "aggregates": aggregates, "limit": limit, "context": ctx},
        )
        if isinstance(raw, list):
            rows = raw
            used_v19_api = True
    except Exception:
        rows = []

if not used_v19_api:
    raw = execute_kw(model, "read_group", [domain, fields_arg, groupby_list], kwargs)
    rows = raw if isinstance(raw, list) else []
```

Also pair multi-version discovery with a cheap `schema_hash` (`odoo_version` + installed `ir.module.module` count/latest `write_date` + `ir.model.fields` latest `write_date`) so cached schemas auto-invalidate whenever a client adds a Studio field or installs a module.

## ⚠️ Pitfalls

- **Never use `if not rows:`** to detect whether `formatted_read_group` is supported on Odoo 19; an empty list `[]` is a valid successful response and must NOT fall back to `read_group`.
- **Propagate `context` (`lang`, `tz`, `company_id`, `allowed_company_ids`) on every RPC:** multi-company in Odoo is a context concern, not only a domain filter.
- **Zero-Install Security Honesty:** A single service account over `/jsonrpc` does NOT enforce per-user `ir.rule` unless each user authenticates with their own Odoo API key (`per_user_api_key` mode) or a server-side bridge addon uses `with_user(uid)`.
- **FastAPI + `from __future__ import annotations`:** When defining FastAPI webhook routes inside a factory function, always import `Request` at module global scope (not inside the factory function), otherwise FastAPI fails to resolve the postponed `"Request"` string annotation and rejects every webhook with `422 Unprocessable Entity`.
- **Group-Level Cohort Set-Diff (`A \ B`, `B \ A`, `A ∩ B`) on `formatted_read_group` / `read_group`:** Never compute "visited/sold in Month A but NOT Month B" by comparing `top_groups[:15]` preview slices or calling `search_read(limit=15)` — both silently truncate high-cardinality dimensions. Instead, fetch with a bounded `limit=5000` directly in **2 RPCs** (skipping redundant preview + `count_distinct_groups`), strip null/unassigned keys (`False`, `None`, `""`), skip date/time granularities (`:month`, `:day`), compute exact set differences + retention % deterministically in Python, and trim oversized JSON payloads with a dedicated row-aware cohort trimmer (`_trim_cohort_payload`) so fence limits (`max_chars`) NEVER slice mid-JSON or drop `only_in_compare_top`.
- **Unfiltered `state` Mix on Transactional/Custom Models:** On models with a selection `state` field (`sale.visit`, `sale.order`, `purchase.request`, `hr.leave`, `mrp.production`), querying by date alone silently mixes `draft`/`cancelled` rows with completed (`done`/`sale`/`validate`) rows. Check cached `fields_get` metadata for a selection `state` field and attach `by_state` + a clear disclosure note whenever `state` is unfiltered and spans draft/cancelled + active states.
- **Odoo v15–v17 `res.users.has_group` Signature & `base.group_system` Trap (Critical Security Pitfall):** On Odoo v18–v19 `res.users.has_groups([[uid], "g1,g2"])` checks multiple XML-IDs in 1 RPC, whereas on Odoo v15–v17 `has_groups` does NOT exist and `res.users.has_group` is `@api.model` taking **`[xmlid]` (1 arg, NOT `[[uid], xmlid]`)** — passing `[[uid], xmlid]` throws `TypeError: takes 2 positional arguments but 3 were given` and silently fails open if caught! Furthermore, NEVER include `base.group_system` (Settings Admin) in module group tuples (`_ACCOUNTING_FULL_GROUPS`, `_SALES_FULL_GROUPS`, etc.): an Odoo admin who unchecks Accounting on their own user still holds `base.group_system=True` while `account.move.line` `ir.rule`s (e.g. Expense Approver `expense_id != False`) silently hide GL rows and produce fake `0.00` financial statements. Always pair strict module group checks (30s TTL) with a defense-in-depth Silent-Zero check (`account.move` posted > 0 yet `account.move.line` visible == 0 -> explicit `access_denied`).
- **Future Upper Date-Bound Mislabeling:** On models with scheduled/planned records (`sale.visit`, `hr.leave`, `calendar.event`, `sale.order`), filtering `<= YYYY-MM-31` mid-month includes future records; always emit a date-bound notice when any domain upper bound exceeds `today_local` so replies never label full-month totals as "up to today".
- **Multi-Company Browser `cids` Cookie vs. Zero-Trust Bot Session Isolation:** Odoo Web UI's top-right company checkboxes (`cids`) live ONLY in browser cookies, NOT in Postgres (`res.users` only stores default `company_id` and permitted `company_ids`). External bots/channels MUST NOT blindly set `allowed_company_ids = res.users.company_ids` (that leaks data from unselected companies when a user only checked 1 company in a meeting) AND must not silently leave the user blind to their other companies (claiming "the system is empty" when records exist in another allowed company). Instead: (1) default every read/write strictly to the single active bot session company (`user_links.company_id`, initialized from `res.users.company_id`), (2) live-fetch `res.users.company_ids` + `res.company` (`id`, `name`, `currency_id` only, 120s TTL, 0 extra RPCs for single-company users), intersecting every switch/query against live `company_ids` with auto-fallback on revocation, (3) expose an explicit `/company` switcher (`✅/☐`) + optional read-tool `company_scope` (`"active"` | `"all_allowed"` | `<allowed company>`) with non-leaking zero-hit hints and multi-currency warnings, and (4) preserve the active-company prompt line in `_CRITICAL_SYSTEM_TOKENS` so prompt compaction never strips it.

## Verification

```bash
cd "/Users/gamal/odoo/the_secret_voice_erp/odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_version_adapter.py tests/test_adversarial_audit.py -v
```

## References

- Related file: `security/odoo-external-bot-jsonrpc-user-scoped-execution-and-pin-linking.md`
