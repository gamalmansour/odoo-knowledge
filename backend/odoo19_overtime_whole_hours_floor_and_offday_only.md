# Odoo 19 Attendance Overtime: Whole-Hour Flooring (Drop Minutes), Excuse-Inflation Guard & Weekend-Only Mode

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 18, 19                                     |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-13                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `hr_attendance`, `hr_payroll`, `overtime`, `excuses`, `whole_hours`, `floor`, `weekend_overtime`, `intervals`, `outside_shift`

---

## Problem

Four related overtime discrepancies appear on Egyptian payroll cycles in Odoo 19:

1. **Fractional minutes counted on weekends & workdays:** HR policy requires counting only completed whole hours per day (dropping extra minutes without rounding up — e.g., `1:00 + 1:06 + 1:10 = 3.00 hrs`, and weekend punches `4:00 + 4:15 + 3:03 + 4:12 = 15.00 hrs` instead of `15.49 hrs`).
2. **Pre-shift / post-shift overtime wiped out by early departure or late arrival:** Core `hr_attendance_overtime` (and naive `worked_hours - shift_hours` formulas) subtract full shift duration from total worked hours. When an employee on a `09:00–17:00` shift arrives at `07:50` (`08:00–09:00` pre-shift overtime) and leaves early at `14:00` (with an approved `Excuse` or with a penalty), or arrives late at `11:00` and stays until `19:00`, core Odoo produces `0.00 hrs` (creating no `hr.attendance.overtime.line` at all) even though HR policy pays completed hours worked outside the scheduled shift independently of arrival/departure excuses or penalties.
3. **Partial punch on a validated full-day leave:** If an employee has a validated full-day Annual/Casual/Sick/Unpaid leave and still clocks a partial morning punch (e.g. `07:16–10:48`), naive outside-shift subtraction would erroneously award `1.00 hr` of pre-shift overtime on a full leave day.
4. **Weekend-only overtime staff:** White-collar / sales staff eligible strictly for Friday/Saturday (`2.0x`) overtime still accumulate fractional weekday (`1.5x`) overtime unless weekday overtime can be suppressed per contract without disabling `enable_overtime`.

## Root Cause

- Per-contract `overtime_rounding_minutes` previously applied only to scheduled workdays and skipped off-days / public holidays and `Missions`.
- Core `hr_attendance_overtime` computes net `worked_hours - expected_hours` instead of time worked outside scheduled shift intervals (`worked_iv - excluded_iv`), and skips creating `hr.attendance.overtime.line` rows whenever `worked_hours <= expected_hours`.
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
2. **Outside-shift workday overtime via `odoo.tools.intervals.Intervals` subtraction (company-wide):**
   - Build `worked_iv = Intervals([(eff_in, eff_out, set()), ...])` across the day's punches (optionally clamped to `[win_start, win_end]` with checkout grace when `overtime_workday_window_only=True`).
   - Build `excluded_iv` from scheduled work + `lunch` intervals (`cal._attendance_intervals_batch(span_start, span_end, tz=local_tz, lunch=False/True)`), or for sliding flexible schedules (`flex_checkin_minutes > 0`) shift `day_cal_lines` forward by `flex_offset = min(max(first_in - base_start, 0), flex_mins)` with `local_tz.normalize(...)`.
   - Compute `new_duration = max(0.0, sum_intervals(worked_iv - excluded_iv))`, then apply `daily_cap` and `workday_step_mins`.
   - Do **not** `continue` when core `lines` is empty on workdays (since `worked_hours < shift_hours` creates no core line); create the `hr.attendance.overtime.line` whenever `ver.enable_overtime` is True and `new_duration > 0.0`, and remove any `worked_hours - shift_hours` cap from `hr.payslip` so attendance and payslip agree 100%.
   - **Full-day validated leave guard (batch pre-fetched, zero N+1):** Pre-fetch `(employee_id, date)` pairs for validated non-hourly, non-half-day `hr.leave` records (excluding Missions and Excuses) in a single query and return `0.0h` on those dates.
3. **Per-contract / employee flag (`hr.version.overtime_offday_only`, default `False`):**
   - Mirrored on `hr.employee` (`groups='hr.group_hr_user'`), synced across sibling `version_ids`, and auto-recalculating overtime & open draft payslips on write.
   - Suppresses weekday overtime (attendance + missions) to `0.0h` while preserving full `2.0x` off-day & public holiday overtime.

## ⚠️ Pitfalls

- **Never skip `not lines` on workdays when measuring outside-shift overtime:** Core Odoo creates zero `hr.attendance.overtime.line` rows when total `worked_hours < expected_hours` (e.g., `07:50–14:00`), so the policy method must still evaluate `worked_iv - excluded_iv` and create the line (guarded strictly by `ver.enable_overtime`).
- **Normalize `Intervals` 3rd tuple element (`set()`) when combining custom and calendar intervals:** `Intervals.__init__` calls `.union()` on overlapping tuples' 3rd elements, which raises `TypeError` if mixing different Odoo model recordsets; wrap `(s, e, set())` uniformly.
- **Sliding flexible schedules (`flex_checkin_minutes > 0`) must shift `excluded_iv` by `flex_offset`:** Otherwise an `08:00–16:00 +60 Flexible` employee working `09:00–17:00` would falsely earn `1.0h` overtime for `16:00–17:00`. Always use `local_tz.normalize(...)` when adding `timedelta` offsets to `pytz`-localized datetimes to prevent DST drift.
- **Never use `max(hour_to) - min(hour_from)` for `scheduled_shift_hrs`:** calendars with a `lunch` break (e.g., `09:00–12:00` + `13:00–18:00`) would compute `9h` instead of `8h`. Always exclude both `lunch=False` and `lunch=True` intervals.
- **Keep `hr.payslip` synchronized with `hr.attendance`:** Leaving a `min(ovt, worked_hours - shift_hours)` cap inside `hr.payslip` will silently zero out legitimate outside-shift overtime lines shown on `hr.attendance`.
- **Do NOT disable `to_approve` overtime globally if blue-collar/buffet staff rely on automatic payroll inclusion without manager clicks:** use `overtime_whole_hours_only` + `overtime_offday_only` instead.

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy -u solargy_hr --test-enable --test-tags /solargy_hr:TestAttendancePolicy.test_37_buffet_staff_workday_overtime_window_cap_and_rounding,/solargy_hr:TestAttendancePolicy.test_46_whole_hours_overtime_floor_and_offday_only_policy,/solargy_hr:TestAttendancePolicy.test_47_outside_shift_overtime_independent_of_early_out_or_late_in --stop-after-init
```

## References

- `solargy_hr/models/res_company.py`, `solargy_hr/models/hr_version.py`, `solargy_hr/models/hr_attendance.py`, `solargy_hr/models/hr_payslip.py`
- `solargy_hr/tests/test_attendance_policy.py` (`test_37`, `test_46`, `test_47`)
