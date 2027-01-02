# `fields_get()` `aggregator` / `group_operator` Defaults Almost All Numeric Fields to `'sum'`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 15, 16, 17, 18, 19, 20                     |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2027-01-02                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `orm`, `fields_get`, `aggregator`, `group_operator`, `export`, `read_group`, `totals`

---

## Problem

When building generic Excel/PDF exporters, BI connectors, or AI reporting tools over Odoo's `fields_get()` metadata, relying solely on `aggregator == 'sum'` (Odoo 18+) or `group_operator == 'sum'` (Odoo 15–17) to decide whether a numeric column should have a grand-total row produces nonsensical sums on unit-rate and attribute fields:

```text
Product Catalog Export:
  lst_price (Sales Price):       Total = 48,750.00   <-- meaningless sum of unit list prices!
  standard_price (Cost):         Total = 31,200.00   <-- meaningless sum of unit costs!
  sale_delay (Lead Time days):   Total = 142         <-- meaningless sum of lead days!
  odometer / seats / horsepower: Total = 189,400     <-- meaningless sum of vehicle attributes!
```

Conversely, applying a naive substring blocklist (`"price"`, `"unit"`, `"rate"`) accidentally suppresses legitimate additive compound columns such as `price_subtotal`, `price_total`, `price_tax`, `unit_amount` (analytic/timesheet hours), and `prorated_revenue`.

## Root Cause

In Odoo's ORM (`odoo/fields.py`), `fields.Integer`, `fields.Float`, and `fields.Monetary` set `group_operator = 'sum'` (renamed to `aggregator = 'sum'` in Odoo 18.0) by default unless the model developer explicitly passes `aggregator=None` / `group_operator=None` (or `'avg'`/`'min'`/`'max'`). Most core and custom models omit explicit `aggregator=False` on unit-price, rate, delay, and physical-attribute fields.

## Solution ✅

Combine Odoo metadata with a **compound-safe positive allowlist evaluated BEFORE a token-bounded non-additive blocklist**:

```python
# Step 1: Request BOTH version attributes in fields_get()
meta = client.execute_kw(
    model,
    "fields_get",
    [],
    {"attributes": ["string", "type", "aggregator", "group_operator", "store"]},
)

# Step 2: Three-stage additivity policy
ADDITIVE_EXACT = {
    "price_subtotal", "price_total", "price_tax", "unit_amount",
    "worked_hours", "effective_hours", "planned_hours", "remaining_hours",
    "number_of_days", "duration", "overtime", "expected_revenue",
    "planned_amount", "practical_amount", "value", "remaining_value", "margin",
}
NON_ADDITIVE_TOKENS = {
    "lst_price", "list_price", "price_unit", "unit_price", "purchase_price",
    "unit_cost", "standard_price", "price", "cost", "rate", "delay", "age",
    "odometer", "seats", "horsepower", "percentage", "percent", "ratio",
}

def is_summable_numeric_field(field_name: str, field_meta: dict) -> bool:
    # 1) Respect explicit non-sum metadata from Odoo (False / None / 'avg' / 'min' / 'max')
    for attr in ("aggregator", "group_operator"):
        if attr in field_meta:
            op = field_meta[attr]
            if op is False or (isinstance(op, str) and op.lower() != "sum"):
                return False

    # 2) Positive allowlist of compound totals FIRST (saves price_subtotal, unit_amount, etc.)
    low = field_name.lower()
    if low in ADDITIVE_EXACT:
        return True

    # 3) Token-bounded non-additive rejection (split on '_' so 'prorated_revenue' != 'rate')
    tokens = set(low.split("_"))
    if low in NON_ADDITIVE_TOKENS or bool(tokens & {"price", "cost", "rate", "delay", "percentage", "percent", "ratio"}):
        return False

    return True
```

## ⚠️ Pitfalls

- **Substring traps:** Checking `"rate" in field_name` breaks `prorated_revenue`; always split field names on `_` into tokens.
- **Compound percentage fields:** `amount_percentage` starts with `amount_`, so check percentage/ratio exclusions before broad `amount*` wildcards.
- **Odoo 18+ rename:** `group_operator` was renamed to `aggregator` in Odoo 18.0 — request BOTH attributes in `fields_get()` so your code works seamlessly across Odoo 15–20.
- **Multi-company mixed currency:** Never sum monetary columns across multiple companies unless every row resolves to the same normalized currency code (`.upper()`); otherwise omit combined totals or split sheets per company/currency.

## Verification

```python
assert is_summable_numeric_field("price_subtotal", {"aggregator": "sum"}) is True
assert is_summable_numeric_field("unit_amount", {"aggregator": "sum"}) is True
assert is_summable_numeric_field("prorated_revenue", {"aggregator": "sum"}) is True
assert is_summable_numeric_field("lst_price", {"aggregator": "sum"}) is False
assert is_summable_numeric_field("amount_percentage", {"aggregator": "sum"}) is False
assert is_summable_numeric_field("price_subtotal", {"aggregator": "avg"}) is False
```

## References

- Odoo 18+ `odoo/fields.py` (`_Field.aggregator` replacing `group_operator`)
- Implemented & verified in Secret Voice ERP v2 `secret_voice/core/media/export_totals_policy.py`
