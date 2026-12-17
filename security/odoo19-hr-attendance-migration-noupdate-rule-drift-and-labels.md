# Odoo 19 `hr_attendance` Migration `noupdate="1"` Record-Rule Drift (`group_hr_attendance_user` vs `group_hr_attendance_manager`) & Misleading Role Labels

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | 19                                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-17                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `hr_attendance`, `ir.rule`, `noupdate`, `group_hr_attendance_user`, `group_hr_attendance_manager`, `migration`, `odoo19`

---

## Problem

On databases migrated from Odoo 18 to Odoo 19, HR Admins report that the **Attendances** access dropdown on `res.users` looks backwards or misleading:

- Assigning **`Officer: Manage all attendances`** (`hr_attendance.group_hr_attendance_user`) restricts the user to seeing **only their own attendances and their direct managed team** — NOT all attendances.
- Assigning **`Administrator`** (`hr_attendance.group_hr_attendance_manager`) shows all employees across the company.
- Meanwhile, on the newly introduced Odoo 19 model `hr.attendance.overtime.line`, the same `group_hr_attendance_user` **does** have full company-wide visibility, creating a silent cross-team overtime-line leak — and fresh Odoo 19 CI/staging databases behave completely differently from the migrated production database!

## Root Cause

1. In Odoo 19 core (`hr_attendance/security/hr_attendance_security.xml`), `hr_attendance.hr_attendance_rule_attendance_admin` (`[(1,'=',1)]`) is wrapped in `<data noupdate="1">` and was repointed to `hr_attendance.group_hr_attendance_user`.
2. On a database migrated from Odoo 18 → 19, because `ir_model_data.noupdate = True` on `hr_attendance_rule_attendance_admin`, the existing record rule stays linked to **`hr_attendance.group_hr_attendance_manager`** (`Administrator`), so `group_hr_attendance_user` only inherits `group_hr_attendance_officer` (own + managed team via `employee_id.attendance_manager_id = user.id`).
3. However, `hr_attendance.hr_attendance_overtime_line_rule_admin` (`[(1,'=',1)]`) is a brand-new Odoo 19 record rule created during upgrade, so it gets linked to **`group_hr_attendance_user`**.
4. Furthermore, overriding a `noupdate="1"` core `ir.rule` with a plain `<record id="hr_attendance.hr_attendance_rule_attendance_admin">` in a custom addon is **silently ignored** during `-u` upgrades.

## Solution ✅

When the business wants the two Attendances dropdown tiers to mean **Team Manager (Own & Team)** vs **Administrator (All Company)** consistently across migrated production AND fresh Odoo 19 staging/CI databases:

1. **Relabel both `res.groups` in your custom module's `security.xml`** (`noupdate=False` on core `res.groups`, so XML updates cleanly on every upgrade):

```xml
<record id="hr_attendance.group_hr_attendance_user" model="res.groups">
    <field name="name">Team Manager: Own &amp; Team Attendances</field>
    <field name="comment">The user can view their own attendances and manage the attendance records of employees where they are assigned as Attendance Manager.</field>
</record>

<record id="hr_attendance.group_hr_attendance_manager" model="res.groups">
    <field name="name">Administrator: All Company Attendances</field>
    <field name="comment">Full access to all employees' attendance records, reports, biometric logs, penalties, and attendance settings across the company.</field>
</record>

<function model="hr.employee" name="_solargy_align_attendance_access_rules_and_labels"/>
```

2. **Align both `noupdate="1"` core record rules and any active Arabic (`ar_001`) JSONB group translations programmatically** in an idempotent model helper called by `<function>`:

```python
@api.model
def _solargy_align_attendance_access_rules_and_labels(self) -> None:
    manager_group = self.env.ref(
        'hr_attendance.group_hr_attendance_manager', raise_if_not_found=False)
    user_group = self.env.ref(
        'hr_attendance.group_hr_attendance_user', raise_if_not_found=False)
    if manager_group:
        for rule_xmlid in (
            'hr_attendance.hr_attendance_rule_attendance_admin',
            'hr_attendance.hr_attendance_overtime_line_rule_admin',
        ):
            rule = self.env.ref(rule_xmlid, raise_if_not_found=False)
            if rule and set(rule.sudo().groups.ids) != {manager_group.id}:
                rule.sudo().write({'groups': [Command.set([manager_group.id])]})
    # Also sync active ar_001 JSONB translations if installed
    if self.env['res.lang'].sudo().search([('code', '=', 'ar_001'), ('active', '=', True)], limit=1):
        if user_group:
            user_group.sudo().with_context(lang='ar_001').write({'name': 'مدير الفريق: حضوره وفريقه فقط'})
        if manager_group:
            manager_group.sudo().with_context(lang='ar_001').write({'name': 'مدير النظام: حضور جميع الموظفين'})
```

## ⚠️ Pitfalls

- **Never rely on a plain XML `<record>` to modify a core `ir.rule` inside `<data noupdate="1">`:** Odoo silently skips it on module upgrade; use `<function>` (diff-guarded so it writes only when needed).
- **Never relabel `group_hr_attendance_user` without checking `hr_attendance_overtime_line_rule_admin`:** Otherwise migrated DBs hide other teams' `hr.attendance` rows while still leaking their `hr.attendance.overtime.line` rows, and fresh Odoo 19 CI DBs leak both.
- **Check `ar_001` JSONB translations on `res.groups.name`:** Core `group_hr_attendance_manager` ships with a populated `'ar_001'` key (`'المدير '`), so updating only English `<field name="name">` leaves Arabic UI users seeing the stale label.
- **In Odoo 19, `ir.rule`'s group relation field is still `groups`** (not `group_ids`, unlike `res.users`).

## Verification

```bash
python odoo-bin -c solargy.conf -d solargy -u solargy_hr --no-http --stop-after-init --test-tags /solargy_hr:TestAttendanceAccess
```

Verify that:
1. A user with `group_hr_attendance_user` reads own + managed team `hr.attendance` and `hr.attendance.overtime.line`, and gets 0 rows for unrelated employees.
2. A user with `group_hr_attendance_manager` reads all company employees' `hr.attendance` and `hr.attendance.overtime.line`.
3. `Settings → Users → Access Rights → Human Resources → Attendances` displays `Team Manager: Own & Team Attendances` and `Administrator: All Company Attendances`.

## References

- Related file: `security/odoo19_res_groups_privilege_id.md`
