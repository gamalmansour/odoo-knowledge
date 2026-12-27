# Read-Only Pre-Write Discovery of `base.automation` Validation Guardrails (Odoo v15–v19)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | orm                                        |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-27                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `base.automation`, `ir.actions.server`, `UserError`, `ValidationError`, `preflight`, `rpc`, `studio`, `required-fields`

---

## Problem

When integrating with Odoo via external XML-RPC / JSON-RPC (zero-install clients, bots, portals), checking `fields_get()` (`required=True`) and form view XML (`get_view()` `required="..."`) misses custom mandatory-field constraints implemented via **Automated Actions (`base.automation`)** / Odoo Studio guardrails.

For example, a tenant may enforce a mandatory custom `report_salesperson` field on `res.partner` (or SFDA/ZATCA fields on `product.template`) via an active `base.automation` rule (`trigger='on_create_or_write'`) whose server action raises `UserError` / `ValidationError`. Calling `create()` over RPC fails only *after* user confirmation, while simulating `create()` over external RPC is unsafe because external RPC calls commit immediately in PostgreSQL (consuming sequences, firing webhooks/chatter, and violating zero-delete guarantees).

## Root Cause

- `fields_get()` only reports ORM-level `required=True`.
- `get_view()` only reports UI-level `required="..."` attributes.
- External RPC has no transaction rollback handle for `create()`, and `onchange()` does NOT execute `@api.constrains` or `base.automation` rules.
- Schema difference across Odoo versions:
  - **Odoo 15–16:** `base.automation` inherits `ir.actions.server` (`_inherits`), so `state` and `code` live directly on `base.automation`.
  - **Odoo 17–19:** `base.automation` uses M2M `action_server_ids` pointing to `ir.actions.server` (where `state='code'` and `code` live).

## Solution ✅

Perform **100% read-only preflight evaluation** of active `base.automation` validation guardrails before issuing write confirmation cards:

1. **Zero-RPC Fast-Path:** Check `ir.module.module` snapshot first — skip if `base_automation` is not installed.
2. **Version-Portable Read-Only Discovery (Cached 300s, ACL Fail-Open):**
   - Query `base.automation` with `[["active", "=", True], ["model_id.model", "=", model]]` (works across Odoo 15–19).
   - Fetch `["id", "name", "trigger", "filter_domain", "action_server_ids"]` (falling back to `["id", "name", "trigger", "filter_domain", "state", "code"]` on v15–16).
   - Filter to `trigger in ("on_create", "on_create_or_write", "on_save")` (for creates) whose server action has `state == "code"` containing `raise UserError(` or `raise ValidationError(`.
3. **Pure-Python Polish-Notation `filter_domain` Evaluation:**
   - Parse `filter_domain` safely via `ast.literal_eval()` (never `eval()`).
   - Include all non-dotted fields referenced in `filter_domain` in the existing `default_get()` RPC so live Odoo defaults (`active=True`, `purchase_ok=True`, etc.) are populated with zero extra RPCs.
   - Evaluate `&`, `|`, `!`, and standard leaf operators against `eval_ctx = {**defaults, **vals}`.
   - Flag ONLY positive missing-field leaves (`(field, "=", False/""/None)`) where the field is writable and currently empty — avoiding false positives on conditional checks like `('vat', '!=', False)` duplicate checks.
4. **Live Option Suggestions via `read_group`:**
   - For missing custom `many2one` fields (e.g. `report_salesperson` -> `res.partner`), query top distinct values via `read_group(model, [[field, "!=", False]], [field], [field], limit=8)` rather than blind `search_read(relation)` (which would return arbitrary partners instead of actual salespersons).

## ⚠️ Pitfalls

- **Never dry-run `create()` + `unlink()` over external RPC:** Each RPC request commits its own transaction, mutating sequences, triggering emails/webhooks, and risking orphan records on network failure.
- **Watch out for non-admin ACLs:** Regular Odoo users may lack `read` rights on `base.automation` or `ir.actions.server`. Always catch `AccessError`, negative-cache for 300s, and fail-open cleanly.
- **Never expose raw `ir.actions.server.code` to end users:** Use only the rule's `name` and extracted writable field metadata.
