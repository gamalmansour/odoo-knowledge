# Layer-1 `product_lookup` Regex Hijacks Arabic Compound Document Nouns (`عرض سعر مفتوح` → Product Search)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `layer1`, `routing`, `arabic-nlp`, `regex`, `quotation`, `sale.order`, `product_lookup`, `state-filter`

---

## Problem

When a user asks in Arabic:
```
عندنا كام عرض سعر مفتوح؟
```
Layer-1 `LocalERPEngine` hijacks the query into `product_lookup` and returns a product whose name happens to contain `"مفتوح"` (e.g., `كوع 32مم مفتوح — الرصيد 0، السعر 0`) instead of querying open `sale.order` quotations (`state in ['draft', 'sent']`).

## Root Cause

1. **Compound-noun regex collision:** `_PRODUCT_ENTITY_RE` matched bare `سعر\s+(.+)` inside the compound document noun `عرض سعر مفتوح`, capturing the state adjective `"مفتوح"` as a product search term.
2. **Route priority inversion:** `product_lookup` was registered BEFORE document routes (`orders`, `invoice_status`, `recent_invoices`, `purchases_summary`, `sales_summary`) in `ARABIC_ERP_ROUTES`.
3. **Missing state-adjective target filter:** `_route_product_lookup` only excluded 6 generic words (`المخازن`, `العميل`, ...) and allowed pure state adjectives (`مفتوح`, `مسودة`, `مؤكد`, `ملغي`, `مرسل`) as product names.

## Solution ✅

1. **Negative lookbehind + word boundaries on `_PRODUCT_ENTITY_RE`:** Prevent bare `سعر` from matching after `عرض `, `عروض `, `قائمه `, `قائمة `.
2. **Word-boundary `_DOCUMENT_NOUN_RE` guard & `_NON_PRODUCT_TARGET_TOKENS` filter in `_route_product_lookup`:** Never treat an utterance containing ERP document nouns (`عرض سعر`, `طلب عرض`, `امر شراء`, `امر بيع`, `فاتوره`, `اذن`, `قيد`, `فرصه`, ...) as a product search unless the user explicitly says `صنف`/`منتج`, and reject targets consisting solely of state adjectives (`مفتوح`, `مسوده`, `موكد`, `مرسل`, `draft`, `sent`, `open`, ...).
3. **Route priority:** Place `product_lookup` AFTER all ERP document routes (`orders`, `invoices`, `sales`, `purchases`) in `ARABIC_ERP_ROUTES`.
4. **State-adjective domain extraction (`_extract_order_state_filter`):** Convert explicit state adjectives (`مسودة` → `draft`, `مرسل`/`مبعوت` → `sent`, `مؤكد` → `sale`/`purchase` + `done`, `مفتوح` → `draft`/`sent`) into real Odoo domains on `sale.order` and `purchase.order`.

## ⚠️ Pitfalls

- **Never use raw substring `in` for short 3-letter Arabic document nouns (`عقد`, `قيد`, `سند`, `اذن`):** Always wrap them in word boundaries `(?:^|\s)...(?:\s|$)` so they never false-match inside longer product names.
- **Test with a real decoy product containing the state word** (e.g. `كوع 32مم مفتوح`): unit tests without a matching decoy product silently fall through `_handle_product_lookup -> None` and hide the hijacking bug!

## Verification

```bash
PYTHONPATH="odoo stander v2" python3 -m unittest \
  "odoo stander v2/tests/test_hardening_batch1_3.py"
```

Live verification on Solargy Odoo 19: `عندنا كام عرض سعر مفتوح؟` returns `orders_count_summary` on `sale.order` (`973` open quotations, `مسودة / عرض سعر: 973`).

## References

- Implementation: `odoo stander v2/secret_voice/core/agent/local_handlers/patterns.py`, `registry.py`, `ops_handlers.py`
