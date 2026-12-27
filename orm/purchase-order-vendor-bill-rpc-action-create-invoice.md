# Creating Vendor Bills from Purchase Orders via RPC (`account.move.purchase_id` is `store=False` — Use `purchase.order.action_create_invoice`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-27                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `purchase.order`, `account.move`, `purchase_id`, `purchase_line_id`, `action_create_invoice`, `jsonrpc`, `vendor-bill`, `three-way-matching`

---

## Problem

When external integrations, RPC scripts, or AI agents create a Vendor Bill (`account.move` with `move_type='in_invoice'`) from a confirmed Purchase Order by calling `account.move.create({... 'purchase_id': po_id, 'invoice_line_ids': [...]})` over JSON-RPC / XML-RPC / JSON-2:

- The Vendor Bill is created and even posts cleanly, **but it is completely detached from the Purchase Order**:
  - `account.move.invoice_origin` stays `False`
  - Every `account.move.line.purchase_line_id` and `purchase_order_id` stays `False`
  - `purchase.order.invoice_count` remains `0` and `purchase.order.invoice_ids` remains `[]`
  - `purchase.order.line.qty_invoiced` remains `0.0` and `purchase.order.invoice_status` stays `'to invoice'`
- This breaks 3-way matching (PO vs Receipt vs Vendor Bill) and exposes the company to **double billing / duplicate vendor payments**.

## Root Cause

In Odoo's `purchase` module, `account.move.purchase_id` is a UI-only **non-stored (`store=False`) helper field** whose sole purpose is triggering `@api.onchange('purchase_id')` inside the web form view to copy `purchase.order.line` records into `invoice_line_ids` with `purchase_line_id` populated.

Because RPC `create()` calls do **not** execute `@api.onchange` methods, passing `purchase_id` in `vals` silently drops the field with no error and leaves every bill line unlinked from `purchase.order.line`.

## Solution ✅

Always create PO-linked Vendor Bills via Odoo's official workflow method `purchase.order.action_create_invoice()` instead of calling `account.move.create()` directly:

```python
# 1. Pre-check PO status & billable quantities
po = client.execute_kw(
    "purchase.order", "search_read",
    [[["id", "=", po_id]]],
    {"fields": ["id", "name", "state", "company_id", "invoice_status", "invoice_ids"]},
)[0]
assert po["state"] in ("purchase", "done")
assert po["invoice_status"] == "to invoice"

# 2. Execute native PO bill creation with multi-company context
company_id = po["company_id"][0]
action = client.execute_kw(
    "purchase.order", "action_create_invoice",
    [[po_id]],
    {"context": {"company_id": company_id, "allowed_company_ids": [company_id]}},
)

# 3. Extract created bill ID from returned act_window (or diff purchase.order.invoice_ids)
bill_id = action.get("res_id")

# 4. Optionally set supplier invoice_date / ref on the newly created draft bill
if bill_id and supplier_bill_date:
    client.execute_kw(
        "account.move", "write",
        [[bill_id], {"invoice_date": supplier_bill_date}],
        {"context": {"company_id": company_id, "allowed_company_ids": [company_id]}},
    )
```

## ⚠️ Pitfalls

- **`invoice_date` is blank by default:** `purchase.order.action_create_invoice()` intentionally leaves `invoice_date=False` on the draft bill so the accountant enters the vendor's printed bill date before posting. Write `invoice_date` explicitly if supplied before calling `action_post()`.
- **Multi-company context:** Always pass `company_id` and `allowed_company_ids` matching `purchase.order.company_id` so the bill lands in the right company's Purchase Journal.
- **Control Policy (`purchase_method='receive'`):** If `invoice_status == 'no'`, Odoo will raise a `UserError` (Nothing to Bill) until the linked incoming `stock.picking` receipt is validated.
- **Standalone bills:** Only use direct `account.move.create({'move_type': 'in_invoice', ...})` for non-PO vendor bills (e.g., utilities/rent).

## Verification

Confirm that after `action_create_invoice()`, the live Purchase Order and Vendor Bill lines are officially linked:

```python
po_post = client.execute_kw("purchase.order", "search_read", [[["id", "=", po_id]]], {"fields": ["invoice_count", "invoice_status", "invoice_ids"]})[0]
assert po_post["invoice_count"] >= 1
assert po_post["invoice_status"] == "invoiced"
```

## References

- Odoo core `addons/purchase/models/purchase_order.py` (`action_create_invoice`)
- Odoo core `addons/purchase/models/account_invoice.py` (`purchase_id = fields.Many2one(..., store=False)`)
