# Purchase Order Placeholder `price_unit=0.0` Suppresses `product.supplierinfo` & Odoo 19 `default_get` Omits `currency_id`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `purchase.order`, `product.supplierinfo`, `price_unit`, `currency_id`, `default_get`, `odoo19`, `commercial-preview`, `llm-writes`

---

## Problem

When an AI agent / external RPC client creates a `purchase.order` (or `sale.order` / `account.move`) via JSON-RPC / XML-RPC and the user did **not** specify a unit price:

1. The LLM often emits a placeholder `"price_unit": 0.0` inside `order_line: [[0, 0, {"product_id": 3211, "product_qty": 5.0, "price_unit": 0.0}]]`.
2. Commercial confirmation previews render `0.00` for unit price, subtotal, tax, and total (with a zero-price warning), **and** if approved, Odoo persists `price_unit = 0.0` instead of computing the vendor pricelist price (`product.supplierinfo`).
3. On **Odoo 19 Enterprise**, calling `purchase.order.default_get(["currency_id", "picking_type_id", "date_order"])` returns `{"picking_type_id": ..., "date_order": ..., "company_id": ...}` **without `currency_id`** because `currency_id` is a precomputed stored field derived from `partner_id` / `company_id`. Any preview relying solely on `default_get("currency_id")` renders amounts with **no currency code**.

## Root Cause

1. **Explicit `price_unit: 0.0` overrides Odoo `_compute_price_unit_and_date_planned_and_name()`:** In Odoo v15–v19, `purchase.order.line` only auto-populates `price_unit` from `product.supplierinfo` (via `_select_seller()`) when `price_unit` is **omitted** from the `create()` command dict. Passing `0.0` tells Odoo the caller explicitly wants a zero price.
2. **Odoo 19 `default_get` omits computed `currency_id`:** `purchase.order.currency_id` is computed from `partner_id.property_purchase_currency_id` / `company_id.currency_id`, so `default_get` does not populate it prior to record creation.
3. **Child contacts & tiered `product.supplierinfo`:** Vendor pricelists may be attached to `partner.commercial_partner_id`, bounded by `date_start`/`date_end`, specific to a variant (`product_id`), or tiered by `min_qty`.

## Solution ✅

### 1. Strip Unrequested Placeholder `price_unit <= 0` on New Lines (`[0, 0, {...}]`)

Before persisting or previewing a proposed `create` or `update` on `purchase.order`, `sale.order`, or `account.move`, remove `price_unit` from `[0, 0, {...}]` line dicts when `price_unit <= 0` **unless** the user's raw utterance explicitly requests a free/zero-price line (`مجاني`, `بسعر 0`, `free`, `gratis`, `zero price`, etc.). Never strip `[1, line_id, {"price_unit": 0}]` explicit edits on existing lines.

```python
if isinstance(cmd, (list, tuple)) and len(cmd) == 3 and cmd[0] == 0 and isinstance(cmd[2], dict):
    d = cmd[2]
    if "price_unit" in d and d.get("product_id"):
        if d["price_unit"] in (None, "", False) or float(d["price_unit"]) <= 0.0:
            d.pop("price_unit", None)
```

### 2. Match Odoo `_select_seller()` Semantics & Multi-Tier Currency Fallback in Previews

1. Query `res.partner` for `["id", "commercial_partner_id", "property_purchase_currency_id"]` and search `product.supplierinfo` with `["partner_id", "in", [partner_id, commercial_partner_id]]` ordered by `sequence asc, id desc`.
2. Filter active rows by `date_start <= today <= date_end`, then per line prefer exact variant (`product_id == pid`) over template-wide rows (`product_id == False`) where `min_qty <= qty`.
3. Resolve currency with a resilient fallback chain:
   `vals.currency_id` → `default_get.currency_id` → `supplierinfo.currency_id` → `partner.property_purchase_currency_id` → `account.move.company_currency_id`.

## ⚠️ Pitfalls

- **Never silently allow zero prices when NO pricelist exists:** If stripping placeholder `price_unit=0.0` still leaves `unit_p == 0.0` (neither `supplierinfo` nor `standard_price` / `list_price` is positive), keep the `0.00` safety warning active on the confirmation card.
- **Never ignore `min_qty` on `product.supplierinfo`:** A bulk tier (`min_qty=100, price=38.00`) placed at `sequence=1` above the base tier (`min_qty=1, price=44.44`) will misquote small orders unless `min_qty <= qty` is checked.
- **Never strip `price_unit=0` when the user intentionally asked for a free/sample item** (`مجاني` / `free` / `بسعر 0`) or when editing an existing line (`[1, id, {"price_unit": 0}]`).

## Verification

```bash
PYTHONPATH="odoo stander v2" python3 -m unittest \
  "odoo stander v2/tests/test_hardening_batch1_3.py"
```

Live zero-mutation verification on Odoo 19 (`purchase.order`, vendor Tesla Power id `137`, product `EW-CABLE-008` id `3211`, qty `5`, LLM payload containing `"price_unit": 0.0`):
- `price_unit` stripped from saved `vals`.
- Preview displays `5 m × 44.44 EGP (قائمة المورد) = 222.20 EGP`, Tax `31.11 EGP` (14%), Total `253.31 EGP`, with no `0.00` warning.

## References

- Related file: `misc/stock-picking-warehouse-uom-and-draft-validation-invariants.md`
- Implementation: `odoo stander v2/secret_voice/core/safety/write_invariants.py`, `card_renderer.py`, `action_plan.py`
