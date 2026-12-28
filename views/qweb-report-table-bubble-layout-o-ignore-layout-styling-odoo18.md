# Custom QWeb Report Table Borders Overridden by Odoo 18 `external_layout_bubble` (`o_ignore_layout_styling`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | views                                      |
| Odoo Versions | 18, 19                                     |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-28                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `qweb`, `report`, `pdf`, `o_ignore_layout_styling`, `external_layout_bubble`, `report_tables.scss`, `table`, `borders`, `odoo18`

---

## Problem

When customizing a QWeb PDF report table (such as `sale.report_saleorder_document` or `account.report_invoice_document`) in Odoo 18 on a company configured with `web.external_layout_bubble` (or any boxed/striped report layout), custom CSS borders and corners on `<table>`, `<th>`, and `<td>` are unexpectedly overridden:

- Header borders turn gray (`$gray-300 !important`) with rounded top corners (`border-radius`).
- A floating outer pseudo-border (`table::before`) overlays the table.
- Body cells receive alternating background shading or gray inner borders.
- The `div#total` block overlaps the bottom of the custom table because standard templates set `class="row mt-n3"`.

## Root Cause

In Odoo 18 (`addons/web/static/src/webclient/actions/reports/report_tables.scss`), layout classes such as `.o_table_boxed-rounded`, `.o_table_boxed`, `.o_table_striped`, `.o_table_bold`, and `.o_table_standard` apply opinionated rules to **every** `table:not(.o_ignore_layout_styling)` inside the report article — including `th { border-color: $gray-300 !important; }` and `table::before` overlay borders.

## Solution ✅

1. Add the `o_ignore_layout_styling` opt-out class on your custom report `<table>` while preserving `o_main_table` so other core/third-party modules (e.g. `sale_product_matrix`) that target `//table[hasclass('o_main_table')]` continue to work:

```xml
<xpath expr="//table[contains(@class, 'o_main_table')]" position="replace">
    <table class="o_main_table o_ignore_layout_styling my_custom_table" dir="rtl">
        ...
    </table>
</xpath>
```

2. Replace `mt-n3` on `div#total` with `mt-3` so the totals summary box does not pull upward into the bottom border of the custom table:

```xml
<xpath expr="//div[@id='total']" position="attributes">
    <attribute name="class">row mt-3</attribute>
</xpath>
```

3. Register the custom table SCSS under `web.report_assets_common` in `__manifest__.py`.

## ⚠️ Pitfalls

- **CRITICAL — `rtlcss` flips `direction: rtl;` into `direction: ltr;` in RTL PDF bundles:** Never write bare `direction: rtl;` or `direction: ltr;` inside Odoo report SCSS files (`web.report_assets_common`). When Odoo renders an Arabic (`ar_001`) PDF, `rtlcss` compiles `web.report_assets_common.rtl.min.css` and **inverts** `direction: rtl;` to `direction: ltr;` (reversing all table columns in `wkhtmltopdf` even when HTML preview looked RTL under an English user session!). Always annotate forced direction/alignment rules with `/*rtl:ignore*/` AND set `dir="rtl"` / `dir="ltr"` directly in QWeb HTML.
- **Removing `o_main_table` completely:** Core modules like `sale_product_matrix` inherit `sale.report_saleorder_document` using `xpath expr="//table[hasclass('o_main_table')]"`. Keep `o_main_table` alongside `o_ignore_layout_styling`.
- **RTL percentages (`10%` rendering as `%10`):** In `dir="rtl"` tables rendered by `wkhtmltopdf`, add `/*rtl:ignore*/ direction: ltr; unicode-bidi: embed;` and `dir="ltr"` on numeric/percentage `<td>` cells so `10%` renders as `10%` rather than `%10`.
- **Translated `<strong>` inside `<td>` in `i18n/ar.po`:** Odoo's `xml_translate` keeps inline wrapper tags around text inside `<td>` (e.g. `msgid "<strong class=\"me-2\">Subtotal</strong>"`), whereas plain text directly inside `<th>` extracts cleanly without tags (`msgid "Net Total"`).

## Verification

Inspect the rendered HTML/PDF of `sale.action_report_saleorder` on a company using `web.external_layout_bubble` and confirm the table carries both `o_main_table` and `o_ignore_layout_styling`, borders render crisp `#000000` with square corners, and `div#total` sits cleanly below the table.

## References

- Core stylesheet: `addons/web/static/src/webclient/actions/reports/report_tables.scss`
- Related file: `views/qweb-report-display-type-odoo17-18.md`
