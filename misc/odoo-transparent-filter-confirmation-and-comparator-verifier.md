# Eliminating the "Black-Box Filter" Problem in ERP AI: Comparator Verifier, Option-2 Filter Confirmation Card & Deterministic Filter Receipts

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All (15, 16, 17, 18, 19, 20)               |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo-domain`, `filter-confirmation`, `comparator-inversion`, `voice-stt`, `polish-notation`, `amount-signed`, `secret-voice`

---

## Problem

When an ERP user sends a colloquial voice/text filter query (e.g. *"فلتر لي المنتجات اللي سعر البيع فوق 100 ريال وتكلفتها أقل من 90 ريال"*), standard LLM-to-Odoo agents build `domain_json` silently in the background and reply *"يوجد 70 منتج"*. This creates three silent failure modes:

1. **Operator inversion (`>` vs `<`) or dropped condition:** The LLM flips `>` into `<` or drops one of two numeric thresholds, and the user has zero visibility into what Odoo actually queried.
2. **Number anchoring & Voice STT mishearing:** Once a number (`70`) is displayed, busy managers anchor on it without checking footnotes — even if Whisper misheard `90` as `19` or `100` as `1000`.
3. **Missing proof columns:** Sample rows returned by `search_read` may omit the filtered columns (`list_price`, `standard_price`), preventing quick visual verification.

## Root Cause

- Read queries executed invisibly without deterministic verification of user-stated comparator polarities against the generated Odoo domain.
- No pre-execution Filter Confirmation Card existed for explicit/numeric read filters, and final replies trusted the LLM to summarize its own filter instead of deterministically translating the executed `applied_domain` in Python.

## Solution ✅

Implement a 3-layer **Transparent Filter Architecture** (`domain_filter_verifier.py` + `filter_confirm_card.py`):

1. **Pre-Execution Comparator Polarity & Missing-Threshold Verifier (`verify_domain_matches_utterance_filters`):**
   - Extracts explicit `(polarity, number)` thresholds & ranges across 6 languages (supporting Arabic-Indic digits `٠-٩` and scale words `ألف`/`آلاف`/`k` = `×1,000`, `مليون`/`million` = `×1,000,000`), while excluding percentages (`%`/`٪`), time durations (`آخر 30 يوم`), and negated phrases (`ما عدا اللي فوق 100`).
   - Normalizes negative-signed Odoo vendor bill fields (`amount_total_signed < -100000` ≡ `amount_total > 100000`) before comparison.
   - Immediately rejects flipped operators (`>` vs `<`) or dropped numeric thresholds with an actionable tool error so the LLM self-corrects before showing any card or answer.

2. **Option-2 Interactive Filter Confirmation Card with `$0.00` Direct Execution (`filter_confirm_card.py`):**
   - On pure read queries with ANY explicit numeric comparison threshold, explicit `"فلتر / filter"` verb, or compound multi-condition / `OR` filter (while keeping simple daily KPIs, single-ID lookups, zero-stock checks, exports, and write turns frictionless):
   - Pauses BEFORE showing counts, resolves `many2one` IDs to display names, stores the normalized domain in `session_scratchpads["pending_filter_confirm"]`, and shows a localized bulleted **🔎 تأكيد الفلتر قبل عرض النتيجة** card with 2 Meta-WhatsApp-compliant (`<= 20` char) buttons (`flt:ok:<id>` / `flt:no:<id>`).
   - Tapping `✅ تأكيد الفلتر` executes the exact confirmed domain directly in Python at **`$0.00` LLM tokens (~150ms)**, auto-projecting the filtered columns (`ensure_filter_fields_in_query`) and saving `last_query` for seamless follow-up actions.

3. **Deterministic Python Applied-Filter Receipt (`format_domain_human_receipt` + `formatter.py`):**
   - Translates the ACTUAL executed `applied_domain` (including Odoo Polish prefix notation `|` / `&` / `!` and flipping negative `*_signed` bill leaves back to positive human-readable `أكبر من 100,000`) using live `fields_get` labels and selection labels, appending `🔎 الفلتر المُطبّق فعلياً: ...` at the end of every filtered read reply.

## ⚠️ Pitfalls

- **Odoo Negative `*_signed` Vendor Bills (`account.move`):** `_normalize_account_move_amount_domain` rewrites vendor bill `['amount_total', '>', 100000]` to `['amount_total_signed', '<', -100000]`. Both the polarity verifier AND human receipt formatter MUST invert `< -X` back to `> +X` for `*_signed` fields, otherwise vendor bill filters falsely trigger inversion errors or render ugly `"أقل من -100000"` text!
- **Arabic Scale Multipliers (`100 ألف` / `2 مليون`):** Always parse trailing `ألف`/`آلاف`/`k`/`مليون` multipliers on numeric regex extractions, otherwise `"فوق 100 ألف"` compares `100` against `100000`.
- **Negation with Relative Pronouns (`ما عدا اللي فوق 100`):** Include optional relative pronouns (`اللي`, `التي`, `those`, `that`) between negation cues and comparator cues so negated phrases are never misclassified as positive thresholds.
- **Meta WhatsApp 20-Char Reply Button Limit:** Keep all `flt:ok` / `flt:no` button labels `<= 20` characters across all 6 languages (`ar`, `en`, `es`, `fr`, `de`, `it`).
- **`aggregate_odoo` `sum_field="count"` & Unique-Key `— 1` Trap:** When `aggregate_odoo` only counts records, it sets `sum_field="count"` and `total_sum=0.0`. Confirmation result formatters MUST exclude `sum_field.lower() == "count"` (otherwise they leak `• إجمالي count: 0.0`), and when all top groups have `count <= 1` on a count query, display clean sample names with a scope disclosure instead of noisy `— 1` suffixes.
- **Arabic Chat on `en_US` Odoo Databases (`Sales Price` Leak):** Never prioritize raw `fields_get["string"]` before `get_field_label(fld, lang=loc, odoo_meta_label=...)`. On `en_US` databases, `fields_get` returns English labels (`Sales Price`), leaking English into Arabic cards & receipts; always route through `get_field_label(..., odoo_meta_label=...)` and keep core business fields (`list_price`, `standard_price`, `qty_available`, `amount_residual`, etc.) synchronized across all 6 locale JSON packs.
- **Grouped Excel Subtotals (`=SUBTOTAL(9, ...)`) & Paginated Export:** When exporting filtered Odoo lists to `.xlsx` with `group_by`, NEVER use plain `=SUM(...)` for the Grand Total over rows containing inline group subtotals (it double-counts every record). Use `=SUBTOTAL(9, ...)` for both per-group subtotals and the Grand Total (natively ignores nested `SUBTOTAL` rows in Excel and LibreOffice), paginate `search_read` in 500-row chunks up to 5,000 rows, and embed the deterministic `🔎 الفلتر المُطبّق فعلياً` receipt inside both the workbook subtitle and chat reply.
- **Skip Auto-TTS on Visual Filter Confirmation Cards (`flt:`):** Filter Confirmation Cards have `flt:ok:`/`flt:no:` buttons (no `plan_id`) and are meant for rapid visual scanning; exclude them from automatic TTS unless the user explicitly requested voice on that turn, avoiding ~6s of wasted TTS latency.
- **Unmistakable `«...»` Delimiters on `ilike` Literals & User-Correction Smart Escalation:** Always wrap `ilike`/`like` filter values in `«...»` (`اسم المنتج يحتوي على «["»`) and resolve model-specific `name` labels (`product.product` -> `اسم المنتج`, not generic `الوصف / البيان`) so a stray character like `["` (instead of `[`) glares visually on mobile cards. Escalate explicit user-correction turns (`فهمتني غلط` / `مش قصدي` / `you misunderstood` / `I meant`) to Smart Model so lightweight models don't mash punctuation symbols together, and suppress exploratory `query_odoo_records` truncation footers when the final answer comes from a non-truncated `aggregate_odoo` count.
- **No Duplicate Receipt After Card Confirmation & Hide Constant Boolean Flags (`TSK-367`):** When the user just confirmed a Filter Confirmation Card (`flt:ok:`), omit the trailing `🔎 الفلتر المُطبّق فعلياً` line from the immediate callback result (keep the receipt ONLY on direct non-card replies and inside Excel reports), and exclude constant boolean filter flags (`sale_ok`, `purchase_ok`, `is_storable`, or any bool identical across all shown rows) from per-row extras so sample lists never repeat `— قابل للبيع: نعم` on every row.
- **Odoo `External ID` (`ir.model.data`) in Excel Exports & Interactive Import-vs-Report Choice (`TSK-368`):** `external_id` is NOT a regular `search_read` field in Odoo — never silently substitute integer DB `id` when a user asks for `External ID`. Support virtual `external_id`/`xml_id` via `model.get_external_id(ids)` (plus `model.export_data(ids, ["id"])` ONLY in `odoo_import` mode to generate persistent `__export__.*` IDs, with read-only `ir.model.data` fallback, parsing string JSON-RPC keys to `int`). When `external_id` or custom column specs are requested without explicit import/report intent, pause with a 2-button choice card (`exp:imp:` flat Odoo Import-Ready `.xlsx` with Row 1 headers and zero banners/`=SUM` rows vs `exp:rep:` styled executive report), display the exported column names in the reply, and skip automatic TTS on both `exp:` choice cards and `document_path` file exports (saving ~14s latency).

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests.test_filter_confirmation_and_verifier tests.test_report_exporter tests.test_i18n_multilang tests.test_architecture_hygiene -v
./scripts/release_gate.sh
```

## References

- Related entry: `misc/llm-multi-turn-bulk-update-amnesia-and-formula-engine.md`
- Secret Voice ERP v2 Task Log: `TSK-363`, `TSK-364`, `TSK-365`, `TSK-367`, `TSK-368`
