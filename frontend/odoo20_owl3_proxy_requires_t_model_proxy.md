# Odoo 20.0 OWL 3 `proxy()` State Requires `t-model.proxy` Instead of `t-model`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | frontend                                   |
| Odoo Versions | 20                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-02                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo20`, `owl3`, `proxy`, `t-model`, `t-model.proxy`, `client-action`, `runtime-error`

---

## Problem

In Odoo 20.0 (OWL 3), custom client action components using `this.state = proxy({...})` throw a runtime `Oops!` error modal whenever a tab or view containing `<input t-model="this.state.foo"/>` or `<select t-model="this.state.bar">` mounts.

## Root Cause

OWL 3 replaced `useState` with `proxy(...)` and changed two-way form bindings on proxy objects to require the explicit `.proxy` modifier (`t-model.proxy="this.state.field"`). Bare `t-model` is incompatible with `proxy()` state objects and fails at render time.

## Solution ✅

Use `t-model.proxy` on all `<input>`, `<select>`, and `<textarea>` elements bound to `proxy()` state in Odoo 20.0 OWL 3 templates:

```xml
<!-- ❌ Crashes at runtime in Odoo 20.0 OWL 3 -->
<input type="text" t-model="this.state.cvSearch"/>
<select t-model="this.state.cvPoolFilter">...</select>

<!-- ✅ Works cleanly in Odoo 20.0 OWL 3 -->
<input type="text" t-model.proxy="this.state.cvSearch"/>
<select t-model.proxy="this.state.cvPoolFilter">...</select>
```

## ⚠️ Pitfalls

- **Bundle compilation succeeds silently:** `web.assets_web.min.js` compiles without warnings and the initial tab renders cleanly; the crash only surfaces when the user navigates to the tab containing the `t-model` input. Always click through every tab in a live browser (or headless Chrome CDP) to verify.
- **Explicit `this.` prefix:** Always reference component properties as `this.state.xxx`, `this.methodName(...)` in Odoo 20.0 OWL 3 templates.

## Verification

Open the client action in Odoo 20.0, switch to every tab containing bound inputs/selects, and verify zero console/modal errors and reactive filtering.

## References

- Verified live on Odoo 20.0 Enterprise (`ingaz_command_center/static/src/components/ingaz_command.xml`).
