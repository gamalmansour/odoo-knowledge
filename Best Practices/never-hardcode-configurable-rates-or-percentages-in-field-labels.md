# Never Hardcode Configurable Rates, Percentages, or Multipliers in Static Field Labels or Views

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | Best Practices                             |
| Odoo Versions | All                                        |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-21                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `best-practices`, `ux`, `labels`, `field-string`, `rates`, `percentages`, `statutory`, `payroll`, `social-insurance`, `tax`, `i18n`

---

## Problem

When developers embed configurable business or statutory percentages/multipliers inside static Odoo field `string` labels, `Selection` option labels, XML button text, XML `<field sum="..."/>` footer strings, or `.po` translations — for example:

```python
# BAD ❌ — Static percentages baked into field labels
si_employee_share = fields.Monetary(string='Monthly Employee Share (11%)', ...)
si_company_share = fields.Monetary(string='Monthly Company Share (18.75%)', ...)
si_total_monthly = fields.Monetary(string='Total Monthly NOSI (29.75%)', ...)
```

The moment a law changes or an administrator updates the rate in configuration (e.g., annual Egyptian NOSI Law 148/2019 contribution rate increases, VAT rate changes, commission tiers, or overtime multipliers), the live calculation updates accurately from the config table, **while the UI still displays the stale hardcoded percentage in the label** — creating a direct contradiction between the label (`11%`) and the computed number (e.g., `11.5%`) that erodes user trust and looks like a calculation bug.

## Root Cause

Field `string` attributes, `Selection` tuples, XML button labels, and `.po` translation entries are static metadata stored in `ir.model.fields` / `ir.ui.view` / `ir.translation` at module install/upgrade time. They do **not** re-evaluate when a user edits a configuration record in the UI.

## Solution ✅

Keep all static UI metadata **100% rate-agnostic**, and render actual percentages dynamically ONLY inside runtime outputs (Excel headers, PDF reports, Journal Entry descriptions, Chatter notifications, or dedicated numeric rate columns/fields):

```python
# GOOD ✅ — Rate-agnostic static labels in Python & XML
si_employee_share = fields.Monetary(string='Monthly Employee Share', ...)
si_company_share = fields.Monetary(string='Monthly Company Share', ...)
si_total_monthly = fields.Monetary(string='Total Monthly NOSI', ...)
```

```xml
<!-- GOOD ✅ — Rate-agnostic XML button & list sum labels -->
<button name="action_compute_si_subscription_from_comprehensive"
        string="Calculate Capped Subscription Wage"
        type="object"/>
<field name="si_employee_share" widget="monetary" sum="Total Employee Share"/>
```

```python
# GOOD ✅ — Dynamic percentages in runtime exports / journal entries
si_rate = self.config_id.employee_si_rate or 0.0
header = f"Employee Share ({si_rate:g}%)" if si_rate else "Employee Share"
```

## ⚠️ Pitfalls

- **Check ALL layers, not just `models/*.py`:** Hardcoded percentages often hide in 5 places:
  1. `fields.*(string='... (11%)')` in models
  2. `Selection` tuples (`[('combined', 'Combined Full 29.75%')]`)
  3. XML `<button string="... (30% Rule)"/>`, `<field sum="Total 11%"/>`, and alert banners
  4. Runtime Excel/PDF header strings (`'تأمينات الموظف 11%'` instead of interpolating `config_id.employee_si_rate`)
  5. Translation files (`i18n/ar.po`) — always update `msgid` and `msgstr` in sync!
- **Enforce with a unit test:** Add a lightweight assertion checking `self.assertNotIn('%', model._fields[fname].string)` on configurable financial/statutory models so static rates never regress.

## Verification

```bash
# Audit any custom module for hardcoded percentage digits in UI metadata
grep -rnE '[0-9]+(\.[0-9]+)?%' <module>/models/ <module>/views/ <module>/i18n/
```

## References

- Applied across `solargy_hr_social_insurance` (`19.0.1.2.0`) and `solargy_hr_income_tax` (`19.0.1.2.0`).
