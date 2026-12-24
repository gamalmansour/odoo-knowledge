# UTM Medium & Source Safe Deletion (Core Guards, RESTRICT FKs, and `_get_unique_names` Archived Name Collision)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 17, 18, 19                                 |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-24                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `utm.medium`, `utm.source`, `utm.mixin`, `_get_unique_names`, `ondelete`, `restrict`, `unlink`, `active_test`

---

## Problem

> Marketing teams attempting to clean up unused `utm.medium` or `utm.source` records hit three distinct blockers in Odoo:
> 1. Core `@api.ondelete` blocks deleting required XML-ID records (`Email`, `Direct`, `Website`, `X`, `Facebook`, `LinkedIn`, `SMS` on `utm.medium`; `Referral` on `utm.source`).
> 2. Other installed apps (`social_account`, `social_post`, `mailing_mailing`, `hr_recruitment_source`, `marketing_activity`) hold `ondelete='restrict'` foreign keys on `utm.medium` / `utm.source`.
> 3. `utm.source` does not ship with an `active` field in Odoo core, AND if you archive a `utm.medium` or `utm.source`, `utm.mixin._get_unique_names()` queries `search_read()` **without `active_test=False`**, causing a PostgreSQL `UNIQUE(name)` `IntegrityError` whenever a new record with the same name is created later (e.g., by Zapier or Mass Mailing).

```
UserError: Oops, you can't delete the Medium 'Facebook'. Doing so would be like tearing down a load-bearing wall — not the best idea.
ValidationError: You cannot delete the 'Referral' UTM source record.
psycopg2.errors.ForeignKeyViolation: update or delete on table "utm_source" violates foreign key constraint "hr_recruitment_source_source_id_fkey"
psycopg2.errors.UniqueViolation: duplicate key value violates unique constraint "utm_medium_unique_name"
```

## Root Cause

1. `utm.medium._unlink_except_utm_medium_record()` protects `SELF_REQUIRED_UTM_MEDIUMS_REF` because core/Enterprise modules (`ai_crm`, `website_crm`, `mass_mailing`, `hr_referral`) resolve them via `env.ref(...)`.
2. `utm.source.mixin` declares `source_id = fields.Many2one('utm.source', required=True, ondelete='restrict')`, so every Social Post, Mass Mailing, Recruitment Source, or Marketing Activity blocks hard deletion at the PostgreSQL layer.
3. `addons/utm/models/utm_mixin.py` (`_get_unique_names`) runs `self.env[model_name].search_read(search_domain, ['name'])` under default `active_test=True`, missing archived rows that still occupy the `UNIQUE(name)` database index.

## Solution ✅

1. Add `active = fields.Boolean(default=True)` and a Search View (`Archived` filter) to `utm.source`.
2. Override `utm.mixin._get_unique_names()` with `active_test=False` for `utm.medium` and `utm.source`:

```python
class UtmMixin(models.AbstractModel):
    _inherit = 'utm.mixin'

    @api.model
    def _get_unique_names(self, model_name: str, names: List[str]) -> List[str]:
        if model_name in ('utm.medium', 'utm.source'):
            return super(UtmMixin, self.with_context(active_test=False))._get_unique_names(model_name, names)
        return super()._get_unique_names(model_name, names)
```

3. Dynamically detect `ondelete='restrict'` references across all installed models (using `env.registry` + `active_test=False` + `sudo()`) alongside core XML-ID records; hard-delete unreferenced custom records and safely archive protected/FK-restricted ones in `unlink()`:

```python
def _find_restrict_referenced_ids(self) -> Set[int]:
    if not self.ids:
        return set()
    referenced: Set[int] = set()
    for model_name, model_cls in self.env.registry.items():
        if model_cls._abstract or not model_cls._auto:
            continue
        for fname, field in model_cls._fields.items():
            if field.type == 'many2one' and field.store and field.comodel_name == self._name and field.ondelete == 'restrict':
                rows = self.env[model_name].sudo().with_context(active_test=False).search_read(
                    [(fname, 'in', self.ids)], [fname]
                )
                for row in rows:
                    val = row.get(fname)
                    if val:
                        referenced.add(val[0] if isinstance(val, (tuple, list)) else val)
    return referenced
```

## ⚠️ Pitfalls

- **Never bypass `_unlink_except_utm_medium_record` to hard-delete core XML-ID mediums** — Enterprise modules like `ai_crm` call `self.env.ref('utm.utm_medium_website')` directly and will crash with `ValueError`.
- **Always scan with `active_test=False`** when checking `ondelete='restrict'` references — archived `mailing.mailing` or `social.account` rows still enforce PostgreSQL foreign key constraints.
- **Remember default UTM ACLs**: `utm`'s `ir.model.access.csv` sets `perm_unlink = 0` for `base.group_user` (only `base.group_system` can unlink unless a custom marketing config group grants `perm_unlink = 1`).

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy -u solargy_crm_marketing --test-enable --test-tags /solargy_crm_marketing --stop-after-init
```

## References

- Odoo 19 Core: `addons/utm/models/utm_medium.py`, `addons/utm/models/utm_source.py`, `addons/utm/models/utm_mixin.py`
