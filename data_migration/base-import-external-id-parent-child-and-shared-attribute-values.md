# Odoo `base_import` Traps: Shared Attribute Value Collisions & Same-Batch Parent/Child Category Failures

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | data_migration                             |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-24                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `base_import`, `excel_import`, `external_id`, `xml_id`, `product_template`, `attributes`, `one2many`, `parent_category`, `multiple_matches`, `data_migration`

---

## Problem

When bulk-importing `product.template` (or any model with hierarchical categories and `One2many` attribute/value lines) via Odoo's standard Excel/CSV import (`base_import`), two fatal errors appear even when every category, attribute, and value already exists in the database:

### Error 1 — Shared Attribute Values Collide & Violate Parent Constraint
```text
Found multiple matches for value '8 GB' in field 'E-commerce Attributes' (4 matches) at multiple rows
Found multiple matches for value '16 GB' in field 'E-commerce Attributes' (4 matches) at multiple rows
Found multiple matches for value 'Black' in field 'E-commerce Attributes' (2 matches) at multiple rows
Found multiple matches for value 'HDMI' in field 'E-commerce Attributes' (2 matches) at multiple rows
The value "8 GB" does not belong to the attribute "RAM". at multiple rows
The value "Black" does not belong to the attribute "Color". at multiple rows
The value "128 GB" does not belong to the attribute "Storage". at multiple rows
```

### Error 2 — Parent/Child Category Path Not Found
```text
No matching records found for the following name in field E-commerce Category:
- Security & Surveillance / Surveillance Cameras at multiple rows
- Computer Components / Memory (RAM) at multiple rows
- Networking & Infrastructure / Conduits & Ducts at multiple rows
```

## Root Cause

1. **Global Unscoped `name_search` on `One2many` Sibling Fields:**
   When `base_import` resolves a `Many2one` subfield inside a `One2many` line by display name (e.g., `E-commerce Attributes/Attribute Value` = `8 GB`), Odoo calls `name_search('8 GB')` globally on the value model **without filtering by the sibling `Attribute` column (`RAM`) on the same import row**.
   - Whenever the same value string exists under multiple attributes (e.g., `8 GB` under `RAM`, `Storage`, `VRAM`, and `NETX Demo RAM`; `Black` under `Color` and `NETX Demo Color`; `HDMI` under `Cable Type` and `Connectivity`), Odoo either flags `Found multiple matches` OR picks the lowest-ID match (belonging to a *different* attribute), triggering the model's `@api.constrains` error: `The value "8 GB" does not belong to the attribute "RAM"`.
2. **Same-Batch Parent/Child Resolution & `complete_name` Fragility:**
   When parent categories and child categories are placed in the **same** import sheet (`Name`, `Parent Category`), Odoo's `BaseModel._convert_records()` attempts to resolve `Many2one` parent references before the parent rows in the same batch are committed (or users skip the unmapped `Parent Category` column, leaving categories flat without `Parent / Child` in `complete_name`). Subsequent product imports referencing `Parent / Child` by name then fail with `No matching records found`.
3. **Non-Importable Extra Columns Pollute Auto-Mapping:**
   Adding informational/helper columns (`Full Path (Reference)`, `Products Count`, `Display Name`) inside an Odoo import workbook interferes with auto-mapping and risks accidental edits to computed or unrelated fields.

## Solution ✅

**Never import relational master data or `One2many` attribute/value assignments by Name.** Always use **deterministic, scope-prefixed External IDs (`id` / `.id`)** and split hierarchical self-referencing imports by tree depth.

### 1. Deterministic, Collision-Free XML ID Generator
Scope every child value's External ID with its parent attribute slug so identical names (`8 GB`, `Black`, `HDMI`) have completely distinct XML IDs:

```python
import re

def slugify_xmlid(text: str) -> str:
    s = text.strip().lower()
    s = s.replace('"', "_inch").replace("+", "_plus").replace(".", "_dot_").replace("&", "_and_")
    s = re.sub(r"[^a-z0-9]+", "_", s)
    return re.sub(r"_+", "_", s).strip("_") or "item"

# Category XML ID:    netx_ecom.cat_security_and_surveillance_surveillance_cameras
# Attribute XML ID:   netx_ecom.attr_ram
# Scoped Value ID:    netx_ecom.val_ram__8_gb   (vs netx_ecom.val_storage__8_gb)
```

### 2. Strict 5-File Top-Level Dependency-Ordered Import Package (Pure Import Columns Only)

> **Critical Odoo Core Fact (`ir_fields.py:_str_to_one2many` + `models.py:_load_records`):** Importing `Values/External ID` as a **nested `One2many`** inside the parent Attributes sheet does **NOT** create `ir.model.data` XML IDs! `_str_to_one2many` passes `writable['id'] = record['id']` to `Command.create()`, which `Model.create()` silently ignores. Only **top-level imports** register XML IDs in `ir.model.data`. Therefore, child records that will be referenced by XML ID downstream MUST be imported at the **top level** of their own model (`02b`).

| Step | File | Target Model | Exact Columns | Notes |
|---|---|---|---|---|
| **1a** | `01a_parent_categories.xlsx` | E-commerce Categories | `External ID`, `Name` | Top-level parent categories — committed to `ir.model.data` first. |
| **1b** | `01b_child_categories.xlsx` | E-commerce Categories | `External ID`, `Name`, `Parent Category/External ID` | Children reference committed parent XML IDs (repeat `01c` for depth 3 if needed). |
| **2a** | `02a_attributes.xlsx` | E-commerce Attributes | `External ID`, `Name` | Top-level attributes — registers `<prefix>.attr_*` in `ir.model.data`. |
| **2b** | `02b_attribute_values.xlsx` | E-commerce Attribute Values | `External ID`, `Name`, `Attribute/External ID` | Top-level values (open via menu or `?debug=1#action=import&model=<value_model>`) — registers every `<prefix>.val_*` in `ir.model.data`! |
| **3** | `03_products_import.xlsx` | `product.template` | `External ID`, `E-commerce Category/External ID`, `E-commerce Attributes/Attribute/External ID`, `E-commerce Attributes/Attribute Value/External ID` | Exact `ir.model.data` resolution — zero `name_search`, zero demo collisions, zero `Display Name` or accounting fields touched. |
| **QA** | `04_qa_review_report.xlsx` | *(Human review only)* | *(Never imported)* | Keep all counts, `Full Path`, `Product Name`, `Excluded Items`, and audit flags strictly in a separate workbook. |

### 3. Pre-Import Cleanup on Existing Databases
- If a prior test import already created categories/attributes **by Name without External IDs**, delete those un-linked test records first to keep dropdowns clean.
- On products that already carry old/demo `One2many` attribute lines, clear those demo lines first — Odoo `base_import` **appends** `One2many` rows when no line `id` is provided.

## ⚠️ Pitfalls

- **Slug Collisions on Punctuation:** Naively stripping punctuation turns `2.4 TB` and `24 TB` (or `1"` and `1`) into the same slug. Always normalize `.` → `_dot_`, `"` → `_inch`, `+` → `_plus` and `assert xid not in seen_xids` before writing Excel files.
- **Mixing `Name` and `External ID` Lookups:** Never mix `Attribute` (by Name) with `Attribute Value/External ID` (by XML ID) — map **both** by `External ID` for 100% deterministic ownership.
- **Re-importing Computed `Display Name` or Internal `Name`:** When updating only e-commerce/enrichment columns on existing `product.template` records, include ONLY `External ID` + the target enrichment columns so internal ERP names and accounting categories remain untouched.
- **Export `display_name` vs. Import `name_search` on Hierarchical Categories (`Parent / Child` Trap):** Custom category models often compute `display_name` as `Parent / Child` (so an Odoo **Export** prints `Security & Surveillance / Surveillance Cameras`), while keeping `_rec_name = 'name'` without a `complete_name` `_name_search` override. During **Import by Name**, passing `Parent / Child` fails with `No matching records found` — you MUST pass **the bare leaf category `Name` directly** (e.g., `Surveillance Cameras`), and ensure every leaf category name is globally unique (never identical to its parent or sibling).
- **Name-Based Import Alternative (Zero External IDs on New Master Data):** When importing by `Name` (preferred by operators who want simple UI uploads without `02b` top-level value imports), guarantee **100% globally unique attribute value names** across all attributes (e.g., `8 GB RAM` vs `256 GB Storage` vs `8 GB VRAM`, `HDMI Cable` vs `HDMI`) and remove conflicting demo attributes (`NETX Demo Color`), while keeping `01a` (Parents) → `01b` (Children) split so parents exist before child linking.
- **Same-Batch Parent/Child Self-Reference:** Always split parent levels (`01a`) and child levels (`01b`) into separate imports (even for 50 rows) so parent records are already committed before child conversion runs.

## Verification

1. Run an automated Python referential integrity check across all generated workbooks asserting:
   - Every `01b` `Parent Category/External ID` exists in `01a`.
   - Every `03` `Category/External ID` exists in `01b`.
   - Every `03` `(Attribute/External ID, Value/External ID)` exists in `02` AND `val_to_attr[val_xid] == attr_xid`.
   - Every XML ID matches `^[a-z0-9_]+\.[a-z0-9_]+$` with zero duplicates.
2. In Odoo UI (`Favorites -> Import records`), import in exact order `01a` → `01b` → `02` → `03`, clicking **Test** on each step and verifying `"Everything seems valid."`.

## References

- Related KB entry: `data_migration/excel-import-header-mapping-and-many2one-resolution.md`
- Related KB entry: `data_migration/complex-hierarchical-excel-import.md`
- Odoo Core: `addons/base_import/models/base_import.py`, `odoo/models.py` (`BaseModel.load`)
