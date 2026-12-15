# Odoo 19 Transient Wizard Auto-Completion & Large-Model `<header>` Workflow Button Preservation

| Field | Value |
|---|---|
| **Category** | `misc` |
| **Odoo Versions** | 15, 16, 17, 18, 19 (verified live across 90 unique actions on 19.0+e) |
| **Severity** | 🔴 Critical |
| **Last Verified** | 2026-12-15 |
| **Author** | ENG/Gamal Mansour |
| **Tags** | `wizard`, `transient-model`, `workflow`, `helpdesk.ticket`, `crm.lead`, `mail.activity`, `action_post`, `l10n_eg_edi_eta`, `ai-agent` |

---

## Problem / Symptom

During a zero-repetition 90-action E2E matrix covering 45+ Odoo 19 Enterprise models and 22+ real `<header>` workflow buttons (`ACT-01..ACT-90`), 4 general enterprise workflow gaps surfaced that do NOT appear on simple `create` tests:

1. **Odoo Single-Action Transient Wizards (`ir.actions.act_window` dict returns):**
   - Clicking workflow buttons like `helpdesk.ticket.action_convert_ticket_to_lead_or_opportunity` does not execute the conversion directly — it returns an `ir.actions.act_window` dict pointing to a `TransientModel` wizard (`helpdesk.ticket.convert.wizard`) whose default fields + single primary submit button (`action_convert`) actually perform the conversion!
   - Furthermore, on multi-company databases, creating the wizard without propagating the user's active `company_id` / `allowed_company_ids` (or selecting a team in another company) can create the resulting record in the wrong company.
2. **Fence Trimming Dropping `workflow_buttons` on Large Odoo Models:**
   - Models with 100+ fields (`crm.lead`, `account.move`, `sale.order`) produce large `inspect_model_fields` payloads; generic character/row truncation in `fence_untrusted_odoo_data()` clipped the tail of the JSON where `workflow_buttons` lived, hiding `action_set_won_rainbowman` from the LLM.
3. **Unverified Mutation Claims & Passive Deflection on `mail.activity` / `hr.leave.allocation`:**
   - Without strict write-turn guardrails, fast LLMs occasionally replied with passive text (*"يمكنك جدولة النشاط..."*) or plain-text fake confirmation prompts instead of calling `propose_odoo_write`.
4. **Egypt ETA (`l10n_eg_edi_eta`) Invoice Posting Prerequisite:**
   - On Odoo 19 databases with Egyptian e-Invoicing (`l10n_eg_edi_eta`), `account.move.action_post` requires complete ETA partner address fields on the customer (`street`, `city`, `state_id`, `country_id`, building number / receiver type).

---

## Solution ✅

All 4 general capabilities were implemented across 7 commits (`d029b42..da23747`), verified across `90/90` unique live Odoo 19 actions (`82/90 -> 90/90`, 100% live RPC-verified), `213/213` unit tests, and `200/200` Golden Eval:

1. **General Single-Primary-Action Transient Wizard Auto-Completion (`secret_voice/core/safety/wizard_helper.py` + `plan_executor.py`, commits `a2dec61`, `da23747`):**
   - When a workflow button returns `{"type": "ir.actions.act_window", "res_model": "<wizard>", "target": "new"}`, inspect the wizard form view `<footer/>`; if it has a single safe primary object action button and all required fields resolve via `default_get` + `context` (propagating active `company_id` & `allowed_company_ids`), create the wizard record and invoke its primary button automatically, returning the resulting target record!
2. **Schema-Aware `workflow_buttons` Preservation (`discovery.py` + `policy.py`, commit `c91e47d`):**
   - Preserve `workflow_buttons` intact before trimming field lists in `fence_untrusted_odoo_data()` so large models always expose every safe `<header>` button.
3. **Expanded Write-Turn & Fake-Card Guardrails (`orchestrator_guards.py` + `agent_loop.py`, commits `d029b42`, `bcd47a9`, `9cb0ff4`, `708842e`):**
   - Catch passive deflection and plain-text fake confirmation prompts on write imperatives and retry with `tool_choice=required` so `propose_odoo_write` is always invoked; include concise `mail.activity` write schema guidance.

---

## ⚠️ Pitfalls

- **Never auto-execute destructive or multi-branch wizards:** Restrict transient wizard auto-completion strictly to single-primary-action safe wizards (`is_workflow_method_safe()`), never bypassing the Safety Cage or `unlink`/delete buttons.
- **Check localization modules before `action_post`:** In Egypt (`l10n_eg_edi_eta`) and KSA (`l10n_sa_edi`), posting an `out_invoice` validates partner address/VAT fields at post time; surface the humanized Odoo validation message cleanly when fields are missing.
