# Odoo v15–v18 `hr.expense` Two-Step Submission (`reported` = To Submit, NOT Submitted!)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 15, 16, 17, 18                             |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-27                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `hr.expense`, `hr.expense.sheet`, `action_submit_expenses`, `action_submit_sheet`, `reported`, `submitted`, `workflow`

---

## Problem

When submitting an employee expense (`hr.expense`) via RPC in Odoo v15–v18 by calling `hr.expense.action_submit_expenses([expense_id])`:

- `hr.expense.state` changes from `'draft'` (`To Report`) to `'reported'`.
- Integrations/UI wrappers often misinterpret `'reported'` as `"Submitted"`, telling the employee their expense was submitted for manager approval.
- In reality, the newly created `hr.expense.sheet` is still in state **`'draft'` (`To Submit`)**, `"Submit to Manager"` has **NOT** been executed yet, and the manager never receives an approval request.

## Root Cause

In Odoo v15–v18 (`hr_expense`), `hr.expense.state` has **two distinct pre-approval states**:

| `hr.expense.state` | Odoo UI Label | `hr.expense.sheet.state` | Meaning |
|---|---|---|---|
| `draft` | To Report | *(none)* | Standalone expense, no report created |
| `reported` | **To Submit** | `draft` (`To Submit`) | Expense report created, **NOT submitted to manager yet** |
| `submitted` | **Submitted** | `submit` (`Submitted`) | Actually submitted to manager for approval |
| `approved` | Approved | `approve` (`Approved`) | Approved by manager, ready to post |
| `done` | Done | `post` / `done` | Posted / Paid |

Calling `hr.expense.action_submit_expenses()` only executes Step 1 (`Create Report` -> `sheet.state = 'draft'`). Step 2 requires calling `hr.expense.sheet.action_submit_sheet([sheet_id])`.

## Solution ✅

When submitting an `hr.expense` on Odoo v15–v18:

```python
# Step 1: Create the Expense Report (skip if hr.expense already has sheet_id!)
if not expense["sheet_id"]:
    client.execute_kw("hr.expense", "action_submit_expenses", [[expense_id]], {})
    expense = client.execute_kw("hr.expense", "search_read", [[["id", "=", expense_id]]], {"fields": ["sheet_id", "company_id"]})[0]

sheet_id = expense["sheet_id"][0]

# Step 2: Submit the Expense Report to the Manager (draft -> submit)
sheet = client.execute_kw("hr.expense.sheet", "search_read", [[["id", "=", sheet_id]]], {"fields": ["state", "user_id"]})[0]
if sheet["state"] == "draft":
    client.execute_kw("hr.expense.sheet", "action_submit_sheet", [[sheet_id]], {})
```

Subsequent approvals, posting, and payment live on `hr.expense.sheet`:
- Approve: `hr.expense.sheet.action_approve_expense_sheets([sheet_id])` (`submit -> approve`)
- Post Journal Entries: `hr.expense.sheet.action_sheet_move_post([sheet_id])` (`approve -> post`, populates `sheet.account_move_ids`)
- Register Payment: run `account.payment.register` on `sheet.account_move_ids` (or `hr.expense.sheet.action_register_payment`)

## ⚠️ Pitfalls

- **Never call `action_submit_expenses` twice:** If `hr.expense.sheet_id` already exists (`state='reported'`), calling `action_submit_expenses` raises a `UserError` (`You cannot report twice the same line`). Route straight to `hr.expense.sheet.action_submit_sheet`.
- **Odoo 19+ difference:** Odoo 19 unified `hr.expense.sheet` into `hr.expense` (`sheet_id` no longer exists); check gracefully before querying `sheet_id`.
- **Manager (`user_id`) may be empty:** If `hr.employee.expense_manager_id` and `parent_id` are unset, `hr.expense.sheet.user_id` stays `False`; `action_submit_sheet()` still transitions `draft -> submit`, so disclose manager status transparently.

## Verification

```python
sheet = client.execute_kw("hr.expense.sheet", "search_read", [[["id", "=", sheet_id]]], {"fields": ["state"]})[0]
exp = client.execute_kw("hr.expense", "search_read", [[["id", "=", expense_id]]], {"fields": ["state"]})[0]
assert sheet["state"] == "submit" and exp["state"] == "submitted"
```

## References

- Odoo core `addons/hr_expense/models/hr_expense.py` (`action_submit_expenses`)
- Odoo core `addons/hr_expense/models/hr_expense_sheet.py` (`action_submit_sheet`, `action_approve_expense_sheets`, `action_sheet_move_post`)
