# CRM Mandatory Activity Deadlock & UTM Write Guards with Live Automations

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 17, 18, 19                                 |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-11-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `crm.lead`, `mail.activity`, `owl`, `utm.source`, `base.automation`, `zapier`, `view-modifiers`

---

## Problem

When implementing a CRM Lead Qualification workflow with mandatory follow-up activities and Marketing-only UTM dropdown ownership in Odoo 19, two subtle pitfalls occur:

1. **OWL Form Modifier & Auto-Save Deadlock:**
   - Referencing `activity_ids` directly inside an `invisible="..."` or `required="..."` modifier on `crm.crm_lead_view_form` fails view validation because `<chatter>` manages activities and `activity_ids` is not declared inside `<sheet>`.
   - Even after exposing it, requiring `activity_ids` on `write()` when selecting an "In Progress / Follow-up" outcome causes an OWL deadlock: clicking **Schedule Activity** in the chatter triggers an automatic form save *before* opening the activity modal, which fails validation because no activity exists yet.

2. **UTM Write Guards Breaking Live Automations & Mixins:**
   - Restricting `create`/`write` on `utm.medium` and `utm.source` blindly to a Marketing Owner group breaks live `base.automation` scripts (e.g., Zapier UTM note parsers) and standard Odoo apps (`mass_mailing`, `social`) that call `utm.source.create()` via `UtmSourceMixin`.

## Root Cause

1. `crm.crm_lead_view_form` renders activities via `<chatter/>`, not a sheet `<field name="activity_ids"/>`, and OWL flushes dirty record state before opening chatter action modals.
2. `base.automation` runs under the triggering user (passing `__action_done` in `env.context`), and `UtmSourceMixin.create()` auto-provisions `utm.source` records for social/mailing users.

## Solution ✅

### 1. Avoid Activity Deadlock via `has_open_activity` + Inline Follow-up Fields
Add a lightweight computed boolean `has_open_activity` plus inline helper fields (`followup_activity_type_id`, `followup_activity_date`, `followup_activity_summary`) on `crm.lead`:

```python
has_open_activity = fields.Boolean(compute='_compute_has_open_activity')
followup_activity_type_id = fields.Many2one('mail.activity.type', ondelete='set null')
followup_activity_date = fields.Date()
followup_activity_summary = fields.Char()

@api.depends('activity_ids')
def _compute_has_open_activity(self) -> None:
    for lead in self:
        lead.has_open_activity = bool(lead.activity_ids)
```

In `create()` / `write()`, if the inline fields are populated, call `lead.activity_schedule(...)` and clear the helper fields **before** running `_validate_qualification_rules()`. In XML, reference `has_open_activity` (hidden field in `<sheet>`) instead of `activity_ids`.

### 2. Preserve Live Automations & Standard Mixins in UTM Write Guards
```python
def _check_marketing_config_owner(self, allow_automation: bool = False) -> None:
    if self.env.su:
        return
    if allow_automation and self.env.context.get('__action_done'):
        return
    if (
        self.env.user.has_group('solargy_crm_marketing.group_marketing_config_owner')
        or self.env.user.has_group('base.group_system')
    ):
        return
    raise AccessError(_("Only the designated Marketing Configuration Owner can modify this catalog."))
```

Also guard optional group checks (`mass_mailing.group_mass_mailing_user`, `social.group_social_user`) with `self.env.ref(xmlid, raise_if_not_found=False)` so minimal test databases never crash with `ValueError`.

## ⚠️ Pitfalls

- Never declare `<field name="activity_ids" invisible="1"/>` inside a form `<sheet>` that already uses `<chatter/>`; use a computed boolean like `has_open_activity`.
- Never call `self.env.user.has_group('optional_module.group_x')` without checking `self.env.ref(..., raise_if_not_found=False)` if `optional_module` is not in your module's `depends`.
- Always preserve `self.env.context.get('__action_done')` on UTM models when live `base.automation` integrations (like Zapier) create `utm.medium`/`utm.source` records.

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy -i solargy_crm_marketing --test-enable --test-tags /solargy_crm_marketing --stop-after-init
```
