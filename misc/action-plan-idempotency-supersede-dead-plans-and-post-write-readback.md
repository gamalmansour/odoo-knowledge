# ActionPlan Idempotency Key Collision on Cancelled/Failed/Expired Plans Swallows Retried Approvals

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-15                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `idempotency`, `action_plans`, `approval`, `cancelled`, `read-back`, `write-verification`, `state-machine`

---

## Problem

A user proposes an Odoo write (e.g., updating `purchase.order` `P01358` line qty `5 -> 8`), cancels or fails the first confirmation card, and then re-sends the exact same request. The bot displays a fresh confirmation card, the user taps **Approve**, and the bot replies with a vague message:

```
ℹ️ الطلب ده تم التعامل معاه بالفعل أو جاري تنفيذه دلوقتي.
```

Meanwhile, **no change was applied in Odoo at all** — the approval was silently swallowed.

## Root Cause

1. **Dead-plan collision on `UNIQUE(idempotency_key)`:** `create_action_plan()` looked up `WHERE idempotency_key = ?` across ALL statuses (including `cancelled`, `expired`, `failed`) and returned `(False, dead_row)`. The caller only checked `if existing_status == "done":` and blindly reused `dead_row["id"]` as the `plan_id` on the new confirmation card's inline button!
2. **Claim fails on dead status & emits vague catch-all:** When the user tapped Approve on the reused dead `plan_id`, `claim_action_plan_for_approval()` refused because `status != 'proposed'` (`already_cancelled`), and the executor lumped `already_cancelled`, `already_failed`, `already_done`, and `already_executing` into one misleading message.
3. **Update idempotency ignored `expected_write_date`:** Legitimate back-and-forth updates on the same day (`qty 5 -> 8 -> 5 -> 8`) collided with earlier `done` rows even though the record had changed.
4. **No post-`write()` live read-back:** Even when `write()` succeeded, the confirmation reply didn't read back the live Odoo record/totals to prove the applied values.

## Solution ✅

### 1. Atomically Supersede Dead Plans Inside `create_action_plan()`

Inside the same DB transaction, when an existing `idempotency_key` row has `status in ('cancelled', 'expired', 'failed')` (or an already-expired `proposed` row), archive its `idempotency_key` (`<key>:dead:<old_id>:<new_id>`) to preserve full audit history, then `INSERT` the brand-new `proposed` plan with a fresh `plan_id`, TTL, and `expected_write_date`. For active non-expired `proposed` rows, refresh payload/snapshot/TTL in place.

### 2. Scope `update` / `workflow_button` Idempotency to `expected_write_date`

Include `expected_write_date` in `_compute_idempotency_key()` for `update` and `workflow_button` so re-proposing the exact same edit on an unchanged record stays idempotent while legitimate subsequent edits after a change succeed.

### 3. Truthful Claim-Failure Messaging & Post-`write()` Live Read-Back (`write_verifier.py`)

- Distinguish every non-claimable state explicitly:
  - `already_done` → ONLY here say "already executed", citing the proven record ref/id from `result_json`.
  - `already_executing` / `already_approving` / `race_lost` → explicitly say "currently executing".
  - `already_cancelled` → explicitly say "previously cancelled; NO change applied; re-send to run".
  - `already_failed` → explicitly say "previously failed; NO change applied; re-send to retry".
  - `expired` → explicitly say "expired; NO change applied".
- After `write()` succeeds on `update`, read back the live record (and edited commercial lines + `amount_untaxed`/`amount_tax`/`amount_total` on `purchase.order`/`sale.order`/`account.move` using `fields_get()`-filtered fields for Odoo v15–v19 compatibility) and display the exact persisted values.

## ⚠️ Pitfalls

- **Never delete cancelled/failed `action_plans` rows** to free an `idempotency_key` — archive the key via `UPDATE` so audit logs remain referentially intact.
- **Never emit `"already processed"` for a cancelled or failed plan** — users interpret that as "my change went through", which is the single most dangerous UX failure mode in an ERP copilot.

## Verification

```bash
PYTHONPATH="odoo stander v2" python3 -m unittest \
  "odoo stander v2/tests/test_hardening_batch1_3.py"
```

Verified: Cancel `p1` → tap old `p1` reports explicit `cancelled` → re-propose creates fresh `p2 != p1` → approve `p2` executes `write()`, reads back live Odoo record & totals (`405.29 EGP`), and double-tap on `p2` cites `P01358 #1950`.

## References

- Related file: `misc/purchase-order-placeholder-zero-price-and-odoo19-currency-default.md`
- Implementation: `odoo stander v2/secret_voice/core/state/plans_and_audit_repo.py`, `secret_voice/core/safety/write_verifier.py`, `plan_executor.py`, `action_plan.py`
