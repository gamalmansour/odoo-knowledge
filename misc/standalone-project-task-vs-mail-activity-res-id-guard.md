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
3. **Zero-Silent-Default `project.task` & `mail.activity` Normalization (`write_invariants.py`, `mail_activity_guard.py`):**
   - `project.task`: Always populate `user_ids = [[6, 0, [odoo_user_id]]]` when omitted; auto-select sole active project; accept explicit personal tasks (`project_id = False` -> `بدون مشروع (مهمة شخصية)`); ask with options when 2+ active projects exist.
   - `mail.activity`: Always populate `user_id = odoo_user_id` when omitted so the assignee (`المسؤول`) explicitly displays on every activity confirmation card; enforce explicit target-record grounding (`is_mail_activity_target_grounded()` via explicit ID, multi-language anaphora, target-model noun, or target `display_name` including cross-script Arabic↔Latin matching) so unlinked activity requests (`"اعمل نشاط متابعة موعده بكرة"`) NEVER silently hijack an unrelated prior-turn record and instead return `type="reference"` (`needs_missing_fields`) prompting the assistant to ask which record to link or offer creating a standalone `project.task`.
4. **Humanized Card Rendering (`card_renderer.py` + 6-language `locales/*.json`):**
   - Allow read-only `display_name`/`name` lookup for `_SAFE_DISPLAY_NAME_MODELS = {"res.users", "ir.model"}` on confirmation cards only.
   - Humanize `many2many` commands (`[[6, 0, [2]]]`, `[[4, 2, 0]]`, `[2]`) into comma-separated display names.
   - Resolve `mail.activity.res_id` into `<Record Display Name> (#<res_id>)` using `res_model_id` (supporting both `int` and `[id, name]` tuples).
   - Add localized `field_labels` (`summary`, `date_deadline`, `user_ids`, `res_model_id`, `res_id`, `activity_type_id`, `stage_id`, `client_order_ref`, `payment_term_id`) across all 6 locale catalogs (`ar/en/es/fr/de/it`).
5. **Unified Read/Create/Update Document Routing & Update Card Identity (`document_routing.py`, `agent_loop.py`, `entity_resolver.py`, `tools.py`, `action_plan.py`, `card_renderer.py`):**
   - Core invariant: **Verb = operation (`read`/`create`/`update`), Document noun = Odoo model.** `infer_explicit_document_model()` maps `"مهمة"`/`task` to `project.task` and `"نشاط"`/`activity` to `mail.activity` consistently across read, create, and update (while keeping personal-inbox `"مهامي"` free for `get_my_notifications`).
   - Turn-level routing hints (`build_document_routing_turn_hint`) + deterministic runtime redirects (`check_model_mismatch_redirect` in `query_odoo_records`, `aggregate_odoo`, `resolve_entity`, and `ActionPlanService.propose()`) prevent prior-turn `mail.activity` momentum from hijacking `project.task` updates.
   - `entity_resolver.py` surfaces `project_id`, `date_deadline`, `stage_id`, `partner_id`, `state`, `res_name` on candidates and blocks short-prefix session-cache fast-pathing (`len(q) < 0.65 * len(e)`) so ambiguous queries like `"TEST"` always query live Odoo and disambiguate all matches.
   - Every `update` confirmation card renders `record_display_name (#id)` plus read-only identity context (`project_id`/`user_ids` for `project.task`, `res_model_id`+`res_id`+`user_id` for `mail.activity`, `partner_id` for commercial orders) without touching unchanged fields in `write()`.
   - **Safety Cage Update Ambiguity Guard (`update_ambiguity_guard.py`):** Even if an LLM bypasses `resolve_entity` and grabs a recent session entity directly (`res_id=2350`), `ActionPlanService.propose()` checks whether `raw_utterance` only partially covers `record_display_name` (without explicit ID or explicit prior-record selection), queries live active siblings matching the shared partial token(s), and blocks the card with `type="ambiguous_target"` + full `available_options` (title, project, deadline, stage) whenever 2+ siblings tie. Skip cross-document sibling checks on child line models (`*.line`, `stock.move`, `stock.move.line`).
   - **Commercial Child-Line -> Parent-Document Lifting (`write_invariants.py`, `action_plan.py`, `orchestrator_guards.py`):** Automatically lift `update`/`create` proposals on `purchase.order.line`, `sale.order.line`, and `account.move.line` onto their parent commercial document (`purchase.order`, `sale.order`, `account.move`) using one2many `[1, line_id, vals]` / `[0, 0, vals]` commands so EVERY financial line edit runs through full before/after financial previews (carried unit price, UoM, tax, currency totals), vendor/customer identity, placeholder zero-price stripping, and post-write live Odoo read-back; block free-text approval bypasses (`"تحب أعتمد التعديل ده دلوقتي؟"`) in `_claims_fake_confirmation_card()`.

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

- Implementation: `odoo stander v2/secret_voice/core/odoo/document_routing.py`, `safety/mail_activity_guard.py`, `safety/plan_executor.py`, `safety/write_invariants.py`, `safety/action_plan.py`, `safety/card_renderer.py`, `agent/agent_loop.py`, `agent/entity_resolver.py`, `agent/provider.py`, `agent/tools.py`, `core/locales/*.json`
