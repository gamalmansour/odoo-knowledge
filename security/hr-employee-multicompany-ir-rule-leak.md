# Multi-Company Cross-Company Leak via Permissive `hr.employee` `ir.rule` (`allowed_company_ids` Alone Is Not Enough)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-27                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `multi-company`, `ir.rule`, `hr.employee`, `allowed_company_ids`, `rpc`, `isolation`, `security`

---

## Problem

When querying `hr.employee` over JSON-RPC / XML-RPC / JSON-2 API on a multi-company Odoo database with a pinned single-company context (`context={'company_id': 3, 'allowed_company_ids': [3]}`), Odoo STILL returns employee records belonging to **another company** (e.g. `company_id = 1`, `Administrator`), inflating employee counts (e.g. returning `3` instead of `2`) and leaking records across company boundaries.

```python
# Active company is #3 (ATHEER PHARMA LLC), yet Odoo returns #1 Administrator (Company #1)!
client.execute_kw(
    "hr.employee", "search_read", [[]],
    {"fields": ["id", "name", "company_id"]},
    context={"company_id": 3, "allowed_company_ids": [3]},
)
# Returns:
# [{'id': 1, 'name': 'Administrator', 'company_id': [1, 'Company A']},
#  {'id': 2, 'name': 'ERP Integration', 'company_id': [3, 'Company B']},
#  {'id': 3, 'name': 'Ahmed El Kashef', 'company_id': [3, 'Company B']}]
```

## Root Cause

Odoo's global `Employee multi company rule` (`hr.hr_employee_comp_rule`) intentionally combines `company_id` with permissive **OR-clauses** so employees can always view themselves, their manager, and direct reports across companies:

```python
['|', '|', '|',
    ('company_id', 'in', company_ids + [False]),
    ('parent_id.user_id', '=', user.id),
    ('id', '=', user.employee_id.parent_id.id),
    ('user_id', '=', user.id)
]
```

Because `('user_id', '=', user.id)` evaluates to `True` for the logged-in user's own employee record regardless of `allowed_company_ids`, any RPC query relying solely on `context['allowed_company_ids']` silently includes the caller's own employee (and manager/subordinates) from another company. Custom/Studio models that omit a multi-company `ir.rule` exhibit the exact same cross-company leak.

## Solution ✅

For any single-company (`active` or `specific`) read, count, aggregation, or report export on a multi-company tenant, explicitly enforce an active-or-shared company filter in the search domain whenever the target model has a stored, searchable `company_id` field and the domain does not already filter `company_id`:

```python
def enforce_single_company_domain(model: str, domain: list, active_company_id: int, fields_meta: dict) -> list:
    if any(isinstance(leaf, (list, tuple)) and len(leaf) == 3 and str(leaf[0]).startswith("company_id") for leaf in domain):
        return list(domain)
    co_info = fields_meta.get("company_id")
    if not isinstance(co_info, dict) or co_info.get("store") is False or co_info.get("searchable") is False:
        return list(domain)
    return list(domain) + ["|", ["company_id", "=", False], ["company_id", "=", active_company_id]]
```

- Using `['|', ['company_id', '=', False], ['company_id', '=', active_company_id]]` preserves genuinely shared master records (`company_id = False`, e.g. shared `res.partner` / `product.product`) while hard-blocking records explicitly owned by another company (`company_id = 1`).

## ⚠️ Pitfalls

- **Never use `['company_id', '=', active_company_id]` without `False` globally:** Shared partners (`res.partner`) and products (`product.product`) often have `company_id = False` in Odoo; omitting `False` will falsely drop them to `0`.
- **Never append `company_id` without checking `fields_meta`:** Models like `mail.activity` or unstored computed `company_id` fields will raise `ValueError: Invalid field 'company_id'` if blindly filtered.
- **Do not apply when user explicitly requests `all_allowed`:** Only enforce single-company isolation on `active` or `specific` company scopes.

## Verification

```python
# With explicit domain ['|', ['company_id', '=', False], ['company_id', '=', 3]]:
# Returns ONLY Company #3 employees (2) and excludes Company #1 Administrator.
```

## References

- Odoo standard `addons/hr/security/hr_security.xml` (`hr_employee_comp_rule`)
- Related code: `secret_voice/core/odoo/company_domain_guard.py`
