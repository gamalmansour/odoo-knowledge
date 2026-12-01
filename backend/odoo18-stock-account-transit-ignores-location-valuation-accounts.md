# Intercompany Transit Transfers Ignore Location Valuation Accounts & Cause Cross-Company AVCO Mismatches

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | backend                                    |
| Odoo Versions | 18                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `stock_account`, `intercompany`, `transit`, `valuation`, `avco`, `stock_move`

---

## Problem

When sister companies sharing a VAT certificate transfer inventory via a shared `Virtual Locations/Inter-company transit` location (`usage = 'transit'`, `company_id = False`) instead of issuing VAT invoices:

1. Valuation entries always hit `Stock Output` (sender) and `Stock Input` (receiver) instead of Intercompany Receivable / Payable GL accounts, leaving interim accounts polluted.
2. Receiving stock from the transit location values the receipt at the **receiving company's old `standard_price`** (or `0.00`), creating large cross-company valuation discrepancies.

## Root Cause

In Odoo 18 `addons/stock_account/models/stock_move.py`:

```python
def _get_dest_account(self, accounts_data):
    if not self.location_dest_id.usage in ('production', 'inventory'):
        return accounts_data['stock_output'].id
```

1. `_get_dest_account` explicitly ignores `valuation_in_account_id` for `usage == 'transit'`.
2. `stock.location.valuation_in_account_id` and `valuation_out_account_id` are non-company-dependent integer columns, so one shared transit location cannot hold separate GL accounts per company.
3. `_get_price_unit()` on an incoming transit move with `price_unit == 0` falls back to `product.with_company(receiving_company).standard_price`, ignoring the sending company's outgoing `stock.valuation.layer`.

## Solution ✅

1. Add `company_dependent=True` fields `intercompany_valuation_out_account_id` and `intercompany_valuation_in_account_id` (plus `propagate_intercompany_cost`) on `stock.location`.
2. Override `_get_dest_account` and `_get_src_account` on `stock.move` to return the active company's configured transit account when `usage == 'transit'`.
3. Override `_get_price_unit` on incoming transit moves (`location_id.usage == 'transit'`, `location_dest_id.usage == 'internal'`, `price_unit == 0`) to fetch `abs(svl.value / svl.quantity)` from the sending company's latest done outgoing SVL into the same transit location — matching by `lot.name` first (since `stock.lot` IDs differ across companies).

## ⚠️ Pitfalls

- **Never match `lot_id` across companies:** Each company owns separate `stock.lot` records; match on `lot_id.name` instead.
- **Filter `company_id != self.company_id.id`:** Prevents picking up same-company inter-warehouse transfers.
- **Odoo 18 unit tests without picking:** Always set `move.picked = True` before calling `move._action_done()`, otherwise Odoo 18 skips unpicked moves and creates zero SVLs.

## Verification

```bash
./odoo-bin -c atheer.conf -d atheer_test --test-enable --test-tags /atheer_intercompany_transit --stop-after-init
```

## References

- `addons/stock_account/models/stock_move.py`
