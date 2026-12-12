# Dotted XML IDs & Missing `:id` Header in `ir.model.access.csv` Break XML ACL Overrides and Silently Leave `group_id` Empty

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | All (14, 15, 16, 17, 18, 19)               |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-12                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `security`, `ir.model.access`, `csv`, `xmlid`, `portal`, `convert.py`

---

## Problem

When hardening custom addons whose `ir.model.access.csv` rows have an empty `group_id` (exposing models with full CRUD `1,1,1,1` to Portal and Public users), two silent traps appear:

1. **XML override crashes on dotted CSV IDs:** Trying to override an ACL whose CSV `id` contains dots (e.g., `crm.lead.feedback.tracker` or `lead.assignment.last.run.user`) from another module's XML file fails at module upgrade:

```text
AssertionError: The ID reference "crm_customizations_zib.crm.lead.feedback.tracker" must contain maximum one dot. They are used to refer to other modules ID, in the form: module.record_id
```

2. **Missing `:id` suffix on the CSV header:** A CSV header written as `id,name,model_id:id,group_id,perm_read,...` (missing `:id` on `group_id`) fails to resolve external group XML IDs like `base.group_user` when filled in later.

## Root Cause

1. **CSV `id` dot-splitting in `ir_model_data`:** When `ir.model.access.csv` imports a row whose `id` column contains dots (e.g., `crm.lead.feedback.tracker` inside `crm_customizations_zib`), Odoo splits on the **first** dot and stores it in `ir_model_data` under `module = 'crm'`, `name = 'lead.feedback.tracker'` — NOT under the declaring module. Meanwhile, XML `<record id="...">` calls `convert._test_xml_id()`, which explicitly asserts `'.' not in id` after splitting on the first dot (`odoo/tools/convert.py`). Thus dotted CSV IDs cannot be overridden from XML at all.
2. **Empty `group_id` grants global access:** Any `ir.model.access` record with `group_id IS NULL` applies to **all** users — including `base.group_portal` (Portal Agents / customers) and `base.group_public`. As soon as a project enables Portal users or Portal Agents, every custom model with an empty `group_id` (including Meta/WhatsApp API token configs) becomes directly readable/writable by Portal/Public users.

## Solution ✅

1. **Audit all NULL-group ACL rows directly in PostgreSQL** (catches mis-attributed dotted IDs that module-filtered queries miss):

```sql
SELECT d.module, d.name, a.id, m.model
  FROM ir_model_access a
  JOIN ir_model m ON m.id = a.model_id
  LEFT JOIN ir_model_data d
    ON d.model = 'ir.model.access' AND d.res_id = a.id
 WHERE a.group_id IS NULL
 ORDER BY d.module, d.name;
```

2. **Override standard (single-token) ACL IDs cleanly via XML** in a dedicated hardening module (survives future updates to third-party/colleague addons):

```xml
<record id="sb_meta_integration.access_facebook_instance" model="ir.model.access">
    <field name="group_id" ref="sb_meta_integration.group_facebook_integration_user"/>
</record>
```

3. **Fix dotted-ID rows and broken headers directly in the owning `ir.model.access.csv`** (always use `group_id:id` in the header, and assign explicit groups such as `base.group_user` or `base.group_system`):

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
crm.lead.feedback.tracker,crm.lead.feedback.tracker,model_crm_lead_feedback_tracker,base.group_user,1,1,1,1
```

4. **Check `Many2one` chains before restricting to admin-only groups:** Before locking a token-bearing model (e.g., `facebook.page`) to a manager group, grep all `Many2one` references and `read_group()` callers — e.g., grant `meta_marketing_user` read-only (`1,0,0,0`) on `facebook.page` if marketing views or `read_group()` traverse `form.page_id_ref`.

## ⚠️ Pitfalls

- **Never assume `ir_model_data.module` matches the addon folder for CSV rows:** Dotted CSV IDs like `lead.assignment.last.run.user` get registered under bogus module names (`module='lead'`) in `ir_model_data`. Always query `WHERE a.group_id IS NULL` without filtering by module name first.
- **Check `group_id:id` header spelling:** Without `:id`, adding `base.group_user` to a CSV will raise an import error instead of resolving the external ID.
- **Keep Portal controllers using `.sudo()` with strict ownership domains:** Verify portal controllers never rely on empty-`group_id` ACLs before closing them.

## Verification

```bash
# Confirm zero unexpected NULL-group custom ACLs remain after upgrade:
psql -d <db> -c "SELECT d.module, d.name, m.model FROM ir_model_access a JOIN ir_model m ON m.id = a.model_id LEFT JOIN ir_model_data d ON d.model = 'ir.model.access' AND d.res_id = a.id WHERE a.group_id IS NULL ORDER BY d.module, d.name;"
```

And in `TransactionCase`, assert `with self.assertRaises(AccessError): self.env[model_name].with_user(portal_user).check_access('read')`.

## References

- Core XML ID assertion: `odoo/tools/convert.py` (`_test_xml_id`)
- Related entry: `security/consolidating-duplicate-groups-xmlid-rename-and-link-vs-replace.md`
