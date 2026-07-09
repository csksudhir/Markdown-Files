# Prompt: Praśna Upaniṣad — Commentarial Study File Generator

## What this prompt is for

Use this prompt whenever you want to generate a study `.md` file for a verse
from the Praśna Upaniṣad, following exactly the format established for
Praśna 1.9. The file will contain three layers — Mūla, Śaṅkara Bhāṣya, and
Ānandagiri Ṭīkā — each with an overall translation, word-to-word glossary,
and (for the Bhāṣya) an Anvaya section.

---

## How to use this prompt

1. Copy the full prompt below into a new conversation.
2. Paste the Mūla verse in Devanāgarī — it will be converted to Kannada script.
3. Paste the Śaṅkara Bhāṣya in Kannada script (as found in your edition).
4. Paste the Ānandagiri Ṭīkā in Devanāgarī — it will be converted to Kannada script.
5. The assistant will generate the complete `.md` file.

---

## THE PROMPT (copy everything below this line)

---

I am studying the Praśna Upaniṣad using three layers of text:
- **Mūla** — the root Upaniṣad verse
- **Bhāṣya** — Śaṅkarācārya's commentary
- **Ṭīkā** — Ānandagiri's sub-commentary on the Bhāṣya
  (Source: Ānandāśrama Sanskrit Series No. 8)

Please generate a `.md` file for git in exactly the format described below.

---

### FORMAT RULES

**Scripts:**
- All Sanskrit text (Mūla, Bhāṣya, Ṭīkā) must appear in **Kannada script** only.
- If I provide the Mūla or Ṭīkā in Devanāgarī, convert it to Kannada script before use.
- All meanings and translations are in **English only**.

**Section headers:**
Use only the traditional Sanskrit terms as headers — no "Layer 1 / 2 / 3":
- `## ಮೂಲ (Mūla)`
- `## ಭಾಷ್ಯ (Bhāṣya)`
- `## ಟೀಕಾ (Ṭīkā)`

Do not use sub-headers like "Text (Kannada Script)" — just show the text directly.

**Text formatting — sentence breaks:**
- In blockquote text sections, every sentence ends with । or ॥
- After each । or ॥, insert a blank `>` line so each sentence renders as a
  separate paragraph. Example:
  ```
  > First sentence ।
  >
  > Second sentence ।
  >
  > Final sentence ॥
  ```

**Word-to-word format:**
- Use the **inline run-on format**: words separated by ` · ` and word–meaning
  pairs separated by ` — `
- Each sentence (ending in । or ॥) goes on its own line, followed by a blank line.
- Example:
  ```
  ಸಂವತ್ಸರಃ — the Year · ವೈ — indeed · ಪ್ರಜಾಪತಿಃ — Lord of creatures ।

  ತೇ — they · ಲೋಕಂ — world · ಅಭಿಜಯಂತೇ — win / attain ॥
  ```
- Sanskrit words are in Kannada script; meanings are in English.
- Do NOT use tables for the word-to-word sections.

**Each section contains:**
1. The Sanskrit text (in Kannada script, with sentence breaks as above)
2. `### Overall Translation` — a flowing English translation of the full passage
3. `### Word-to-Word` — inline glossary, one sentence per line

**Bhāṣya additionally contains:**
4. `### Anvaya (Prose Order of the Bhāṣya)` — for sentences where Ānandagiri
   flags the syntactic connection with "ಇತ್ಯನ್ವಯಃ", provide:
   - The sentence *as written*
   - The *resolved prose order* (with supplied words in square brackets)
   - A brief *English* explanation
   - A *Note* on what makes the sentence difficult

**Ṭīkā word-to-word:**
- Must be **complete** — cover every word and phrase in the Ṭīkā, not just key terms.
- Include Ānandagiri's meta-commentary markers:
  ಇತಿ ಆಹ · ಇತ್ಯನ್ವಯಃ · ಪೃಚ್ಛತಿ · ವ್ಯಾಚಷ್ಟೇ · ಪರಿಹರತಿ · ಪ್ರಮಾಣಯತಿ etc.

**Summary section at the end:**
```
## Summary of Mūla, Bhāṣya, and Ṭīkā

| Text | Author | Function |
|---|---|---|
| **ಮೂಲ** (Mūla) | Upaniṣad (Atharva-veda tradition) | ... |
| **ಭಾಷ್ಯ** (Bhāṣya) | Śaṅkarācārya (8th c. CE) | ... |
| **ಟೀಕಾ** (Ṭīkā) | Ānandagiri (13th c. CE) | ... |

### Core Philosophical Thread
(numbered list of key ideas)
```

**File metadata header:**
```
# ಪ್ರಶ್ನೋಪನಿಷತ್ — [section title in Kannada]
# Praśna Upaniṣad — [section title in English]

> **Source of Ṭīkā:** Ānandāśrama Sanskrit Series No. 8 (Ānandagiri on Śaṅkara Bhāṣya)
```

---

### TEXTS TO PROCESS

**Mūla** (I will provide in Devanāgarī — please convert to Kannada script):

[PASTE MŪLA HERE]

**Bhāṣya** (I will provide in Kannada script):

[PASTE BHĀṢYA HERE]

**Ṭīkā** (I will provide in Devanāgarī — please convert to Kannada script):

[PASTE ṬĪKĀ HERE]

---

### NOTES ON AUTHENTICITY

- The Mūla and Bhāṣya texts are to be used exactly as provided (no changes).
- The Ṭīkā text is to be used exactly as provided, only converted to Kannada script.
- Translations are scholarly English renderings — they should be flagged as such
  and ideally checked against published translations (G.V. Tarlekar or
  S. Radhakrishnan for the Praśna Upaniṣad).
- The Anvaya is reconstructed based on Ānandagiri's own "ಇತ್ಯನ್ವಯಃ" signals —
  it should be reviewed by a Sanskrit scholar before use in formal study.

---

### REFERENCE: Completed example

A fully worked example following this exact format is available for
**Praśna Upaniṣad, First Question, Verse 9** (Praśna 1.9) in the file:
`prashna_upanishad_1_9_with_tika.md`
