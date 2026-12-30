# Gemini 2.5 Expressive TTS Arabic Accent Drift & Metadata Chrome Leakage

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | misc                                       |
| Odoo Versions | All (15, 16, 17, 18, 19, 20)               |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-30                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `gemini-tts`, `tts`, `arabic`, `dialect`, `voice-erp`, `aoede`, `puck`

---

## Problem

When sending Arabic ERP replies to expressive Gemini TTS (`gemini-2.5-flash-tts`), voice notes drift into an unnatural mixed/foreign-accented Levantine-Gulf hybrid — especially when:

1. The spoken text is formal unvoweled Modern Standard Arabic (e.g., report/export summaries) with no dialect words.
2. The expressive delivery prompt instructs *"conversational, never news-anchor, matching the exact dialect of the text"* without specifying an Arabic dialect.
3. The server voice timbre is set to `Puck` (an English-first theatrical voice) instead of a cleaner multilingual voice such as `Aoede` or `Orus`.
4. Technical metadata lines (`🔎 الفلتر المُطبّق فعلياً:`, `📌 نطاق التقرير:`, `• تاريخ التصدير:`, `• الأعمدة:`) and raw symbol quotes (`«[»`) leak into the spoken script.

## Root Cause

- `gemini-2.5-flash-tts` interprets *"conversational, not news-anchor"* on unvoweled formal Arabic text as a cue to improvise an arbitrary Arabic dialect, causing mid-sentence accent switching and foreign-sounding pronunciation.
- Hardcoding a single country dialect (e.g., Egyptian-only) breaks global multi-country deployments (Saudi Arabia, UAE, Levant, Europe, LATAM).
- Technical receipt lines (`🔎`, `📌`, `📎`) and raw bracket symbols (`«[»`) disrupt TTS prosody and inflate synthesis latency (up to 13+ seconds).

## Solution ✅

1. **Global-Safe Arabic Dialect Mirroring (`detect_arabic_tts_dialect` + `build_tts_delivery_direction`):**
   - Only inject an Arabic dialect directive when `catalog_lang(lang) == "ar"` (leaving `en/es/fr/de/it` untouched).
   - Resolve dialect in strict priority order:
     1. Distinctive cues in the **user's own utterance** (`eg`, `gulf`, `levant`) — so an Egyptian consultant testing a Saudi `Asia/Riyadh` Odoo DB still gets natural Egyptian delivery, while a Saudi user on any DB gets Gulf delivery.
     2. Distinctive cues in the **spoken text** itself (e.g., onboarding welcome clip or colloquial confirmation summary).
     3. Fallback to the user's **Odoo timezone** (`Africa/Cairo` → `eg`, `Asia/Riyadh`/`Asia/Dubai`/`Asia/Kuwait`/`Asia/Qatar`/`Asia/Bahrain`/`Asia/Muscat` → `gulf`, `Asia/Amman`/`Asia/Beirut`/`Asia/Damascus` → `levant`).
     4. Neutral fallback → **`msa`** (clear warm white Arabic — العربية البيضاء السلسة — explicitly forbidding foreign accents and mid-sentence dialect switching).
2. **Spoken Script Hygiene (`build_spoken_confirmation_script` & `_clean_spoken_line`):**
   - Strip lines starting with `🔎`, `📌`, `📎`, `💡` and metadata prefixes (`الفلتر المُطبّق`, `تاريخ التصدير`, `الأعمدة:`, `نطاق العرض`, `Filter applied`, `Columns:`).
   - Strip empty symbol quotes (`«[»`) and raw bracket tokens (`[]{}<>«»`).
3. **Cleaner Default Voice (`Aoede`) & Safe Adapter Invocation (`invoke_tts_synthesize`):**
   - Set `SV_GEMINI_TTS_VOICE=Aoede` as default (keeping `/voice <name>` overrides for `Aoede`, `Orus`, `Sulafat`, `Charon`, `Kore`, `Puck`).
   - Route adapter calls through `invoke_tts_synthesize(tts, text, lang, voice_name=..., dialect=...)` which inspects `synthesize_to_ogg` signature so legacy 2/3-arg mocks remain 100% compatible.

## ⚠️ Pitfalls

- **Never include pan-Arabic words (`طيب`, `يعني`, `عشان`, `خلاص`) in Egyptian dialect cues:** Gulf and Levantine users use them constantly and would be misclassified as Egyptian.
- **Never inject the delivery direction into verbatim models (`gemini-3.8-flash-lite-tts`):** Verbatim TTS models read prompt headers aloud; restrict delivery directions strictly to expressive models (`gemini-2.5-flash-tts`, `gemini-2.5-pro-tts`).
- **Always place the dialect line BEFORE `SPEAK ONLY THIS TEXT:\n`:** Anything placed after the marker is read aloud verbatim.
- **Updating `SV_GEMINI_TTS_VOICE` automatically invalidates disk-cached welcome clips** only when the cache filename includes `voice_name` (e.g., `welcome_Aoede_ar.ogg`).

## Verification

```bash
cd "odoo stander v2"
./scripts/release_gate.sh
```

## References

- Related file: `misc/whisper-stt-hallucination-guard-and-arabic-fractions.md`
