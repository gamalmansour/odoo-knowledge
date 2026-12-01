# Aged Receivable Custom Column Crashes Unfold All & XLSX Export with `KeyError`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 18 (Enterprise)                            |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `account_reports`, `aged_receivable`, `unfold_all`, `custom_column`, `xlsx`

---

## Problem

When adding a custom column (e.g., `payment_term`) to Odoo 18 Enterprise's `account_reports.aged_receivable_report` and overriding only `_report_custom_engine_aged_receivable`, normal collapsed views work, but clicking **Unfold All** or exporting **XLSX/PDF** crashes with:

```
File ".../enterprise/account_reports/models/account_aged_partner_balance.py", line 345, in _common_custom_unfold_all_batch_data_generator
    (aml_data['aml_id'], aml_data[expression.subformula])
KeyError: 'payment_term'
```

## Root Cause

`_common_custom_unfold_all_batch_data_generator()` bypasses `_report_custom_engine_aged_receivable()` and directly invokes `_aged_partner_report_custom_engine_common()` (for AML rows) and `_prepare_partner_values()` (for partner rows). Any custom expression `subformula` missing from either dict raises `KeyError`.

## Solution ✅

Override `_aged_partner_report_custom_engine_common` and `_prepare_partner_values` to seed the custom key placeholder, then batch-populate actual display values in `_custom_line_postprocessor` (avoiding SQL duplication and N+1 queries):

```python
class AgedReceivableCustomHandler(models.AbstractModel):
    _inherit = 'account.aged.receivable.report.handler'

    def _prepare_partner_values(self):
        vals = super()._prepare_partner_values()
        vals['payment_term'] = None
        return vals

    def _aged_partner_report_custom_engine_common(
        self, options, internal_type, current_groupby, next_groupby, offset=0, limit=None
    ):
        res = super()._aged_partner_report_custom_engine_common(
            options, internal_type, current_groupby, next_groupby, offset=offset, limit=limit
        )
        if isinstance(res, dict):
            res.setdefault('payment_term', None)
        elif isinstance(res, list):
            for _key, val_dict in res:
                if isinstance(val_dict, dict):
                    val_dict.setdefault('payment_term', None)
        return res
```

## ⚠️ Pitfalls

- **Always test with `{'unfold_all': True}` AND `report.export_to_xlsx(options)`:** Collapsed rendering does not execute `_common_custom_unfold_all_batch_data_generator`.
- **True `due_date` under `base_on_invoice_date`:** Standard SQL aliases `aging_date_field` as `due_date`, so switching the filter to *Based on Invoice Date* makes `due_date` return `invoice_date`. Overwrite `due_date` in `_custom_line_postprocessor` from `aml.date_maturity or aml.date`.

## Verification

```bash
./odoo-bin -c atheer.conf -d atheer_test --test-enable --test-tags /atheer_aged_receivable_payment_terms --stop-after-init
```

## References

- `enterprise/account_reports/models/account_aged_partner_balance.py`
