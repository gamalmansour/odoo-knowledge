# Odoo 18 `stock.quant` Physical Inventory Import: `Counted Quantity` vs. `Inventoried Quantity`, Mandatory Location & Multi-Company Traps

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | data_migration                             |
| Odoo Versions | 16, 17, 18, 19                             |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-31                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `stock.quant`, `inventory_quantity`, `inventory_quantity_auto_apply`, `base_import`, `physical_inventory`, `multi_company`, `lot_id`, `data_migration`

---

## Problem

When importing physical inventory count Excel sheets via **Inventory → Operations → Physical Inventory → ⚙️ Import records** (`stock.quant`), teams hit four severe structural traps before data quality issues are even reached:

1. **Silent Auto-Apply & Performance Collapse:** Using the column header **`Inventoried Quantity`** auto-maps to `inventory_quantity_auto_apply`, which immediately applies the adjustment during import — creating `stock.move`, `stock.move.line`, and valuation journal entries with **zero review step**, requiring `stock.group_stock_manager`, and triggering downstream move hooks on every row (on 80 rows in an Odoo 18 DB with `stock_moves_inventory_snapshot`, `Test` took **18.06s / 8,694 queries** vs. **2.65s / 1,546 queries** with `Counted Quantity`).
2. **Missing Mandatory Location:** Count sheets exported or edited by warehouse teams often drop `Location`, failing immediately with:
```text
Missing required value for the field 'Location'
```
3. **False Mass-Mismatch in Multi-Company Databases:** Running the import while logged into a different active company than the warehouse's company causes hundreds of false errors on valid records:
```text
No matching records found for the following name in field Location: ...
No matching records found for the following name in field Product: ...
No matching records found for the following name in field Lot/Serial Number: ...
```
4. **Unmapped `Lot/Serial Number` & Unimportable Scratch Columns:** Even Odoo's own label `Lot/Serial Number` remains unmapped (`To import, select a field...`), while leftover export columns (`Reserved Quantity`, `Unit of Measure`) and Excel formula scratch columns pollute the mapping screen.

## Root Cause

1. **`inventory_quantity_auto_apply` Inverse Side-Effect:** In `addons/stock/models/stock_quant.py`, the field labeled `Inventoried Quantity` is `inventory_quantity_auto_apply` with `inverse='_set_inventory_quantity'`. Writing to it inside `base_import` triggers `action_apply_inventory()` immediately instead of staging counts on `inventory_quantity` (`Counted Quantity`).
2. **Active Company Context in `base_import`:** `base_import.import.execute_import()` runs in the UI session's active company (`allowed_company_ids[0]`), enforcing multi-company `ir.rule` filters on `stock.location`, `product.product`, and `stock.lot`.
3. **The `/` Delimiter Rule in `_get_mapping_suggestion()`:** In `addons/base_import/models/base_import.py`, headers containing `/` bypass exact label matching (`if '/' not in header:`) and are split as relational paths (`['Lot', 'Serial Number']`), causing even Odoo's native `Lot/Serial Number` label to fail auto-mapping.

## Solution ✅

### 1. Switch to the Target Company First
Before clicking **Import records**, use the top-right company switcher to select the exact company that owns the warehouse/locations being counted.

### 2. Clean the Workbook Structure Before Import
Keep a copy of the original client sheet untouched and build a clean import workbook containing only importable columns, with all Excel formulas materialized to static values (`openpyxl.load_workbook(..., data_only=True)`):

| Column Header (UI-Friendly) | Technical Header (100% Auto-Map) | Purpose |
|---|---|---|
| `Location` | `location_id` | Explicit internal location `complete_name` (e.g., `ATHER/Stock`, `Physical Locations/EXP STOCK/QUARANTINE`) |
| `Product` | `product_id` | Product display name / database ID |
| `Lot/Serial Number` *(manual map)* | `lot_id` *(auto-maps)* | Existing lot name or database ID (`lot_id/.id`) |
| **`Counted Quantity`** | **`inventory_quantity`** | Stages counted qty safely for `Difference` review before clicking **Apply** |

### 3. Drop Non-Importable & Scratch Columns
Remove readonly/export-only columns (`Reserved Quantity`, `Unit of Measure`, `Available Quantity`, `Value`) and warehouse working columns (`New Quantity`, `NEW`, `NEW BATCH`, duplicate columns) from the `stock.quant` import sheet.

### 4. Validate via **Test** Before **Import**, Then Review Before **Apply**
1. Upload the cleaned workbook in **Physical Inventory → Import records**.
2. Confirm `Counted Quantity` maps to **`Counted Quantity`** (NEVER `Inventoried Quantity`).
3. Click **Test** and confirm **0 errors** (and confirm in logs that no `stock.move` creation fired).
4. Only after **Test** passes cleanly, click **Import**, inspect the `Difference` column in Physical Inventory, and click **Apply** deliberately.

## ⚠️ Pitfalls

- **Never map to `Inventoried Quantity` (`inventory_quantity_auto_apply`) on bulk counts:** Besides skipping accounting/quantity review, any custom module hooking `stock.move`/`stock.move.line` `create()` (e.g., inventory snapshot/audit loggers) will fire per row during both `Test` and `Import`, multiplying queries by 5–10× and causing HTTP timeouts on 2,000+ row sheets.
- **Do not trust `Lot/Serial Number` to auto-map:** Always verify the mapping dropdown on the `Lot/Serial Number` column (or rename the header to `lot_id` / `lot_id/.id`).
- **Keep the original file untouched:** Always transform into a versioned working copy (`*_v2.xlsx`) so audit reconciliation back to the warehouse team's original count sheet stays intact.

## Verification

1. Switch active company in Odoo UI to the target warehouse's company.
2. Open **Inventory → Operations → Physical Inventory → ⚙️ → Import records** and upload the cleaned workbook.
3. Verify `Location` → `Location`, `Product` → `Product`, `Counted Quantity` → `Counted Quantity` auto-map cleanly with zero junk columns.
4. Click **Test** and verify in server logs that `base_import.import/execute_import` completes rapidly without creating any `stock.move` records.

## References

- Odoo 18 Core: `addons/stock/models/stock_quant.py` (`inventory_quantity` vs `inventory_quantity_auto_apply`)
- Odoo 18 Core: `addons/base_import/models/base_import.py` (`_get_mapping_suggestion`, slash splitting)
- Related entry: `data_migration/excel-import-header-mapping-and-many2one-resolution.md`
