# Archiving Resigned Employees in Odoo 19 Enterprise: Avoiding 30-Day Documents Trash Auto-Deletion & Filtering Time Off Safely

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 19                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-17                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `documents_hr`, `hr.employee`, `action_archive`, `_gc_clear_bin`, `hr.leave`, `hr.leave.allocation`, `odoo19`, `Domain`

---

## Problem

When HR archives a departed/resigned `hr.employee` (`active = False`), their employee folder in **Documents** (`hr_employee_folder_id`) and their records in **Time Off** (`hr.leave`, `hr.leave.allocation`, `hr.leave.report`, `hr.leave.employee.type.report`) remain visible in active HR views.

Naive implementations cause two severe production bugs in Odoo 19 Enterprise:

1. **Permanent Data Loss in Documents (30-Day Trash Autovacuum):**
   - Calling `action_archive()` on `employee.hr_employee_folder_id` fails with:
     ```
     ValidationError: Impossible to delete employee folder or employee 'Contract' folder
     ```
     (`documents_hr._raise_if_used_folder()`).
   - Worse, forcing `active = False` on `documents.document` moves files into Odoo 19's **Trash Bin**, where `@api.autovacuum _gc_clear_bin()` **permanently unlinks all trashed files after 30 days** (`documents.deletion_delay`), destroying legally required personnel files (contracts, Form 6, clearance forms).
2. **Corrupted Historical Payroll / Missing `active` Column on Time Off:**
   - Neither `hr.leave` nor `hr.leave.allocation` has an `active` column in Odoo 19; deleting or cancelling historical `validate` leaves breaks historical work entries and payroll audits.

## Root Cause

- In `enterprise/documents/models/documents_document.py`, `active = False` means **Trash**, not safe long-term archival, and `_gc_clear_bin()` permanently deletes records older than `documents.deletion_delay` days.
- In `enterprise/documents_hr/models/res_company.py`, `_get_used_folder_ids_domain(folder_ids)` returns an Odoo 19 `odoo.fields.Domain` object (not a plain `list`).
- Core `hr_holidays` management & reporting window actions do not include `search_default_active_employees` in their default context.

## Solution ✅

### 1. Move Departed Employee Document Folders to a Dedicated `Archived Employees` Folder (Never Trash)

```python
from odoo.fields import Domain

class ResCompany(models.Model):
    _inherit = 'res.company'

    documents_archived_employee_folder_id = fields.Many2one(
        'documents.document',
        string='Archived Employees Documents Folder',
        domain="[('type', '=', 'folder'), ('company_id', '=', id)]",
    )

    def _get_used_folder_ids_domain(self, folder_ids):
        return (
            super()._get_used_folder_ids_domain(folder_ids)
            | Domain('documents_archived_employee_folder_id', 'in', folder_ids)
        )
```

On `hr.employee.write({'active': False})`:
- Lazily create per-company `Archived Employees` folder as a sibling of `company.documents_employee_folder_id` with `access_internal = 'none'`, `active = True`.
- Move `emp.hr_employee_folder_id` (and any loose `res_model='hr.employee'` root documents) into `Archived Employees` via `folder_id`.
- On `write({'active': True})` (unarchive), restore `emp.hr_employee_folder_id.folder_id` back to `company.documents_employee_folder_id`.
- Auto-refuse leftover unapproved (`confirm`/`validate1`) leave requests in a savepoint while leaving all `validate` leaves untouched.

### 2. Default `Active Employees` Search Filters Across Time Off & Reporting

Add `active_employees` and `archived_employees` filters to:
- `hr_holidays.view_hr_holidays_filter` (`[('employee_id.active', '=', True)]`)
- `hr_holidays.view_hr_leave_allocation_filter` (`['|', ('employee_id', '=', False), ('employee_id.active', '=', True)]` — preserves bulk allocation parents!)
- `hr_holidays.view_hr_holidays_filter_report` (`[('employee_id.active', '=', True)]`)
- `hr_holidays.view_search_hr_holidays_employee_type_report` (`[('active_employee', '=', True)]`)

Set `'search_default_active_employees': 1` on Time Off window actions and in `HrLeaveEmployeeTypeReport.action_time_off_analysis()`.

## ⚠️ Pitfalls

- **Never use `|` with a plain `list` in `_get_used_folder_ids_domain`:** Odoo 19's `documents` returns `odoo.fields.Domain`; always combine with `Domain(...)`.
- **Never filter out `employee_id = False` on `hr.leave.allocation`:** Bulk allocation parent records have no single `employee_id` and must remain visible under `Active Employees`.
- **Add `'documents_hr'` to `__manifest__.py` `depends`** whenever touching `hr_employee_folder_id` or `documents_employee_folder_id`.

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy --test-enable \
  --test-tags /solargy_hr:TestResignedEmployeeArchiveSync \
  --stop-after-init --http-port=8029
```

## References

- `enterprise/documents/models/documents_document.py` (`action_archive`, `_gc_clear_bin`)
- `enterprise/documents_hr/models/documents_document.py` (`_raise_if_used_folder`)
- `solargy/solargy_hr/models/hr_employee.py`, `solargy/solargy_hr/views/hr_leave_views.xml`
