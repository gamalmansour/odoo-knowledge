# Conversational ERP Safety Cage: Conditional Form-View Required AST, Delete-vs-Archive Honesty, Pre-Card Material Duplicate Guard & Open-Analytical Ambiguity Guard

- **Category:** misc
- **Odoo Versions:** 15, 16, 17, 18, 19
- **Severity:** 🟠 High
- **Last Verified:** 2026-12-15
- **Author:** ENG/Gamal Mansour
- **Tags:** `safety-cage`, `duplicate-detection`, `archive-vs-delete`, `analytical-ambiguity`, `form-view-required`, `currency-disclosure`, `secret-voice`

---

## Problem / Context

During live 21-round E2E QA of conversational Odoo ERP agents (Secret Voice ERP v2 on Odoo 19), four subtle safety and trust gaps surfaced across write and analytical flows:

1. **Conditional XML Form-View `required` Expressions (v2.9.31):** Odoo 17+ Form views declare dynamic expressions like `required="type == 'opportunity' and qualification_status != 'unassessed'"`. Naive XML scanners either miss conditional expressions or treat all conditional fields as unconditionally required, and post-`ValidationError` failures drop users out of the creation flow.
2. **Delete-vs-Archive Mislabeling (v2.9.32):** When `unlink` is hard-blocked by policy, an LLM sometimes silently proposes `update(active=False)` while still labeling the confirmation card summary `"حذف"` (Delete) — misleading users about whether the action is permanent deletion or reversible archiving.
3. **Silent Duplicate Card Issuance (v2.9.33):** Checking exact `name` equality only fails when the user re-requests an expense or record with slightly different wording (`"TEST تنقلات"` vs existing `#49 "مصروف TEST تنقلات"` with identical `employee_id`, `product_id`, `date`, and `total_amount=100.0`).
4. **Silent All-Time Defaults on Underspecified Analytical Queries (v2.9.34):** Fast Layer-1 regex/semantic handlers answering `"عايز أعرف المبيعات"` immediately dump an all-time posted-invoice total without asking timeframe/source/tax-basis AND without disclosing currency, date bounds, or tax basis (`amount_total_signed` vs `amount_untaxed_signed`).

---

## Solution ✅

### 1. Safe AST Conditional Form-View Evaluator (`view_inspector.py`)
- Evaluate Odoo 17+ `required` / `invisible` / `readonly` XML attributes safely via Python `ast.parse(..., mode="eval")` against the merged `default_get` + proposed `vals` dict (never `eval()`).
- Pair with in-flow `ValidationError` recovery (`callback_handlers.py`) that preserves the draft plan and prompts only for missing fields when a custom server-side Python constraint rejects a write.

### 2. Delete-vs-Archive Honesty Guard (`write_invariants.py`)
- Keep permanent `unlink` hard-blocked in `policy.py`.
- When `raw_utterance` requests deletion and the model proposes `update(active=False)` without explicit archive consent (`أرشيف`/`archive`), block the card with `type="archive_confirmation"`, disclose that permanent deletion is blocked while reversible archiving is available, display full target identity (`#id`, deadline, stage), and sanitize any `"حذف"` wording out of archive card summaries.

### 3. Universal Pre-Card Material Duplicate Guard (`duplicate_guard.py`)
- Scan live Odoo records *before* issuing any `create` confirmation card across all models (`hr.expense`, `crm.lead`, `project.task`, `hr.leave`, `account.move`, `account.payment`, `sale.order`, `purchase.order`, `mail.activity`, `res.partner`, `product.*` + generic fallback).
- For `hr.expense`, match material fields (`employee_id`, `product_id`, `date`, amount within `±0.01`, and meaningful normalized description tokens after stripping generic nouns like `مصروف`/`expense`).
- If probable duplicate(s) exist and `raw_utterance` lacks explicit second-copy consent, return `status="needs_missing_fields"` with `type="duplicate_confirmation"` and `existing_records` (including `#id` and material fields) so no card is issued until the user explicitly confirms.

### 4. Universal 6-Language Open-Analytical Ambiguity Guard & Explicit Disclosure (`analytical_ambiguity.py`, `finance_handlers.py`)
- Before dispatching open KPI queries (`sales`, `purchases`, `expenses`, `profit`) in Layer 1 or Layer 2, verify whether BOTH timeframe/all-time scope AND source/tax-basis/breakdown qualifiers are absent.
- Always short-circuit (`return None`) when `session.is_unseated` is True so unseated users are never prompted for company financial report dimensions.
- When underspecified, ask ONE concise clarifying question with explicit choices (Timeframe, Source/Definition, Tax Basis) and **zero** default numbers.
- Whenever any financial summary IS reported, resolve company currency safely via 1 lightweight `search_read` (`["company_currency_id", "currency_id"]`, never querying `res.company` directly), support `amount_untaxed_signed` on explicit net/pre-tax requests, and explicitly state period bounds, source definition, currency, and tax basis.

---

## ⚠️ Pitfalls

- **Never bypass `is_unseated` isolation in Layer-1 clarification routes:** Placing an analytical ambiguity route in `MULTILINGUAL_ROUTES` ahead of financial ACL checks will accidentally engage unseated employees on company sales queries unless `if getattr(ctx.session, "is_unseated", False): return None` is checked first.
- **Do not over-trigger ambiguity on explicit grand-total queries:** Queries like `"إجمالي المبيعات كام؟"` or `"¿Cuánto vendimos en total?"` explicitly state total scope and must answer directly (with full currency, source, and tax-basis disclosure) rather than forcing a redundant clarification turn.
- **Always validate `raw_utterance` (user text), not LLM arguments, for override consent:** Checking `has_explicit_duplicate_override(raw_utterance)` guarantees the LLM cannot self-approve a duplicate card in the same turn.
