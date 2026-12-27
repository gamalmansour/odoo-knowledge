# `stock.quant` Internal Locations Inflate Sellable Stock Beyond `product.product.qty_available`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-27                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `stock.quant`, `product.product`, `qty_available`, `free_qty`, `stock.warehouse`, `lot_stock_id`, `quarantine`, `inventory`

---

## Problem

Querying `stock.quant` with `[["location_id.usage", "=", "internal"]]` and summing `quantity` / `available_quantity` returns a higher stock balance than Odoo's own product screen (`product.product.qty_available` / `free_qty`). For example, a pharmaceutical product with `76` sellable units in warehouses and `6` expired/quarantine units in `EXP STOCK/QUARANTINE` (`usage='internal'`, NOT under any `stock.warehouse.lot_stock_id`) is reported as `82` available units instead of `76`.

## Root Cause

In Odoo Inventory, non-warehouse holding locations (quarantine, expired stock, inspection, damaged bins) are routinely configured with `usage = 'internal'` so they remain on-balance-sheet physical locations, **outside** any active `stock.warehouse.lot_stock_id` hierarchy. Odoo's native `product.product._compute_quantities()` restricts `qty_available` and `free_qty` to locations that are `child_of` active warehouse stock locations (`stock.warehouse.lot_stock_id`), whereas a raw `stock.quant` domain on `location_id.usage = 'internal'` sums every internal location indiscriminately.

## Solution ✅

Never hardcode location names (`QUARANTINE`, `EXP`, `DAMAGED`). Use Odoo's native inventory model:

1. **Authoritative sellable totals:** Read `qty_available` (sellable on-hand) and `free_qty` (sellable unreserved) directly from `product.product`.
2. **Warehouse-scoped location classification:** Query `stock.warehouse` (`fields=["lot_stock_id"]`) and resolve all internal descendants via `stock.location` `[["id", "child_of", lot_stock_ids], ["usage", "=", "internal"]]`.
3. **Separate presentation:** Report `free_qty` / `qty_available` as the primary sellable stock figure, and list any `stock.quant` rows whose `location_id` is NOT in the warehouse `lot_stock_id` tree in a separate "non-sellable internal locations" section.

```python
wh_rows = client.execute_kw("stock.warehouse", "search_read", [[]], {"fields": ["id", "lot_stock_id"]})
root_ids = [w["lot_stock_id"][0] for w in wh_rows if isinstance(w.get("lot_stock_id"), list)]
sellable_locs = client.execute_kw(
    "stock.location", "search_read",
    [[["id", "child_of", root_ids], ["usage", "=", "internal"]]],
    {"fields": ["id"]},
)
sellable_ids = {r["id"] for r in sellable_locs}
```

## ⚠️ Pitfalls

- **Guard against `False` (`bool`) values over XML-RPC / JSON-RPC:** In Python, `isinstance(False, int)` is `True` and `float(False) == 0.0`. Always check `not isinstance(qa, bool) and isinstance(qa, (int, float))` before overwriting `stock.quant` totals with `qty_available` or `free_qty`, otherwise missing/restricted fields silently zero out valid stock balances!
- **When `free_qty` is unavailable** (older versions or custom projections), fall back to `max(0.0, qty_available - reserved_quantity)` rather than treating `qty_available` as unreserved.
- **Do not hardcode location names:** Different companies name quarantine/expired bins in Arabic, English, French, or custom codes — `stock.warehouse.lot_stock_id` (`child_of`) works identically across every Odoo database worldwide.

## Verification

Seed products across both a warehouse child location (`WH/Stock`, 76 units) and a sibling internal location outside `lot_stock_id` (`EXP STOCK/QUARANTINE`, 6 units), set `product.product.qty_available = 76` and `free_qty = 76`, and assert:
1. Primary sellable total = `76` (never `82`).
2. `non_sellable_internal_quantity = 6` listed separately with its location name.
3. Products whose RPC response omits `qty_available` (returns `False`) still preserve their exact `stock.quant` `quantity` / `reserved_quantity` / `available_quantity`.

## References

- Odoo Core `addons/stock/models/product.py` (`_compute_quantities_dict` & `_get_domain_locations`)
