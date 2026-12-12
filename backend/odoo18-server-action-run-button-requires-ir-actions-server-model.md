# Odoo 18 `ir.actions.server` "Run" Button Is Hidden Unless `model_id` Is `base.model_ir_actions_server`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 17, 18, 19                                 |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-12                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `ir.actions.server`, `run`, `server-action`, `views`, `data-step`, `ux`

---

## Problem

An administrator opens a one-shot idempotent Server Action under **Settings → Technical → Actions → Server Actions** expecting to click **Run**, but there is **no Run button** in the header — only **Create Contextual Action**.

## Root Cause

In core Odoo 18 (`odoo/addons/base/views/ir_actions_views.xml`, `view_server_action_form`), the **Run** button has a strict visibility condition:

```xml
<button name="run" string="Run" type="object"
        class="btn-primary"
        invisible="model_name != 'ir.actions.server' or state != 'code'"/>
```

Whenever `model_id` is set to a business model (e.g. `base.model_res_partner`, `mail.model_discuss_channel_member`, `base.model_res_company`), Odoo hides the **Run** button because it expects the action to be bound as a **Contextual Action** on that model's List/Form Action menu (`Create Contextual Action` + selecting records).

## Solution ✅

For any **standalone / global one-shot or idempotent admin Server Action** that does NOT require selecting specific records in a list view, ALWAYS set `model_id` to `base.model_ir_actions_server` and call the target model via `env['<target.model>']`:

```xml
<record id="action_server_gm_unpin_inactive_whatsapp_channels" model="ir.actions.server">
    <field name="name">LXET: Unpin Inactive WhatsApp Channels (Idempotent)</field>
    <field name="model_id" ref="base.model_ir_actions_server"/>
    <field name="state">code</field>
    <field name="code">action = env['discuss.channel.member'].action_unpin_inactive_whatsapp_channels()</field>
</record>
```

Now the **Run** button appears directly in the Server Action form header without needing `Create Contextual Action` or navigating to another screen.

If the action **must** operate on user-selected `records` in a List/Form view (e.g., recalculating selected rows), keep `model_id` on the business model AND set `binding_model_id` + `binding_view_types` so it appears directly in that model's **Action** menu, and explicitly instruct the user to run it from the model's **Action** menu (NOT by clicking "Run" inside Technical → Server Actions).

## ⚠️ Pitfalls

- **Never tell the user "open Technical → Server Actions and click Run" unless `model_id` is `base.model_ir_actions_server` and `state == 'code'`.**
- **`noupdate="1"` on existing DBs:** Changing `model_id` in XML later will not update already-loaded `<data noupdate="1">` server actions unless updated manually or via a schema/metadata step.
- **Keep `binding_model_id` empty** on global `base.model_ir_actions_server` actions so they don't clutter the Server Actions list's Action dropdown.

## Verification

Open **Settings → Technical → Actions → Server Actions → `<Action>`**: the primary **`Run`** button is immediately visible in the top-left header and executes the action in one click.

## References

- Core view: `odoo/addons/base/views/ir_actions_views.xml` (`base.view_server_action_form`)
