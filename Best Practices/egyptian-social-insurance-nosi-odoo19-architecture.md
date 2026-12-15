# Egyptian Social Insurance (NOSI — Law 148/2019) Architecture in Odoo 19 (`l10n_eg_hr_payroll`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | Best Practices                             |
| Odoo Versions | 19                                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `social_insurance`, `nosi`, `l10n_eg_hr_payroll`, `hr.version`, `hr.employee`, `form1`, `form2`, `form6`, `egypt`, `odoo19`

---

## Problem

> Standard `l10n_eg_hr_payroll` in Odoo 19 Enterprise provides only two bare fields (`ssnid` and `l10n_eg_social_insurance_reference` on `hr.version`) and two fixed salary rules (`SICOMP` 18.75% and `SIEMP` 11%). Real Egyptian companies face four recurring operational failures when managing NOSI (Law No. 148 of 2019) in Odoo:
> 1. **Net-Salary Payroll Conflict:** Many Egyptian companies store **Net agreed salaries** in Odoo contracts with `SIEMP`, `SICOMP`, and `TOTTB` archived. Re-activating `SIEMP` without grossing up contracts breaks every employee's net payout.
> 2. **No Form 1 / Form 2 / Form 6 Lifecycle:** HR falls back to manual Excel workbooks (`Database`, `Resignation`, `Pending`, arrears sheets) that suffer from formula drift, missing Form 6 exits (causing ongoing NOSI billing for resigned staff), lost-paperwork (`بدل فاقد`) gaps, and stripped leading zeros on 8-digit SSNs.
> 3. **Annual Statutory Cap Rollover (January 15 Form 2 Deadline):** Subscription wage Min/Max caps adjust every January 1 (2025: `2,300–14,500 EGP`; 2026: `2,700–16,700 EGP`; 2027+: updated by NOSI circular). Updating live contract fields without snapshotting mutates historical Form 2 figures.
> 4. **National ID Typos:** Entering an invalid 14-digit Egyptian National ID (e.g., invalid day `55` in `30302550102373`) breaks employee matching and government filing exports.

## Root Cause

`l10n_eg_hr_payroll` models social insurance strictly as a stateless monthly payslip calculation rather than a statutory compliance register with annual cap history, Form 1/6 filing state, retroactive arrears, and optional standalone Finance accrual entries.

## Solution ✅

Build a dedicated, isolated addon (e.g., `solargy_hr_social_insurance`) decoupled from core attendance/payslip rules:

1. **Annual Statutory Config (`*.social.insurance.config`):** Per-company, per-year unique table storing `min_subscription_wage`, `max_subscription_wage`, `employee_rate` (`11%`), `company_rate` (`18.75%`), `exempt_allowance_pct` (`30%` Law 148/2019 rule: `min(max_cap, max(min_cap, round(comprehensive / 1.30)))`), and optional Accounting accrual accounts.
2. **Native Field Synchronization (Zero Net-Payslip Disruption):** Keep standard `hr.version.ssnid` (Char — preserves leading zeros) and `hr.version.l10n_eg_social_insurance_reference` synchronized without unarchiving `SIEMP` / `SICOMP` / `TOTTB`. Add `si_comprehensive_wage` on `hr.version` and NOSI status/dates/profession on `hr.employee`.
3. **Immutable Form 2 & Monthly Register Snapshots:** Freeze statutory caps, rates, and per-employee lines upon confirmation (`state != 'draft'` write-lock). Provide a `recalculate_from_comprehensive` toggle so rolling Form 2 to a new year previews every cap jump automatically.
4. **Optional Draft Accrual Journal Entry:** Provide an idempotent *"Create Draft Accrual Entry"* button (`move_id` guard) booking `Dr Company Share (18.75%)` + `Dr Employee Share (11%)` / `Cr Accrued NOSI Authority (29.75%)` as a Draft `account.move` for Finance review.
5. **Defensive 14-Digit Egyptian NID Validator:** Validate century (`2`/`3`), calendar date (`YYMMDD`), governorate code, and gender (13th digit odd=male / even=female) on numeric IDs for Egyptian employees while skipping non-numeric foreign passports.
6. **Two-Step Dry-Run Excel Import Wizard:** Never mutate business rows in `post_init_hook` or migrations. Provide a transient wizard that parses legacy Excel sheets, previews National ID typos, stripped SSN leading zeros, and cap variances, then applies changes idempotently.

## ⚠️ Pitfalls

- **Never store Egyptian SSNs or National IDs as numeric Excel cells on export:** Always set `cell.number_format = '@'` and write string values, otherwise Excel strips leading zeros (`08148971` -> `8148971`).
- **Never compute `total_share = round(sub * 0.2975, 2)` independently of `emp + comp`:** Round `employee_share` and `company_share` to currency precision first and set `total_share = currency.round(emp + comp)` so Draft accrual journal entries always balance to the exact piaster.
- **Never use `category_id` on `res.groups` in Odoo 19:** Use `res.groups.privilege` pointing to the `ir.module.category`, and set `privilege_id` on `res.groups`.
- **Never mark compliance cron notifications as sent when the recipient group is empty:** Check `if not partners: return` before writing notification date stamps.
- **Never add `domain="[('company_id', '=', company_id)]"` on `Many2one('account.account')` in Odoo 18/19:** `account.account` replaced `company_id` with `company_ids` (M2M), and `check_company=True` already enforces `('company_ids', 'parent_of', [company_id])` automatically — adding `company_id` fails view validation with `Unknown field "account.account.company_id"`.
- **Never filter `('company_id.country_id.code', '=', 'EG')` in ORM SQL domains in Odoo 19:** `res.company.country_id` is non-stored and raises `ValueError: Cannot convert res.company.country_id to SQL because it is not stored`. Resolve `eg_company_ids = self.env['res.company'].sudo().search([]).filtered(lambda c: c.country_id.code == 'EG').ids` first, then filter `('company_id', 'in', eg_company_ids)`.

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy -i solargy_hr_social_insurance --test-enable --test-tags /solargy_hr_social_insurance --stop-after-init
```

## References

- Related module: `solargy/solargy_hr_social_insurance`
- Related KB: `orm/odoo-19-res-groups-category-id-deprecation.md`
