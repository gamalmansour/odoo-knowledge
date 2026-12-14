# Odoo 19 `purchase.order` `action_create_invoice` Moved Out of Default Form/List View Into Secondary `purchase_order_view_tree`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 19                                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-14                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `purchase.order`, `action_create_invoice`, `ir.ui.view`, `get_view`, `odoo19`, `workflow-buttons`

---

## Problem

When inspecting `purchase.order` workflow buttons via `get_view(view_type='form')` or the default `get_view(view_type='list')` in Odoo 19, `action_create_invoice` ("Create Bills") is **missing** from the returned `<header><button type="object">` XML. Automated clients, RPC agents, or button-discovery services that validate allowed workflow methods against the default `form` / `list` view XML erroneously block `action_create_invoice` even though `purchase.order.action_create_invoice()` is still a standard public workflow method.

## Root Cause

In Odoo 19 (`addons/purchase/views/purchase_views.xml`), `purchase.order` has two active list views:
1. `purchase_order_kpis_tree` (default RFQ list view — returned first by `get_view(view_type='list')`, does **not** include `action_create_invoice`).
2. `purchase_order_view_tree` (Purchase Orders list view — contains `<header><button name="action_create_invoice" type="object" string="Create Bills"/>`).

Meanwhile, the form view header no longer renders `<button name="action_create_invoice" type="object"/>` directly in the default XML `<header>`.

## Solution ✅

When discovering safe `<button type="object">` workflow methods for any Odoo model dynamically, query **all active `form`, `list`, and `tree` views** from `ir.ui.view` (falling back to `get_view` when `ir.ui.view` read ACL is restricted for non-admin users):

```python
view_rows = execute_kw(
    "ir.ui.view",
    "search_read",
    [[["model", "=", model], ["type", "in", ["form", "list", "tree"]], ["active", "=", True]]],
    {"fields": ["arch_db"], "limit": 25},
)
```

Also note two related Odoo 19 Purchase-to-Bill RPC invariants:
1. `purchase.order.action_create_invoice([po_id])` returns an `ir.actions.act_window` dict containing `res_model='account.move'` and `res_id=<bill_id>` for the newly created draft vendor bill.
2. Newly created vendor bills (`move_type='in_invoice'`) have `invoice_date=False` — calling `action_post()` directly raises `UserError: The Bill/Refund date is required to validate this document` unless `invoice_date` is set first.

## ⚠️ Pitfalls

- Relying solely on `get_view(view_type='form')` misses Odoo 19 list-header batch/workflow buttons (`action_create_invoice`, etc.).
- Relying solely on `get_view(view_type='list')` only returns the highest-priority list view (`purchase_order_kpis_tree`), still missing secondary list views like `purchase_order_view_tree`.
- Non-admin users may lack read access on `ir.ui.view`; always wrap `ir.ui.view` lookup in `try/except` with fallback to `get_view`.

## Verification

```python
# Confirm action_create_invoice is discovered and creates + posts a linked vendor bill on Odoo 19:
# 1) discover_workflow_buttons("purchase.order") includes "action_create_invoice"
# 2) execute_kw("purchase.order", "action_create_invoice", [[po_id]]) -> {'res_model': 'account.move', 'res_id': bill_id, ...}
# 3) write invoice_date -> action_post -> state == 'posted'
```

## References

- `addons/purchase/views/purchase_views.xml` (`purchase_order_view_tree`, line 633)
- `addons/purchase/models/purchase_order.py` (`action_create_invoice`, line 760)
