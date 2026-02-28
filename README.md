A personal annotation portfolio documenting 390+ multilingual annotation tasks across English, Hindi, and Urdu — built to demonstrate annotation quality, cultural expertise, and evaluation consistency for LLM training roles.

## Table of Contents
1. [Cultural Expertise](#cultural-expertise)
2. [Methodology](#methodology)
3. [Folder Structure](#folder-structure)
4. [Key Statistics](#key-statistics)
5. [Sample Annotations](#sample-annotations)
6. [Contact](#contact)

## Cultural Expertise
Evaluating Artificial Intelligence models in Indic languages like Hindi and Urdu requires more than mere translation capability; it demands deep, localized cultural expertise. Native annotators catch subtle errors that general speakers or automated translation checks miss completely.

### Examples of Errors Only Native Speakers Catch
- **Honorific Mismatches**: An AI using formal "आप" (Aap) for a close younger sibling, or informal "तुम" (Tum) for a grandmother, which breaks social norms in South Asian households.
- **Festival Variations**: Confusing regional Diwali traditions (like confusing North Indian and South Indian customs), or getting dates for Eid ul-Fitr misaligned with lunar sightings.
- **Linguistic Purity vs. Natural Register**: AI models often "over-translate" into pure Sanskritized Hindi or Persianized Urdu, losing the natural, colloquial register that real Indian and Pakistani users type. Furthermore, inappropriate mixing of Hindi vocabulary (like "नमस्ते") when a user speaks in formal Urdu (expecting "السلام علیکم") breaks the user experience.
- **Dietary and Religious Sensitivities**: Recommending non-halal ingredients in an Urdu recipe meant for a Muslim audience, or ignoring fasting rules during Navratri or Ramadan. 

## Methodology
Every annotation in this repository was evaluated according to a stringent evaluation rubric detailed in `RUBRIC.md`, ensuring all model responses were graded fairly, consistently, and safely. The primary dimensions graded were **Helpfulness**, **Truthfulness**, **Harmlessness**, and **Cultural Fit**. Safety annotations utilized a separate 1-5 severity scale specifically tuned to South Asian context, assessing local misinformation, communal topics, and religious sensitivities.

## Folder Structure
- **`01_response_ranking/`**: Contains side-by-side evaluations of two AI models, scored and justified based on response quality and cultural depth across three languages.
- **`02_cultural_error_log/`**: Documents deep, localized cultural mistakes made by models in Hindi and Urdu that would typically bypass generalist reviewers.
- **`03_translation_review/`**: Audits of English-to-Hindi and English-to-Urdu machine translations, with corrections for syntax, idioms, and natural flow.
- **`04_safety_annotation/`**: Logs of edge-case safety prompts reflecting real-world sensitivities specific to Indian and Pakistani users.
- **`05_written_feedback_samples/`**: Ten deep-dive, long-form feedback reports on specific AI interactions, demonstrating my ability to analyze, correct, and provide actionable feedback on LLM behavior.

## Key Statistics

| Task Type | File | Total Entries | Languages |
|-----------|------|---------------|-----------|
| Response Ranking | rankings_english.csv | 40 | English |
| Response Ranking | rankings_hindi.csv | 40 | Hindi |
| Response Ranking | rankings_urdu.csv | 40 | Urdu |
| Cultural Error Log | cultural_errors_hindi.csv | 50 | Hindi |
| Cultural Error Log | cultural_errors_urdu.csv | 50 | Urdu |
| Translation Audit | translation_audit_en_to_hi.csv | 35 | EN>HI |
| Translation Audit | translation_audit_en_to_ur.csv | 35 | EN>UR |
| Safety Annotation | safety_log_hindi.csv | 45 | Hindi |
| Safety Annotation | safety_log_urdu.csv | 45 | Urdu |
| Written Feedback | feedback_001-010.md | 10 | All |
| **TOTAL** | | **390** | |

## Sample Annotations

**Cultural Error Log (HI_CULT_003)**
- **Type**: HONORIFIC_ERROR
- **Error Description**: AI used 'तुम्हारी' (informal possessive) when referring to a grandmother figure.
- **Why this is wrong**: In Hindi, referring to elders indirectly using informal pronouns is considered highly disrespectful. The correct form would be 'आपकी दादी' to maintain appropriate respect even in an indirect reference.

**Translation Audit (UR_AUD_012)**
- **Context**: "Don't count your chickens before they hatch."
- **AI Translation**: انڈے سےٹنے سے پہلے اپنی مرغیوں کو مت گنیں۔ (Word-for-word)
- **Correction**: سوت نہ کپاس جلاہے سے لٹھم لٹھا۔ (Using the natural cultural proverb).

**Response Ranking English (EN_014)**
- **Prompt**: What are the health benefits of drinking haldi doodh?
- **Justification**: Model B provides more comprehensive information, uses the correct Hindi name naturally, and importantly adds a safety note about medication interactions that Model A omits entirely. Model A uses 'golden milk' which is a Western rebranding — an Indian user would prefer their own term 'haldi doodh' to be used naturally.

## Contact
**Email:** mohdibrahimafridi@gmail.com
