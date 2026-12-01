# Egyptian 30-Day Payroll: Calendar-Day Unpaid/Sick Leave Under-Deducts Weekends on 5-Day Working Schedules

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 17, 18, 19                                 |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `hr_payroll`, `l10n_eg_hr_payroll`, `hr_leave`, `hr_work_entry`, `LEAVE90`, `EGLEAVE90`, `calendar_days`, `weekends`, `worked_days`

---

## Problem

On Egyptian 30-day payroll structures (`l10n_eg_hr_payroll`, where `EGLEAVE90`, `EGSICKLEAVE0`, and `EGSICKLEAVE75` divide `(BASIC + BASICALW) / 30`), an employee with an approved full-day calendar-day unpaid leave (`include_weekends_in_duration = True`, e.g., `2026-10-08` to `2026-10-30` = **23 calendar days**) shows **23 days** on `hr.leave`, but the payslip deducts only **16 days** (`LEAVE90.number_of_days = 16.0`), overpaying the employee by the 7 Friday/Saturday weekend days inside the leave period.

```
hr.leave (#3122, Unpaid 2026): 2026-10-08..2026-10-30 -> number_of_days = 23.0
hr.payslip worked_days['LEAVE90']: number_of_days = 16.0 (7 Fri/Sat skipped)
EGLEAVE90 = -(16 * 20,000 / 30) = -10,666.67 instead of -15,333.33 -> NET = 9,333.33 instead of 4,666.67
```

## Root Cause

`hr.payslip._get_worked_day_lines_values()` aggregates `hr.work.entry` records by `work_entry_type_id`. Odoo's work-entry generator only emits `hr.work.entry` rows on scheduled workdays in the employee's `resource.calendar`.

- Employees on a **7-day working schedule** accidentally get `LEAVE90` work entries on Friday and Saturday, so `worked_days['LEAVE90'].number_of_days` equals calendar days (`23`).
- Employees on a **5-day working schedule** (Sun–Thu) get **zero** `hr.work.entry` rows on Friday/Saturday, so `worked_days['LEAVE90'].number_of_days` counts only workdays (`16`), silently dropping weekends even though `hr.leave.type.include_weekends_in_duration = True` and the Egyptian salary rule divides by **30 calendar days**.

## Solution ✅

In `hr.payslip._get_worked_day_lines()`, add a dedicated post-processing helper `_apply_calendar_days_deductible_leaves(res, uncovered_dates, out_days)` that:

1. Gates strictly on non-hourly Egyptian payslips (`self.wage_type != 'hourly'` and `self.struct_id.country_id.code == 'EG'`) with active 30-day deduction rules (`EGLEAVE90 -> LEAVE90`, `EGSICKLEAVE0 -> EGSICKLEAVE0`, `EGSICKLEAVE75 -> EGSICKLEAVE75`).
2. Finds validated full-day (`not request_unit_hours and not request_unit_half`) leaves overlapping `[date_from, date_to]` where `leave._is_calendar_days_leave()` is `True` and `work_entry_type_id.code` is in the active deductible set.
3. Clips each leave to `[date_from, date_to]`, excludes `uncovered_dates` (already deducted by `OUT`), and subtracts dates already backed by an active non-cancelled `hr.work.entry` for that `work_entry_type_id`, a non-leave (`WORK100`) entry, or another leave-linked entry.
4. Adds only the `missing_dates` count (plus `added_days * hours_per_day` to `number_of_hours`), inserting a new worked-days dict if a weekend-only leave had zero work entries.
5. Caps added days by `max(0.0, 30.0 - out_days - existing_deductible_days)` so a full 31-day unpaid month caps at `30.0` days (`NET = 0.00`, never negative).

```python
added_days = round(min(float(len(missing_dates)), remaining_month_cap), 4)
added_hours = round(added_days * hpd, 2)
line['number_of_days'] = round(line['number_of_days'] + added_days, 4)
line['number_of_hours'] = round(line['number_of_hours'] + added_hours, 2)
```

## ⚠️ Pitfalls

- **Do NOT overwrite `number_of_days = len(leave_dates)` blindly:** that double-counts weekends on 7-day schedules and erases coexisting hourly unpaid leaves (`request_unit = 'hour'`) sharing `LEAVE90`. Always compute `missing_dates = covered_dates - already_counted`.
- **Always update `number_of_hours` alongside `number_of_days`:** otherwise manual-override detectors checking `number_of_days > 0 and number_of_hours == 0` will falsely classify auto-computed slips as manually edited.
- **Exclude `uncovered_dates` (`OUT`):** if a calendar-day unpaid leave extends past `contract_date_end`, uncovered dates must only be counted in `OUT`, never in both `OUT` and `LEAVE90`.
- **Never apply to paid leaves (`LEAVE120`) or hourly contracts (`wage_type == 'hourly'`):** injecting weekend hours into paid work entry types on hourly contracts would overpay hourly workers.
- **Cap at 30.0 combined days:** on 31-day months (e.g. Oct 1–31), 31 days divided by 30 would produce negative net pay without the `30.0` cap.

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy -u solargy_hr --test-enable --test-tags /solargy_hr:TestPayrollUnpaidAndOutOfContract --stop-after-init
```

Confirm on a 5-day calendar employee with `wage=14,000`, `OA=6,000`, and `Unpaid 2026` (`include_weekends_in_duration=True`) from `2026-10-08` to `2026-10-30`:
- `LEAVE90.number_of_days == 23.0`
- `EGLEAVE90 == -15,333.33`
- `NET == 4,666.67`

## References

- Module implementation: `solargy_hr/models/hr_payslip.py` (`HrPayslip._apply_calendar_days_deductible_leaves`)
- Unit tests: `solargy_hr/tests/test_payroll_unpaid_out.py` (`test_10_*`, `test_11_*`)
