# Odoo 18/19 Enterprise AI Agent Patterns — Lessons from 900-Question Live Read+Write E2E Audit

| Field | Value |
|---|---|
| **Category** | `misc` |
| **Odoo Versions** | 15, 16, 17, 18, 19 (verified live across 900 scenarios on 19.0+e) |
| **Severity** | 🔴 Critical |
| **Last Verified** | 2026-12-15 |
| **Author** | ENG/Gamal Mansour |
| **Tags** | `odoo19`, `account.payment`, `account.move`, `stock.picking`, `mail.activity`, `resource.mixin`, `crm.lead`, `e2e`, `ai-agent` |

---

## Problem / Symptom

During a sequential 900-question (9 modules × 100 Q: 715 Read + 185 Real Create/Update/Workflow) live E2E audit against a real multi-company, multi-currency Odoo 19 Enterprise database, several subtle Odoo 18/19 ORM & agent-runtime traps surfaced that never appear in small synthetic test databases:

1. **Odoo 18/19 `account.payment` Breaking Changes:**
   - Payment state `'posted'` was replaced by `'in_process'` / `'paid'`, and `'cancel'` was renamed `'canceled'`.
   - Field `ref` on `account.payment` was renamed to `memo`.
   - Creating `account.payment` or `account.move` without an explicit `journal_id` fails unless auto-resolved from `move_type` / `payment_type`.
2. **Create-Only Readonly Fields & Auto-Parent Mixin Pointers:**
   - `account.move.move_type` is marked `readonly=True` in `fields_get()` metadata, yet MUST be passed on `create` (only readonly on `write`/update).
   - Models inheriting `resource.mixin` (`hr.employee`) or `mail.alias.mixin` (`project.project`) expose required `resource_id` / `alias_id` pointers that Odoo auto-creates internally — demanding them in pre-write validation blocks valid creates!
3. **`mail.activity` `res_model_id` Resolution:**
   - Creating `mail.activity` requires an integer `ir.model` ID in `res_model_id`, even though `ir.model` is blocked from raw LLM queries by the Safety Cage.
4. **`stock.picking` Location Auto-Fill & Hierarchical Names:**
   - Creating `stock.picking` requires `location_id` and `location_dest_id` (derived from `picking_type_id`), and `stock.location` lookups must resolve hierarchical `complete_name` (e.g. `WH/Stock`).
5. **SQL `COUNT(DISTINCT)` vs `formatted_read_group` NULL Buckets:**
   - Grouping by a nullable `many2one` field returns a `False` bucket for unassigned records; counting `len(groups)` inflates `distinct_group_count` by +1 compared to SQL `COUNT(DISTINCT col)`.
6. **Whole-Row JSON Fence Trimming & Pre-Formatted Totals:**
   - Character-truncating fenced tool JSON mid-object corrupts `top_groups` and hides `distinct_group_count` at the tail.
   - Very large floats (`104046548.42`) occasionally suffer LLM digit-dropping unless accompanied by `total_sum_formatted`, and European dot-thousands (`4.587.233,37`) can leak in localized responses.
7. **Token-Boundary & Contrast-Clause Layer-1 Safety:**
   - Substring matching `"help"` hijacks `"helpdesk"` queries; `"إشعارات"` hijacks accounting credit notes (`إشعارات الدائن/المدين`); contrast/negation clauses (`وليس / بخلاف / بدون`) must always escalate out of stateless Layer 1.

---

## Solution ✅

All 57 general-capability fixes (`a3f8148..40d73ed`) were implemented cleanly and verified across `900/900` live scenarios (`842/900 -> 900/900`), `185/185` real Odoo writes, `202/202` unit tests, and `200/200` Golden Eval:

- **Odoo 18/19 Write Auto-Resolvers (`plan_executor.py` / `action_plan.py`):**
  - Auto-resolve `account.move.journal_id` from `move_type`, `account.payment.journal_id` from `payment_type`, `account.payment.ref -> memo`, `stock.picking` `location_id`/`location_dest_id` from `picking_type_id`, and `mail.activity.res_model_id` safely via internal `ir.model` lookup.
  - Allow create-only readonly fields (`account.move.move_type`) on `create`, and skip core mixin auto-parent pointers (`resource_id`, `alias_id`) during required-field checks.
- **Odoo 18/19 Query Normalization (`tools.py` / `version_adapter.py`):**
  - Normalize `account.payment` state aliases (`cancel -> canceled`, `posted -> in_process/paid`), route `account.move` `payment_state` values off `state`, exclude `False`/NULL bucket from `distinct_group_count`, attach exact `by_state` / `by_payment_state` / `by_stage_id` / `by_department_id` breakdowns, and prioritize custom third-party module `many2one` fields in `discovery.inspect_model()`.
- **Output Integrity (`policy.py` / `formatter.py` / `agent_loop.py`):**
  - Trim `top_groups` by whole JSON rows in `fence_untrusted_odoo_data()` and place `distinct_group_count` before `top_groups`.
  - Include `total_sum_formatted` on `aggregate_odoo`, normalize European dot-thousands in AR/EN replies, and enforce `tool_choice=required` on grounding retries after ungrounded numeric claims.
- **Layer-1 Precision (`registry.py` / `patterns.py`):**
  - Match single-word `_HELP_CUES` on whole tokens only, escalate contrast/negation clauses and subset follow-ups (`كام <noun> منهم`), parse Arabic quarters/half-years/named months (`Q1–Q4`, `H1–H2`), and route purchase RFQs before sales quotations.

---

## ⚠️ Pitfalls

- **Never use raw `stage_id.name ilike` for Odoo 17–19 `project.task` status counts:** Always enforce canonical `state` (`01_in_progress`, `1_done`, `1_canceled`).
- **Keep `tools.py` modularized:** After heavy feature growth (1,961L), schedule a dedicated modular split of `execute_read_tool` into per-domain helper submodules per `AGENTS.md §7`.
