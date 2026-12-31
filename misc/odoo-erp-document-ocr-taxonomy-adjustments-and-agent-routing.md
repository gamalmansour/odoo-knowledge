# ERP Document Vision OCR Taxonomy, Extra-Charge Math Reconciliation & Agent Model Routing

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19, 20                     |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-31                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `ocr`, `document-ai`, `account.move`, `account.payment`, `purchase.order`, `stock.picking`, `hr.expense`, `journal_id`, `tip`, `legibility`, `ai-agent`

---

## Problem

When an Odoo AI agent ingests real-world degraded scans, stamped commercial documents, or handwritten forms (invoices, credit notes, receipts, purchase orders, warehouse delivery notes, remittance advices, payment/receipt vouchers, expense reports), an invoice-only Vision OCR schema (`vendor_bill | customer_invoice | receipt | other`) causes 6 systemic production failures:

1. **Wrong Odoo Model Routing (GL Double-Counting):** Non-invoice documents (`remittance_advice`, `purchase_order`, `credit_note`, `expense_report`) fall into `other` and get forced into `account.move` (`in_invoice` Vendor Bill) instead of `account.payment`, `purchase.order`, `account.move` (`in_refund`), or `hr.expense`.
2. **False-Positive Math Discrepancy on Receipts with Tips / Service Charges:** Valid receipts with `tip` / `service_charge` / `shipping` / `discount` (e.g. `subtotal + tax + tip == total`) get hard-blocked by strict `subtotal + tax == total` arithmetic critics (60% false rejection on receipts in benchmark).
3. **Silent Hallucination on Illegible Scans:** Heavily blurred/noisy scans without a `legibility` / `low_confidence_fields` gate allow Vision LLMs to invent internally-consistent fake numbers that pass `subtotal + tax == total` math verification.
4. **`account.move` Journal / Move-Type Mismatch:** Pre-populated or LLM-supplied `journal_id` (e.g. `Customer Invoices` `type='sale'`) paired with `move_type='in_invoice'` triggers Odoo `UserError: Journal and move type are incompatible`.
5. **External Commercial Invoices Bypassing Vendor Preflight:** Vision OCR often labels commercial vendor invoices as `customer_invoice`, bypassing vendor-existence preflight when the issuer is not the tenant's own company.
6. **Phantom Approval Card Claims:** Text-only replies saying `"اضغط على موافقة أدناه"` / `"Click Approve below"` without an active `ActionPlan` confuse users when write validation fails.

## Root Cause

- Narrow 4-value `document_type` JSON schema paired with a hardcoded `account.move` turn-level prompt hint for all attachments.
- Missing header adjustment fields (`tip_amount`, `service_charge`, `shipping_amount`, `discount_amount`) in OCR JSON schema and math auditors.
- Missing scan-quality (`legibility: clear | marginal | illegible`) pre-gate before write planning.
- Journal hydration skipping `account.journal.type` verification whenever `journal_id` was already set.

## Solution ✅

1. **Centralize a 14-class ERP Document Taxonomy (`doc_taxonomy.py`):**
   - Enum: `vendor_bill`, `customer_invoice`, `credit_note`, `receipt`, `purchase_order`, `delivery_note`, `packing_list`, `remittance_advice`, `payment_voucher`, `receipt_voucher`, `expense_report`, `work_order`, `bank_details_form`, `other`.
   - Map each `document_type` dynamically to its exact Odoo target model in turn routing hints (`purchase.order`, `account.move` `in_refund`/`out_refund`, `account.payment` `outbound`/`inbound`, `stock.picking`, `hr.expense`).
   - Add `source_po_ref` alongside `invoice_ref` so Delivery Notes preserve both `DN-xxxx` and `PO-xxxx`, and instruct OCR to put Payee in `vendor_name`, Payer in `customer_name`, and Payment Reference (`EFT...`) in `invoice_ref` on Remittance Advices.
2. **Extra-Charge-Aware Arithmetic Reconciliation:**
   - Add optional `tip_amount`, `service_charge`, `shipping_amount`, `discount_amount` fields to OCR schema and compute `expected_total = subtotal + tax_amount + tip + service_charge + shipping - discount` (leaving strict checks untouched when adjustments are `0.0`).
3. **Degraded-Scan Legibility Pre-Gate:**
   - Add `legibility` (`clear | marginal | illegible`) + `low_confidence_fields` to OCR schema.
   - Hard-block in preflight when `legibility == "illegible"` on core fields (request clearer photo/PDF), and inject non-blocking field-review advisories when `legibility == "marginal"`.
4. **Always Validate `account.journal.type` vs `move_type`:**
   - Even when `journal_id` is already present in `vals`, verify `journal.type` matches `move_type` (`sale` for `out_invoice`/`out_refund`, `purchase` for `in_invoice`/`in_refund`) when `type` is returned, replacing/re-resolving on mismatch (and re-running after `document_bill_guard` flips `move_type`).
5. **External-Issuer Commercial Invoice Preflight:**
   - Treat `customer_invoice` uploads where `vendor_name != company_name` as incoming vendor-bill preflight candidates while never blocking self-issued outgoing invoices (`vendor_name == company_name`) or non-invoice ERP docs.
6. **Hardened Phantom Card Guard:**
   - Expand `_claims_fake_confirmation_card` cues (`اضغط علي موافقه`, `تاكيد ادناه`, `موافقه ادناه`, `click approve below`, `approve below`) and enforce a final deterministic replacement in `finalize_no_tool_reply` when `workflow_nudged` already fired without creating an `ActionPlan`.

## ⚠️ Pitfalls

- **Never pop `journal_id` if `account.journal.search_read` omits `type`:** Some mocks/restricted views omit `type`; only replace `journal_id` when `actual_t` is non-empty and explicitly incompatible with `move_type`.
- **Accept `legibility == "illegible"` in JSON cleaner even when fields are empty:** If Vision OCR honestly leaves `invoice_ref`/`total_amount` empty on an unreadable scan, rejecting the JSON as empty breaks the re-upload preflight prompt.
- **Keep new OCR fields optional in `responseSchema`:** Never add `tip_amount`, `source_po_ref`, or `legibility` to `required` so non-invoice docs and fallback models never fail schema validation.

## Verification

Verified on a live 50-document torture benchmark (`hyperbots-inc/synthetic-bad-scans`, `synthetic-stamped-documents`, `synthetic-handwritten-forms`) + 10 live `CoreOrchestrator` E2E runs + full v2 release gate:
- `doc_type` classification: **50/50 (100.0%)** across 11 ERP doc types.
- Vendor/Customer extraction: **50/50 (100%)** / **43/43 (100%)**, **0 swaps** (down from 1).
- Receipts with tips: **5/5 (100%)** verified (down from 60% false-positive blocks).
- Live E2E routing: Remittance Advice -> `account.payment` (`Bank`, `EUR`), Credit Note -> `account.move` (`in_refund`, `Vendor Bills`), Purchase Order -> `purchase.order`, severe blurry scan -> flagged `marginal` with zero phantom card claim.
- Release gate: **942/942** Tier-1 unit tests + architecture hygiene + **16/16 (100%)** Tier-2 E2E eval gate.

```bash
cd "odoo stander v2" && ./scripts/release_gate.sh
```

## References

- Related file: `misc/odoo19-round2-900q-live-e2e-write-and-analytics-patterns.md`
- Related file: `orm/multi-company-franchise-brokerage-commission-tripartite-invoicing.md`
