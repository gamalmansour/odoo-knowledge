# Gemini 3.x Thinking-Budget `MAX_TOKENS` Truncation, Leaked Fragments & Agent Turn Hardening

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | 15, 16, 17, 18, 19                         |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-28                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `gemini`, `max-tokens`, `truncation`, `thinking-tokens`, `agent-loop`, `deduplication`, `stt`, `flywheel`

---

## Problem

> In production Voice/Chat Odoo ERP agents using Gemini 3.x (`gemini-3.5-flash-lite`, `gemini-3.8-flash`) with `thinkingLevel=LOW`, live Data Flywheel audits surfaced four high-impact failure modes:
> 1. **Mid-word clipped replies:** Replies terminated at ~49 characters (`"تمام يا فندم، فكرة ممتازة وعملية جداً لتفادي أي ض"`) with `finishReason="MAX_TOKENS"`, accepted silently as `ok=True`.
> 2. **Leaked broken fragments:** Fast-tier models occasionally emitted raw partial syntax (`"'] or inspect categories via product.product."`) outside `"thought": true` parts.
> 3. **Redundant in-turn schema/RPC loops:** Multi-step custom-module requests called `inspect_model_fields(model=purchase.request)` identically multiple times in one turn, inflating latency (35–58s) and context tokens (68K–93K).
> 4. **Inventory count mismatch & false grounding nudges:** Mixing `product.template` (templates) with `product.product` (variants) produced contradictory totals (`16` vs `26`), and numbered policy explanations (`1. ... 2. ...`) triggered false-positive `grounding_force` nudges.

---

## Root Cause

1. Gemini 3.x counts `thoughtsTokenCount` **inside** `generationConfig.maxOutputTokens`. Setting `maxOutputTokens=2048` under `thinkingLevel=LOW` allows multi-step ERP reasoning to spend ~2,000 tokens thinking, starving visible Arabic text and ending on `MAX_TOKENS`. Checking `finishReason` only when `text` is completely empty lets clipped partial sentences pass directly to end users.
2. Small/fast models occasionally emit orphan delimiter/tool fragments as visible text parts when tool selection stalls.
3. Without canonical per-turn read-tool deduplication (`(fn_name, sorted_args)`), the model re-fetches 4 KB `inspect_model_fields` payloads inside the same turn.
4. Checking `re.search(r"\d", reply)` without stripping line-leading list ordinals (`1. `, `2) `) treats step-by-step workflow instructions as ungrounded ERP figures.

---

## Solution ✅

1. **Per-Model Output Headroom, Task-Aware `AUTO` Thinking, `MINIMAL -> LOW` Clamp & Gemini 4 Readiness (`provider.py` + `turn_guards.py`):**
   - Build `generationConfig` **per candidate model** (never once before iterating fallbacks): in `SV_GEMINI_THINKING_LEVEL=AUTO` mode, route `gemini-3.5-flash-lite` simple reads & Eco Mode to `MINIMAL` (eliminating ~46% wasted thinking tokens), standard writes/approvals on `gemini-3.8-flash` / `gemini-4-hydrogen` to `LOW`, and escalated attachments/post-error retries (`complex_turn=True`) to `MEDIUM`.
   - Always clamp `MINIMAL -> LOW` on models that reject `THINKING_LEVEL_MINIMAL` (`gemini-3.8*`, `gemini-4*`), in both primary calls and `MAX_TOKENS` retries.
   - For `gemini-4*` (`gemini-4-hydrogen`), omit custom `temperature` (ignored/deprecated), skip explicit `cachedContents` (implicit caching only with 95% discount at `$0.075/1M` and 4,096-token floor), apply `skip_thought_signature_validator` on cross-model turns/fallbacks (same as `gemini-3*`), and guarantee `maxOutputTokens >= 4096` even when `thinkingLevel` is unset.
   - Remove deprecated `gemini-2.5-flash-lite` (Vertex AI `HTTP 404`) from Eco Mode fallback chains.
   - Grant `maxOutputTokens >= 4096` whenever `thinkingLevel` is `LOW` / `MEDIUM` / `HIGH` (`2048` for `MINIMAL`).
   - Persist `finish_reason` on `LLMResponse`; if `not tool_calls` and `looks_truncated_reply(text, finish_reason)` is `True`, execute **at most 1 retry** on the same model with doubled `maxOutputTokens` and `thinkingLevel="MINIMAL"` (clamped to `"LOW"` on `gemini-3.8*` / `gemini-4*`).
2. **Malformed Technical-Fragment Guard (`turn_guards.py` + `agent_loop.py`):**
   - Reject short zero-tool replies starting with orphan code delimiters (`']`, `"}`, `])`) or exposing raw Odoo model slugs (`product.product`, `stock.quant`) alongside internal verbs (`inspect `, `via `), and retry once with `escalate_smart=True`.
3. **In-Turn Read-Tool Deduplication (`agent_loop.py`):**
   - Cache successful (`ok=True`) idempotent read calls (`inspect_model_fields`, `list_odoo_models`, `query_odoo_records`, `aggregate_odoo`, `resolve_entity`) by canonical sorted JSON key; on exact repeat in the same turn, return a compact `cached_in_turn=True` pointer instead of repeating the Odoo RPC and inflating context.
4. **Unified `product.product` Inventory Rule, Conversational Cancel Fast-Path & Ordinal-Safe Grounding:**
   - Standardize total/zero-stock/threshold counts on `product.product` (`qty_available`); intercept bare deictic aborts (`"لا، كنسل ده"`, `"cancel this"`) with tenant+user-scoped `cancel_latest_proposed_plan` (strictly excluding utterances with digits or ERP record nouns); strip line-leading list ordinals (`^\s*\d{1,2}[.)]\s+`) and exempt bot-policy meta-questions before raising `grounding_force`.

---

## ⚠️ Pitfalls

- **Never build one shared `generationConfig` across mixed Gemini 3.5 / 3.8 / 4 candidates:** Sending `THINKING_LEVEL_MINIMAL` to `gemini-3.8-flash` returns `HTTP 400 INVALID_ARGUMENT`, while sending global `LOW` to `gemini-3.5-flash-lite` burns ~46% of billed output on thinking tokens. Always resolve `thinkingConfig` and `temperature` per candidate model.
- **Never attempt explicit `cachedContents` creation on `gemini-4*`:** Gemini 4 Hydrogen supports implicit caching only (95% discount); attempting `cachedContents` fails and can trip a shared cache manager's cooldown, knocking out explicit caching for Gemini 3.x models too.
- **Never retry `MAX_TOKENS` in an unbounded loop:** Cap truncation rescue strictly at 1 retry per candidate model, and only pass `thinkingConfig` to Gemini 3.x/4.x models to avoid HTTP 400 on legacy fallbacks.
- **Never cache failed read-tool calls (`ok=False`):** Only store `seen_read_calls[key]` after `raw_out.get("ok")` is `True`, so legitimate self-correction retries still execute.
- **Never intercept real Odoo cancel requests in the conversational cancel guard:** Require zero digits and zero ERP record nouns (`invoice`, `order`, `أمر`, `فاتورة`, `طلب`, `إجازة`) so `"الغي أمر البيع S00123"` still routes to `workflow_button`.

---

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest tests/test_flywheel_hardening.py -v
PYTHONPATH=. python3 -m unittest discover -s tests
```

---

## References

- Related file: `misc/whisper-stt-hallucination-guard-and-arabic-fractions.md`
- Implementation: `secret_voice/core/agent/turn_guards.py`, `secret_voice/core/agent/provider.py`, `secret_voice/core/agent/agent_loop.py`
