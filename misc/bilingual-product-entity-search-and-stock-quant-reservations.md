# Bilingual Product Entity Search, Arabic Orthographic ILIKE & `stock.quant` Reservation Visibility

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19 (verified on 19.0+e)    |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `product.product`, `stock.quant`, `reserved_quantity`, `available_quantity`, `arabic`, `ilike`, `hamza`, `entity-resolution`, `bilingual`, `ai-agent`

---

## Problem

On real enterprise Odoo catalogs where product names mix English and Arabic (e.g. `[EW-CABLE-041] Earth Cable 1*35 mm - Elsewedy سلك ارث 35 مم`), asking in Arabic for a specific product's stock (`"عندنا كام متر من كابل إرث 35 مم السويدي في المخازن؟"`) caused the assistant to report *"not found"* and list unrelated smaller sizes (`6, 10, 16 mm`), and even when found, risked omitting that all stock was reserved (`available_quantity = 0`):

1. **PostgreSQL `ILIKE` Arabic Orthography Sensitivity:** `إرث` (with hamza `\u0625`) never matches `ارث` (bare alef `\u0627`) in PostgreSQL `ILIKE`, and `شركة` (`ة`) never matches `شركه` (`ه`).
2. **Head-Noun Saturation Under SQL `LIMIT`:** Searching the first distinctive token (`كابل` or `سلك`) with `limit=15/25` returns 25 other wires (`6, 10, 16 mm`) and short-circuits before checking numeric specs (`35`) or cross-script stems (`earth`, `elsewedy`).
3. **Literal Scorer Dropping Mixed-Script Records:** Even when Odoo returns `[EW-CABLE-041] Earth Cable 1*35 mm - Elsewedy سلك ارث 35 مم`, pure `SequenceMatcher` + literal token overlap scores `< 0.55` due to the `[SKU]` prefix and English/Arabic mix, discarding the exact winning record.
4. **Python `0.0 in (False, None, "")` Truthiness Bug on `stock.quant`:** Filtering out empty Odoo fields with `if v not in (False, None, "")` silently deletes `available_quantity: 0.0` and `reserved_quantity: 0.0` because `0 == False` in Python!

## Root Cause

- PostgreSQL `ILIKE` compares Unicode codepoints literally without Arabic orthographic normalization.
- Generic head nouns (`كابل`, `سلك`, `cable`, `pipe`) have low selectivity compared to numeric specs (`35`, `63A`, `110`) and proper brands.
- `stock.quant.available_quantity` is a non-stored computed field (cannot be passed to `read_group`/`formatted_read_group`), while `reserved_quantity` is stored (`store=True`) across Odoo v15–v19.
- In Python, `bool` subclasses `int`, so `0 in (False, None, "")` and `0.0 in (False, None, "")` evaluate to `True`.

## Solution ✅

1. **Orthographic SQL Expansion (`arabic_orthographic_variants` + `expand_domain_arabic_orthography`):**
   - Expand Arabic `ilike` tokens/phrases into single-RPC Odoo `OR` blocks covering raw, bare-alef (`أإآٱ -> ا`), `ة <-> ه`, `ى -> ي`, and `الـ`-stripped variants.
2. **Numeric-Anchored Multi-Stage Entity Retrieval (`entity_resolver.py`):**
   - Before falling back to generic head nouns, anchor SQL queries on exact numeric spec tokens (`35`, `6`, `63`) combined with `OR` of orthographic Arabic variants + Latin stems (`limit=25`).
   - Apply a **quality gate** (`_has_strong_match`) so noisy single-token results (`limit=25` of unrelated sizes) never halt candidate gathering prematurely.
3. **Exact Numeric Specification Guard + Cross-Script Scoring (`entity_matching.py`):**
   - Strip leading `[SKU]` brackets before extracting candidate body numbers so zero-padded codes like `[EW-CABLE-006]` never falsely match `6 mm`.
   - Preserve 1-digit numbers (`6`, `4`, `2`) and match numeric tokens strictly by exact set membership — NEVER via fuzzy `SequenceMatcher` (`35` != `003`, `6` != `16`).
   - Apply a strict numeric mismatch penalty (`<= 0.45`) when a queried size/rating is missing so non-existent sizes (`70 mm`) return `not_found` instead of hallucinating another size.
   - Exclude legal/generic boilerplate tokens (`شركة`, `كابل`, `سلك`, `مصر`) from triggering `strong_brand_hit` boosts.
4. **Full `stock.quant` Reservation Split & Safe Zero-Preserving Dict Comp:**
   - Use `not (v is False or v is None or v == "")` (NEVER `v not in (False, None, "")`) so `0` and `0.0` values like `available_quantity=0.0` are preserved.
   - Auto-include `reserved_quantity` and `available_quantity` in `query_odoo_records` on `stock.quant`.
   - In `aggregate_odoo` on `stock.quant` with a `product_id` filter, aggregate stored `reserved_quantity` (total and per `location_id`) and compute `available_quantity = quantity - reserved_quantity` in Python.

## ⚠️ Pitfalls

- **NEVER use `v not in (False, None, "")` on Odoo record dicts:** `0` and `0.0` equal `False` in Python and get silently deleted! Always check `v is not False and v is not None and v != ""`.
- **NEVER aggregate `available_quantity` via `read_group`/`formatted_read_group`:** It is non-stored computed on `stock.quant` and raises an Odoo RPC error. Aggregate stored `quantity` and `reserved_quantity`, then subtract in Python.
- **NEVER let boilerplate tokens (`شركة`, `مؤسسة`, `كابل`) set `strong_brand_hit=True`:** Otherwise a non-existent query like `"شركة المريخ الفضائية غير الموجودة"` will falsely match `"شركة النور للتجارة"`.

## Verification

```bash
PYTHONPATH="odoo stander v2" python3 -m unittest "odoo stander v2/tests/test_bilingual_entity_and_stock_reservations.py" -v
PYTHONPATH="odoo stander v2" python3 "odoo stander v2/tests/eval_golden_200.py"
```

## References

- Related file: `misc/multicurrency-signed-accounting-and-live-100q-erp-e2e.md`
