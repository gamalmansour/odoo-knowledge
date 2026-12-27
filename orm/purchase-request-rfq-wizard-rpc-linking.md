# OCA `purchase.request` -> Linked RFQ via RPC (`purchase.request.line.make.purchase.order`)

- **Category:** ORM / RPC / Procurement (`purchase_request`)
- **Odoo Versions:** Odoo 15, 16, 17, 18, 19 (OCA `purchase_request`)
- **Last Verified:** 2026-12-27

## Problem ❌
Creating a `purchase.order` directly via RPC (`purchase.order.create({"origin": "PR00001", ...})`) sets only the plain-text `origin` field. It does **NOT** create `purchase.request.allocation` links between `purchase.request.line` and `purchase.order.line`, leaving:
- `purchase.request.line.purchased_qty == 0`
- `purchase.request.line.purchase_state == False`
- `purchase.request.purchase_count == 0`
- The Purchase Request remains completely open to duplicate RFQs for the same quantities.

Additionally, creating `purchase.request.line` directly over RPC does not trigger UI `@api.onchange('product_id', 'product_qty')`, leaving `estimated_cost = 0.0` and `product_uom_id = False` (which later crashes the wizard because `purchase.request.line.make.purchase.order.item.product_uom_id` is `required=True`).

## Solution ✅
1. **Hydrate `purchase.request.line` over RPC on `create`:** Populate missing `product_uom_id` from `product.uom_po_id` (fallback `product.uom_id`) and `estimated_cost = round(product.standard_price * product_qty, 2)`.
2. **Create linked RFQs via the official transient wizard `purchase.request.line.make.purchase.order`:**
   - Pre-validate `purchase.request.state in ('approved', 'in_progress')`.
   - Compute `remaining_qty = max(0.0, product_qty - purchased_qty)` per line and **block** if all lines have `remaining_qty <= 0` (prevents duplicate RFQs).
   - Ensure every item dict in `item_ids` supplies a non-empty `product_uom_id` (fallback to `product.uom_po_id` / `product.uom_id`).
   - Pass explicit `active_model="purchase.request"`, `active_ids=[pr_id]`, `active_id=pr_id`, plus `company_id` & `allowed_company_ids` in context when calling `create` and `make_purchase_order`.
   - Read back the created `purchase.order` ID from the returned action `res_id` or `domain` (`[('id', 'in', [...])]`) and verify updated `purchased_qty`, `purchase_state`, and `purchase_count`.

## ⚠️ Pitfalls
- Never rely on `purchase.order.origin` alone for Purchase Request traceability — OCA computes `purchased_qty` and `purchase_state` strictly from `purchase.request.allocation` records created by `make_purchase_order()`.
- On multi-company databases, always pass `company_id` and `allowed_company_ids` matching `purchase.request.company_id`, and forward `purchase_category_id` if that custom field exists on the wizard (`fields_get` check first).
- Always re-verify `product_qty - purchased_qty` right before wizard execution to avoid race-condition duplicate RFQs.
