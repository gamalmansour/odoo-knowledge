# Multi-Currency `*_signed` Accounting, Layer-1 Scale Traps & 100-Question Live Ground-Truth ERP E2E

| Field | Value |
|---|---|
| **Category** | `misc` |
| **Odoo Versions** | 15, 16, 17, 18, 19 (verified live on 19.0+e) |
| **Severity** | 🔴 Critical |
| **Last Verified** | 2026-12-14 |
| **Author** | ENG/Gamal Mansour |
| **Tags** | `account.move`, `amount_total_signed`, `amount_residual_signed`, `project.task`, `stock.quant`, `e2e`, `multi-currency`, `ai-agent` |

---

## Problem / Symptom

Testing an ERP AI assistant exclusively on small synthetic databases (single year, single company, single currency, <12 partners) hides severe production accuracy failures that immediately appear on real multi-company, multi-currency, multi-year Odoo databases:

1. **Multi-Currency Silent Corruption (`account.move`):** Summing `amount_total` or `amount_residual` across invoices/bills without filtering a single `currency_id` adds raw USD + EUR + GBP + EGP figures together without FX conversion (e.g., losing 17M EGP on vendor bills and 4.3M EGP on AP payables).
2. **Inverted Sorting on Signed Vendor Bills (`in_invoice` / `out_refund`):** In Odoo, `amount_total_signed` and `amount_residual_signed` are stored as **negative** values for `in_invoice` and `out_refund`. Ordering by `amount_residual_signed:sum desc` puts the *smallest* vendor balances (`-50`) first and drops the *largest* (`-47,000,000`) outside top-N!
3. **Layer-1 Deterministic/Semantic Router Hijacks:** Coarse overview handlers (`partner_count`, `sales_orders_summary`, `purchase_orders_summary`, `sales_summary`, `crm_pipeline`) hijack filtered, year-specific (`2025`/`2026`), partner-specific (`مع Schneider Electric`), count-ranked (`من حيث عدد`), or status-filtered (`cancelled`, `to invoice`, `won`) queries in `0.5s` with wrong all-time numbers.
4. **Odoo 17–19 `project.task.state` Aliases:** LLMs guess `'in_progress'`, `'done'`, `'cancel'` instead of canonical Odoo 17+ keys `'01_in_progress'`, `'1_done'`, `'1_canceled'`, causing 0-count results or wrong `stage_id.name` fallbacks.
5. **Cardinality & Disambiguation Traps:** `stock.quant` has multiple rows per product across warehouse bins/lots (`total_records` != distinct products), and `resolve_entity` forced unnecessary disambiguation when an exact 100% name match (`Schneider Electric`) competed with longer child names (`Schneider Electric's Client`).

---

## Solution ✅

1. **Auto-Upgrade `account.move` Monetary Aggregations to Company-Currency `*_signed`:**
   - In `aggregate_odoo` and Layer-1 finance handlers, automatically map `amount_total` / `amount_residual` / `amount_untaxed` -> `*_signed` whenever `currency_id` is not explicitly filtered.
   - In `OdooVersionAdapter.aggregate_group()`, detect negative-signed move domains (`in_invoice`, `out_refund`) and order **`asc`** (so largest-magnitude negative totals rank first), then normalize display values with `abs()`.
2. **Strict Layer-1 Escalation Gates:**
   - Parse explicit 4-digit calendar years (`2010–2039`) in `extract_arabic_date_range()`.
   - Escalate to Layer 2 whenever queries contain explicit years (on non-date handlers), count/distinct rankings (`من حيث عدد`, `مختلف`), sub-status/billing filters (`ملغي`, `to invoice`, `تم الفوز`, `مراحل`), grouping (`حسب`, `وزع`), named entities (`مع <Entity>`), or follow-up anaphora (`فيهم`, `بيهم`).
   - Block `partner_count` whenever transaction nouns (`فواتير`, `أوامر`, `مبيعات`, `مشتريات`) appear.
3. **Odoo 17–19 Model Invariants & Enrichment:**
   - Normalize invalid `project.task.state` aliases (`in_progress` -> `01_in_progress`, `done` -> `1_done`, `cancel/canceled` -> `1_canceled`) on Odoo `major >= 17`.
   - Enrich ungrouped `stock.quant` with `distinct_products_count` and ungrouped `stock.picking` with `by_picking_type_code`.
   - Emit an explicit `warning` in `aggregate_odoo` whenever `raw_utterance` mentions a 4-digit year (`20xx`) absent from `domain`.
   - Auto-resolve `resolve_entity` when exactly ONE candidate matches the query verbatim.
   - Run a read-only 100-question Live Ground-Truth E2E suite (`tests/e2e_live_ground_truth.py`) computing exact truth live from Odoo RPC across all modules (lifted pass rate from **69% -> 96%**).

---

## ⚠️ Pitfalls

- **Arabic `"المرحلة"` (posted) vs `"مرحلة"` (stage):** Never match substring `"مرحله"` without word boundaries in escalation regexes, or `"فواتير البيع المرحلة"` (posted invoices) will falsely trigger the CRM stage gate.
- **Standalone `"منهم"`:** Phrases like `"أكبر 3 موردين اشترينا منهم الشهر اللي فات"` are standalone, NOT conversational follow-ups — keep `"فيهم"` in follow-up pronouns, not `"منهم"`.
- **Odoo 19 JSONB Translated Stage Names:** Searching `stage_id.name ilike 'تم حل'` or `'جديد'` can return 0 when base records store English keys (`Solved`, `New`); verify stage IDs or `fold=True` in ground-truth queries.
