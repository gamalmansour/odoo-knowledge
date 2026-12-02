# Odoo 18 Portal Agent Workspace (`/my/brokerage`) & Tightening Open `base.group_user` Child Model ACLs

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | 18                                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-02                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `portal`, `portal_my_home`, `share`, `ir.rule`, `ir.model.access`, `odoo18`, `agent-portal`

---

## Problem

1. **Converting Sales Agents to Portal Users (`base.group_portal`) fails in CRM/Views & `/my/home`:**
   - Standard `crm.lead.user_id` and custom tree views enforce `domain="[('share', '=', False)]"`, blocking assignment of Portal Agents (`share=True`).
   - Inheriting `portal.portal_my_home` with legacy Odoo 16/17 XPaths fails in Odoo 18 because `/my/home` now uses category containers (`#portal_common_category`, `#portal_client_category`, etc.).
2. **Child Tab Models Left Wide Open (`base.group_user` `1,1,1,1` without `ir.rule`):**
   - A rule placed only on a parent/template model (e.g., `commission.incentive.line`) leaves the actual transaction tab model (`commission.tcr.incentive`) readable and editable by every internal user.

## Root Cause

- Portal users cannot access `/odoo` backend views; they require dedicated `CustomerPortal` routes with strict ownership checks and an explicit opt-in flag (`gm_is_portal_agent`) so CRM domains only expose authorized portal agents (not regular customer portal accounts).
- In Odoo 18, `portal.portal_my_home` renders `<div class="o_portal_category row g-2 mt-3" id="portal_common_category">` inside `.o_portal_docs`.
- Tightening a child model's `ir.model.access` to Read-Only (`1,0,0,0`) for `base.group_user` via XML override is safe when backend auto-apply hooks already run via `.sudo()`, and pairing it with a global `ir.rule` guarantees row-level isolation.

## Solution ✅

1. **Portal Agent Flag & Safe CRM Assignment:**
   ```python
   # res.users
   gm_is_portal_agent = fields.Boolean(string='Portal Agent (LXET)', default=False)

   # crm.lead
   user_id = fields.Many2one(
       domain="['|', ('share', '=', False), ('gm_is_portal_agent', '=', True)]",
   )

   # crm.team / crm.team.member & kpis.overview._cron_create_missing_cards()
   # Relax ('share', '=', False) to ['|', ('share', '=', False), ('gm_is_portal_agent', '=', True)]
   # so Portal Agents can be added to Sales Teams, receive lead distribution, and get KPI Overview cards.
   ```
2. **Odoo 18 `portal.portal_my_home` XPath:**
   ```xml
   <template id="gm_portal_my_home_brokerage" inherit_id="portal.portal_my_home" priority="25">
       <xpath expr="//div[@id='portal_common_category']" position="before">
           <div t-if="gm_show_agent_portal" class="o_portal_category row g-2 mt-3" id="gm_portal_brokerage_category">
               ...
           </div>
       </xpath>
   </template>
   ```
3. **Child Tab Model ACL + Row-Level `ir.rule` Override (Inheritance-Only):**
   ```xml
   <!-- Tightens upstream base.group_user (1,1,1,1) to Read-Only without touching upstream -->
   <record id="sb_commission_enhancement.access_commission_tcr_incentive" model="ir.model.access">
       <field name="perm_read" eval="True"/>
       <field name="perm_write" eval="False"/>
       <field name="perm_create" eval="False"/>
       <field name="perm_unlink" eval="False"/>
   </record>
   ```
   Pair with full CRUD CSV rows for privileged groups (`group_tcr_incentive_lines_all`, `base.group_system`) and a global `ir.rule` scoping non-privileged users to `[('agent_id', '=', user.id)]`.

## ⚠️ Pitfalls

- **Never use raw `**post` in Portal POST routes:** Always extract and validate an explicit allowlist of fields, enforce CSRF tokens (`request.csrf_token()`), and verify record ownership (`user_id == request.env.user.id` / `agent_id == request.env.user.id`) before reading or mutating via `.sudo()`.
- **Never expose Draft/Internal records in Portal Inventory:** Always filter `[('status', '!=', 'draft'), ('is_other', '=', False)]`.
- **Never allow non-admin users to call user-group conversion methods:** Always gate with `self.env.user.has_group('base.group_system')` and skip converting the current admin user.

## Verification

```bash
python3 -m py_compile gm_lxet_enhancements/controllers/agent_portal.py
# In Odoo unit tests: verify AccessError on agent write to commission.tcr.incentive,
# own-only search results, and Admin-only Portal Agent conversion + Lead assignment.
```

## References

- Related module: `gm_lxet_enhancements` v18.0.1.2.0 (`controllers/agent_portal.py`, `views/portal_templates.xml`, `security/ir_rules.xml`)
