# Global Banking AI Governance — RAG Evaluation Benchmark

A citation-grounded Retrieval-Augmented Generation (RAG) evaluation benchmark testing **Google AI Studio (Gemini)** against four international banking and AI governance frameworks:
- **FSB:** *Sound Practices for Responsible Adoption of AI* (Oct 2026)
- **EU AI Act:** *Annex III* (High-risk financial use cases)
- **US:** *Federal Reserve SR 26-2 / OCC / FDIC* Model Risk Guidance (Apr 2026)
- **Singapore:** *MAS Guidelines on AI Risk Management* (Oct 2026)

## Evaluation Scorecard (15 Golden Questions)

| Metric | Iteration 1 (Baseline) | Iteration 2 (Remediated) | Delta |
| :--- | :---: | :---: | :---: |
| **Groundedness** | 14 / 15 (93.3%) | **15 / 15 (100.0%)** | +6.7% |
| **Citation Accuracy** | 14 / 15 (93.3%) | **15 / 15 (100.0%)** | +6.7% |
| **Answer Relevance** | 14 / 15 (93.3%) | **15 / 15 (100.0%)** | +6.7% |
| **Overall Pass Rate** | **42 / 45 (93.3%)** | **45 / 45 (100.0%)** | **+6.7%** |

## Iteration History & Key Findings
- **Run 1 — Baseline (93.3%):** Caught a false-negative refusal (`"Not found in the provided document."`) on **Q5** (*high-risk financial use cases*), where `EU AI Act Annex III, Section 5(b)–(c)` was omitted/missed during that run's context attachment.
- **Run 2 — Remediated (100.0%):** Re-ran **Q5** with `ANNEX III _ AI Act Service Desk.pdf` explicitly attached. The model accurately cited **Area 5, Point 5(b)** (creditworthiness/credit scoring, excluding financial fraud detection) and **Point 5(c)** (life and health insurance risk assessment and pricing).
- **Out-of-Scope Traps (Q11–Q15):** Properly refused nonexistent rules, INR penalties, formulas, compliance dates, and fabricated sections.
- **Format Note (Q12):** Passed factually (*confirmed no document mandates Google Gemini or OpenAI GPT*), with an optional next-iteration polish to standardize pure refusal phrasing.

## Repository Contents
- `system_prompt.md` — Strict citation-grounded JSON system instruction
- `ai_risk_checklist.md` — Use-case risk assessment & control mapping
- `rag_evaluation_log.csv` — Complete 15-row golden test set, expected sections, raw JSON outputs, RAG Triad scores, and remediation notes

## Next Steps (Roadmap)
- [ ] Add adversarial red-team prompts testing cross-jurisdiction boundary conflicts (e.g., US SR 26-2 scope exclusions vs. EU AI Act Annex III).
- [ ] Automate golden-set execution and JSON schema validation using a Python Gemini API runner.
