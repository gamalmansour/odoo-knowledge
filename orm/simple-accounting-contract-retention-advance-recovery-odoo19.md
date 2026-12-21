# Accounting Simple Contract: ZATCA-Compliant Retention, Advance Payment Recovery & PO-to-Bill Propagation (Odoo 19)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 19                                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-21                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `account.move`, `purchase.order`, `retention`, `advance-payment`, `zatca`, `odoo19`, `tax_ids`, `analytic_distribution`

---

## Problem

Contracting companies deploying Odoo 19 Accounting + Procurement without a full BOQ Construction module need automatic **Advance Payment Recovery** and **Retention Withholding** across multiple projects per subcontractor/client. Common implementation pitfalls in Odoo 19 include:

1. **ZATCA VAT Mismatch:** Applying VAT to Retention lines (incorrect in KSA; retention is a 0% cash withholding) or forgetting to apply VAT on Advance Payment Recovery (which must reduce the VAT taxable base since VAT was accounted for on the advance invoice).
2. **Concurrent Over-Recovery / Over-Release:** Two draft bills or retention release moves posted concurrently can push Advance Remaining or Retention Balance below zero if balances are checked only during draft calculation.
3. **Odoo 19 Field Renames in Purchase Tests/Code:** `purchase.order.line` renamed `taxes_id` → `tax_ids` (`ValueError: Invalid field 'taxes_id' on model 'purchase.order.line'`), and `account.tax` strictly enforces `tax_group_id` NOT NULL.
4. **OWL Domain Expression Errors:** Using `(not partner_id, '=', True)` inside XML `domain` attributes fails in Odoo's OWL domain evaluator.

## Root Cause

- Deduction lines generated on `account.move` without a discriminator field (`smart_contract_line_type`) feed back into gross work calculations on recompute.
- Checking remaining advance/retention only at draft time leaves a TOCTOU gap when multiple bills are drafted before posting.
- Odoo 19 unified tax field naming on `purchase.order.line` to `tax_ids`.

## Solution ✅

1. **Classify Move Lines with a Stored Discriminator + Contract FK:**
   Add `smart_contract_id` (`related='move_id.smart_contract_id', store=True, index=True`) and `smart_contract_line_type` (`'none'`, `'advance_recovery'`, `'retention'`, `'site_deduction'`, `'retention_release'`) on `account.move.line`. Base gross work calculations exclusively on `display_type == 'product'` lines where `smart_contract_line_type == 'none'`.
2. **Enforce ZATCA VAT Defaults per Contract (Configurable):**
   - `advance_apply_tax = True` (default): inherits dominant work-line VAT or explicit `advance_tax_ids`.
   - `retention_apply_tax = False` (default): clears `tax_ids` (`0%` VAT).
3. **Cap & Guard Inside `account.move._post()`:**
   Re-aggregate posted recovery/retention via `_read_group(..., exclude_move_id=move.id)` inside `_post()` and raise `UserError` if recovery exceeds unrecovered advance or release exceeds held retention.
4. **Propagate Contract & Analytic from `purchase.order`:**
   Inject `smart_contract_id` in `purchase.order._prepare_invoice()`, default `analytic_distribution` in `purchase.order.line._prepare_account_move_line()`, and trigger `new_moves.action_apply_contract_deductions()` in `action_create_invoice()`.
5. **Safe Conditional View Domain in Odoo 19 XML:**
   ```xml
   domain="[('company_id', '=', company_id), ('state', '=', 'active'), ('contract_type', '=', smart_contract_type_filter)] + ([('partner_id', '=', partner_id)] if partner_id else [])"
   ```

## ⚠️ Pitfalls

- **Never put non-writeable related fields in `@api.constrains`:** Adding a readonly `related` field (e.g., `retention_balance`) to `@api.constrains` emits an Odoo startup/test warning (`@constrains parameter '...' is not writeable`). Constrain only the writeable input field (`release_amount`).
- **Odoo 19 `purchase.order.line` uses `tax_ids`:** Always use `tax_ids` (not legacy `taxes_id`) when creating PO lines in Odoo 19 code or tests.
- **Self-Contained Accounting Tests on Clean DBs:** Databases without a pre-installed Chart of Accounts lack default `purchase`/`sale` journals and `account.tax.group` records; create fallback test journals, payable/receivable accounts, and tax groups in `setUpClass`.

## Verification

```bash
/Users/gamal/odoo/odoo19.0/.venv/bin/python /Users/gamal/odoo/odoo19.0/odoo-bin \
  -c /Users/gamal/odoo/khymah_tech/smart/Docs/smart_odoo19_clean.conf \
  -d smart_odoo19_clean --http-port=8029 \
  --test-tags /smart_accounting_contracts --stop-after-init
# Expected: 0 failed, 0 error(s) of 6 tests
```

## References

- Module: `smart_hr_odoo19/smart_accounting_contracts`
- Related file: `orm/wafi-escrow-disbursement-retention-gate.md`
