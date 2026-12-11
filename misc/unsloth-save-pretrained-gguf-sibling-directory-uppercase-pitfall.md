# Unsloth `save_pretrained_gguf` Sibling `_gguf` Directory, Uppercase Quant Filenames, and BF16 Decoy Trap

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All                                        |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-11                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `unsloth`, `gguf`, `save_pretrained_gguf`, `q4_k_m`, `bf16`, `qlora`, `ollama`, `colab`, `oom`, `llm`

---

## Problem

After finishing a multi-hour QLoRA fine-tuning run (e.g., Qwen3-14B on Colab Pro+ H100/A100/L4) and exporting to GGUF via `model.save_pretrained_gguf(str(GGUF_OUT), tokenizer, quantization_method="q4_k_m")`, post-export scripts fail or silently ship the wrong file in three ways:

```
# Failure Mode A: FileNotFoundError / AssertionError when globbing GGUF_OUT
assert gguf_files, "No GGUF file found in /content/sv_odoo_v2_gguf"

# Failure Mode B: Case-sensitive quant filter misses uppercase filename
# Unsloth writes Qwen3-14B.Q4_K_M.gguf, NOT *q4_k_m*.gguf

# Failure Mode C: Blind max(st_size) fallback copies the 28 GiB BF16 intermediate instead of the 8.5 GiB Q4_K_M file
# -> Exhausts Google Drive quota / Colab /content disk (needs >= 75 GiB for 14B) or crashes Ollama on 16 GiB RAM VPS!
```

## Root Cause

In modern Unsloth (`unsloth/save.py`), `save_pretrained_gguf(save_directory, tokenizer, quantization_method="q4_k_m")` behaves differently from older tutorials:

1. **Sibling `{save_directory}_gguf` output folder:** Unsloth merges the 16-bit weights into `save_directory` (`/content/sv_odoo_v2_gguf`), then writes the actual `.gguf` artifacts into a **sibling directory** `{save_directory}_gguf` (`/content/sv_odoo_v2_gguf_gguf`) — or in some versions into the current working directory (`/content`).
2. **Uppercase quantization suffix:** The quantized artifact is named with an **uppercase** quant tag (e.g. `Qwen3-14B.Q4_K_M.gguf`), so lowercase glob patterns like `f"*{quant}*.gguf"` silently return `[]`.
3. **BF16/F16 intermediate decoy:** During quantization, Unsloth first creates a full-precision intermediate (e.g. `Qwen3-14B.BF16.gguf`, `~28 GiB` for 14B) alongside the quantized file (`~8.5 GiB`). Any fallback that picks `max(candidates, key=lambda p: p.stat().st_size)` will **always** select the 28 GiB BF16 decoy instead of `Q4_K_M`.
4. **Peak RAM & Disk exhaustion during 14B merge:** Keeping `trainer`, optimizer states, and training datasets in RAM during `save_pretrained_gguf` (default `maximum_memory_usage=0.85`) frequently triggers Colab host-RAM OOM or `/content` disk exhaustion (14B needs `~28 GiB` merged safetensors + `~28 GiB` BF16 GGUF + `~9 GiB` Q4_K_M GGUF ≈ **75 GiB** free disk).

## Solution ✅

1. **Back up the LoRA adapter first**, then free `trainer`, datasets, and CUDA cache before calling `save_pretrained_gguf(..., maximum_memory_usage=0.75)` and enforce a `75 GiB` disk check for 14B (`35 GiB` for 8B, `20 GiB` for 4B).
2. **Capture the return value** `gguf_res = model.save_pretrained_gguf(...)` and resolve the quantized file through a dedicated case-insensitive resolver that checks `gguf_res["gguf_files"]` + `[Path(f"{gguf_out}_gguf"), gguf_out, Path("/content")]` and **explicitly rejects `bf16`/`f16`/`f32` intermediates**:

```python
import gc
import re
from pathlib import Path
from typing import Any, List, Optional, Sequence


def resolve_exported_gguf(
    export_result: Any,
    gguf_out: Path,
    quant: str = "q4_k_m",
    extra_dirs: Optional[Sequence[Path]] = None,
) -> Path:
    """Resolve the quantized GGUF file without ever selecting an F16/BF16/F32 intermediate."""
    quant_low = quant.lower()
    candidates: List[Path] = []
    seen: set[Path] = set()

    def _add(p: Path) -> None:
        try:
            if p.is_file() and p.suffix.lower() == ".gguf":
                rp = p.resolve()
                if rp not in seen:
                    seen.add(rp)
                    candidates.append(p)
        except OSError:
            pass

    search_dirs: List[Path] = [Path(f"{gguf_out}_gguf"), gguf_out]
    if extra_dirs:
        search_dirs.extend(Path(d) for d in extra_dirs)

    if isinstance(export_result, dict):
        for item in export_result.get("gguf_files") or []:
            if not item:
                continue
            item_path = Path(str(item))
            _add(item_path)
            if not item_path.is_absolute():
                for d in search_dirs:
                    _add(d / item_path)

    for d in search_dirs:
        if d.is_dir():
            for p in sorted(d.glob("*.gguf")):
                _add(p)

    assert candidates, f"No GGUF file found! Checked export_result={export_result!r}, dirs={search_dirs}"

    quant_matches = [p for p in candidates if quant_low in p.name.lower()]
    if quant_matches:
        return max(quant_matches, key=lambda p: p.stat().st_mtime)

    def _is_full_precision_intermediate(p: Path) -> bool:
        return bool(re.search(r"(?:^|[._-])(?:bf16|f16|f32)(?:[._-]|$)", p.stem.lower()))

    non_fp = [p for p in candidates if not _is_full_precision_intermediate(p)]
    if non_fp:
        return max(non_fp, key=lambda p: p.stat().st_mtime)

    raise AssertionError(
        f"Only full-precision intermediate GGUF file(s) found ({[p.name for p in candidates]}), "
        f"missing expected '{quant}' quantized GGUF!"
    )


# Pre-export RAM & CUDA cleanup (always run AFTER backing up LoRA adapter to Drive!)
for _name in ("trainer", "train_ds", "eval_ds", "ds", "train_texts", "eval_texts", "all_texts"):
    if _name in globals():
        del globals()[_name]
gc.collect()
torch.cuda.empty_cache()

gguf_res = model.save_pretrained_gguf(
    str(GGUF_OUT),
    tokenizer,
    quantization_method="q4_k_m",
    maximum_memory_usage=0.75,
)
src_gguf = resolve_exported_gguf(gguf_res, GGUF_OUT, quant="q4_k_m", extra_dirs=[Path("/content")])
```

## ⚠️ Pitfalls

- **Never pick the largest `.gguf` file (`max(st_size)`):** The BF16/F16 intermediate is always 3–4× larger than `Q4_K_M` and will silently overwrite your target Drive export.
- **Never skip the LoRA Drive backup before GGUF export:** If Colab disconnects or hits a disk/RAM spike during llama.cpp quantization, having the ~150 MB LoRA adapter safely on Drive lets you re-run export in 5 minutes without re-training for 2 hours.
- **Keep `maximum_memory_usage=0.75` for 14B on Colab High-RAM / L4:** Leaving the default `0.85` leaves too little headroom for the Python process and `llama-quantize` subprocess.

## Verification

Unit-test `resolve_exported_gguf()` with a synthetic sibling directory `{gguf_out}_gguf` containing a larger `Qwen3-14B.BF16.gguf` decoy alongside `Qwen3-14B.Q4_K_M.gguf`, and verify:
1. It returns `Qwen3-14B.Q4_K_M.gguf` (both when `export_result=None` and when `export_result={"gguf_files": [...]}`).
2. After deleting `Qwen3-14B.Q4_K_M.gguf`, it raises `AssertionError` instead of falling back to `BF16`.

```bash
PYTHONPATH=. python3 -m unittest tests.test_odoo_specialist.TestOdooSpecialistEngine.test_v22_cli_trainer_qwen3_parity_and_gguf_resolver
```

## References

- Related file: `misc/qwen3-think-tool-calling-train-inference-mismatch-unsloth-qlora.md`
- Unsloth GGUF saving implementation: `unsloth/save.py` (`save_pretrained_gguf`)
