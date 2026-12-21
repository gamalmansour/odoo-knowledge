# Odoo 19 Custom `hr.employee` List Action Raises `AccessError` on `hr.version` (`HR Contract: Multi Company`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | 19                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-21                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo19`, `hr.employee`, `hr.version`, `multi-company`, `AccessError`, `ir.rule`, `act_window`, `allowed_company_ids`

---

## Problem

When a multi-company HR user (who has access to Company A and Company B, but currently selects **only Company A** in the top-right company switcher) opens a custom `ir.actions.act_window` on `hr.employee` whose list view displays `hr.version`-delegated fields (such as `ssnid`, `identification_id`, `l10n_eg_social_insurance_reference`, `wage`, or custom fields on `hr.version`), Odoo 19 immediately crashes with:

```text
odoo.exceptions.AccessError: Sorry, <User> doesn't have 'read' access to:
- Employee Contract, <Date> (hr.version: <id>, company=<Company B>)

Blame the following rules:
- HR Contract: Multi Company

This seems to be a multi-company issue, you might be able to access the record by switching to the company: <Company B>.
```

## Root Cause

In Odoo 19, `hr.employee` and `hr.version` have **asymmetric** global multi-company `ir.rule` domains:

1. `hr.employee` (`Employee multi company rule`) intentionally allows cross-company reads for a user's own employee record and direct manager/subordinates:
   ```python
   ['|', '|', '|',
       ('company_id', 'in', company_ids + [False]),
       ('parent_id.user_id', '=', user.id),
       ('id', '=', user.employee_id.parent_id.id),
       ('user_id', '=', user.id),
   ]
   ```
2. `hr.version` (`HR Contract: Multi Company`) strictly enforces:
   ```python
   [('company_id', 'in', company_ids)]
   ```

If a custom `hr.employee` window action omits an explicit company `domain`, searching `hr.employee` under `allowed_company_ids=[company_A.id]` returns Company A employees **plus** any Company B employee profile belonging to the user or reporting to the user (`parent_id.user_id = user.id`). As soon as the list view reads any field delegated to `hr.version`, Odoo enforces `HR Contract: Multi Company` on the Company B `hr.version` record and raises `AccessError`.

## Solution ✅

Always add an explicit `allowed_company_ids` domain to any custom `ir.actions.act_window` on `hr.employee` that renders `hr.version`-delegated columns:

```xml
<record id="my_module_employees_action" model="ir.actions.act_window">
    <field name="name">Insured Employees</field>
    <field name="res_model">hr.employee</field>
    <field name="view_mode">list,form</field>
    <field name="view_id" ref="my_module_employee_list"/>
    <field name="domain">[('company_id', 'in', allowed_company_ids)]</field>
</record>
```

## ⚠️ Pitfalls

- **Never weaken `HR Contract: Multi Company` on `hr.version`:** Relaxing the contract rule would leak sensitive compensation and contract data across legal entities.
- **Test with `allowed_company_ids=[company_A.id]` while the user also has an employee profile and a subordinate in `company_B`:** Standard single-company unit tests never catch this bug because `company_ids` covers every record.
- **Same trap applies to `<menuitem groups="..."/>` upgrades:** When tightening a previously broader `<menuitem>` group on upgrade, XML `<menuitem groups="new_group"/>` appends instead of replacing in `ir_ui_menu_group_rel`; follow it with `<record id="..." model="ir.ui.menu"><field name="group_ids" eval="[Command.set([ref('new_group')])]"/></record>`.

## Verification

```python
from odoo.tools.safe_eval import safe_eval

action = env.ref('solargy_hr_social_insurance.solargy_hr_social_insurance_employees_action')
domain = safe_eval(action.domain, {'allowed_company_ids': [company_eg.id]})
res = env['hr.employee'].with_user(hr_user).with_context(
    allowed_company_ids=[company_eg.id]
).web_search_read(
    domain=domain,
    specification={'name': {}, 'ssnid': {}, 'l10n_eg_social_insurance_reference': {}},
    limit=80,
)
assert all(r['id'] not in mena_emp_ids for r in res['records'])
```

## References

- Verified on Odoo 19.0 Enterprise (`solargy_hr_social_insurance` v`19.0.1.1.0`).
