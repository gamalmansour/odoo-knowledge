# Whisper STT Silence Hallucinations, Groq 429 Failover & Arabic Spoken Fractions in Voice ERP

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All                                        |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-16                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `whisper`, `stt`, `groq`, `arabic`, `voice`, `hallucination`, `fractions`, `secret-voice`

---

## Problem

When deploying Arabic voice-note ERP assistants (Telegram/WhatsApp → Groq Whisper / faster-whisper → Odoo) for non-technical family-business staff (e.g., warehouse managers in Egypt and Saudi Arabia), four production defects silently corrupt ERP data or break UX:

```
1. Pure silence / warehouse ambient noise sent to Groq Whisper:
   -> Returns "ترجمة نانسي قنقر" or "موسيقى" instead of ""!
2. Spoken Arabic fractional quantities:
   - "اتنين ونص طن حديد" -> normalized to "2 طن" (silently drops 0.5 ton!)
   - "ربع طن أسمنت" -> normalized to "250 طن" (1000x data corruption!)
   - "نص كيلو سكر" -> normalized to "0 كيلو"!
3. Groq free/on-demand `whisper-large-v3-turbo` 10 RPM cap:
   -> Returns HTTP 429 under concurrent voice bursts without failing over to sibling `whisper-large-v3`.
4. FMCG / food distributor warehouse voice notes ("نزلنا 100 كرتونة مكرونة"):
   -> Blocked by off-topic cooking cues ("مكرونه") when warehouse nouns ("كرتون", "بضاعه", "نزلنا") are absent from business cues.
```

## Root Cause

1. Whisper models trained on YouTube/subtitles emit subtitle artifacts (`ترجمة نانسي قنقر`, `اشتركوا في القناة`, `موسيقى`, `Thank you for watching`) on silent or non-speech clips when `response_format="json"` is used without `verbose_json` segment confidence checks.
2. Naive integer-only Arabic number parsers treat `"ربع"` as `250` (assuming thousands scale) and ignore `"نص"` when `total < 1000`.
3. `whisper-large-v3-turbo` and `whisper-large-v3` have independent Groq RPM quota buckets, but single-model Groq calls drop straight to slower fallbacks on HTTP 429.
4. Generic off-topic food keyword lists collide with real FMCG/warehouse products unless operational nouns override them.

## Solution ✅

1. **Acoustic + Lexical Whisper Guard (`voice_guard.py` + `stt.py`):**
   - Pass `response_format="verbose_json"` and `temperature="0"` to Groq Whisper.
   - Drop segments with `no_speech_prob >= 0.72` or (`compression_ratio >= 2.4` and `avg_logprob <= -0.85`).
   - Filter known 6-language subtitle silence phrases and degenerate repetition loops (`unique_ratio <= 0.25` for `>= 6` tokens) while NEVER blocking genuine short replies like `"شكراً"` or `"السلام عليكم"`.
   - Short-circuit failover (`last_source = "groq_silence_filtered"`) on confirmed silence so Gemini/local CPU tokens are never wasted.
2. **Groq 429 Sibling Model Failover:**
   - On HTTP `429` / `5xx` from `whisper-large-v3-turbo`, automatically retry once with `whisper-large-v3` (separate RPM bucket) before falling back to local Whisper / Gemini Audio.
3. **Dynamic Per-Tenant Prompting (`<= 800` UTF-8 bytes):**
   - Include operational warehouse vocabulary (`كرتونة، شيكارة، طن، كيلو، مستودع، جرد، هالك، تالف، سولار`) in `ARABIC_ERP_PROMPT` and append up to 14 cached tenant custom-model/business terms strictly under Groq's 896-byte UTF-8 hard cap.
4. **Float-Safe Spoken Arabic Fractions with Idiom Guard (`arabic.py`):**
   - Resolve `pending_frac` (`0.5` / `0.25`) relative to `last_scale` when scaled (`"ألف ونص"` → `1500`, `"تلاتة ونص مليون"` → `3500000`) and as decimals when unscaled (`"اتنين ونص طن"` → `2.5 طن`, `"ربع طن"` → `0.25 طن`, `"نص كيلو"` → `0.5 كيلو`).
   - Guard standalone `"نص"` / `"ربع"` / `"ميت"` so they only convert when followed by a scale or recognized quantity/currency unit (leaving idioms like `"في نص الكلام"` / `"في نص الشهر"` untouched).

## ⚠️ Pitfalls

- **Never put real greetings or thanks (`"شكراً"`, `"السلام عليكم"`) in the Whisper hallucination blocklist** — real users genuinely send short thank-you voice notes.
- **Never force `language=None` for Arabic-primary users with code-switching** — live benchmarks on `MohamedRashad/arabic-english-code-switching` showed `lang="ar"` beat `lang="auto"` by ~19 WER points (`0.458` vs `0.647`).
- **Always check `"اول امبارح"` BEFORE `"امبارح"`** in relative date parsers (since `"اول امبارح"` contains `"امبارح"`).

## Verification

- Verified live via `tests/benchmark_voice_stt.py` against `MohamedRashad/MGB-3-Arabic`, `MohamedRashad/SADA22`, `MohamedRashad/arabic-english-code-switching`, 12 family-business vernacular Odoo voice notes, noisy warehouse 12kbps Opus audio, and pure silence/ambient noise clips.
- Verified with full unit suite (`283` tests passing including `tests/test_voice_vernacular_and_stt.py`).
