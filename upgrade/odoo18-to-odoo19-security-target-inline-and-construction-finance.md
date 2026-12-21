# Upgrading Odoo 18 Modules to Odoo 19: `res.groups.privilege`, Removed `target='inline'`, and `account.view_move_form` Dual `ref` XPath

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | upgrade                                    |
| Odoo Versions | 19                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-21                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `upgrade`, `odoo19`, `res.groups.privilege`, `user_ids`, `act_window`, `inline`, `xpath`, `account.move`

---

## Problem

When porting an Odoo 18 accounting/finance module (such as `construction_finance`) to Odoo 19, installation fails with multiple breaking schema and view errors:

```
ValueError: Wrong value for ir.actions.act_window.target: 'inline'
```
```
ValueError: Invalid field 'category_id' / 'users' on model 'res.groups'
```
```
Element '<xpath expr="//field[@name='ref']">' matches multiple elements
```

## Root Cause

1. **`ir.actions.act_window.target` removed `'inline'` in Odoo 19:** Settings window actions previously used `<field name="target">inline</field>`. Odoo 19 removed `'inline'` from the `target` selection.
2. **`res.groups` refactored in Odoo 19:** Group categorization moved from `category_id` on `res.groups` to a dedicated `res.groups.privilege` record referenced via `privilege_id`, and `users` was renamed to `user_ids`.
3. **Multiple `ref` fields in Odoo 19 `account.view_move_form`:** Odoo 19 renders separate `<field name="ref"/>` nodes for vendor bills vs. journal entries inside `header_left_group`, making `//field[@name='ref']` ambiguous.

## Solution ✅

### 1. Replace `target="inline"` on `res.config.settings` Actions
```xml
<record id="action_my_settings" model="ir.actions.act_window">
    <field name="name">Settings</field>
    <field name="res_model">res.config.settings</field>
    <field name="view_mode">form</field>
    <field name="target">current</field>
    <field name="context">{'module': 'construction_finance', 'bin_size': False}</field>
</record>
```

### 2. Migrate `res.groups` to Odoo 19 `res.groups.privilege` & `user_ids`
```xml
<record id="construction_finance_privilege" model="res.groups.privilege">
    <field name="name">Construction Finance</field>
    <field name="category_id" ref="base.module_category_accounting"/>
</record>

<record id="group_construction_finance_manager" model="res.groups">
    <field name="name">Finance / Manager (Approve &amp; Post)</field>
    <field name="privilege_id" ref="construction_finance_privilege"/>
    <field name="implied_ids" eval="[(4, ref('group_construction_finance_user'))]"/>
    <field name="user_ids" eval="[(4, ref('base.user_root')), (4, ref('base.user_admin'))]"/>
</record>
```

### 3. Anchor `account.view_move_form` XPaths on Named Groups
```xml
<xpath expr="//group[@id='header_left_group']" position="inside">
    <field name="request_custody_id" invisible="not request_custody_id"/>
</xpath>
```

## ⚠️ Pitfalls

- **Search View `<group>` Attributes:** Remove legacy `expand="0" string="Group By"` from `<group>` inside `<search>` views in Odoo 19; use plain `<group>`.
- **Conflicting `invisible` + `required` on Workflow Fields:** Audit form fields for impossible combinations like `invisible="state in ['draft', 'submitted']" required="state == 'submitted'"` (which deadlocks approval buttons in UI).
- **QWeb Python f-strings Crash in Odoo 19 (`NameError: name 'doc' is not defined`):** Odoo 19's QWeb AST compiler does not rewrite variable names inside Python f-strings (`t-esc="f'{doc.amount:,.2f}'"`). Always use `t-out="'{:,.2f}'.format(doc.amount)"` or `t-field` instead, and verify every QWeb report with `_render_qweb_html()` in tests.
- **`check_company=True` + Unpopulated `related` `company_id` = Empty Dropdown Deadlock:** Never pair `check_company=True` on a selection field (`custodian_id`) with a `company_id` defined solely as `related='parent_id.company_id'` without a default. On new records before `parent_id` is chosen, `company_id` is `False`, causing Odoo's auto-injected multi-company domain to filter out every company-bound record. Always define `company_id` with `default=lambda self: self.env.company`.

## Verification

```bash
/Users/gamal/odoo/odoo19.0/.venv/bin/python /Users/gamal/odoo/odoo19.0/odoo-bin \
  -c /Users/gamal/odoo/khymah_tech/smart/Docs/smart_odoo19_clean.conf \
  -d smart_odoo19_clean --http-port=8029 \
  --test-tags /construction_finance,/smart_accounting_contracts --stop-after-init
# Expected: 0 failed, 0 error(s) of 12 tests
```

## References

- Module: `smart_hr_odoo19/construction_finance`
- Related file: `setup/company-custody-accounting-config-and-employee-partner-deadlock.md`
