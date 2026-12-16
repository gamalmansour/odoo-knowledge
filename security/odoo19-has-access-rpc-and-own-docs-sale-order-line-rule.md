# Odoo 18/19 JSON-RPC `has_access` Signature, Own-Documents `sale.order.line` Rule Crash, and Silent `account.move` Zero Trap

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-16                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `security`, `ir.rule`, `has_access`, `sale.order.line`, `account.move`, `jsonrpc`, `odoo19`

---

## Problem

When external integrations or bots execute JSON-RPC calls as a limited-permission Odoo user (e.g., `sales_team.group_sale_salesman` — *Sales: User: Own Documents Only* — with NO Accounting groups), four subtle security traps occur:

1. **Odoo 18/19 `has_access` JSON-RPC crash:**
```text
TypeError: BaseModel.has_access() missing 1 required positional argument: 'operation'
```
2. **Creating a `sale.order` with `order_line` fails with an Odoo 19 AccessError even though the user HAS `create` ACL on both `sale.order` and `sale.order.line`:**
```text
Uh-oh! Looks like you have stumbled upon some top-secret records.
Sorry, TEST Limited User (id=134) doesn't have 'create' access to:
- Sales Order Line (sale.order.line)
If you really, really need access, perhaps you can win over your friendly administrator with a batch of freshly baked cookies.
```
3. **Querying `account.move` (e.g., unpaid customer invoices + vendor bills) returns `0` silently instead of `AccessError`**, misleading restricted users into thinking the company has zero unpaid invoices.
4. **Odoo 19 AccessError phrasing changed** (`top-secret records`, `doesn't have 'create' access to`, `freshly baked cookies`) and no longer contains `"not allowed to access"`, breaking naive error humanizers.

## Root Cause

1. **`has_access` is an instance method (`def has_access(self, operation)`), NOT `@api.model`:** Over JSON-RPC `execute_kw`, the first argument MUST be the recordset IDs list (`[]`), so the call is `execute_kw(model, 'has_access', [[], 'create'])`, NOT `['create']`.
2. **`sale_order_line_personal_rule` vs `partner.user_id` hijack:** When `sale.order.create(vals)` omits `user_id`, Odoo's `_compute_user_id` copies `partner_id.user_id` (often another salesperson). Child `sale.order.line` records inherit `salesman_id = order.user_id`, violating `sale.sale_order_line_personal_rule` (`['|', ('salesman_id', '=', user.id), ('salesman_id', '=', False)]`).
3. **`sale` module grants `perm_read=1` on `account.move` to `sales_team.group_sale_salesman`:** Combined with `sale.account_invoice_rule_see_personal` (`move_type in ('out_invoice', 'out_refund')` & `invoice_user_id = user.id`), Odoo returns `0` records instead of `AccessError` when a salesperson with no Accounting groups queries company-wide invoices or vendor bills.

## Solution ✅

1. **Call `has_access` with an empty recordset on Odoo 18+:**
```python
execute_kw(model, "has_access", [[], operation], {"context": ctx})
```
2. **Pin `user_id = current_uid` when an Own-Documents-Only salesperson creates `sale.order` / `crm.lead` without specifying a salesperson:**
```python
# Check group membership via standard Odoo ORM (v18+ single-RPC `has_groups`, v15-17 `has_group`)
has_all_sales = execute_kw("res.users", "has_groups", [[uid], "base.group_system,sales_team.group_sale_salesman_all_leads,sales_team.group_sale_manager"])
has_own_sales = execute_kw("res.users", "has_groups", [[uid], "sales_team.group_sale_salesman"])
if not has_all_sales and has_own_sales and not vals.get("user_id"):
    vals["user_id"] = uid
```
3. **Check domain group membership (`res.users.has_groups` / `has_group`) BEFORE querying `account.move` / financial reports** so users lacking `account.group_account_readonly` / `invoice` / `user` / `manager` receive an explicit permission refusal instead of a misleading `ir.rule`-filtered `0`.
4. **Update AccessError matchers for Odoo 19** to match `"top-secret records"`, `"freshly baked cookies"`, `"security restrictions"`, and `"doesn't have '" + "access to"`.

## ⚠️ Pitfalls

- `res.users.has_group` and `res.users.has_groups` are also instance methods: pass `[[uid], group_spec]`, NOT `[group_spec]`.
- `res.users.has_groups("g1,g2,...")` silently ignores non-existent XML IDs (safe across Community/Enterprise), while Odoo v15–v17 requires falling back to `has_group` per group.
- Never restrict `stock.quant` or `purchase.order` purely on `stock.group_stock_user` / `purchase.group_purchase_user` without checking Odoo's real CSVs: `base.group_user` legitimately has read access to `stock.quant`, and `stock.group_stock_user` legitimately reads `purchase.order` via `purchase_stock`.

## Verification

```python
# Odoo 19 JSON-RPC verification for uid=134 (Own-Documents Sales, No Accounting):
execute_kw("sale.order.line", "has_access", [[], "create"])  # -> True
execute_kw("res.users", "has_groups", [[134], "base.group_system,account.group_account_readonly,account.group_account_invoice,account.group_account_user,account.group_account_manager"])  # -> False
```

## References

- Odoo 19 Core: `addons/sale/security/ir_rules.xml` (`sale_order_line_personal_rule`, `account_invoice_rule_see_personal`)
- Related file: `security/purchase-team-visibility-buyer-hijack-and-double-validation.md`
