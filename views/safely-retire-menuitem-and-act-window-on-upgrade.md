# Safely Retiring a Custom Menuitem & Window Action Across Live Production Upgrades

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 16, 17, 18, 19                             |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `ir.ui.menu`, `ir.actions.act_window`, `menuitem`, `upgrade`, `noupdate`, `post-migrate`, `ON DELETE RESTRICT`

---

## Problem

> You need to completely retire an unused custom screen from Odoo's menus (top navbar, submenus, Command Palette `Ctrl+K`, and direct action URLs) on a live production database without breaking existing DB tables, foreign keys, or historical/backend code.

Common failure modes when retiring a menuitem naively:
1. **Menu still appears on production after `-u <module>`:** Someone modified the menu in production (e.g., via Studio or *Settings → Technical → Menus*), flipping `ir_model_data.noupdate` to `True`, so Odoo's `ir.model.data._process_end()` silently skips unlinking the removed XML `<menuitem>` record.
2. **Upgrade crashes with `ForeignKeyViolation` (`ir_ui_menu_parent_id_fkey`):** `ir_ui_menu.parent_id` uses `ON DELETE RESTRICT`; if a child menu was manually attached under the retired menu, direct `unlink()` fails.
3. **Hidden backdoor entry points remain:** A form smart button (e.g., `oe_stat_button` on `hr.employee`) or user home action (`res.users.action_id`) still launches the retired screen or throws a missing-action error.
4. **Noisy `<delete>` XML warnings forever:** Putting `<delete id="menu_foo" model="ir.ui.menu"/>` in XML logs `Skipping deletion for missing XML ID` on every future fresh install and upgrade.

## Root Cause

- `ir.model.data._process_end()` only auto-deletes XML records removed from module data files when `COALESCE(noupdate, false) != true`.
- `ir_ui_menu.parent_id` has an `ON DELETE RESTRICT` foreign key constraint in PostgreSQL (unlike `ir_ui_menu_group_rel` and `ir_ui_menu_res_users_rel`, which are `ON DELETE CASCADE`).
- Dropping the Python model itself when retiring only the UI screen breaks stored `Many2one` foreign keys on sibling models and existing test suites.

## Solution ✅

1. **Remove `<menuitem>` and `<record model="ir.actions.act_window">` from the XML view file** (keeping the `ir.ui.view` records and Python model intact for zero-breakage schema/backend compatibility).
2. **Audit and remove secondary UI entry points** (e.g., `oe_stat_button` buttons on related forms, and add `invisible="not <m2o_field>"` on optional read-only links).
3. **Bump the module version and ship an idempotent `post-migrate` script** (`migrations/<new_version>/post-remove_<screen>_menu.py`):

```python
# -*- coding: utf-8 -*-
import logging
from odoo import SUPERUSER_ID, api

_logger = logging.getLogger(__name__)


def migrate(cr, version: str | None) -> None:
    if not version:
        return

    env = api.Environment(cr, SUPERUSER_ID, {})
    IrModelData = env['ir.model.data'].sudo()
    IrUiMenu = env['ir.ui.menu'].sudo().with_context(active_test=False)
    ActWindow = env['ir.actions.act_window'].sudo()

    action_imd = IrModelData.search([
        ('module', '=', 'my_module'),
        ('name', '=', 'action_my_retired_screen'),
    ], limit=1)
    action = ActWindow.browse(action_imd.res_id).exists() if action_imd else ActWindow.browse()

    menu_imd = IrModelData.search([
        ('module', '=', 'my_module'),
        ('name', '=', 'menu_my_retired_screen'),
    ], limit=1)
    menus_to_remove = IrUiMenu.browse(menu_imd.res_id).exists() if menu_imd else IrUiMenu.browse()
    if action:
        menus_to_remove |= IrUiMenu.search([
            ('action', '=', f'ir.actions.act_window,{action.id}'),
        ])

    if menus_to_remove:
        # Unlink leaves before parents to satisfy ON DELETE RESTRICT on parent_id
        descendants = IrUiMenu.search([('id', 'child_of', menus_to_remove.ids)])
        for menu in descendants.sorted(key=lambda m: len(m.parent_path or ''), reverse=True):
            menu.unlink()

    if menu_imd.exists():
        menu_imd.unlink()

    if action:
        users_with_home = env['res.users'].sudo().with_context(active_test=False).search([
            ('action_id', '=', action.id),
        ])
        if users_with_home:
            users_with_home.write({'action_id': False})

        env['ir.filters'].sudo().search([('action_id', '=', action.id)]).unlink()
        action.unlink()

    if action_imd.exists():
        action_imd.unlink()

    env.registry.clear_cache()
```

## ⚠️ Pitfalls

- **Always use `with_context(active_test=False)` on `ir.ui.menu` and `res.users`:** Archived menus or archived users with `action_id` still hold foreign keys or external IDs.
- **Avoid `<delete>` tags in module XML for one-time retirements:** They emit repeated warnings on fresh installs and every subsequent upgrade; prefer XML removal + versioned `post-migrate`.
- **Keep backend model & backward-compatible Python methods unless explicitly deprecating the schema:** Dropping a live model or button method referenced by a Studio view breaks upgrades; remove only the UI button/menu/action.

## Verification

- Upgrade the module (`-u <module>`) and confirm both XML IDs return `None` via `env.ref(..., raise_if_not_found=False)`.
- Assert no `ir.ui.menu` (active or archived) points to an `ir.actions.act_window` with `res_model == '<retired.model>'`.
- Assert `env['<related.model>'].get_view(view_type='form')['arch']` no longer contains the retired smart button method name.
