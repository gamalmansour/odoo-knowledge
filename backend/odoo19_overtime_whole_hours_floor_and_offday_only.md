# Odoo 19 Attendance Overtime: Whole-Hour Flooring (Drop Minutes), Excuse-Inflation Guard & Weekend-Only Mode

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 18, 19                                     |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `hr_attendance`, `hr_payroll`, `overtime`, `excuses`, `whole_hours`, `floor`, `weekend_overtime`

---

## Problem

Three related overtime discrepancies appear on Egyptian payroll cycles in Odoo 19:

1. **Fractional minutes counted on weekends & workdays:** HR policy requires counting only completed whole hours per day (dropping extra minutes without rounding up — e.g., `1:00 + 1:06 + 1:10 = 3.00 hrs`, and weekend punches `4:00 + 4:15 + 3:03 + 4:12 = 15.00 hrs` instead of `15.49 hrs`).
2. **Approved Excuses inflating workday overtime:** Core `hr_attendance_overtime` deducts approved hourly `Excuses` (`hr.leave`) from `expected_hours`. An employee with a 15-minute morning excuse working `09:15–18:00` (`8.75 hrs` total, less than `9.00 hrs`) gets `1.00 hr` of phantom overtime; an employee with a 10-minute afternoon excuse leaving at `16:54` (`7.93 hrs`) gets `0.10 hr` of phantom overtime.
3. **Weekend-only overtime staff:** White-collar / sales staff eligible strictly for Friday/Saturday (`2.0x`) overtime still accumulate fractional weekday (`1.5x`) overtime unless weekday overtime can be suppressed per contract without disabling `enable_overtime`.

## Root Cause

- Per-contract `overtime_rounding_minutes` previously applied only to scheduled workdays and skipped off-days / public holidays and `Missions`.
- Core `hr_attendance_overtime` lowers `expected_hours` on days with approved hourly `Excuses`, so `worked_hours - expected_hours` exceeds `worked_hours - scheduled_shift_hours`.
- Biometric ZKTeco punches include seconds (e.g., `15:40:39 -> 19:40:33` = `3.9983h = 239.9m`), which naive `math.floor(hours)` would truncate to `3h` instead of `4h` even though the UI displays `04:00`.

## Solution ✅

1. **Company-level toggle (`res.company.overtime_whole_hours_only`, default `True`):**
   - Exposed in **Settings → HR → Attendance & Lateness Policy**.
   - Applies whole-hour flooring (`step_mins = 60`) per date across workdays, weekends, public holidays, and validated `Missions` in both `hr.attendance._apply_solargy_workday_overtime_policy()` and `hr.payslip._get_overtime_breakdown()`.
   - Rounds seconds to the nearest minute before flooring so `3:59:54` (`239.9m`, UI `04:00`) floors to `4.0h`, while `3:59:00` (`239.0m`) floors to `3.0h`:
     ```python
     total_mins = int(round(hours * 60.0))
     floored = round((total_mins // step_mins) * (step_mins / 60.0), 4)
     ```
2. **Excuse-inflation guard on non-window workdays:**
   - Cap daily biometric workday overtime at `max(0.0, actual_worked_hrs - scheduled_shift_hrs)` (excluding `lunch` intervals) in both `hr.attendance` and `hr.payslip`.
3. **Per-contract / employee flag (`hr.version.overtime_offday_only`, default `False`):**
   - Mirrored on `hr.employee` (`groups='hr.group_hr_user'`), synced across sibling `version_ids`, and auto-recalculating overtime & open draft payslips on write.
   - Suppresses weekday overtime (attendance + missions) to `0.0h` while preserving full `2.0x` off-day & public holiday overtime.

## ⚠️ Pitfalls

- **Never use `max(hour_to) - min(hour_from)` for `scheduled_shift_hrs`:** calendars with a `lunch` break (e.g., `09:00–12:00` + `13:00–18:00`) would compute `9h` instead of `8h`. Always sum `hour_to - hour_from` over `day_period != 'lunch'` lines.
- **Keep `overtime_whole_hours_only` configurable per company:** tests or entities requiring exact fractional off-day hours can toggle it off cleanly.
- **Do NOT disable `to_approve` overtime globally if blue-collar/buffet staff rely on automatic payroll inclusion without manager clicks:** use `overtime_whole_hours_only` + `overtime_offday_only` instead.

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy -u solargy_hr --test-enable --test-tags /solargy_hr:TestAttendancePolicy.test_46_whole_hours_overtime_floor_and_offday_only_policy --stop-after-init
```

## References

- `solargy_hr/models/res_company.py`, `solargy_hr/models/hr_version.py`, `solargy_hr/models/hr_attendance.py`, `solargy_hr/models/hr_payslip.py`
- `solargy_hr/tests/test_attendance_policy.py` (`test_46_whole_hours_overtime_floor_and_offday_only_policy`)
