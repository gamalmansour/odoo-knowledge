# Querying Odoo Enterprise `knowledge.article` via RPC: HTML Bloat, Per-User `ir.rule`, & In-Process BM25

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 16, 17, 18, 19, 20                         |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `knowledge.article`, `odoo-enterprise`, `bm25`, `html`, `ir.rule`, `ai-agent`, `rag-alternative`

---

## Problem

When an external integration or AI agent queries `knowledge.article` via standard `search_read` with `('body', 'ilike', full_user_sentence)` and raw `fields=['name', 'body']`:
1. Multi-word natural-language queries (especially in Arabic with `ال`/clitic prefixes or synonyms) return **0 results** on exact-substring `ilike`.
2. `knowledge.article.body` is a `fields.Html(prefetch=False)` column often containing massive `<img src="data:image/...;base64,...">` blobs, scripts/styles, and widget markup that immediately overflow LLM context caps before reaching the relevant paragraph.
3. Querying through a shared service account bypasses Odoo's per-user `knowledge.article` visibility rules (`category` = `workspace` / `shared` / `private`).

## Root Cause

- `knowledge.article` stores rich visual HTML (`body`) and enforces per-user privacy through Odoo `ir.rule` based on the authenticated user (`uid`).
- Some fields (`last_edition_date`, `is_article_item`) evolved across Odoo Enterprise v16–v20, so hardcoding newer columns without fallback breaks older Enterprise databases.

## Solution ✅

1. **Enforce per-user authentication (`per_user_api_key`)** so Odoo's native `ir.rule` filters out private articles automatically.
2. **Decompose the query into normalized keywords** (stripping stopwords and Arabic `ال`/`وال`/`بال`/`لل` prefixes) and run a bounded OR `ilike` `search_read` (`active=True`, `limit=25`, with fallback to recent 15 articles and progressive field sets `last_edition_date` → `write_date`).
3. **Strip `<script>`, `<style>`, and base64 `<img>` blobs** while converting block tags (`</p>`, `</h*>`, `</li>`, `</tr>`) to newlines, split into ~580-char passages, and rank in-memory with pure-Python **BM25 (`k1=1.5`, `b=0.75`)** + title boost — zero Vector DB, zero Embeddings cost, zero stored customer data.

## ⚠️ Pitfalls

- **Never expose a `knowledge.article` tool to Community tenants:** Check installed modules (`"knowledge" in installed_modules`) at tenant level so Community databases never attempt RPCs against a non-existent model and pay zero schema token overhead.
- **Always filter `('active', '=', True)`:** Trashed/archived Knowledge articles remain in the table with `active=False`.
- **Fence returned passages against Prompt Injection:** Internal wikis may paste untrusted external text; always wrap the returned JSON payload in `<odoo_data_untrusted id="...">` with injection pattern filtering.

## Verification

Verified against live Odoo 20 Enterprise `knowledge/models/knowledge_article.py` (`name`, `body`, `category`, `parent_id`, `last_edition_date`, `is_article_item`) and covered by automated unit tests (`tests/test_knowledge_bm25.py`).

## References

- Related module: `enterprise-20.0/knowledge/models/knowledge_article.py`
