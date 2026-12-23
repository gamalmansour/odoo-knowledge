# Odoo 19 KSA Payroll: Double-Overtime with Site Sheets & Missing GL Accounts on Custom Rules

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 19                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-23                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `l10n_sa_hr_payroll`, `hr.payslip`, `overtime`, `hr.salary.rule`, `account_debit`, `active_test`, `gosi`, `journal-entry`

---

## Problem

When extending Odoo 19 Enterprise `l10n_sa_hr_payroll` (`Saudi Arabia: Monthly Pay`) with custom KSA salary rules (`FOODALLOW`, `MOBALLOW`, `SMART_SITE_OT`, `SMART_OTHER_ADD`, `SMART_GOSI_EE`, `SMART_GOSI_ER`, `SMART_LOAN_DED`, `SMART_VIOL_DED`), two subtle production issues appear during end-to-end payroll execution:

1. **Double-Paid Overtime (`OT` + Custom Site Overtime Rule):** When biometric attendance punches (> 8h/day) exist in `hr.attendance` AND an Operations-approved Site Attendance Sheet pays overtime via a custom rule (`SMART_SITE_OT`, seq 41), Odoo's built-in `l10n_sa_hr_payroll.ksa_saudi_overtime` (`OT`, seq 40) ALSO fires on `is_extra_hours` work entries, double-paying overtime.
2. **Unbalanced Journal Entry Adjustment Plugs (`تعديل القيد` / Adjustment Entry) & Missing GOSI Accounts:** Custom rules created without `account_debit`/`account_credit` force Odoo Payroll Accounting to generate a balancing plug line on `Payables`. Furthermore, copying GOSI GL accounts from built-in `GOSI_EMP` / `GOSI_COMP` fails silently when those rules were previously archived (`active = False`), because `search()` filters `active = True` by default.

## Root Cause

1. Built-in `l10n_sa_hr_payroll.ksa_saudi_overtime` has condition `any(work_day.work_entry_type_id.is_extra_hours ...)` and is unaware of custom site overtime approval sheets.
2. `hr.salary.rule.search()` excludes archived built-in rules (`GOSI_EMP`, `GOSI_COMP`) unless `.with_context(active_test=False)` is passed; and `account_debit`/`account_credit` are company-dependent properties (`with_company(company)`).

## Solution ✅

### 1. Guard Built-In `OT` Against Site Sheet Double-Payment
Update `l10n_sa_hr_payroll.ksa_saudi_overtime` condition during idempotent KSA setup so native extra-hours overtime still works when no site sheet applies, while skipping cleanly when an approved site sheet is active:

```python
builtin_ot = self.env.ref('l10n_sa_hr_payroll.ksa_saudi_overtime', raise_if_not_found=False)
if builtin_ot and 'smart_site_overtime_amount' not in (builtin_ot.condition_python or ''):
    builtin_ot.write({
        'condition_select': 'python',
        'condition_python': (
            "result = (not payslip.smart_site_overtime_amount) and "
            "any(work_day.work_entry_type_id.is_extra_hours for _code, work_day in worked_days.items())"
        ),
    })
```

### 2. Map GL Accounts Using `with_company(company)` and `active_test=False`
```python
Rule = self.env['hr.salary.rule'].with_company(company)
RuleAll = Rule.with_context(active_test=False)
ref_gosi_ee = RuleAll.search([('struct_id', '=', sa_struct.id), ('code', '=', 'GOSI_EMP')], limit=1)
ref_gosi_er = RuleAll.search([('struct_id', '=', sa_struct.id), ('code', '=', 'GOSI_COMP')], limit=1)
gosi_payable = ref_gosi_ee.account_debit if ref_gosi_ee else False
gosi_expense = ref_gosi_er.account_credit if ref_gosi_er else alw_debit
```

And check `account_debit` and `account_credit` independently (`if acc_dr and not rule.account_debit` / `if acc_cr and not rule.account_credit`) so a rule that already has `account_debit` still gets its missing `account_credit`.

## ⚠️ Pitfalls

- **Never put monthly variable bonuses/additions after `GROSS` (seq 80):** Standard `REIMBURSEMENT` runs at seq 110 (excluded from `GROSS`). Place custom variable additions (`SMART_OTHER_ADD`) at seq 42 (`category_id = ALW`) so `GROSS` matches legacy ERP and WPS totals.
- **Employer GOSI (`SMART_GOSI_ER`) must set BOTH `account_debit` (Expense) and `account_credit` (GOSI Payable):** Setting only debit creates an adjustment plug equal to employer GOSI on every payslip move.
- **Loan Recovery (`SMART_LOAN_DED`) negative line:** Setting `account_debit = 106012` (Prepaid Employee Expenses / Employee Loans asset) on a negative salary rule posts a **Credit** to `106012`, cleanly offsetting the disbursement Debit (`Dr 106012 / Cr Bank`).

## Verification

1. Create a site worker with 10h/day `hr.attendance` punches AND an Ops-approved Site Attendance Sheet (`50h`).
2. Confirm `OT` is NOT in `payslip.line_ids` while `SMART_SITE_OT` computes cleanly.
3. Confirm `payslip.action_payslip_done()` produces a balanced `account.move` (`sum(debit) == sum(credit)`) with **zero** `Adjustment Entry` / `تعديل القيد` lines.

## References

- Smart Projects HR Payroll KSA: `smart_hr_payroll_ksa/models/res_company.py`
- Smart Projects HR Payroll KSA: `smart_hr_payroll_ksa/data/salary_rules.xml`
