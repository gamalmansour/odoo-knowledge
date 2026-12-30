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

1. **Native-Language, Gender-Matched Arabic Dialect Delivery (`build_tts_delivery_direction` & `resolve_voice_gender`):**
   - **Write Arabic TTS delivery directions in NATIVE Arabic (NOT English!):** Passing English conditioning text (`VOICE DELIVERY DIRECTION... Egyptian Arabic`) right before Arabic speech pulls `gemini-2.5-flash-tts` / `gemini-2.5-pro-tts` prosody toward stiff/accented Arabic. Writing the delivery direction natively in Arabic matching the exact target dialect (`تحدثي باللهجة المصرية القاهرية العامية الطبيعية 100%...`) and matching the speaker's voice gender (`Aoede`/`Sulafat`/`Kore` → female; `Orus`/`Charon`/`Puck` → male) produces authentic colleague-like human delivery.
   - Only apply Arabic directions when `catalog_lang(lang) == "ar"` (leaving `en/es/fr/de/it` untouched).
   - Resolve dialect in strict priority order:
     1. Distinctive cues in the **user's own utterance** (`eg`, `gulf`, `levant`) — including common spelling variants like `كدة` (`ة`), `عليا`, `تاني`, `بقولك`.
     2. Distinctive cues in the **user's recent session messages** (`memory.get_recent_user_text` — `Session Dialect Memory`) so short/neutral turns (`"رد عليا فويس"`, `"تمام"`, `"المبيعات كام؟"`) never forget the user's dialect and fall back to a foreign Odoo DB timezone (e.g., an Egyptian consultant on a Saudi `Asia/Riyadh` DB).
     3. Distinctive cues in the **spoken text** itself (e.g., onboarding welcome clip or colloquial confirmation summary).
     4. Fallback to the user's **Odoo timezone** (`Africa/Cairo` → `eg`, `Asia/Riyadh`/`Asia/Dubai`/`Asia/Kuwait`/`Asia/Qatar`/`Asia/Bahrain`/`Asia/Muscat` → `gulf`, `Asia/Amman`/`Asia/Beirut`/`Asia/Damascus` → `levant`).
     5. Neutral fallback → **`msa`** (clear warm white Arabic — العربية البيضاء السلسة — explicitly forbidding foreign accents and mid-sentence dialect switching).
2. **Match LLM First-Person Gender to Active Voice Timbre (`_build_assistant_persona_opening`):**
   - Never let a female voice (`Aoede`, `Sulafat`, `Kore`) say masculine Arabic self-references (`أنا آسف` / `جاهز`). Dynamically derive assistant grammatical gender from `resolve_voice_gender(effective_voice)` in both `prompt_builder.py` (female: `زميلة عمل خبيرة` / `أنا آسفة` / `جاهزة`; male: `زميل عمل خبير` / `أنا آسف` / `جاهز`) and `/voice <name>` preview clips (`slash_commands.py`).
   - Enforce **Answer-First** natural conversational phrasing in Arabic replies (direct decision/answer on line 1, concise scope note at the end, avoiding stiff MSA or inline English jargon like `(Quant)`).
3. **Spoken Script Hygiene (`tts_text.py` + `build_spoken_confirmation_script`):**
   - Strip lines starting with `🔎`, `📌`, `📎`, `💡`, metadata prefixes (`الفلتر المُطبّق`, `تاريخ التصدير`, `الأعمدة:`, `نطاق العرض`), inline English parentheticals `(Quant)` / `(ATHEER PHARMA LLC)` on Arabic TTS, empty symbol quotes (`«[»`), and raw brackets (`[]{}<>«»`).
   - Convert ISO dates `YYYY-MM-DD` to natural localized spoken dates (`format_spoken_iso_dates`: `2026-01-11` → `11 يناير 2026` / `January 11, 2026`) so TTS never reads dashed numbers as digit runs ("2026 one one eleven").
   - Join and truncate spoken lines strictly on complete sentence/clause boundaries (`join_spoken_lines_within_budget` / `trim_spoken_to_sentence_boundary`) so voice notes never cut off mid-sentence on a dangling word (e.g., `"تحب"`).
   - Skip leading scope preambles (`في الشركة النشطة حالياً...`) when substantive answer lines exist below so the voice note always speaks the actual decision/answer.
4. **Pro Quality Model + Automatic Failover (`gemini-2.5-pro-tts` → `gemini-2.5-flash-tts` → `gemini-3.8-flash-lite-tts`):**
   - Set `SV_GEMINI_TTS_VOICE=Aoede` and `SV_GEMINI_TTS_MODEL=gemini-2.5-pro-tts` (`SV_PRICE_TTS_PER_REPLY=0.00185`) for maximum human breathing/intonation realism, backed by automatic failover to `gemini-2.5-flash-tts` and `gemini-3.8-flash-lite-tts`.
   - Route adapter calls through `invoke_tts_synthesize(tts, text, lang, voice_name=..., dialect=...)` which inspects `synthesize_to_ogg` signature so legacy 2/3-arg mocks remain 100% compatible.

## ⚠️ Pitfalls

- **Never write Arabic expressive TTS style prompts in English:** Live A/B audio tests prove that English headers before Arabic scripts subtly distort Gemini 2.5 TTS into accented/stiff Arabic; always use native Arabic instructions matching the target dialect and voice gender.
- **Never mismatch voice timbre gender and LLM self-gender:** A female voice (`Aoede`/`Sulafat`/`Kore`) speaking masculine Arabic (`أنا آسف` / `جاهز`) immediately breaks user immersion.
- **Never send automatic TTS over interactive cards or exported files:** Any response carrying interactive buttons/cards (`plan_id`, `ap:`, `bt:`, `flt:`, `exp:`, `co:`) or exported files (`document_path`) is visually scannable already; skip auto-TTS (`apply_voice_output_policy`) unless the user explicitly asks for voice on that turn (`turn_override == "voice"`). Keep natural conversational mute phrases (`ما تبعتليش فويسات تاني`) guarded against ERP keywords so real queries (`هاتلي رصيد العميل بس ما تبعتليش فويس`) remain single-turn text overrides rather than muting the account permanently.
- **Never read raw `/voice` help messages aloud when enabling `always_voice`:** Passing the literal UI string (`تم حفظ تفضيل الرد الصوتي (+ النص تحت) بأمر /voice...`) makes TTS read `"سلاش فويس"` robotically. Use a dedicated dialect-matched spoken confirmation (`build_always_voice_enabled_spoken_script`).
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
