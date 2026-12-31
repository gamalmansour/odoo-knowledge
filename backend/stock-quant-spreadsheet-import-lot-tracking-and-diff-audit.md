# Safe `stock.quant` Spreadsheet Import (`inventory_mode`, Lot Tracking) & Full-Sheet Missing-Records Audit

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-31                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `stock.quant`, `inventory_mode`, `lot_id`, `tracking`, `spreadsheet-import`, `ilike-whitespace`, `batch-resolution`

---

## Problem

> Importing a real-world inventory count spreadsheet (e.g. a 600-row pharmaceutical count sheet) into Odoo `stock.quant` via generic `create()` RPCs fails or silently corrupts inventory in four distinct ways:
> 1. **Dropped `lot_id` on `tracking='lot'` products:** Multiple rows for the same product with different lot numbers collapse into duplicate `(product_id, location_id)` rows (`0 -> 31 -> 0`) or fail Odoo's lot-tracking constraint.
> 2. **Raw `stock.quant.create()` without `inventory_mode=True`:** Creating `stock.quant` records without `context={'inventory_mode': True}` or without checking for an existing `(product_id, location_id, lot_id, package_id, owner_id)` quant creates broken duplicates instead of staging `inventory_quantity` in Inventory Adjustments.
> 3. **Silent double-space `ILIKE` misses & unchunked `[:60]` / `limit=200` truncation:** Products stored in Odoo with double spaces (e.g. `ACRETIN  0.05% CREAM`) return 0 hits against `['name', 'ilike', 'ACRETIN 0.05% CREAM']`, and batching >60 unique names into one `limit=200` `search_read` silently drops remaining items.
> 4. **Truncated staging (`MAX_STAGED_ROWS = 100`) & missing diff/export tool:** Auditing only the first 100 rows of a 599-row multi-sheet workbook misses all remaining rows and second worksheets (`EXP STOCK`), and without a dedicated spreadsheet-vs-Odoo diff tool an LLM may hallucinate calling generic Odoo report export (`product.product`, `limit=5`).

```text
Planned batch_create on stock.quant (BROKEN):
  Row 2: {location_id: 26, product_id: 10809, inventory_quantity: 0.0}  # lot 23L066-1-(1-12-26)76 DROPPED!
  Row 3: {location_id: 26, product_id: 10809, inventory_quantity: 31.0} # lot 23L066-1 DROPPED!
  Row 4: {location_id: 26, product_id: 10809, inventory_quantity: 0.0}  # lot 23L066-1-(31-12-26)33 DROPPED!
Row 23: "ACRETIN 0.05% CREAM" not found (Odoo has "ACRETIN  0.05% CREAM" #11461)
```

## Root Cause

> Generic `batch_create` engines treat `stock.quant` like a plain master-data model (`name`-keyed `create()`), ignore Odoo's per-product `tracking` flag and `inventory_mode` context requirement, query `many2one` names via unchunked literal `ilike`, and cap staging at 100 rows.

## Solution ✅

### 1. Enforce Lot-Tracking Safety & Product-Scoped `stock.lot` Resolution Before Confirming

```python
# 1) Read product tracking in batched chunks (200 IDs/RPC)
meta = client.execute_kw("product.product", "read", [product_ids], {"fields": ["id", "name", "tracking"]})
lot_tracked = {r["id"] for r in meta if r.get("tracking") in ("lot", "serial")}
if lot_tracked and "lot_id" not in column_mapping.values():
    return needs_missing_fields("lot_id", type="lot_tracking_required")

# 2) Resolve lots strictly scoped by (product_id, normalized_lot_name) — NEVER globally by name alone
lots = client.execute_kw(
    "stock.lot", "search_read",
    [[["product_id", "in", pid_chunk], ["name", "in", name_chunk]]],
    {"fields": ["id", "name", "product_id"], "limit": 500},
)
```

### 2. Bulk Multi-Create (`create([50])`) & Grouped `stock.quant` Upsert Under `inventory_mode=True`

- **Standard models (`v15–v19`):** Pass lists of 50 dicts (`execute_kw(model, "create", [vals_list])`) — 500 records = **10 RPCs (~5–8s)** instead of 500 sequential RPCs, falling back to per-row isolation ONLY if a chunk fails so valid rows still succeed and failing rows get itemized errors. Works identically on JSON-RPC (`v15–v18`) and `/json/2` (`v19+`, mapped to `vals_list`).
- **`stock.quant` bulk count sheets:** Prefetch existing quants in 1 batched `search_read` per 100 products, group existing quants sharing identical count values (`0.0`, `1.0`, etc.) into single multi-ID `write([ids], wvals)` RPCs, and multi-create brand-new quants in chunks of 50 — all under `context={"inventory_mode": True}` and a dedicated bulk-import RPC budget scope (`360 RPC/min`).

```python
inv_ctx = {"context": {"inventory_mode": True}}
existing = client.execute_kw(
    "stock.quant", "search",
    [[
        ["product_id", "=", pid], ["location_id", "=", loc_id],
        ["lot_id", "=", lot_id or False],
        ["package_id", "=", pkg_id or False], ["owner_id", "=", owner_id or False],
    ]],
    {"limit": 1, **inv_ctx},
)
if existing:
    client.execute_kw("stock.quant", "write", [[existing[0]], {"inventory_quantity": qty}], inv_ctx)
else:
    client.execute_kw("stock.quant", "create", [vals], inv_ctx)
```

### 3. Chunked Batch `many2one` Lookup + Collapsed-Whitespace Pass + Unit-Aware Near-Match Suggestions

```python
# Pass 1: chunk unique terms (40/chunk, limit=500) so >60 items are never silently truncated
# Pass 2: for unresolved multi-word values, query ["name", "ilike", re.sub(r"\s+", "%", txt)]
#         and auto-match ONLY when collapsed whitespace matches identically:
#         "ACRETIN 0.05% CREAM" == "ACRETIN  0.05% CREAM" (never auto-matching "AERIUS SYRUP" -> "AERIUS 150ML SYRUP")
# Near-match suggestions for missing-items Excel export: split digit-unit boundaries ("5MG" -> "5", "mg")
# so "AMLOPINE 5 MG" ranks "AMLOPINE 5MG 30CAP" (0.75) ahead of "AMLOPINE 10 MG 30 CAPSULES" (0.50).
```

## ⚠️ Pitfalls

- **Composite Dedup Key for `stock.quant`:** `stock.quant` has no `name` field; intra-sheet deduplication MUST key on `(product_id, location_id, lot_id, package_id)`.
- **`stock.location` Full Path (`complete_name`) vs Short Name (`name`) Ambiguity:** Spreadsheets may provide either full paths (`Physical Locations/EXP STOCK/QUARANTINE`), partial suffixes (`EXP STOCK/QUARANTINE`), or short names (`QUARANTINE` / `Stock`). Always query BOTH `name` and `complete_name` via `ilike`, auto-resolve unique short names (`QUARANTINE`) and unique `complete_name` matches, and return unresolved (`None`) when a short name like `Stock` collides across multiple warehouses (`ATHER/Stock` vs `NW/Stock`) so stock never lands in the wrong warehouse.
- **Arabic Word-Boundary Substring Trap (`متأكد` vs `أكد`):** Never test workflow-approval cue tuples with raw `cue in norm` substring matching — `"تاكد "` false-matches `"متاكد ان هما دوال بس"` ("are you sure those are all of them?") as a write/approval command, triggering wrong write-incomplete apologies on timeout. Always compile approval cues with word-start anchors.
- **Self-Fenced Attachment False Positives:** When running indirect prompt-injection checks (`role_delimiter_spoofing`) on an utterance that already contains our own `<attachment_untrusted type="..." id="...">...</attachment_untrusted>` wrapper, unwrap our canonical outer fence (and unescape inner `&lt;`/`&gt;`) first so legitimate uploads never spam security alerts while attacker-injected inner tags are still caught.
- **Telegram `uc:` Double-Tap Race:** When an inline choice callback triggers a multi-second LLM turn, immediately clear `reply_markup=None`, deduplicate recent `uc:<token>` taps, and never let an already-consumed duplicate tap call `edit_message_text` over the fresh confirmation card.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_spreadsheet_audit_quant_and_guards.py -v
./scripts/release_gate.sh
```

## References

- Related modules: `secret_voice/core/safety/spreadsheet_quant_guard.py`, `secret_voice/core/safety/spreadsheet_audit.py`, `secret_voice/core/safety/spreadsheet_coercion.py`
