# Odoo 19 QWeb Inventory Count Sheet: `wkhtmltopdf` `<colgroup>` Width Collapse & XML `%%` Unescaping

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 19 (also `wkhtmltopdf` / XML `%%` in 16–19)|
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `qweb`, `wkhtmltopdf`, `report_inventory`, `count-sheet`, `colgroup`, `table-layout`, `xml-percent`, `external_layout`, `odoo19`

---

## Problem

When customizing Odoo 19's `stock.report_inventory` (Inventory Count Sheet) to restore company branding (`web.external_layout`), bordered multi-page tables, per-location pagination, and explicit `On Hand` + `Counted` columns, three distinct pitfalls occur:

1. **Odoo 19 Core Regression vs Odoo 18:**
   Odoo 19 switched `stock.report_inventory` from `web.external_layout` (3 quantity columns) to `web.internal_layout` (no company logo/footer), `table-borderless` (rows visually blend together), and a single `Quantity` column hidden by default unless `ir.config_parameter` `stock.show_expected_quantity_count == 'True'`.

2. **XML Data Loader Unescapes `%%` Inside QWeb `t-att-style`:**
   Writing Python `%` formatting inside a QWeb attribute in an XML view file:
   ```xml
   <th t-att-style="'width: %s%%;' % product_width">Product</th>
   ```
   fails at QWeb render time with:
   ```text
   odoo.addons.base.models.ir_qweb.QWebError: Error while rendering the template:
       TypeError: not enough arguments for format string
       Element: <th t-att-style="\'width: %s%;\' % product_width"/>
   ```

3. **`wkhtmltopdf` Ignores Column Widths on Row 2 When Row 1 Has `colspan`:**
   In QtWebKit (`wkhtmltopdf 0.12.6`), a table with `table-layout: fixed;` whose first `<thead>` row is a full-width location banner (`<th colspan="5">`) divides all columns into equal widths (e.g., 20% each), completely ignoring `width: 5%` / `width: 50%` declared on the second `<thead>` row.

---

## Root Cause

1. **XML Import Formatting Pass (`convert.py`):** Odoo's XML loader parses `%(xml_id)d` references and unescapes `%%` to `%` before storing `ir.ui.view.arch_db`, corrupting `'%s%%'` into `'%s%'` which Python treats as two format placeholders.
2. **QtWebKit `table-layout: fixed` Algorithm:** QtWebKit computes fixed column tracks from `<colgroup>` or, if absent, strictly from the **first row** of the table. A single `colspan="N"` banner cell in row 1 provides no per-column widths, forcing equal division across all `N` columns.

---

## Solution ✅

1. **Inherit ONLY `stock.report_inventory` and scope all CSS under a unique wrapper class** (e.g., `.o_solargy_count_sheet`) so zero styles leak into Sales, Purchase, Accounting, or Delivery reports.
2. **Avoid `%` formatting in QWeb attributes** — use string concatenation (`'width: ' + str(product_width) + '%;'`).
3. **Declare explicit `<colgroup>` tracks** inside `<table>` before `<thead>` so `wkhtmltopdf` enforces exact widths even when `<thead>` starts with a `colspan` repeating Location banner row.
4. **Use `$O(N)$` `docs.grouped('location_id')`** and `page-break-before: always` only on `not location_first` (prevents trailing blank pages).

```xml
<template id="solargy_stock_reports_report_inventory" inherit_id="stock.report_inventory">
    <xpath expr="//t[@t-call='web.internal_layout']" position="replace">
        <t t-set="company" t-value="docs[:1].company_id or docs.env.company"/>
        <t t-call="web.external_layout">
            <div class="page o_solargy_count_sheet">
                <t t-set="quants_by_location" t-value="docs.grouped('location_id')"/>
                <t t-set="sorted_locations" t-value="sorted(quants_by_location.keys(), key=lambda l: l.complete_name or '')"/>
                <t t-foreach="sorted_locations" t-as="location">
                    <t t-set="loc_lines" t-value="quants_by_location[location].sorted(key=lambda q: (q.product_id.default_code or '', q.product_id.display_name or '', q.lot_id.name or ''))"/>
                    <t t-set="show_lot" t-value="docs.env.user.has_group('stock.group_production_lot') and bool(loc_lines.filtered(lambda q: q.lot_id or q.product_id.tracking != 'none'))"/>
                    <t t-set="total_cols" t-value="4 + (1 if show_lot else 0)"/>
                    <t t-set="product_width" t-value="65 - (15 if show_lot else 0)"/>
                    <div class="o_solargy_loc_section"
                         t-att-style="'page-break-before: always;' if not location_first else None">
                        <table class="o_solargy_count_table">
                            <colgroup>
                                <col style="width: 5%;"/>
                                <col t-att-style="'width: ' + str(product_width) + '%;'"/>
                                <col t-if="show_lot" style="width: 15%;"/>
                                <col style="width: 14%;"/>
                                <col style="width: 16%;"/>
                            </colgroup>
                            <thead>
                                <tr class="o_solargy_loc_banner">
                                    <th t-att-colspan="total_cols"><span t-out="location.display_name"/></th>
                                </tr>
                                <tr>
                                    <th>#</th>
                                    <th>Product</th>
                                    <th t-if="show_lot">Lot/Serial Number</th>
                                    <th>On Hand</th>
                                    <th>Counted</th>
                                </tr>
                            </thead>
                            <tbody>
                                ...
                            </tbody>
                        </table>
                    </div>
                </t>
            </div>
        </t>
    </xpath>
</template>
```

---

## ⚠️ Pitfalls

- **Never use `<tfoot>` for Location Totals in `wkhtmltopdf`:** `<tfoot>` repeats at the bottom of every intermediate page; place the summary row as the final `<tr>` inside `<tbody>` instead.
- **Never use `page-break-after: always` on a Location loop:** It creates an empty trailing page after the last location. Use `page-break-before: always` when `not location_first`.
- **Use `line.inventory_quantity_set` (not `line.inventory_quantity != 0`) for the `Counted` column:** Otherwise an explicitly counted `0` disappears and looks uncounted.
- **Never rely on HTML unit tests alone for PDF layout:** Always render a real multi-page PDF via `wkhtmltopdf` and inspect the pages visually to catch `<colgroup>` / pagination issues.

---

## Verification

```bash
/Users/gamal/odoo/odoo19.0/.venv/bin/python /Users/gamal/odoo/odoo19.0/odoo-bin \
  -c /Users/gamal/odoo/odoo19.0/solargy.conf -d solargy \
  -u solargy_stock_reports --test-enable --test-tags /solargy_stock_reports \
  --stop-after-init --http-port=8029
```

Result: `0 failed, 0 error(s) of 9 tests when loading database 'solargy'`, verified visually across 4-page multi-location PDF rendered by `wkhtmltopdf 0.12.6`.

---

## References

- Related file: `views/wkhtmltopdf-report-overlapping-header-columns.md`
- Related file: `orm/cross-subsystem-site-analytics-sql-view-and-qweb-pdf-rendering.md`
