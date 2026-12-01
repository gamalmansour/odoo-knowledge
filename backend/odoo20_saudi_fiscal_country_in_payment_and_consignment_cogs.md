# Odoo 20 Accounting Pitfalls: Saudi Domestic Fiscal Country, `in_payment` Residual, and Consignment COGS

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 20                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo20`, `l10n_sa`, `fiscal_position`, `in_payment`, `amount_residual`, `consignment`, `property_valuation`, `periodic`, `account_move`

---

## Problem

Three silent financial integrity traps in Odoo 20 when configuring Saudi localization (`l10n_sa`), prepayment gates, and IFRS 15 consignment inventory:

1. **0% Exports VAT on Domestic Saudi Invoices:** Even when `company.country_id` and customer `country_id` are `SA`, domestic Saudi invoices silently map `15%` VAT to `0% Exports` (`Foreign Trade`).
2. **`amount_residual == amount_total` on `in_payment` Invoices:** Computing paid advance amounts as `inv.amount_total - inv.amount_residual` returns `0.00` right after `account.payment.register` on bank journals (before bank reconciliation).
3. **Consignment Sales Triggering Bogus COGS Entries & ValueError on `'manual_periodic'`:** Selling vendor-owned consignment items under a perpetual valuation category with `standard_price > 0` posts Anglo-Saxon COGS entries (`Dr Clearing / Cr Inventory`), distorting Balance Sheet inventory and clearing accounts. Setting `property_valuation = 'manual_periodic'` raises `ValueError: Wrong value for product.category.property_valuation: 'manual_periodic'`.

## Root Cause

1. When a database is created with default `US` country before switching to `SA`, `res.company.account_fiscal_country_id`, `account.tax.country_id`, `account.tax.group.country_id`, and the `Domestic` fiscal position (`country_id`) remain `US`, causing Saudi (`SA`) partners to auto-match `Foreign Trade`.
2. In Odoo 20, `account.payment.register` on bank/clearing journals marks the invoice `payment_state = 'in_payment'` while keeping `amount_residual == amount_total` until bank statement reconciliation.
3. In Odoo 20, `product.category.property_valuation` selection keys changed from `'manual_periodic'` to `'periodic'` (`('periodic', 'Periodic (at closing)')`, `('real_time', 'Perpetual (at invoicing)')`). Additionally, `account.move.line.display_type` for invoice product lines is `'product'` (not `False`), so `if not l.display_type:` skips all product lines!

## Solution ✅

```python
# 1. Align Saudi fiscal country across company, taxes, tax groups, and Domestic FP
sa = env.ref('base.sa')
env.company.write({'account_fiscal_country_id': sa.id})
env['account.tax.group'].search([('company_id', '=', env.company.id)]).write({'country_id': sa.id})
env['account.tax'].search([('company_id', '=', env.company.id)]).write({'country_id': sa.id})
env['account.fiscal.position'].search([('name', '=', 'Domestic')], limit=1).write({'country_id': sa.id})

# 2. Compute paid advance amounts accounting for Odoo 20 in_payment state
paid = sum(
    inv.amount_total if inv.payment_state in ('paid', 'in_payment')
    else (inv.amount_total - inv.amount_residual)
    for inv in posted_invoices
)

# 3. IFRS 15 Consignment zero-COGS safeguard in Odoo 20
cons_cat.property_valuation = 'periodic'  # NOT 'manual_periodic'
cons_product.standard_price = 0.0         # Vendor-owned stock has 0 LMB cost
```

## ⚠️ Pitfalls

- When iterating invoice product lines in Odoo 16–20, always filter `l.display_type == 'product'`, never `if not l.display_type:`.
- Always check the live Trial Balance (`110110`, `212100`, `212200`, `251000`) after posting demo/seed invoices to catch fiscal-country or Anglo-Saxon COGS leaks immediately.

## Verification

```bash
# Confirm company fiscal country = SA and Domestic FP resolves for SA partners
env['account.fiscal.position']._get_fiscal_position(sa_partner).name == 'Domestic'
```

## References

- Odoo 20 `addons/stock_account/models/product.py` (`property_valuation` selection)
- Odoo 20 `addons/account/wizard/account_payment_register.py`
