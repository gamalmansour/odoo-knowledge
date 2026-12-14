# Gemini 3.x Vertex AI Fallback `HTTP 400` (`missing thought_signature`) & CPU Multilingual Semantic Routing

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All                                        |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-14                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `gemini-3`, `vertex-ai`, `thoughtSignature`, `fallback`, `fastembed`, `semantic-router`, `secret-voice`

---

## Problem

> When running multi-step tool-calling failover on Gemini 3.x models (`gemini-3.5-flash-lite` -> `gemini-3.5-flash`) over Vertex AI Express, stripping `thoughtSignature` from previous `functionCall` parts on fallback causes every fallback model to immediately fail with `HTTP 400 INVALID_ARGUMENT`:

```json
{
  "error": {
    "code": 400,
    "message": "Function call is missing a thought_signature in functionCall parts. This is required for tools to work correctly, and missing thought_signature may lead to degraded model performance.",
    "status": "INVALID_ARGUMENT"
  }
}
```

Additionally, a hardcoded `timeout=15` in `provider.py` prematurely aborts legitimate multi-step Vertex AI tool calls, and omitting `/v1` normalization on `SV_LOCAL_LLM_URL` (e.g. `https://api.groq.com/openai/v1`) doubles `/v1/v1/chat/completions` (`HTTP 404`).

## Root Cause

> Gemini 2.x models require stripping cross-model `thoughtSignature` keys on failover, whereas Gemini 3.x models on Vertex AI enforce a `thoughtSignature` on every `functionCall` part in conversation history. When falling back from one Gemini 3.x model to another, stripping the primary signature without supplying Google's official bypass sentinel causes `HTTP 400`.

## Solution ✅

> Use model-aware signature sanitization (`use_validator_sentinel=("gemini-3" in mdl.lower())`), configurable HTTP timeouts (`SV_GEMINI_TIMEOUT_SECONDS`, default `40s`), optional `thinkingConfig` (`SV_GEMINI_THINKING_LEVEL=MINIMAL`), and proper `/v1` URL normalization. For Layer-1 cost/latency reduction without GPU, pair deterministic regex fast-paths with a CPU ONNX `FastEmbed` (`paraphrase-multilingual-MiniLM-L12-v2`) Top-2-mean Semantic Router behind strict mutation/entity safety gates.

```python
def strip_thought_signatures(
    payload: Dict[str, Any],
    *,
    use_validator_sentinel: bool = False,
) -> Dict[str, Any]:
    cleaned = dict(payload)
    new_contents = []
    for item in payload.get("contents") or []:
        if not isinstance(item, dict):
            new_contents.append(item)
            continue
        item_copy = dict(item)
        parts = item.get("parts")
        if isinstance(parts, list):
            sanitized = []
            for p in parts:
                if not isinstance(p, dict):
                    sanitized.append(p)
                    continue
                part_copy = {k: v for k, v in p.items() if k != "thoughtSignature"}
                if use_validator_sentinel and "functionCall" in part_copy:
                    part_copy["thoughtSignature"] = "skip_thought_signature_validator"
                sanitized.append(part_copy)
            item_copy["parts"] = sanitized
        new_contents.append(item_copy)
    cleaned["contents"] = new_contents
    return cleaned
```

## ⚠️ Pitfalls

- **Never use `max()` single-anchor similarity in CPU Semantic Routing:** A single noisy colloquial anchor causes cross-domain false positives. Always use **Top-2 anchor mean similarity** (`threshold >= 0.68`, `min_margin >= 0.06`) behind deterministic pre-routing safety gates (blocking mutations, P&L comparisons, document refs, and named-entity queries).
- **Guard against vector-space antonym collisions (`sales <-> purchases`, `AR <-> AP`):** Multilingual embedding models place domain antonyms (`مبيعات` vs `مشتريات`, `sales` vs `purchases`, `receivables` vs `payables`) very close in cosine space. Always apply a deterministic **6-language Accounting Polarity Guard** after scoring so purchase/vendor queries can never route to `sales_summary`/`accounts_receivable` and vice versa.
- **Keep `SV_GEMINI_THINKING_LEVEL=MINIMAL` for tool-calling loops on Gemini 3.5:** Leaving default thinking enabled on Vertex AI Express inflates multi-step ERP latency 3x–9x (e.g., `56s` -> `16s`, `80s` -> `8s`) without improving tool accuracy.
- **Avoid substring traps in Arabic mutation gates:** Checking `"رحل" in text` blocks passive read queries like `"فواتير البيع المرحلة"` ("posted invoices"). Use word-boundary matching for imperative `"رحل"` while allowing passive `"المرحلة"` / `"المترحلة"`.
- **Keep `fastembed` optional & lazy-loaded:** Auto-detect `fastembed` with graceful fallback and set `HF_HUB_DISABLE_XET=1` on macOS so offline/minimal environments and unit tests never fail or stall downloading weights.

## Verification

```bash
cd "odoo stander v2"
PYTHONPATH=. python3 -m unittest discover -s tests
SV_SEMANTIC_ROUTER_ENABLED=1 PYTHONPATH=. python3 tests/eval_golden_200.py
```

## References

- `odoo stander v2/secret_voice/core/agent/provider.py`
- `odoo stander v2/secret_voice/core/agent/local_handlers/semantic_router.py`
- `odoo stander v2/secret_voice/core/agent/local_handlers/semantic_dispatch.py`
- `odoo stander v2/tests/test_semantic_router.py`
