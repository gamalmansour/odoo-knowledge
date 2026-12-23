# Odoo `res.partner` Child Addresses (`type='delivery'`) Trigger Customer Constraints & Misleading `res_partner_user_id_fkey` "Record Being Deleted" Error

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-23                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `res.partner`, `customer_rank`, `delivery-address`, `res_partner_user_id_fkey`, `ForeignKeyViolation`, `res.users`

---

## Problem

Two interrelated issues occur when programmatically creating `res.partner` child addresses or assigning `user_id` (Salesperson) via JSON-RPC / AI agents:

1. **Child delivery/invoice address falsely triggers customer-only constraints:**
   Creating a delivery address (`parent_id=<partner_id>, type='delivery'`) with `customer_rank=1` causes custom Odoo customer validation rules (e.g., mandatory Salesperson on customers) to treat the delivery address as an independent customer and block save.
2. **Misleading `"record being deleted"` error on `INSERT`:**
   Passing a `res.partner` ID (or `hr.employee` ID) instead of a `res.users` ID into `res.partner.user_id` raises PostgreSQL `ForeignKeyViolation`, which Odoo's generic FK error handler formats as a deletion error:

```text
The operation cannot be completed: another model requires the record being deleted. If possible, archive it instead.

Model: Contact (res.partner)
Constraint: res_partner_user_id_fkey
```

## Root Cause

1. In Odoo, sub-addresses (`parent_id` set or `type in ('delivery', 'invoice', 'other', 'private')`) belong to their parent `commercial_partner_id` and must keep `customer_rank=0` / `supplier_rank=0` and `is_company=False`. Blindly hydrating `customer_rank=1` from customer keywords in natural-language utterances promotes child addresses into standalone customers.
2. Every internal `res.users` row has a distinct `res.partner` row (`res.users.partner_id`). If `res.users` lookup is unavailable, callers often resolve the salesperson's `res.partner.id` and pass it into `user_id`. PostgreSQL rejects the `INSERT` with `res_partner_user_id_fkey`, and Odoo's global `ForeignKeyViolation` translator always prints `"another model requires the record being deleted"` regardless of whether the SQL statement was `INSERT`, `UPDATE`, or `DELETE`.

## Solution ✅

1. **Never hydrate `customer_rank` / `supplier_rank` on child addresses:**
   Skip rank hydration (and strip `customer_rank` / `supplier_rank` and `is_company=True`) whenever `parent_id` is set or `type in ('delivery', 'invoice', 'other', 'private')`.
2. **Expose a strictly read-only, safe-column internal user lookup (`res.users`):**
   Keep `res.users` blocked for arbitrary queries/writes, and provide a dedicated resolver enforcing `[['active', '=', True], ['share', '=', False]]` and projecting strictly `['id', 'display_name', 'name']`.
3. **Pre-validate `res.users` FK IDs before execution:**
   Batch-verify all `res.users` IDs (`user_id`, `invoice_user_id`, `user_ids`) via `search_read('res.users', [['id', 'in', ids]], fields=['id', 'display_name'])`. If missing, probe `res.users` by `[['partner_id', '=', bad_id], ['active', '=', True], ['share', '=', False]]` to detect `partner_id` vs `user_id` mixups and return the real `res.users` ID hint.
4. **Humanize `*_fkey` violations cleanly:**
   Detect `foreignkeyviolation` / `_fkey` in error humanizers so end users never see Odoo's misleading `"record being deleted"` message on `create`/`write`.

## ⚠️ Pitfalls

- **Do NOT expose `login`, `email`, `groups_id`, or `share=True` portal users** when resolving `res.users` — restrict projection strictly to `['id', 'display_name', 'name']` and domain `active=True, share=False`.
- **Custom client constraints may also reject `Administrator` (`uid=2`)** as a Salesperson (`user_id`); do not silently default `user_id` to the admin account when a client constraint requests a real salesperson.
- **Avoid N+1 RPCs in FK validation:** batch all `res.users` IDs per proposal into a single `id in [...]` RPC and fail-open on RPC ACL errors so restricted callers are not blocked.

## Verification

- Verified with 9 dedicated unit tests in `tests/test_partner_address_and_user_fk_guard.py` and full v2 suite (437/437 passing).
