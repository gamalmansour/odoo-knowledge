# Odoo 19 `formatted_read_group` Missing `order` Alphabetical Truncation & Under-Counted Grand Total Pitfall

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 19                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-12                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `formatted_read_group`, `odoo19`, `read_group`, `aggregation`, `grand-total`, `limit`, `order`, `jsonrpc`

---

## Problem

When calling Odoo 19's `formatted_read_group(domain, groupby=[...], aggregates=[...], limit=N)` for top-N rankings (e.g., top 10 vendors, top 5 unpaid AR customers, or top expense accounts) and computing a grand total by summing the returned rows:

1. **Wrong Top-N Ranking:** Omitting `order` causes Odoo 19 to order grouped buckets alphabetically by the `groupby` field (e.g., `partner_id` A–Z) instead of by the aggregated metric. With `limit=15`, the true highest-value vendors/customers starting with later letters (e.g. `Tesla`, `Vodafone`) are silently dropped before reaching the client.
2. **Silently Under-Counted Grand Totals:** Summing `row["<field>:sum"]` and `row["__count"]` across the truncated `limit=N` rows produces a partial sum of only those `N` groups instead of the true company-wide total (e.g., reporting ~40% of real monthly vendor bills or AR residual).

## Root Cause

Unlike legacy `read_group(..., orderby="amount_total desc")`, Odoo 19's `formatted_read_group` uses the `order` parameter with explicit aggregate syntax (`"<field>:sum desc"` or `"__count desc"`), and applies `LIMIT` in SQL over the grouped rows. It does **not** return a separate grand-total row when `groupby` is non-empty and truncated by `limit`.

## Solution ✅

1. Always pass `order=f"{sum_field}:sum desc"` (or `"__count desc"` when counting only) whenever `groupby` is non-empty, with a retry without `order` if the target field is non-sortable.
2. Whenever `groupby` is non-empty and `len(rows) >= limit` (indicating SQL truncation), run a fast second **ungrouped** call (`groupby=[]`) on the exact same `domain` to fetch the true `total_count` and `total_sum`.

```python
v19_kwargs = {
    "groupby": groupby_list,
    "aggregates": ["__count"] + ([f"{sum_field}:sum"] if sum_field else []),
    "limit": limit,
    "context": ctx,
}
if groupby_list:
    v19_kwargs["order"] = f"{sum_field}:sum desc" if sum_field else "__count desc"

try:
    rows = execute_kw(model, "formatted_read_group", [domain], v19_kwargs)
except Exception:
    # Retry without order for non-sortable fields
    v19_kwargs.pop("order", None)
    rows = execute_kw(model, "formatted_read_group", [domain], v19_kwargs)

# If grouped results hit `limit`, fetch exact ungrouped grand total
if groupby_list and limit and len(rows) >= limit:
    gt_rows = execute_kw(
        model,
        "formatted_read_group",
        [domain],
        {"groupby": [], "aggregates": v19_kwargs["aggregates"], "context": ctx},
    )
    # Use gt_rows[0]["__count"] and gt_rows[0][f"{sum_field}:sum"] as true grand totals
```

## ⚠️ Pitfalls

- **Credit-balance sign inversion (`account.move.line` income accounts):** Income accounts in Odoo carry negative `balance` (`debit - credit < 0`). Ordering by `balance:sum desc` puts the *smallest* revenue accounts first; either order by `balance:sum asc` or use a larger `limit` (e.g., `50`), negate each bucket's balance to positive revenue, and sort descending in Python.
- **Same truncation bug on Odoo 15–18 `read_group`:** Apply the exact same `len(rows) >= limit` ungrouped `read_group(domain, [f"{sum_field}:sum"], [], lazy=False)` grand-total safeguard for v15–v18.
- **Do not treat `[]` as unsupported API:** Keep an explicit `used_v19_api = True` flag so zero-match queries do not fall back to deprecated `read_group`.

## Verification

```bash
cd "/Users/gamal/odoo/the_secret_voice_erp/odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_version_adapter.py tests/test_deep_tools.py -v
```

## References

- Related file: `backend/odoo-zero-install-multi-version-jsonrpc-adapter-v15-v19.md`
