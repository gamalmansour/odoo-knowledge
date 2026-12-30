# Odoo Live Accounting & GL Impact Preview Before Chat Mutations (`stock_account` / `account.move`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All (15, 16, 17, 18, 19, 20)               |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `stock_account`, `standard_price`, `inventory-valuation`, `account.move`, `gl-impact`, `safety-cage`, `secret-voice`

---

## Problem

In Odoo ERP with `stock_account` installed, writing `product.product.standard_price` (or `product.template.standard_price`) is **not** a harmless master-data field edit when the product is storable, its category uses **Automated Inventory Valuation (`property_valuation == 'real_time'`)**, its costing method is `standard` or `average`, and it has non-zero valued stock (`quantity_svl` / `qty_available != 0`). Odoo immediately executes `_change_standard_price()`, which creates:

1. A `stock.valuation.layer` revaluation adjustment (`value = (new_cost - old_cost) * qty`).
2. A **posted `account.move`** hitting `property_stock_valuation_account_id` and either `property_stock_account_input_categ_id` (cost increase) or `property_stock_account_output_categ_id` (cost decrease).

If an AI assistant presents a plain field-diff confirmation card (`60.00 -> 148.20`) without disclosing the live GL impact, users can inadvertently post dozens of unintended valuation journal entries — and reversing `standard_price` manually later creates offsetting residual balances between Stock Interim (Received) and Stock Interim (Delivered).

## Root Cause

- Confirmation cards treated GL-posting writes (`standard_price`, `account.move.action_post`, `account.payment.action_post`, `stock.picking.button_validate`, `stock.quant` adjustments, `hr.expense.sheet.action_sheet_move_post`) purely as generic field updates or state transitions without inspecting live Odoo valuation/journal metadata beforehand.
- Structural accounting configuration models (`account.account`, `account.tax`, `account.journal`, `stock.valuation.layer`, `stock.warehouse`, `hr.salary.rule`) and GL-routing properties (`product.category.property_valuation`, `res.partner.property_account_receivable_id`) lacked write-only protection while remaining readable.

## Solution ✅

Implement a two-layer **Accounting Transparency & Structural Guard** architecture:

1. **Structural Accounting Write Protection (`accounting_write_policy.py` + `policy.py`):**
   - Keep `SAFETY_WRITE_BLOCKED_MODELS` (`stock.valuation.layer`, `account.account`, `account.journal`, `account.tax`, `account.fiscal.position`, `account.full.reconcile`, `account.partial.reconcile`, `account.fiscal.year`, `account.change.lock.date`, `stock.warehouse`, `stock.location`, `stock.picking.type`, `hr.salary.rule`, `hr.payroll.structure`) **100% readable** (`is_model_blocked() == False`) for CFO reporting, but **strictly blocked from chat writes** (`is_model_write_blocked()` in `check_write_mode_policy()`).
   - Reject writes to GL-rewiring properties (`SAFETY_WRITE_BLOCKED_FIELDS`: `product.category.property_valuation`, `property_cost_method`, `property_stock_*`, `res.partner.property_account_*`, `product.*.property_account_*`) inside `is_field_writable()`.

2. **Live Accounting & GL Impact Preview Engine (`accounting_write_policy.py` + `accounting_impact_preview.py`):**
   - Keep operational actions (`standard_price`, `account.move`, `account.payment`, `stock.picking`, `stock.quant`, `hr.expense.sheet`) fully open, and render a live **📊 Expected Accounting Impact** section directly on every single and batch confirmation card before user confirmation:
     - **`standard_price` (single & batch):** Batch-fetches product (`is_storable` on v18–v20 / `type == 'product'` on v15–v17, `quantity_svl` / `qty_available`, `categ_id`, `uom_id`, `currency_id`) and `product.category` (`property_valuation`, `property_cost_method`, valuation/input/output accounts, journal) in 2 RPCs. Shows exact Debit/Credit accounts, journal, unit delta, and net GL impact (plus aggregated batch net/gross impact + top 3 impacted items). Explicitly distinguishes non-storable, `manual_periodic`, `fifo`, and `qty == 0` (no immediate JE).
     - **`account.move` (`action_post`, single & batch):** Reads live `account.move.line` debit/credit rows and summarizes exact Debit & Credit accounts and total balanced JE.
     - **`account.payment` (`action_post`):** Shows Bank/Cash Journal ↔ AR/AP direction and amount.
     - **`stock.picking` (`button_validate`, single & batch):** Distinguishes Internal Transfer (0 GL impact) vs Automated Receipt/Delivery estimated valuation (`qty × standard_price`).
     - **`stock.quant` (`inventory_quantity` / `action_apply_inventory`) & `hr.expense.sheet` (`action_sheet_move_post`):** Shows live inventory adjustment valuation delta and Expense vs Employee Payable/Bank movement.

## ⚠️ Pitfalls

- **Fail-Safe on `AccessError` (Never Claim "No Impact"):** If the logged-in user lacks read access on `product.category` accounting fields, never silently omit the warning or assume `manual_periodic`. Always render an explicit fail-safe accounting warning advising accountant review.
- **Odoo 18+ `is_storable` vs Odoo 15–17 `type == 'product'`:** Odoo 18 merged `product` into `consu` + boolean `is_storable`. Always inspect `is_storable` first (when boolean) before falling back to `type == 'product'`, and use defensive `_safe_search_read()` with `fields_get` fallback so missing fields never break across versions.
- **Odoo 18 Stock Interim Asymmetry:** Increasing `standard_price` credits `property_stock_account_input_categ_id` while decreasing debits `property_stock_account_output_categ_id`. Reversing a wrong `standard_price` manually zeroes Stock Valuation but leaves offsetting residual balances across Interim Received & Delivered unless settled by an accountant.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests.test_accounting_impact_preview tests.test_architecture_hygiene -v
./scripts/release_gate.sh
```

## References

- Related entry: `misc/llm-multi-turn-bulk-update-amnesia-and-formula-engine.md`
- Secret Voice ERP v2 Task Log: `TSK-361`
