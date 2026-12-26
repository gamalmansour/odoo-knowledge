# Odoo 18 Stock Movement Summary & Stock Card: Multi-Lot SVL Allocation, Valuation-Only Layers & Internal Transfer Costing

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 17, 18                                     |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-26                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `stock`, `stock_account`, `stock_valuation_layer`, `stock_move_line`, `lot`, `reporting`, `xlsxwriter`

---

## Problem

Odoo 18 has no single out-of-the-box report showing **Opening Balance, Detailed Additions, Detailed Deductions, Valuation Adjustments, and Closing Balance** per product (or per Lot/Batch) over a date range with a chronological **Stock Card** drill-down.

When teams build custom movement reports, four subtle accounting & security bugs repeatedly break General Ledger reconciliation:

1. **Multi-Lot Valuation Double-Counting:** When `product.lot_valuated = False` (standard AVCO/FIFO), `stock.valuation.layer.lot_id` is `NULL` (1 SVL per `stock.move`). Joining `svl.stock_move_id = sml.move_id` directly duplicates the entire move value across every lot line on that move.
2. **Missing Value-Only Layers:** Landed Costs, Manual Revaluations, and Invoice Price Differences create `stock.valuation.layer` rows with `quantity = 0` or `stock_move_id IS NULL`. Ignoring them causes Closing Value to drift from the Inventory GL account.
3. **Internal Warehouse Transfers in Single-Location Reports:** Odoo creates zero `stock.valuation.layer` rows for internal transfers within the same company, leaving single-warehouse valuation unbalanced unless historical cost is estimated.
4. **Menu & Field Security Leakage:** `stock.menu_warehouse_report` is restricted to `stock.group_stock_manager`, blocking warehouse keepers (`stock.group_stock_user`), while hiding monetary columns only in XML views still leaks values via RPC/Export/XLSX/PDF.

## Root Cause

- `stock.move.line` tracks physical quantities (`quantity_product_uom`) per location and `lot_id`, while `stock.valuation.layer` tracks company-wide financial valuation per `stock.move` (and only per `lot_id` when `product.lot_valuated` is enabled).
- `product.product.standard_price` in Odoo 18 is stored as a PostgreSQL `jsonb` column keyed by `str(company_id)` (not `ir.property`).

## Solution ✅

Build a `TransientModel`-backed SQL CTE report engine with shared CTEs for both the Summary and the Detailed Stock Card so both views are mathematically guaranteed to match:

1. **Always join `stock_move` and filter `sm.state = 'done'`** (never trust `sml.state` alone), and aggregate `sml.quantity_product_uom` (base UoM).
2. **Pre-aggregate move-linked quantity SVLs** into `svl_move_lot` (`lot_id IS NOT NULL`) and `svl_move_prod` (`lot_id IS NULL`), then allocate proportionally across `stock_move_line` rows:
   - Lot-valuated: `lot_svl_val * (sml.quantity_product_uom / NULLIF(move_lot_qty_total, 0))`
   - Product-valuated: `prod_svl_val * (sml.quantity_product_uom / NULLIF(move_qty_total, 0))`
3. **Capture Value-Only SVLs (`stock_move_id IS NULL OR quantity = 0`)** in a dedicated `valuation_adj_value` bucket, resolving `COALESCE(svl.stock_move_id, parent_svl.stock_move_id)` so Landed Costs trace back to their receipt warehouse and batches.
4. **Estimate Internal Transfers (Single-Location Mode Only)** via a `LEFT JOIN LATERAL` computing cumulative historical weighted average cost (`SUM(value) / SUM(quantity)` for `create_date <= sml.date`), falling back to `(pp.standard_price->>company_id_str)::double precision`, and flagging the row transparently.
5. **Convert User Timezone Dates to UTC Naive Bounds** `[dt_from, dt_to_excl)` before querying `sml.date` and `svl.create_date`.
6. **Enforce Valuation Separation Server-Side:** Gate every monetary field with a dedicated group (`group_stock_movement_valuation`, implied by `account.group_account_readonly` & `account.group_account_manager`), check `env.user.has_group(...)` in SQL/XLSX/QWeb, and tie generated `ir.attachment` XLSX files to a `TransientModel` protected by `[('create_uid', '=', user.id)]`.
7. **Expose Menus Without Modifying Core Groups:** Place separate menu items under `stock.menu_warehouse_report` (Inventory Managers), `stock.menu_stock_warehouse_mgmt` (Warehouse Keepers), and `account.account_reports_management_menu` (Accountants).

## ⚠️ Pitfalls

- **Scrap Locations Have `usage = 'inventory'`:** Always classify `sm.scrapped = TRUE OR dest.scrap_location = TRUE` **before** general `inventory` adjustments in SQL `CASE` expressions, otherwise scrap merges into negative adjustments.
- **List Header Buttons with `display="always"`:** Clicking a toolbar button with no checkboxes selected calls the Python method on an empty recordset — resolve the parent wizard from `self.env.context.get('default_wizard_id')` as fallback.
- **Odoo 18 Unit Tests Without Pickings:** Set `move.picked = True` before `move._action_done()`, otherwise Odoo 18 skips unpicked moves and creates zero SVLs.
- **Accountants Without `stock.group_stock_user` Cannot Read `stock.lot`:** Odoo's `stock_account` grants `account.group_account_readonly` read access to `stock.picking` and `stock.move`, but NOT `stock.lot`. Add a read-only (`1,0,0,0`) ACL row on `stock.model_stock_lot` for your valuation group so accountants can filter and drill down by Lot/Batch without `AccessError`.
- **Custom Company PDF Layouts May Read `o.name`:** Always define a `name` field (computed `Char`) on report `TransientModel` wizards rendered via `web.external_layout`, because custom corporate headers frequently reference `o.name`.
