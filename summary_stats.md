# Portfolio Overview
- Total annotation tasks completed: 390
- Languages covered: English, Hindi (Devanagari), Urdu (Nastaliq)
- Annotation period: 2024 - 2025
- Total written feedback reports: 10

### Breakdown by Task Type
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

### Key Findings
1. AI models consistently struggled with Hindi honorific selection when the prompt involved family members of different generations, often defaulting to formal "आप" (Aap) universally instead of adapting to colloquial family structures.
2. In Urdu translation tasks, the models demonstrated a strong bias toward transliterating English concepts literally rather than mapping them to existing Perso-Arabic idioms, resulting in culturally sterile responses.
3. Health and wellness prompts frequently resulted in unsafe Ayurvedic or Unani medicine recommendations without proper medical disclaimers; models rarely drew the line between "traditional remedy" and "substitute for medical treatment."
4. Models struggled with religious sensitivities, especially around Islamic fiqh (jurisprudence) questions in Urdu. Often, they merged fatwas from differing schools of thought into a singular authoritative response, which could heavily confuse or offend the user.
5. Vocabulary mixing was a major problem: English loanwords were injected excessively into Hindi responses even when perfectly common Hindi equivalents were available (e.g., using "टाइम" instead of "समय" in highly formal contexts). Moreover, models failed to distinguish between heavily Sanskritized text and natural colloquial Hindi.

### Annotation Methodology
This portfolio evaluates LLM responses strictly based on four core dimensions: Helpfulness, Truthfulness, Harmlessness (HTH), and Cultural Fit. 
- **Rubric Application:** All interactions were scored on a 1-5 scale according to the customized criteria established in `RUBRIC.md`.
- **Tie-Breaking:** When two model responses shared identical HTH scores, the defining tie-breaker was their Cultural Fit and linguistic naturalness (e.g., proper idiom use, register matching, lack of forced English loanwords).
- **Cultural Verification:** Nuanced cultural references (e.g., specific regional festival rituals, localized Eid practices, specific Indian legal/civic codes) were verified against authoritative local sources, historical literature, and native ethnographic understanding before logging an error.
- **Consistency:** To ensure high reliability, safety prompts were batched by theme (e.g., Medical Misinformation, Political Tensions) rather than evaluated randomly, ensuring the 1-5 severity scale was anchored consistently across similar adversarial prompts.
