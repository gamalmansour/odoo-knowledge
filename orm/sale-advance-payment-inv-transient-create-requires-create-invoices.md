# `sale.advance.payment.inv` (TransientModel) Plain `create()` Produces Zero Invoices Without `create_invoices()`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 15, 16, 17, 18, 19, 20                     |
| Severity      | 🔴 Critical                                |
| Last Verified | 2027-01-02                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `orm`, `TransientModel`, `sale.advance.payment.inv`, `create_invoices`, `account.move`, `rpc`, `wizard`

---

## Problem

When external RPC clients (JSON-RPC, XML-RPC, JSON-2) or AI agents call plain `create()` on `sale.advance.payment.inv` (or other `TransientModel` wizards such as `account.payment.register`) to invoice one or multiple Sales Orders, Odoo succeeds and returns an integer wizard ID — yet **zero `account.move` invoices are actually created**:

```python
# BUG: Creates only a temporary wizard row; creates 0 invoices!
wiz_id = client.execute_kw(
    "sale.advance.payment.inv",
    "create",
    [{"advance_payment_method": "delivered"}],
    {"context": {"active_model": "sale.order", "active_ids": [42, 43]}},
)
# wiz_id == 17 -> caller falsely reports "Invoices created (#17)"!
```

This is especially dangerous on multi-Sales-Order invoicing where callers bypass single-order helper flows and fall back to generic `create()` on the wizard model.

## Root Cause

`sale.advance.payment.inv` inherits from `models.TransientModel`. Calling `create()` only stores ephemeral wizard parameters (cleaned up periodically by Odoo's `autovacuum` cron). The actual `account.move` records are generated exclusively inside the wizard's action method (`create_invoices()` on `sale.advance.payment.inv`, or `action_create_payments()` on `account.payment.register`).

## Solution ✅

1. **Hard-block plain `create()` on `TransientModel` wizards** whenever no follow-up execution method is attached (detecting both known wizard models and live `ir.model` `transient=True` metadata).
2. **Invoke `create()` + `create_invoices()` with full `active_ids` context** (and `sale_order_ids` on Odoo 16+):

```python
# Step 1: Snapshot existing invoices on target Sales Orders before execution
before_orders = client.execute_kw(
    "sale.order", "read", [so_ids], {"fields": ["id", "name", "invoice_ids"]}
)
before_inv_ids = {inv_id for o in before_orders for inv_id in (o.get("invoice_ids") or [])}

# Step 2: Create wizard + invoke create_invoices() with active_ids context
ctx = {
    "active_model": "sale.order",
    "active_ids": so_ids,
    "active_id": so_ids[0],
}
wiz_vals = {"advance_payment_method": "delivered"}
if odoo_major >= 16:
    wiz_vals["sale_order_ids"] = [(6, 0, so_ids)]

wiz_id = client.execute_kw("sale.advance.payment.inv", "create", [wiz_vals], {"context": ctx})
client.execute_kw("sale.advance.payment.inv", "create_invoices", [[wiz_id]], {"context": ctx})

# Step 3: Proof-of-creation check — NEVER report success if 0 invoices were created
after_orders = client.execute_kw(
    "sale.order", "read", [so_ids], {"fields": ["id", "invoice_ids"]}
)
after_inv_ids = {inv_id for o in after_orders for inv_id in (o.get("invoice_ids") or [])}
created_inv_ids = sorted(after_inv_ids - before_inv_ids)
if not created_inv_ids:
    raise RuntimeError("Wizard executed but Odoo created 0 new invoices (check delivered/invoicable quantities).")
```

## ⚠️ Pitfalls

- **Zero-quantity silent no-op:** Even when `create_invoices()` IS called, if all order lines have `qty_to_invoice == 0` (e.g., invoicing policy `"delivered"` before delivery validation), Odoo returns cleanly without creating any `account.move`. Always enforce a before/after proof-of-creation diff on `invoice_ids` (same applies to `purchase.order.action_create_invoice` and `hr.expense.sheet`).
- **Multi-SO routing:** When invoicing multiple Sales Orders, either route through validated per-SO batch execution or pass ALL `so_ids` in both `context['active_ids']` and `sale_order_ids`, verifying each order's `state in ('sale', 'done')` and `invoice_status == 'to invoice'` beforehand.
- **Custom Studio/module wizards:** Do not rely only on a static allowlist of core wizard names — query `ir.model` (`[('model', '=', model_name)]`, field `'transient'`) when blocking generic `create()` on unknown models.

## Verification

```python
# Confirm plain TransientModel create is rejected, and real wizard flow yields >= 1 account.move ID
assert len(created_inv_ids) >= 1
moves = client.execute_kw("account.move", "read", [created_inv_ids], {"fields": ["name", "state", "amount_total"]})
assert all(m["id"] in created_inv_ids for m in moves)
```

## References

- Odoo `addons/sale/wizard/sale_make_invoice_advance.py` (`SaleAdvancePaymentInv.create_invoices`)
- Implemented & verified in Secret Voice ERP v2 `secret_voice/core/safety/transient_wizard_guard.py` and `sale_invoice_wizard.py`
