# Odoo 19 HR Breaking Changes: `hr.leave._action_validate`, `hr.hr_menu_hr_reports`, and `res.groups.all_user_ids`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | upgrade                                    |
| Odoo Versions | 19                                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-16                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo19`, `hr.leave`, `action_validate`, `hr_menu_hr_reports`, `res.groups`, `all_user_ids`

---

## Problem

When porting or writing HR & Time Off modules on Odoo 19.0 Enterprise, three subtle API/XML-ID changes break code written with Odoo 17/18 conventions:

```text
1. AttributeError: 'super' object has no attribute 'action_validate'   (on hr.leave)
2. ValueError: External ID not found in the system: hr.hr_menu_hr_reporting
3. Cron/activity notifications querying `group.user_ids` miss implied managers (returns 0 users)
```

## Root Cause

1. **`hr.leave` validation refactor:** In Odoo 19 (`addons/hr_holidays/models/hr_leave.py`), public `action_validate()` was removed/privatized into `_action_validate(self, check_state=True)` and driven via `action_approve(self, check_state=True)`.
2. **HR Reporting menu renamed:** `hr.hr_menu_hr_reporting` was renamed to `hr.hr_menu_hr_reports` in `addons/hr/views/hr_views.xml`.
3. **Direct vs. implied group membership:** In Odoo 19, `res.groups.user_ids` holds only *direct* members of that group, while `res.groups.all_user_ids` includes users who inherit the group through implied groups (e.g., `hr.group_hr_manager` implying `hr.group_hr_user`).

## Solution ✅

```python
# 1. Hook final leave validation in Odoo 19 via _action_validate()
class HrLeave(models.Model):
    _inherit = 'hr.leave'

    def _action_validate(self, check_state=True):
        # pre-validation checks here
        res = super()._action_validate(check_state=check_state)
        return res
```

```xml
<!-- 2. Parent HR reporting menus under hr.hr_menu_hr_reports -->
<menuitem id="my_hr_report_menu"
          name="My HR Report"
          parent="hr.hr_menu_hr_reports"
          action="my_hr_report_action"/>
```

```python
# 3. Resolve all effective recipients (direct + implied) of an HR group
hr_group = self.env.ref('hr.group_hr_user', raise_if_not_found=False)
hr_users = hr_group.all_user_ids.filtered(lambda u: u.active and not u.share) if hr_group else self.env['res.users']
```

## ⚠️ Pitfalls

- In automated tests on Odoo 19, call `leave.action_approve()` instead of `leave.action_validate()` to trigger the full approval/validation lifecycle.
- Using `group.user_ids` on `hr.group_hr_user` or `account.group_account_user` silently skips Managers/Admins whose membership comes from implied groups.

## Verification

```bash
grep -n "def action_approve\|def _action_validate" addons/hr_holidays/models/hr_leave.py
grep -n "hr_menu_hr_reports" addons/hr/views/hr_views.xml
```

## References

- `addons/hr_holidays/models/hr_leave.py` (lines 1128, 1216)
- `addons/hr/views/hr_views.xml` (line 33)
