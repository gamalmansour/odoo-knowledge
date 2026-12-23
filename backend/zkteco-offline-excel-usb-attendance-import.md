# ZKTeco Offline USB Excel & DAT Attendance Import with Auto-Linking and Open-Session Safety

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 16, 17, 18, 19                             |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-23                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `zkteco`, `biometric`, `excel-import`, `usb-attendance`, `hr_attendance`, `openpyxl`, `xlrd`, `auto-linking`, `odoo19`

---

## Problem

In many real-world client deployments, biometric attendance machines (such as ZKTeco MB20, K40, or uFace series) are installed in **Standalone** mode without active ADMS / Push firmware, or company security policies forbid connecting the biometric terminal to the internet or corporate WAN.

In this offline scenario, HR officers download attendance records via USB flash drive directly from the machine's menu. This generates an `.xls`, `.xlsx`, `.csv`, or `.dat` file containing hundreds or thousands of raw punch records.

Attempting to import this data into standard Odoo Attendance (`hr.attendance`) fails due to multiple technical roadblocks:
1. **Blocking Open-Session Constraint (`_check_validity`):**
   ```text
   odoo.exceptions.ValidationError: Cannot create new attendance record for Employee X, the employee hasn't checked out since Y.
   ```
   If an employee forgot to punch out on a prior day, Odoo's core SQL/Python constraint blocks creating *any* future attendance records for that employee until the historical record is manually closed.
2. **Proprietary ZKTeco File Layouts:**
   Exported Excel files from ZKTeco terminals often have non-standard layouts with metadata headers, differing column labels (`AC-No.`, `No.`, `Name`, `Time`, `State`), and localized 12-hour timestamps (e.g. `01-Sep-26 08:30 AM`).
3. **Unmapped Biometric IDs:**
   Employees created in Odoo rarely have their `biometric_id` populated in advance, causing 100% of imported punches to be orphaned or rejected.
4. **Door Access Double-Punching:**
   When terminals control door locks, employees punch 5–10 times a day to pass doors. Standard imports create overlapping or broken attendance pairs.

---

## Root Cause

1. **Odoo 19 Attendance Validation:**
   Core Odoo enforces that for any employee, an open attendance session (`check_out = False`) cannot be followed by another `check_in`. When bulk-importing multi-day attendance files, the first missed check-out crashes the entire transaction.
2. **Tabular File Variability:**
   Different ZKTeco firmware versions export either legacy binary `.xls` (BIFF8 format), modern `.xlsx` (ZIP XML), or delimited `.dat`/`.csv` text files. A robust solution must dynamically support all four formats and automatically detect the column indices regardless of header position.
3. **Name Discrepancies:**
   Machine names often contain minor spelling variations (e.g. Arabic Alif with or without Hamza `أ/ا/إ`, Ta Marbuta vs Ha `ة/ه`, extra spaces).

---

## Solution ✅

Implement a dedicated TransientModel import wizard (`zkteco.attendance.import.wizard`) with automated column discovery, name normalization, in-memory caching, and defensive session auto-closure:

### 1. In-Memory Lookup Caching & Batch Pre-fetching

Avoid N+1 queries during imports of 2,000+ rows by pre-loading employees into dictionary caches:

```python
# Cache by biometric ID and normalized names
emp_by_pin = {}
emp_by_name = {}
for emp in self.env['hr.employee'].search([('company_id', '=', self.company_id.id)]):
    if emp.biometric_id:
        emp_by_pin[str(emp.biometric_id).strip()] = emp
    norm_name = self._normalize_name(emp.name)
    if norm_name:
        emp_by_name[norm_name] = emp
```

### 2. Smart Arabic & English Name Normalization

Auto-link employees if their `biometric_id` is blank by matching sanitized names:

```python
@api.model
def _normalize_name(self, name: str) -> str:
    if not name:
        return ''
    text = str(name).strip().lower()
    # Normalize Arabic characters
    text = re.sub(r'[أإآا]', 'ا', text)
    text = re.sub(r'[ة]', 'ه', text)
    text = re.sub(r'[يى]', 'ي', text)
    # Remove special characters and collapse spaces
    text = re.sub(r'[^\w\s]', '', text)
    return ' '.join(text.split())
```

### 3. Defensive Open-Session Auto-Closure (`models/zkteco_attendance_log.py`)

When creating a new day's attendance, detect and auto-close any unclosed sessions from earlier days to satisfy Odoo's `_check_validity()` constraint cleanly:

```python
# Auto-close prior unclosed attendance records from earlier days
open_prior_attendances = Attendance.search([
    ('employee_id', '=', employee.id),
    ('check_out', '=', False),
    ('check_in', '<', start_utc),
])
for prior in open_prior_attendances:
    prior.write({
        'check_out': prior.check_in,
        'out_mode': 'biometric',
    })

# Now safe to create new Check-In without ValidationError
new_att = Attendance.create({
    'employee_id': employee.id,
    'check_in': self.punch_time,
    'in_mode': 'biometric',
    'zk_device_id': self.device_id.id,
})
```

### 4. Chronological Sorting & Strict Debounce (`< debounce_sec` + First-In / Last-Out Check-Out Guarantee)

Sort all parsed rows chronologically `(pin, punch_datetime)` before evaluation, and enforce two strict debounce rules:
- **Use strict `< debounce_sec` (`punch_time > threshold_time`), never `<=` (`>=`):** ZKTeco Excel exports (`.xls`/`.xlsx`) omit seconds (`4:59 PM` → `16:59:00`, `5:00 PM` → `17:00:00`, exact delta = `60s`). Using `>=` drops the `17:00:00` punch on a 60-second debounce window.
- **Under `first_last` policy, keep earliest Check-In and latest Check-Out:** Still debounce morning double-taps within `< debounce_sec` of `check_in` (so a double-tap at arrival never sets `check_out = check_in + 10s`) and exact 0-second duplicates, but **always allow a later end-of-day punch** (when `punch_time - check_in >= debounce_sec` and `punch_time > check_out`) to advance `check_out` to the latest timestamp rather than freezing `check_out` at an earlier tap (`16:59:45` vs `17:00:05`).
- **Honor `debounce_seconds == 0`:** Never write `device.debounce_seconds or 60` (which silently turns `0` into `60`); check `is not None`.

---

## ⚠️ Pitfalls

1. **xlrd vs openpyxl:**
   ZKTeco `.xls` exports are binary BIFF8 files which openpyxl cannot read (`InvalidFileException`). You MUST use `xlrd` for `.xls` and `openpyxl` for `.xlsx`.
2. **Never Let Open Sessions Crash Batch Imports:**
   If a single employee has an open attendance from 3 days ago, standard `Attendance.create()` will raise a `ValidationError` and roll back the *entire* import of 2,000 punches. Always auto-close prior open sessions or wrap the record creation in a safe savepoint.
3. **Locale Timestamp Parsing:**
   ZKTeco formats timestamps with short month names like `01-Sep-26 08:30 AM`. Use `%d-%b-%y %I:%M %p` with fallback parsing for `%Y-%m-%d %H:%M:%S` and ISO 8601.
4. **Always Provide Raw Logs:**
   Never write directly to `hr.attendance` without saving the raw punches in a staging table (`zkteco.attendance.log`). Staging logs allow HR to audit original timestamps and reprocess unmapped employees once their profile is linked.
5. **Missing `active` Boolean on Models with `state` Selection:**
   If a model uses `state = fields.Selection([('draft', '...'), ('active', 'Active')])` and omits `active = fields.Boolean(default=True)`, any search using `('active', '=', True)` (such as in wizard defaults or standard Odoo archive domains) triggers `ValueError: Invalid field model.active in condition ('active', '=', True)`. Always declare `active = fields.Boolean(default=True)` alongside `state` and query `('state', '=', 'active')` for status checks.
6. **Descending Sort Trap in Batch Reprocessing (`action_reprocess`):**
   When users select all records from a tree view ordered by `punch_time desc`, the recordset is received in reverse chronological order (Day 10 before Day 9). Creating open attendances for later days causes Odoo 19's `@api.constrains('_check_validity')` to fail when earlier days are processed. Furthermore, descending order flips check-in and check-out punches.
   **Remedy:**
   - Always force chronological ascending sort: `self.sorted(lambda l: l.punch_time)`.
   - Group records by `(employee, local_calendar_date)` in device timezone.
   - For `first_last` policy, pass BOTH `check_in` and `check_out` simultaneously in the initial `Attendance.create({'check_in': ..., 'check_out': ...})` dict to bypass open-session validation conflicts completely.
7. **Exact 60-Second Debounce Boundary (`>=`) & Freezing Check-Out on End-of-Day Double-Taps:**
   - ZKTeco `.xls`/`.xlsx` exports drop seconds (`4:59 PM` → `16:59:00`, `5:00 PM` → `17:00:00`), producing an exact `60.0`-second delta. Checking `('punch_time', '>=', punch_time - timedelta(seconds=60))` discards the `17:00:00` punch, freezing `check_out` at `16:59:00` and triggering false 1-minute early-departure penalties (`0.25 day`) across every employee who taps at `16:59` and `17:00` (observed live: 40 check-outs / 7 false early-out penalties in a single payroll cycle).
   - Under `first_last` policy, a genuine end-of-day double-tap within `< 60s` (e.g., `16:59:45` then `17:00:05`) must advance `check_out` to the **latest** punch while morning double-taps (`punch_time - check_in < debounce_sec`) and 0-second exact duplicates stay debounced.
   - In single-log `action_reprocess()`, always allow a single selected later punch to extend `day_attendance.check_out` when `punch_time - check_in >= debounce_sec` (do not gate check-out updates on `len(accepted_logs) > 1`).
   - Ship an idempotent one-time Server Action (`action_recover_debounced_checkouts`) that skips closed/validated payslip periods to recover already-ignored check-outs safely on production.

---

## Verification

1. Run unit test suite:
   ```bash
   odoo-bin -c odoo.conf -d solargy -u solargy_zkteco_attendance --test-tags=solargy_zkteco_attendance --stop-after-init
   ```
2. Import a real ZKTeco MB20 `.xls` file with 2,000+ rows via **Attendances > Import Attendance File**.
3. Verify that all punches are ingested into `zkteco.attendance.log`, unmapped employees are auto-linked, and daily attendances in `hr.attendance` reflect accurate First-In / Last-Out hours without validation errors.
