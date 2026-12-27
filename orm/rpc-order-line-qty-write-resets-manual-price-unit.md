# External RPC Line Quantity Write Resets Manual `price_unit` to Pricelist (Odoo 17–19)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 17, 18, 19                                 |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-27                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `sale.order.line`, `purchase.order.line`, `account.move.line`, `price_unit`, `technical_price_unit`, `rpc`, `write`

---

## Problem

When an external integration, bot, or RPC client creates a `sale.order` (or `purchase.order` / draft `account.move`) with a manual line `price_unit` (e.g., `105.00` SAR while the pricelist price is `64.00` SAR) and later updates **only the quantity** via One2many command `[1, line_id, {"product_uom_qty": 12}]`, Odoo silently overwrites `price_unit` back to the pricelist price (`64.00`), producing a wrong total (`768.00` instead of `1,260.00`) with zero error or warning.

## Root Cause

In Odoo 17–19 `sale.order.line`, `_compute_price_unit()` depends on `product_uom_qty`, `product_uom`, and `product_id`. To decide whether a line's price was manually overridden, Odoo compares `price_unit` against `technical_price_unit`. However, during `create()`, `_add_precomputed_values` copies the create-time `price_unit` into `technical_price_unit`, making `technical_price_unit == price_unit`. On a subsequent `write` that modifies `product_uom_qty` without explicitly including `price_unit`, Odoo treats the price as unedited and recomputes it from the pricelist.

## Solution ✅

1. **Pin existing `price_unit` and `discount` right before executing `write`:** Whenever an external `write` sends `[1, line_id, patch]` changing quantity or UoM (without changing `product_id`) on `sale.order`, `purchase.order`, or draft `account.move`, read the live line's `price_unit` (and non-zero `discount`) and inject them into `patch` before calling `write()`.
2. **Post-write total verification:** Re-read `amount_total` immediately after `write()` and compare it against the user-approved preview total; if any server-side rule/fiscal/tax logic still changed the total, flag the discrepancy loudly instead of returning a green success message.

```python
# Right before client.execute_kw(model, "write", [[res_id], vals], ...):
# For each [1, line_id, patch] where qty/UoM changed and product_id did NOT change:
if "price_unit" not in patch and live_line.get("price_unit") is not None:
    patch["price_unit"] = float(live_line["price_unit"])
if "discount" not in patch and abs(float(live_line.get("discount") or 0.0)) > 1e-9:
    patch["discount"] = float(live_line["discount"])
```

## ⚠️ Pitfalls

- **Do NOT inject `price_unit` if `product_id` changed** in the same command — swapping the product legitimately expects the new product's price unless the caller explicitly passed one.
- **Pin at execution time, not proposal time** if your approval layer stores the user's clean diff (`payload_json`) or validates hallucinated `price_unit: 0.0` before confirmation; pinning right before `write()` also protects edited pending plans and avoids an extra RPC on cancelled proposals.
- **Always check `discount` field existence** (`purchase.order.line` may not have `discount` unless `purchase_discount` or Odoo 18+ discount is installed) — fall back cleanly if reading `discount` fails.

## Verification

Write a regression test with a mock/live Odoo 18 server whose `write()` resets `price_unit` to the pricelist price whenever `product_uom_qty` is written without `price_unit`, and assert:
1. Updating `10 -> 12` at manual price `105` (pricelist `64`) saves `amount_total = 1,260.00` across `sale.order`, `purchase.order`, and discounted draft `account.move`.
2. Forcing a post-write mismatch (`768` vs `1,260`) strips success checkmarks and displays both totals to the user.

## References

- Related file: `views/one2many-subview-modifiers-miss-the-mobile-surfaces.md`
