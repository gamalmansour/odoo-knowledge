# `stock.picking` Multi-Warehouse `picking_type_id`, Cross-Version `product_uom` & Honest Draft-to-Validate Lifecycle

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19 (verified live on 19.0+e) |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `stock.picking`, `stock.move`, `stock.picking.type`, `uom.uom`, `relative_uom_id`, `button_validate`, `action_confirm`, `ai-agent`

---

## Problem

When an AI agent proposes and executes an internal stock transfer (`stock.picking.create`) across a multi-warehouse Odoo 19 database (e.g., transferring `10 m` of cable from `NCW/Main` to `NCW/Stock shortage`), three production data-integrity bugs occur if the LLM payload is executed verbatim:

1. **Wrong Warehouse Operation Type (`picking_type_id`):** LLMs querying `stock.picking.type` (`order="id desc"`) pick the newest warehouse's Internal Transfers (`Mostorod Warehouse` -> `MOS/INT/00001`) even though both `location_id` and `location_dest_id` belong to `Nasr City Warehouse` (`NCW`).
2. **Incompatible `product_uom` (`Units` instead of `m`):** LLMs frequently pass `product_uom=1` (`Units`) on `stock.move` lines for products whose real `uom_id` is `m` (Meters). On Odoo 19 (`uom.category` removed in favor of `relative_uom_id`), this creates an invalid cross-dimension move line that crashes on validation.
3. **False-Success on Draft Transfer (`state='draft'`):** `stock.picking.create` always leaves the picking in `draft` with zero stock moved (`quantity=0`). Reporting *"Created successfully (#10040)"* without showing the document ref (`NCW/INT/...`), live `draft` state, or a 1-tap Validate step misleads users into thinking stock actually moved.

## Root Cause

- `stock.picking.type` is warehouse-scoped (`warehouse_id`) and operation-scoped (`code`), independent of `location_id`/`location_dest_id` passed in `create()`.
- Odoo 19 replaced `uom.uom.category_id` with a self-referencing `relative_uom_id` tree (where root units have `relative_uom_id=False`).
- Calling `button_validate()` directly on a `draft` `stock.picking` without `action_confirm()` and populated done quantities (`quantity` + `picked=True` on v17–v19, `quantity_done` on v15–v16) fails or validates zero quantity.

## Solution ✅

1. **Warehouse-Aligned `picking_type_id` Normalization (`write_invariants.py`):**
   - Read `warehouse_id` and `usage` for `location_id` & `location_dest_id` from `stock.location`.
   - Derive `expected_code` (`internal` / `incoming` / `outgoing`) and `target_warehouse_id` (preferring internal source warehouse, else internal destination warehouse).
   - If `picking_type_id` is missing or belongs to a different warehouse/code, auto-resolve `stock.picking.type` for `(warehouse_id=target_warehouse_id, code=expected_code)` BEFORE showing the confirmation card.
2. **Cross-Version UoM Compatibility Guard (`v15–v18 category_id` & `v19+ relative_uom_id`):**
   - Batch-read `product.product.uom_id` for all `move_ids` lines; fill missing `product_uom` automatically.
   - Check compatibility via `category_id` (v15–v18) or walking `relative_uom_id` to root (v19+). Auto-correct incompatible units or blind `product_uom=1` (`Units`) guesses to `product.uom_id`, while preserving genuinely compatible units (e.g. `cm` on a `m` product).
   - Display resolved UoM directly on confirmation cards (`× 10 m`).
3. **Honest Post-Create State Disclosure & 1-Tap Validate Flow:**
   - Read back `["display_name", "state"]` after `create()`, always display document ref + live state, and explicitly warn on `stock.picking` drafts that stock has NOT moved yet.
   - Auto-propose a follow-up `workflow_button` (`button_validate`) plan with a 1-tap inline button (`✅ اعتماد وتنفيذ التحويل`).
   - On `button_validate`, run `prepare_stock_picking_for_validate()` (`action_confirm()` if `draft` + populate done `quantity`/`picked` if all 0), call `button_validate()`, and verify live `state == 'done'` before confirming stock movement.

## ⚠️ Pitfalls

- **Never overwrite compatible UoMs:** Only override `product_uom` when missing, cross-dimension incompatible, or a blind `1` (`Units`) guess not requested by the user — keep compatible units like `cm` for a `m` product intact.
- **Never skip post-validate live `state` read-back:** Always verify `state == 'done'` in Odoo before telling the user stock moved; backorder wizards or stock constraints can leave the picking in `assigned`/`confirmed`.

## Verification

```bash
PYTHONPATH="odoo stander v2" python3 -m unittest "odoo stander v2/tests/test_stock_picking_invariants_and_validate.py" -v
```

## References

- Related file: `orm/product-uom-po-id-removed-odoo19.md`
