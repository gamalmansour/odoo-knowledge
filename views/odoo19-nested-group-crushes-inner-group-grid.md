# Odoo 19 OWL FormCompiler: Nested `<group>` Inside `.o_inner_group` Crushes Sibling Fields into Vertical Stack

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 17, 18, 19                                 |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-02                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `views`, `owl`, `form-compiler`, `group`, `o_inner_group`, `hr.employee`, `payroll_information`, `odoo19`

---

## Problem

On `hr.employee` (or any Odoo 17–19 form view), an entire `<group>` (such as `<group name="contract">` inside `<page name="payroll_information">`) suddenly loses its side-by-side `label | value` CSS grid layout: every label stacks directly above its value in a single narrow vertical column, leaving huge empty whitespace next to the column.

Inspecting the rendered DOM shows:
```html
<!-- Broken: FormCompiler downgraded the inner group to an outer group -->
<div class="o_group row align-items-start col-lg-6">
  <label class="o_form_label">Basic</label>
  <div class="o_row col-lg-6">0.00 SR</div>
  ...
</div>
```
Instead of the expected:
```html
<!-- Healthy -->
<div class="o_inner_group grid col-lg-6">...</div>
```

## Root Cause

In Odoo 17–19's OWL `FormCompiler`, a `<group>` element is compiled into an `.o_inner_group grid` (which aligns `<label>` and `<field>` pairs side-by-side) **only if it has NO direct child `<group>` elements**.

If **any** inherited view injects even a single `<group>` inside an existing inner `<group>` — for example:
- `<xpath expr="//page[@name='payroll_information']//div[@name='wage']" position="after"><group class="o_row">...</group></xpath>`, OR
- `<xpath expr="//field[@name='registration_number']" position="after"><group colspan="2" col="2">...</group></xpath>`

Odoo's `FormCompiler` silently switches the **entire parent `<group>`** from `.o_inner_group grid` to an outer `.o_group row`, destroying the layout of every sibling field inside that column across all modules.

## Solution ✅

1. Locate EVERY nested `<group>` inside the broken parent `<group>` using Odoo's merged view arch:
```python
from lxml import etree
view = env['hr.employee'].get_view(view_type='form')
root = etree.fromstring(view['arch'])
contract_g = root.xpath("//page[@name='payroll_information']//group[@name='contract']")[0]
for ng in contract_g.xpath("./group"):
    print(etree.tostring(ng, encoding='unicode', pretty_print=True))
```

2. Replace nested `<group>` wrappers inside an inner `<group>` with either:
   - `<div class="o_row">` (for inline label + input + unit rows), or
   - direct `<separator string="..."/>` + `<field .../>` elements (when adding a sub-section inside an existing inner `<group>`):

```xml
<!-- ❌ Bad: breaks parent o_inner_group -->
<xpath expr="//field[@name='registration_number']" position="after">
    <group colspan="2" col="2">
        <separator string="Warning on the Employee" colspan="4"/>
        <field name="warning_employee"/>
        <field name="warning_text"/>
    </group>
</xpath>

<!-- ✅ Good: preserves parent o_inner_group grid -->
<xpath expr="//field[@name='registration_number']" position="after">
    <separator string="Warning on the Employee"/>
    <field name="warning_employee"/>
    <field name="warning_text" required="warning_employee" invisible="not warning_employee"/>
</xpath>
```

3. Upgrade the module(s) and restart the server.

## ⚠️ Pitfalls

- **Multiple culprits:** Fixing only one module's `<group class="o_row">` is not enough if a second module (e.g., `warning_employee`) also injects a nested `<group>` into the same parent `<group>`. Always check `get_view()['arch']` with `xpath("./group")` until the count is **0**.
- **Odoo 19 `hr.contract` → `hr.version` migration:** Many legacy Odoo 15/16 `hr.contract` form inheritances were ported into `hr.employee`'s `payroll_information` tab; inspect every migrated view that uses `//page[@name='payroll_information']`.
- **Companion 1-Cell Grid Shift (`<div class="o_row">` containing `<label>`):** Never put `<label for="x"/>` *inside* `<div class="o_row">` inside an `.o_inner_group` (e.g., `<div class="o_row"><label for="arabic_name"/><field name="arabic_name"/></div>`). The `<div>` occupies **1 grid cell** instead of 2 (`[label, input]`), silently shifting **every subsequent label/value pair in the entire group off by 1 column**. Always put `<label>` as a sibling *before* `<div class="o_row">`, or use a plain `<field name="..."/>`.
- **Playwright Below-the-Fold Trap:** In Odoo 19 Enterprise, `.o_content` is the scrollable container (`overflow: auto`), not `document.body`. `page.screenshot(full_page=True)` only captures the top viewport — always audit `.o_inner_group` children via DOM geometry (`.o_wrap_label` vs `.o_wrap_input` `top`/`right` coordinates) AND scroll `.o_content` before capturing long forms.

## Verification

```javascript
// Browser DevTools / Playwright check on active Payroll tab:
document.querySelector('.o_notebook_content .tab-pane.active .o_group')?.children[0]?.className
// Expected: "o_inner_group grid col-lg-6"
```

## References

- Related file: `views/tree-view-column-invisible-odoo17-18.md`
