# Odoo 20.0 Server-Side QWeb `t-esc` Renders Silently Empty (Must Use `t-out`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 20                                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `odoo20`, `qweb`, `t-esc`, `t-out`, `portal`, `templates`, `silent-empty`

---

## Problem

In Odoo 20.0 server-side QWeb templates (`ir.qweb`, such as public HTTP controller portal pages or QWeb PDF reports), using `<t t-esc="variable"/>` no longer raises an XML error — instead it **silently renders empty HTML** (`<div></div>`), while surrounding `t-if`, `t-foreach`, and `t-attf-*` directives continue to render normally.

```html
<!-- Rendered output in Odoo 20.0 when using <t t-esc="st['title']"/> -->
<div style="font-weight:700;"></div>
```

## Root Cause

Odoo deprecated `t-esc` in favor of `t-out` in earlier series and removed server-side `ir.qweb` support for `t-esc` in Odoo 20.0. Because unknown `t-*` attributes are ignored silently during QWeb compilation, templates fail with blank dynamic fields instead of raising a traceback.

## Solution ✅

Replace every `<t t-esc="..."/>` in server-side QWeb XML templates (`views/*.xml`, `report/*.xml`) with `<t t-out="..."/>`:

```xml
<!-- ❌ Broken in Odoo 20.0 server-side QWeb -->
<div class="title"><t t-esc="contract.name"/></div>

<!-- ✅ Works cleanly in Odoo 20.0 server-side QWeb -->
<div class="title"><t t-out="contract.name"/></div>
```

## ⚠️ Pitfalls

- **Client-side OWL 3 templates (`static/src/**/*.xml`) vs Server-side `ir.qweb`:** OWL 3 client-side templates still support `t-esc` (and require explicit `this.` property access like `this.state.foo`), whereas server-side `ir.qweb` templates MUST use `t-out` (or `t-field` for ORM fields).
- **Silent Failure:** Because HTTP returns `200 OK` with no traceback in server logs, always assert rendered business strings in live HTTP smoke tests (`curl` / Playwright) for every custom portal route or QWeb report.

## Verification

```bash
curl -s "http://localhost:2022/ingaz/track?q=TRK-38B89C2C" | grep -E "ING-2026-0013|MSD-2026-38440"
```

## References

- Verified live on Odoo 20.0 Enterprise (`ingaz_recruitment/views/tracking_portal_templates.xml`).
