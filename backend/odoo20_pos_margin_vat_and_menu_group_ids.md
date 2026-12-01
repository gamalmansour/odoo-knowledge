# Odoo 20 Point of Sale: Profit Margin VAT (`15/115`) Split, `ir.ui.menu.group_ids`, and `pos.payment.method.type`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 20                                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo20`, `point_of_sale`, `l10n_sa_pos`, `profit_margin_vat`, `group_ids`, `ir.ui.menu`, `pos_payment_method`

---

## Problem

Three Odoo 20 changes encountered when extending `point_of_sale` for Saudi Profit Margin VAT (`15/115`) and menu visibility restrictions:

1. Modifying `ir.ui.menu` groups in XML using `<field name="groups_id" .../>` raises `ValueError: Invalid field 'groups_id' in 'ir.ui.menu'`.
2. Creating `pos.payment.method` programmatically with only `name` and `journal_id` raises `psycopg2.errors.NotNullViolation: null value in column "type" of relation "pos_payment_method"`.
3. Applying KSA Profit Margin VAT (`15/115` on margin only, 0% on principal) inside Odoo 20 POS without distorting customer cart totals or breaking POS refunds/discounts.

## Root Cause

1. In Odoo 19/20, `ir.ui.menu.groups_id` was renamed to `group_ids` (aligning with `res.users.group_ids`).
2. In Odoo 20, `pos.payment.method.type` (`'bank'`, `'cash'`, `'pay_later'`) is NOT NULL and must be passed explicitly on `create()`.
3. Odoo 20 POS computes all accounting lines (both session closing entries and individual ZATCA customer invoices/credit notes) through `pos.order.line._prepare_base_lines_for_taxes_computation()`.

## Solution ✅

```xml
<!-- 1. Use group_ids (NOT groups_id) on ir.ui.menu in Odoo 20 -->
<record id="my_module.my_menu" model="ir.ui.menu">
    <field name="group_ids" eval="[(6, 0, [ref('my_module.group_manager')])]"/>
</record>
```

```python
# 2. Always pass 'type' when creating pos.payment.method in Odoo 20
env['pos.payment.method'].create({
    'name': 'Mada / Visa',
    'type': journal.type,  # 'bank' or 'cash'
    'journal_id': journal.id,
    'company_id': company.id,
})

# 3. Override pos.order.line._prepare_base_lines_for_taxes_computation()
# Split Margin-Scheme products into 2 base_lines:
#   (a) Principal = min(cost, effective_unit) -> 0% tax, account 403000 or 212200
#   (b) Margin    = max(effective_unit - principal, 0) -> 15% tax_included, account 403000 or 404000
# Works automatically for POS invoices, session closing, POS discounts, and POS refunds!
```

## ⚠️ Pitfalls

- Set `product_id=self.env['product.product']` on the second (margin) base line so Anglo-Saxon perpetual COGS is not posted twice on Buy Outright items.
- Always open POS sessions with a user holding `point_of_sale.group_pos_user`/`group_pos_manager` (not `OdooBot` in shell).

## Verification

```python
# On a 5,000 SAR sale (4,000 cost):
# Principal = 4,000.00 (0.00 VAT), Net Margin = 869.57, VAT = 130.43 -> Total = 5,000.00 exact.
```

## References

- Odoo 20 `addons/point_of_sale/models/pos_order_line.py` (`_prepare_base_lines_for_taxes_computation`)
- Odoo 20 `addons/point_of_sale/models/pos_order.py` (`_prepare_account_move_line_data`)
