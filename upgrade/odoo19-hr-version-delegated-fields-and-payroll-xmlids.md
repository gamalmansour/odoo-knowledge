# Odoo 19 HR & KSA Payroll: `hr.version` Delegated `@api.depends`, Removed `first_contract_date`, Menu XML IDs & `safe_eval` `STORE_ATTR`

- **Category:** Upgrade
- **Odoo Versions:** 19.0+
- **Severity:** 🔴 Critical
- **Tags:** `odoo19`, `hr.employee`, `hr.version`, `l10n_sa_hr_payroll`, `ir.actions.server`, `safe_eval`, `depends`, `xmlid`
- **Last Verified:** 2026-12-16

---

## Problem ❌

When building or re-implementing custom HR & Saudi Payroll modules natively on **Odoo 19 Enterprise**, four breaking changes versus Odoo 15–18 silently break registry loading, stored computed fields, or setup server actions:

1. **`hr.employee.first_contract_date` removed**: Referencing `'employee_id.first_contract_date'` in `@api.depends` raises `ValueError: Dependency field 'first_contract_date' not found in model hr.employee`.
2. **Delegated `hr.version` fields in stored `@api.depends`**: On Odoo 19, `hr.employee.country_id` is delegated to `version_id.country_id`. A stored computed field on `hr.employee` using only `@api.depends('country_id.code')` fails to trigger during `hr.employee.create({'country_id': ...})`, leaving stored flags (e.g., `gosi_category`, `is_saudi`) stuck as `False` (`0` Saudis in Nitaqat!).
3. **Moved Payroll/Attendance menu & Saudi structure XML IDs**:
   - `hr_payroll.menu_hr_payroll_root` and `hr_payroll.menu_hr_payroll_configuration` moved to `hr_work_entry_enterprise.menu_hr_payroll_root` and `hr_work_entry_enterprise.menu_hr_payroll_configuration`.
   - `hr_attendance.menu_hr_attendance_settings` does not exist — the Configuration menu is `hr_attendance.menu_hr_attendance_configuration`.
   - In `l10n_sa_hr_payroll`, the payroll structure XML ID is `l10n_sa_hr_payroll.ksa_saudi_employee_payroll_structure` (while the structure type is `l10n_sa_hr_payroll.ksa_employee_payroll_structure_type`).
4. **`STORE_ATTR` forbidden in `ir.actions.server` `safe_eval`**: Direct attribute assignment (`company.some_field = val`) inside a Python server action XML block fails on install with `ParseError ... STORE_ATTR`.

---

## Solution ✅

1. **First contract date on Odoo 19:**
   - In `@api.depends(...)`, depend on `'employee_id.contract_date_start'`.
   - In Python code, call `emp._get_first_contract_date() or emp.contract_date_start`.
2. **Stored computed fields depending on `hr.version`-delegated fields:**
   ```python
   @api.depends('current_version_id.country_id.code', 'country_id.code')
   def _compute_gosi_category(self) -> None:
       for rec in self:
           country = rec.current_version_id.country_id or rec.country_id
           code = (country.code or '').upper()
           ...
   ```
3. **Exact Odoo 19 Enterprise HR/Payroll XML IDs:**
   - Payroll root menu: `hr_work_entry_enterprise.menu_hr_payroll_root`
   - Payroll config menu: `hr_work_entry_enterprise.menu_hr_payroll_configuration`
   - Attendance config menu: `hr_attendance.menu_hr_attendance_configuration`
   - Saudi Payroll Structure: `l10n_sa_hr_payroll.ksa_saudi_employee_payroll_structure`
   - Saudi Structure Type: `l10n_sa_hr_payroll.ksa_employee_payroll_structure_type`
4. **Server Action setup logic:**
   - Move multi-step setup/seeding code into a Python method on `res.company` (e.g., `action_setup_smart_hr_ksa(self)`) and keep the `ir.actions.server` `<field name="code">` to a single clean line: `action = env.company.action_setup_smart_hr_ksa()`.

---

## ⚠️ Pitfalls

- Do **not** blindly global-replace `ksa_employee_payroll_structure` with `ksa_saudi_employee_payroll_structure` — the Structure **Type** XML ID is still `ksa_employee_payroll_structure_type` (without `saudi`).
- Always verify migrated records in PostgreSQL + ORM after bulk `hr.employee.create()` to confirm stored fields depending on `current_version_id.*` actually computed (e.g., `saudi_count` matching `SELECT count(*) ... WHERE country.code = 'SA'`).
