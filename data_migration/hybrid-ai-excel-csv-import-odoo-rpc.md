# Hybrid AI Schema Mapping + Deterministic Python Excel/CSV Import into Odoo (Zero-Install JSON-RPC)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | data_migration                             |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-21                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `excel_import`, `csv`, `openpyxl`, `batch_create`, `one2many`, `many2one`, `zip_bomb`, `secret_voice`

---

## Problem

> Letting an LLM ingest an entire Excel/CSV spreadsheet directly and generate per-row Odoo `create()` payloads causes severe token burn, numeric/date hallucination, prompt-injection exposure via untrusted cell contents, N+1 relation lookups, and silent partial duplicate imports. Furthermore, temporary files downloaded from Telegram/WhatsApp are deleted at the end of turn 1, breaking multi-turn workflows where the user uploads a sheet first and specifies the target Odoo model on turn 2.

## Root Cause

> Spreadsheets are structured tabular data, not unstructured prose. Passing full row tables through an LLM conflates **schema understanding** (mapping arbitrary multilingual column headers onto live Odoo `fields_get()` fields — which an LLM excels at from just headers + 5 sample rows) with **row-level data transformation & validation** (which must be 100% deterministic in Python).

## Solution ✅

Use a 4-stage **Hybrid Spreadsheet Import Pipeline**:

1. **Bounded Deterministic Parser (`openpyxl read_only=True, data_only=True` + `csv`):**
   - Enforce raw size cap (`<= 5 MiB`) and ZIP uncompressed size cap (`<= 25 MiB` via `ZipFile.infolist()`) before opening `.xlsx`.
   - Sniff magic bytes (`PK\x03\x04` for `.xlsx`, `D0 CF 11 E0` for legacy `.xls` rejected with actionable `.xlsx`/`.csv` guidance).
   - Detect header row within first 5 non-empty rows (skips banner titles), normalize integer-like floats (`101.0 -> 101`), decode UTF-8-BOM / UTF-8 / `cp1256` CSVs, and neutralize dangerous formula prefixes (`=cmd|...`) without breaking valid phone numbers (`+2010...`).
2. **Tenant & User-Scoped Staging (`staged_spreadsheets` with TTL):**
   - Store parsed sheets (up to 100 rows) scoped by `(tenant_id, channel, channel_user_id)` with automatic TTL expiry and max-per-user pruning.
   - Inject ONLY headers, sheet names, row counts, `upload_id`, and up to 5 sample rows wrapped in `<attachment_untrusted type="spreadsheet">` into the LLM context.
3. **Single-Pass AI Schema Mapping -> Deterministic Python Dry-Run (`propose_spreadsheet_import`):**
   - LLM inspects target model fields (`inspect_model_fields`) and submits `column_mapping_json` once.
   - Python coerces every cell (Arabic-Indic digits, currency suffixes, regional dates, multilingual booleans, localized selections), batch-resolves all `many2one` values in O(1) `search_read` per comodel, and scans both intra-sheet and live-Odoo duplicates in O(1) RPCs.
   - Supports BOTH `batch_create` (capped at 50 rows per confirmation card, isolated row-by-row execution with humanized partial-failure report) AND `document_with_lines` (turns rows into `(0, 0, {...})` One2many lines routed through standard `ActionPlanService.propose(action='create')`).
4. **Docker Packaging & Compact Tool Schema Hygiene:**
   - Include `"openpyxl>=3.1"` in BOTH `pyproject.toml` AND `Dockerfile` (explicit `pip install` lists).
   - Keep parameter descriptions in `TOOL_DECLARATIONS` under 140 chars and free of stray single apostrophes (`'` like `user's`) so compact OpenAI/Groq tool schema converters never trip balanced-quote truncation guards.

## ⚠️ Pitfalls

- **Docker vs `pyproject.toml` drift:** Adding `openpyxl` only to `pyproject.toml` leaves explicit `Dockerfile` `pip install` layers unable to read `.xlsx` in production.
- **Document OCR pre-flight collision:** Do NOT route `spreadsheet_path` into invoice/bill Vision OCR pre-flight gates (`preflight_document_bill`), or spreadsheets will be falsely rejected as missing-vendor scanned bills.
- **Captionless upload grounding nudge:** When a user uploads an Excel sheet with no caption and the bot summarizes its row/column count, exempt `type="spreadsheet"` turns from ungrounded-numeric-claim nudges so the bot asks for the target screen cleanly in 1 turn.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_spreadsheet_import.py -v
PYTHONPATH=. python3 -m unittest discover -s tests -p "test_*.py"
```

## References

- Related file: `data_migration/excel-import-header-mapping-and-many2one-resolution.md`
- Related file: `orm/hierarchical-data-import-dot-notation.md`
