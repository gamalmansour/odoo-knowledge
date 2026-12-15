# Odoo Studio / Form-View `required="True"` Fields Bypassed by RPC `create()` (Browser Parity)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `studio`, `form-view`, `required`, `get_view`, `fields_get`, `rpc`, `browser-parity`, `sale.order`

---

## Problem

When an Odoo Studio customization or custom XML view marks a field as required on the Form View (e.g., `<field name="client_order_ref" required="True"/>` on `sale.order`), the Odoo web browser highlights the field in red and blocks saving until it is filled. However, calling Odoo's JSON-RPC / XML-RPC `create()` succeeds silently with `client_order_ref = False` because `fields_get()` still reports `required: False`! Users opening the saved record in Odoo see a red invalid form they cannot edit or confirm without fixing it.

## Root Cause

Odoo separates **ORM/database-level `required=True`** (enforced in Python `create()` and reflected in `fields_get()`) from **View-level `required="1"` / `required="True"`** (added via Odoo Studio or inherited XML views, enforced ONLY by the web client reading `get_view(view_type="form")` / `fields_view_get`).

## Solution ✅

1. **Parse the live composed Form View XML (`get_view(view_type="form")` on v16–v19, `fields_view_get` on v15):**
   - Walk top-level XML nodes recursively and **stop descending whenever entering a `<field>` tag** so embedded one2many `<list>`/`<tree>`/`<form>` subview fields (like `order_line.product_id`) NEVER leak onto the parent model.
   - Collect fields with unconditional `required="1"` / `required="True"` (v17–v19) or JSON `modifiers='{"required": true}'` (v15–v16) that are NOT unconditionally `invisible` (themselves or via any ancestor `<group>`/`<page>`) and NOT unconditionally `readonly`.
2. **Surface & enforce before `create()`:**
   - Mark discovered view-required fields as `required: true` in `inspect_model(for_write=True)` so the AI agent knows proactively.
   - Merge them into `ActionPlanService.propose()`'s required-field check on `create`, returning `needs_missing_fields` (with explicit instruction never to fabricate placeholder values) until the user supplies the value.
   - For partner-dependent view-required `payment_term_id` (`depends=['partner_id']`), check `res.partner.property_payment_term_id` / `property_supplier_payment_term_id`: skip if the partner already supplies one, and ask the user if the partner has none.

## ⚠️ Pitfalls

- **NEVER call `root.iter("field")` blindly:** It pulls nested one2many subview fields (`order_line` -> `product_id`, `product_uom_id`) onto the parent model and breaks creates.
- **NEVER enforce conditional view expressions (`required="state == 'done'"`) as unconditional:** Only enforce static `1` / `True` (or boolean `modifiers["required"] is True`).
- **Do NOT block unrelated `update` calls on historical records** created before a Studio required rule was introduced; enforce view-required fields on `create`.

## Verification

```bash
PYTHONPATH="odoo stander v2" python3 -m unittest \
  "odoo stander v2/tests/test_hardening_batch1_3.py"
```

Live verification on Solargy Odoo 19 `sale.order`:
- `discover_form_required_fields("sale.order")` detects `['payment_term_id', 'client_order_ref', 'picking_policy']`.
- Creating a quotation for `TOYOTA MISR` (has `45 Days` payment term) without `client_order_ref` returns `needs_missing_fields: ['client_order_ref']` (`Customer Reference`), blocking save exactly like the Odoo browser.

## References

- Implementation: `odoo stander v2/secret_voice/core/odoo/view_inspector.py`, `discovery.py`, `safety/action_plan.py`, `agent/agent_loop.py`
