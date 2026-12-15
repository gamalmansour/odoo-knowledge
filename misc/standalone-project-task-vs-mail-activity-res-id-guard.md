# Standalone Tasks (`project.task`) vs. Document Activities (`mail.activity` `res_id > 0`) & Confirmation Card ID Humanization

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `project.task`, `mail.activity`, `res_id`, `card-humanization`, `many2many`, `res.users`, `ir.model`

---

## Problem

1. When a user asks to create a standalone task (e.g., `"اعمل مهمة باسم TEST مراجعة مخزن الشواحن وموعدها بكرة"`), an LLM confuses "task" with a scheduled `mail.activity` and proposes `mail.activity` with `res_id: 0`, `res_model_id: 703`, `user_id: 2`.
2. Odoo rejects `mail.activity.create()` with `Activities have to be linked to records with a not null res_id`, because `mail.activity` requires a positive `res_id > 0` pointing to an existing document.
3. Because `res.users` and `ir.model` are in `BLOCKED_MODELS`, confirmation cards displayed raw technical IDs (`المسؤول: 2`, `Document Model: 703`, `Related Document ID: 0`) and raw `many2many` command lists (`[[6, 0, [2]]]`) for `project.task.user_ids`.

## Root Cause

1. `provider.py` and `tools.py` told the LLM that `"مهامي"` maps to `mail.activity` without clearly separating **reading personal notifications** from **creating standalone tasks (`project.task`)**.
2. `_resolve_mail_activity_model()` validated `res_model_id` but did NOT reject `res_id <= 0` prior to issuing a confirmation card.
3. `_humanize_field_value()` skipped `many2one` display-name lookups for `res.users` / `ir.model` (blocked models) and did not humanize `many2many` command lists (`[[6, 0, [...]]]`).

## Solution ✅

1. **Clear Task vs. Activity Routing (`provider.py`, `tools.py`):** Creating standalone tasks without a linked document MUST use `project.task` (`name`, `date_deadline`, optional `project_id`, `user_ids`); `mail.activity` is strictly for follow-ups attached to an existing record (`res_id > 0`).
2. **Pre-Card `res_id > 0` Guard (`plan_executor.py`):** In `_resolve_mail_activity_model()`, reject `res_id <= 0` FIRST (before any RPC) with an explicit `invalid_field` feedback instructing the LLM to switch to `project.task` for standalone tasks or ask which existing record to attach the activity to.
3. **Zero-Silent-Default `project.task` Normalization (`write_invariants.py`):**
   - Always populate `user_ids = [[6, 0, [odoo_user_id]]]` when omitted so the assignee is **explicitly displayed** on the confirmation card.
   - When `project_id` is omitted (and not a subtask with `parent_id`):
     - If the user explicitly asks for a personal / no-project task (`بدون مشروع` / `مهمة شخصية` / `personal`), set `project_id = False` and render `بدون مشروع (مهمة شخصية)` on the card.
     - If the company has exactly 1 active project, auto-select it explicitly into `vals["project_id"]` so its name appears on the card.
     - If the company has 2+ active projects, return `needs_missing_fields` for `project_id` with top active options so the user chooses explicitly (never silently creating an orphaned task or guessing a project).
4. **Humanized Card Rendering (`card_renderer.py` + 6-language `locales/*.json`):**
   - Allow read-only `display_name`/`name` lookup for `_SAFE_DISPLAY_NAME_MODELS = {"res.users", "ir.model"}` on confirmation cards only.
   - Humanize `many2many` commands (`[[6, 0, [2]]]`, `[[4, 2, 0]]`, `[2]`) into comma-separated display names.
   - Resolve `mail.activity.res_id` into `<Record Display Name> (#<res_id>)` using `res_model_id`.
   - Add localized `field_labels` (`summary`, `date_deadline`, `user_ids`, `res_model_id`, `res_id`, `activity_type_id`, `stage_id`, `client_order_ref`, `payment_term_id`) across all 6 locale catalogs (`ar/en/es/fr/de/it`).

## ⚠️ Pitfalls

- **Never unblock `res.users` or `ir.model` globally in `policy.py`:** Keep them blocked for arbitrary queries/writes, and whitelist ONLY `["id", "display_name", "name"]` inside card rendering.
- **Maintain 6-language key parity in `locales/*.json`:** Always add new `field_labels` to all 6 JSON files (`ar`, `en`, `es`, `fr`, `de`, `it`).

## Verification

```bash
PYTHONPATH="odoo stander v2" python3 -m unittest \
  "odoo stander v2/tests/test_hardening_batch1_3.py"
```

Live verification on Solargy Odoo 19:
- `mail.activity` with `res_id=0` rejected before card (`needs_missing_fields` → `project.task`).
- Standalone `project.task` card shows `المسؤولون: Ahmed Elsayed Nassar Morgan` and `الموعد النهائي: 2026-12-16` with zero raw IDs.
- Valid `mail.activity` on `P01358` shows `المستند المرتبط: P01358 (#1950)`, `المسؤول: Ahmed Elsayed Nassar Morgan`, `نوع المستند: Purchase Order`.

## References

- Implementation: `odoo stander v2/secret_voice/core/safety/plan_executor.py`, `card_renderer.py`, `agent/provider.py`, `agent/tools.py`, `core/locales/*.json`
