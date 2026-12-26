# Odoo 19 Boolean Search Method Receives `operator='in', value=[True]` & Missing `@api.depends_context('uid')`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 19                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-26                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `orm`, `search`, `boolean`, `operator-in`, `depends_context`, `uid`, `odoo19`, `sale.order.line`, `pricelist`

---

## Problem

Custom non-stored Boolean fields with a `search=` method and `self.env.user`-dependent compute silently invert search results and return stale cached values across users in Odoo 19:

1. Calling `model.search([('my_bool_field', '=', True)])` passes `operator='in'` and `value=[True]` to `_search_my_bool_field(self, operator, value)` in Odoo 19. Legacy checks like `positive = (operator in ('=', '==')) == bool(value)` evaluate to `False == True` -> `False` and return the **negated** domain (`['!'] + domain`), showing thousands of wrong records instead of the matching ones.
2. Reading a non-stored computed field that inspects `self.env.user` without `@api.depends_context('uid')` reuses the first user's cached value when switching users via `record.with_user(other_user).my_bool_field` in the same transaction.

```
AssertionError: sale.order(7045,) not found in sale.order(6855, 6854, ...)
AssertionError: False != True : field and search disagree for Heba
```

## Root Cause

- **Odoo 19 Domain Normalization:** Before invoking custom `search=` methods, Odoo 19's ORM normalizes `('field', '=', True)` into `('field', 'in', [True])`. Any custom search method that only checks `operator in ('=', '==')` treats `'in'` as a negative operator (`!=`) and inverts the domain.
- **ORM Field Cache Keying:** Non-stored computed fields only vary their cache key by `uid` when decorated with `@api.depends_context('uid')`. Without it, `record.with_user(u2).field` reads the cached value computed for `u1`.

## Solution ✅

### 1. Handle `'in'` and `'not in'` in custom Boolean `search=` methods

```python
def _search_my_bool_field(self, operator, value):
    # Odoo 19 normalizes ('field', '=', True) into ('field', 'in', [True]).
    if operator in ('=', '=='):
        positive = bool(value)
    elif operator == 'in':
        positive = True in value
    elif operator == 'not in':
        positive = True not in value
    else:
        positive = not bool(value)

    domain = [...]
    return domain if positive else ['!'] + domain
```

### 2. Always decorate user-dependent non-stored computes with `@api.depends_context('uid')`

```python
@api.depends_context('uid')
def _compute_my_bool_field(self) -> None:
    for rec in self:
        rec.my_bool_field = rec._may_decide(self.env.user)
```

## ⚠️ Pitfalls

- **Pricelist-computed discounts on `sale.order.line` (Odoo 19):** When enforcing server-side manual discount locks on `sale.order.line`, do not reject every `line.discount > 0` blindly. In Odoo 19, pricelist rules with `compute_price='percentage'` (where `pricelist_item_id._show_discount()` is true and `group_discount_per_so_line` is enabled) natively write the rule's discount into `line.discount` during `_compute_discount()` / `_recompute_prices()`. Compare `line.discount` against the pricelist's computed discount so native pricelist percentage rules continue working while any manual discount above it is rejected.
- **Test both field and search parity across multiple users:** Assert `record.with_user(u).field == (record in Model.with_user(u).search([('field', '=', True)]))` across multiple users in a loop to catch both missing `@api.depends_context('uid')` and inverted `operator='in'` handling in one test.

## Verification

```bash
./odoo-bin -c solargy.conf -d solargy --test-enable \
  --test-tags /solargy_sale_approval --stop-after-init --http-port=8029
```

## References

- Related file: `solargy_sale_approval/models/sale_order.py`
- Related file: `solargy_sale_approval/models/sale_order_line.py`
