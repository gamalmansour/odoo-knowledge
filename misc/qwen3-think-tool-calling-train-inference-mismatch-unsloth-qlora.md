# Qwen3 `<think>\n\n</think>\n\n` Tool-Calling Train-vs-Inference Mismatch in Unsloth QLoRA (`enable_thinking=False`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All                                        |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-11                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `qwen3`, `unsloth`, `qlora`, `tool-calling`, `think-tags`, `train_on_responses_only`, `sft`, `ollama`, `llm`

---

## Problem

When fine-tuning **Qwen3** models (`unsloth/Qwen3-14B-bnb-4bit`, `Qwen3-8B`, `Qwen3-4B`) with Unsloth QLoRA and `enable_thinking=False` on multi-turn Odoo ERP tool-calling corpora (`user -> assistant(tool_calls) -> tool -> assistant(prose)`), training and evaluation loss converge normally, **but live inference tool-calling collapses catastrophically**:

```
🏆 EXAM SCORE: 9/20 PASSED (Required Gate: >= 17/20)
- 9 out of 10 tool-calling exam prompts wrote natural-language prose or guessed answers
  instead of emitting <tool_call>{"name": ..., "arguments": ...}</tool_call>.
```

## Root Cause

Qwen3's official Hugging Face Jinja `chat_template` (from `unsloth/Qwen3-14B-bnb-4bit/raw/main/tokenizer_config.json`) branches on `loop.last` / `last_query_index` when emitting empty thinking tags:

1. **During training (`add_generation_prompt=False`):**
   - Only the final assistant reply (prose) receives the empty thinking header:
     `<|im_start|>assistant\n<think>\n\n</think>\n\n<prose>`
   - **Every intermediate `assistant(tool_calls)` turn** in a full trajectory (`user -> tool_call -> tool_response -> final_reply`) omits `<think>\n\n</think>\n\n` and renders **bare** as:
     `<|im_start|>assistant\n<tool_call>`
   - Across a 6,487-row corpus, this produced **2,350 bare `<tool_call>` turns** in train and **95 bare turns** in eval!
2. **During inference (`add_generation_prompt=True, enable_thinking=False` or Ollama `think: false`):**
   - The prompt **ALWAYS** pre-fills `<|im_start|>assistant\n<think>\n\n</think>\n\n` before the model generates token #1.
3. **Why tool calling dies:**
   - Because `train_on_responses_only(..., response_part="<|im_start|>assistant\n")` supervised `<think>\n\n</think>\n\n` ONLY before prose replies and NEVER before `<tool_call>`, the LoRA weights learned a hard conditional prior:
     `P(<tool_call> | <|im_start|>assistant\n<think>\n\n</think>\n\n) ≈ 0`.
   - At inference time, seeing the pre-filled `<think>\n\n</think>\n\n` header immediately forces the model into prose mode instead of calling tools.

## Solution ✅

Apply all three complementary safeguards in the training pipeline and corpus:

### Step 1 — Post-Template `<think>\n\n</think>\n\n` Normalization (100% Train/Inference Parity)

Immediately after `tokenizer.apply_chat_template(...)` in `_format_row()`, normalize **every** assistant header so intermediate `<tool_call>` turns carry the exact same `<think>\n\n</think>\n\n` prefix as inference:

```python
import re

txt = _apply_tpl(norm_msgs, tools=ODOO_TOOLS, add_gen=False)
txt = re.sub(
    r"<\|im_start\|>assistant\n(?!<think>)",
    "<|im_start|>assistant\n<think>\n\n</think>\n\n",
    txt,
)
```

### Step 2 — Mask `<think>\n\n</think>\n\n` Out of Loss (`-100`) in `train_on_responses_only`

Include `<think>\n\n</think>\n\n` inside `response_part` so those boilerplate tokens are 100% masked (`-100`) and `<tool_call>` (or prose on non-tool turns) is the **very first supervised token**:

```python
from unsloth.chat_templates import train_on_responses_only

trainer = train_on_responses_only(
    trainer,
    instruction_part="<|im_start|>user\n",
    response_part="<|im_start|>assistant\n<think>\n\n</think>\n\n",
)
```

### Step 3 — Add Decision-Turn Training Rows (Ending on `</tool_call><|im_end|>`)

Complement full trajectories with dedicated Step-1 (`user -> assistant(tool_calls)`) and Step-2 (`user -> tool_call #1 -> tool_response -> assistant(tool_calls #2)`) decision-turn rows across all production tools (target `has_tools=True >= 35%` of corpus). These mirror exact single-step inference prefixes and train clean EOS (`<|im_end|>`) stopping right after `</tool_call>`.

## ⚠️ Pitfalls

- **Adding decision-turn rows alone is NOT enough:** Even with 796 train decision-turn rows, Qwen3's Jinja template still leaves all intermediate `<tool_call>` turns inside full trajectories bare (`2,350` train / `95` eval). Always combine the `re.sub` normalization, `response_part` update, AND decision-turn rows.
- **Leading whitespace breaks BPE `response_part` matching:** In Qwen3's tokenizer, `</think>` (`151668`) is an added token and `\n\n` (`271`) is isolated as its own pre-token **unless** the assistant content starts with `\n` or whitespace (which merges into `\n\n\n`). Strip leading whitespace on every assistant message during corpus construction.
- **Sanity-check `sample_idx` false failures with Step-2 decision-turn rows:** If your pre-training masking sanity check looks for a row with `<tool_call>` + `<tool_response>` and asserts non-empty final prose (`sup_reply_only.strip()`), filter out decision-turn rows with `and not _decode_row(row).rstrip().endswith("</tool_call><|im_end|>")`.
- **Train/eval leakage on decision-turn rows:** Fingerprint final `tool_calls` JSON signatures (`TOOL_CALL:<canonical_json>` ignoring volatile `tool_call_id`) alongside prose answers when splitting train/eval so decision-turn rows keep 0.0% answer-level leakage.

## Verification

Run a pre-training parity and masking audit across all formatted rows before calling `trainer.train()`:

```python
_THINK_HEADER = "<|im_start|>assistant\n<think>\n\n</think>\n\n"
assert sum(t.count("<|im_start|>assistant\n<tool_call>") for t in all_texts) == 0
assert sum(len(re.findall(r"<\|im_start\|>assistant\n(?!<think>\n\n</think>\n\n)", t)) for t in all_texts) == 0
assert sum(t.count(_THINK_HEADER + "<tool_call>") for t in train_texts) >= 2000

# Verify label masking on a formatted has_tools=True sample:
assert "<think>" in masked_txt and "</think>" in masked_txt
assert "<think>" not in supervised_txt and "</think>" not in supervised_txt
assert supervised_txt.lstrip().startswith("<tool_call>")
```

Verified on Secret Voice Odoo Specialist `v2.1` (`6,059` train + `428` eval rows):
- Before fix: `bare_tc = 2,350` (train) / `95` (eval)
- After fix: `bare_tc = 0`, `think_tc = 3,146` (train) / `131` (eval), `0` unnormalized assistant turns, `100%` byte parity with `add_generation_prompt=True, enable_thinking=False`.

## References

- Official Qwen3-14B tokenizer template: `https://huggingface.co/unsloth/Qwen3-14B-bnb-4bit/raw/main/tokenizer_config.json`
- Secret Voice Odoo Specialist v2.1 Trainer: `odoo stander v2/training/Secret_Voice_Odoo_A100_Pro_Trainer.ipynb`
- Secret Voice Odoo Specialist v2.1 Corpus Builder: `odoo stander v2/training/build_odoo_specialist_corpus.py`
