# Odoo JSON-RPC `Invalid language code` on Uninstalled `res.lang` & Multi-Currency `*_signed` Aggregation

| Field         | Value |
|---------------|-------|
| Category      | backend |
| Odoo Versions | 15, 16, 17, 18, 19 |
| Severity      | 🔴 Critical |
| Last Verified | 2026-12-28 |
| Author        | ENG/Gamal Mansour |

**Tags:** `json-rpc`, `res.lang`, `i18n`, `multi-currency`, `amount_total_signed`, `amount_residual_signed`, `fields_get`

---

## Problem

When a multilingual external client (bot / SaaS gateway) connects to an Odoo database and passes the end-user's conversational language in `context={"lang": "es_ES"}` (or `fr_FR`, `de_DE`, `it_IT`) while that language pack is **not installed** in the target Odoo DB's `res.lang`, Odoo raises:

```
OdooRPCError: Invalid language code: es_ES
```

Additionally, two subtle multilingual/multi-currency bugs occur on international Odoo databases:
1. Summing raw `amount_total` or `amount_residual` on `account.move` (`out_invoice` / `in_invoice`) without filtering a single `currency_id` silently adds USD + EUR + EGP raw numbers together instead of reporting company-currency totals.
2. When an Odoo DB defaults to Arabic (`ar_001`) and `fields_get()` returns Arabic field labels (`الاسم`), rendering `odoo_meta_label` directly inside an English/Spanish/French confirmation card leaks Arabic labels into Latin-script UIs.

## Root Cause

- Odoo's `fields_get`, `search_read`, and `formatted_read_group` strictly validate `context["lang"]` against active rows in `res.lang`.
- `account.move.amount_total` and `amount_residual` are stored in the document's transaction currency, whereas `amount_total_signed` and `amount_residual_signed` are converted into the company's base currency (`company_currency_id`), with vendor bills (`in_invoice`) carrying negative signs.

## Solution ✅

1. **Auto-fallback & cache uninstalled `res.lang` codes in `OdooClient.execute_kw`:**
   - Maintain an in-memory `_invalid_langs: set[str]` cache per client/tenant.
   - If `execute_kw` / `execute_service_kw` receives `OdooRPCError` containing `"invalid language code"`, add `req_lang` to `_invalid_langs`, pop `"lang"` from `context` (letting Odoo fall back cleanly to the authenticated user's installed DB language), and retry ONCE transparently.
2. **Always aggregate AND filter `amount_total_signed` / `amount_untaxed_signed` / `amount_residual_signed` on multi-currency `account.move` summaries & queries:**
   - Use `abs(float(sum_val or 0.0))` for vendor bills (`in_invoice`) and `use_abs=True` when formatting top-vendor/partner breakdowns.
   - Normalize domain threshold filters (`>`, `>=`, `<`, `<=`) from `amount_total` / `amount_untaxed` / `amount_residual` to `*_signed` whenever no explicit `currency_id` or foreign-currency request is present; for `in_invoice` / `out_refund`, flip the operator and negate the threshold (`["amount_total", ">", 100000]` → `["amount_total_signed", "<", -100000]`) so foreign-currency vendor bills (e.g., 30,000 USD = 112,500 SAR) are not silently dropped!
3. **Guard confirmation-card field labels & summaries against script leakage:**
   - In `get_field_label(field_name, lang, odoo_meta_label)`, ignore Arabic `odoo_meta_label` when `lang != "ar"` and fall back to the localized catalog (`FIELD_LABELS[loc]` / `FIELD_LABELS["en"]`).
   - Discard any LLM-generated Arabic `summary_ar` when `lang != "ar"` and fall back to the deterministic localized summary template.

## ⚠️ Pitfalls

- Do NOT hardcode `lang="en_US"` on fallback if the target Odoo DB might only have French/Spanish installed — popping `"lang"` from `context` lets Odoo safely apply the user's own valid DB language.
- Remember `in_invoice` and `out_refund` `amount_total_signed` / `amount_untaxed_signed` / `amount_residual_signed` are negative in Odoo; forgetting `abs()` in totals OR forgetting to flip comparison operators (`>` → `< -N`, `>=` → `<= -N`) in domain filters will invert or miss AP/vendor bills in foreign currencies.
- Never apply European dot-thousands normalization (`4.587.233,37 -> 4,587,233.37`) blindly to `de`/`es`/`fr`/`it` replies — scope it strictly to `lang in ("ar", "en")`.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_multilingual_generalization.py -v
# Live 48-scenario EN/ES/FR E2E on Solargy Odoo 19 Enterprise: 48/48 (100.0%), 0 Arabic UI leaks
```

## References

- `odoo stander v2/secret_voice/core/odoo/client.py`
- `odoo stander v2/secret_voice/core/agent/deep_tools.py`
- `odoo stander v2/secret_voice/core/i18n.py`
- `odoo stander v2/tests/test_multilingual_generalization.py`
