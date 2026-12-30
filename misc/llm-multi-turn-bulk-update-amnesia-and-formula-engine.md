# LLM Multi-Turn Bulk Update Amnesia, Arithmetic Drift & Safe Deterministic Formula Batch Engine

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All (15, 16, 17, 18, 19, 20)               |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `llm-memory`, `bulk-update`, `sliding-window`, `formula-engine`, `action-plan`, `numeric-grounding`, `layer1-routing`, `secret-voice`

---

## Problem

During a real 74-turn WhatsApp production session (`sarha-live-33284598`, `#463..#536`), a user asked the AI assistant to list products with zero cost (`standard_price = 0`) and set their cost to `65%` of their sale price (`"حط تكلفتهم ٦٥٪ من سعر البيع"`), then repeatedly pressed Confirm + replied `"اللي بعده"` (Next) across 31 products. Five compounding failure modes emerged:

1. **Layer-1 lookup hijack:** Deterministic `product_lookup` intercepted `"حط تكلفتهم ٦٥٪ من سعر البيع"` as a search for a product named `"سعر البيع"` because Arabic colloquial write verbs (`حط`, `خلي`) were missing from `LAYER1_MUTATION_RE` / `WRITE_REQUEST_CUES`.
2. **Numeric grounding false positive:** The grounding gate checked only the current user message and tool output, so user-supplied business ratios (`65%`) stated in a prior turn caused the reply to be replaced with a generic error.
3. **Sliding-window amnesia & arithmetic drift:** Repeated approval callbacks (`[ضغط زر الموافقة والتنفيذ — Plan: ...]`) and `"اللي بعده"` turns evicted the user's original rule (`65% of list_price, only if standard_price == 0`) from both the active history window and the rolling summary. Combined with `"اللي بعده"` routing down to `flash-lite`, the LLM hallucinated completely different formulas (`÷ 1.15 = 86.96%`, then `× 0.5 ÷ 1.15 = 43.48%`) and overwrote 16 products that already had valid non-zero costs.
4. **Noisy floating-point writes:** Unrounded division/multiplication floats like `75.15652173913044` were written directly to Odoo `standard_price`.
5. **No controlled batch `update`:** Without `res_ids=[2..20]` support on `action="update"`, the user was forced into 31 sequential single-record confirmation loops, burning ~1M gross tokens and 23 minutes.

## Root Cause

- **Ephemeral conversational window:** Storing button callback boilerplate inside the same short sliding window as original user constraints causes task goals to be evicted after ~6–10 confirmations.
- **LLM-computed arithmetic on ERP mutations:** Relying on the LLM to compute percentages/ratios across repeated turns introduces drift, floating-point noise, and loss of preconditions (`only_if_zero`).
- **Missing write-verb guard on fast-path regex handlers:** Fast-path Layer-1 handlers that look for nouns like `"سعر البيع"` will trigger on write commands if colloquial assignment verbs (`حط`, `خلي`, `set`) and `%`/`٪` aren't explicitly guarded.

## Solution ✅

Implement five general, engine-wide capabilities (zero single-question regex patches):

1. **Layer-1 Write-Assignment Guard & Iterative Smart Escalation (`routing_gates.py`, `local_handlers/registry.py`, `local_handlers/patterns.py`):**
   - Add multilingual write-assignment cues (`حط`, `خلي`, `ضع`, `set`, `establece*`, `définir`, `setz*`, `impost*`) to `WRITE_REQUEST_CUES` and `LAYER1_MUTATION_RE`.
   - Bail out of `_route_product_lookup` whenever `%`/`٪` or `match_layer1_mutation_cue()` matches, and exclude generic price/cost tokens (`البيع`, `التكلفة`, `السعر`) from lookup targets.
   - Escalate iterative continuations (`اللي بعده`, `الصنف اللي بعده`, `next`, `siguiente`, `suivant`) to the Smart Model whenever recent turns performed a write/update.

2. **Multi-Turn User-Authored Numeric Grounding (`numeric_grounding_gate.py`, `step_executor.py`):**
   - Extract numbers from up to the last 4 **user-authored** turns only (`extract_recent_user_text`, excluding `_system_nudge` and bracketed button callbacks `[...]`) and treat them as grounded alongside tool-returned numbers.

3. **Pinned Active Task Goal & Boilerplate-Free Rolling Summary (`task_goal_pinning.py`, `memory.py`, `memory_bank.py`):**
   - Persist `active_task_goal` (original directive + up to 4 constraint refinements, 45-min TTL) in `session_scratchpads` and inject it at the top of the per-turn scratchpad hint so 30+ confirmation callbacks never erase the user's formula or preconditions.
   - Filter repetitive callback/approval boilerplate out of `fold_evicted_turns_into_rolling_summary()`.

4. **Controlled Batch `update` with Deterministic Python Formula Engine (`batch_update.py`, `action_plan.py`, `plan_executor.py`, `batch_cursor.py`):**
   - Allow `propose_odoo_write(action="update", res_ids=[2..20], formula_json={...})` while keeping `action="create"` strictly single-record.
   - Evaluate formulas strictly in Python (zero `eval()`): `multiply`, `add_percent`, `add`, `copy`, with `round_digits` (default `2`), `only_if_zero` (default `False`), and `require_source_positive` (default `True`).
   - Persist per-record `before_vals_by_id`, live `write_date` snapshots, and localized `field_labels` from `fields_get` (`string`/`label`) into the HMAC-signed ActionPlan; re-verify `write_date` staleness and `only_if_zero` live at execution time; auto-attach the 1-tap `bt:next` (`▶️ الدفعة التالية`) resumable cursor for >15–20 records at `$0.00` LLM tokens.

5. **Monetary Float Rounding & Non-Zero Overwrite Warning (`batch_update.py`, `action_plan.py`, `plan_stage_finalize.py`):**
   - Round noisy floats (`> 4` decimals) on price/cost fields (`standard_price`, `list_price`, `price_unit`, `lst_price`, etc.) to `2` decimals on single-record creates/updates.
   - Show an explicit warning on single-record confirmation cards if `before_vals["standard_price"] > 0` during a zero-cost task.

## ⚠️ Pitfalls

- **Never use `eval()` for formula evaluation:** Restrict `formula_json` to an explicit enum of pure arithmetic ops (`multiply`, `add_percent`, `add`, `copy`) with strict numeric bounds.
- **Never ground numbers from prior assistant messages or system nudges:** Multi-turn numeric grounding must read ONLY genuine user turns, otherwise LLM hallucinations from turn `N-1` become self-grounding on turn `N`.
- **`fields_get` vs `inspect_model` label keys:** Raw `fields_get` uses `"string"`, while compact `inspect_model` uses `"label"`. Always check `fm.get("string") or fm.get("label")` and persist localized `field_labels` in the signed plan so execution summaries never leak raw technical field names like `standard_price`.
- **Tool schema token budget:** Adding a new parameter like `formula_json` to a core tool increases the compact OpenAI tool schema size across every LLM turn and fine-tuning corpus row — keep parameter descriptions terse and verify corpus token caps (`<= 3800`).
- **Odoo 18+ `type='product'` removal (`is_storable=True`):** On Odoo 18/19/20, `product.product` and `product.template` removed `type='product'` (and `detailed_type`), replacing it with `type='consu'` + `is_storable=True`. If an LLM filters `['type', '=', 'product']`, Odoo 18 returns `0` records, causing the LLM to drop the filter and loop 7–8× per turn skipping POS system items (Gift Card, Tips, Discount, Delivery) — burning ~60% of session tokens! Always normalize `['type', '=', 'product']` / `['detailed_type', '=', 'product']` → `['is_storable', '=', True]` on `odoo_major >= 18` inside the domain normalizer.
- **Contradictory empty claims vs `total_count > 0`:** Guard replies so an LLM that queried an out-of-range cursor (`id > max_id`) cannot claim "no more matching records" when another query in the same turn returned `total_count > 0`. Also exclude generic department/role account names (`Accounting`, `Sales`, `Admin`, `المحاسبة`) from friendly caller greetings and collapse stray `\n`/`\xa0` in Odoo display names before rendering confirmation cards.
- **Arabic 1st-Person/Plural Write Intents (`أعدل / أشيل / أحطه / نعمل`) & Deterministic `regex_move` Text Cleanup (`TSK-366`):** Arabic voice notes overwhelmingly express edits in 1st-person/plural form (`عايز أعدل`, `أشيل الكود`, `أحطه في الرفرنس`, `ممكن نعمل`) rather than 2nd-person imperatives (`عدل`, `حط`). Missing 1st-person forms from `WRITE_REQUEST_CUES` and `LAYER1_MUTATION_RE` causes write turns to stay on `flash-lite` AND get hijacked by read-only Filter Confirmation Cards! Always include 1st-person/plural forms in parity across both gates, deduplicate identical recently-confirmed filters in `last_query`, and use deterministic `formula_json={"op": "regex_move", "source_field": "name", "target_field": "default_code", "pattern": "^\\s*\\[([^\\]]+)\\]\\s*", "strip_from_source": true, "only_if_empty": true}` (with ReDoS check, non-empty stripped-source protection, and live `only_if_empty` execution guard in `batch_formulas.py`) for bulk text/code separation.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests.test_batch_update_and_memory_guard tests.test_filter_confirmation_and_verifier tests.test_batch_workflow tests.test_architecture_hygiene -v
./scripts/release_gate.sh
```

## References

- Related entry: `misc/safety-cage-duplicate-archive-and-analytical-ambiguity-guards.md`
- Secret Voice ERP v2 Task Log: `TSK-360`, `TSK-362`, `TSK-366`
