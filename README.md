# Global Banking AI Governance — RAG Evaluation Benchmark

A grounded retrieval & evaluation benchmark testing **Google AI Studio (Gemini)** against four international banking and AI governance frameworks:
- **FSB:** *Sound Practices for Responsible Adoption of AI* (Oct 2026)
- **EU AI Act:** *Annex III* (High-risk financial use cases)
- **US:** *Federal Reserve SR 26-2 / OCC / FDIC* Model Risk Guidance (Apr 2026)
- **Singapore:** *MAS Guidelines on AI Risk Management* (Oct 2026)

## Baseline Evaluation Scorecard (15 Golden Questions)
| Metric | Score | Pass Rate |
|---|---|---|
| Groundedness | 14 / 15 | 93.3% |
| Citation Accuracy | 14 / 15 | 93.3% |
| Answer Relevance | 14 / 15 | 93.3% |
| **Overall** | **42 / 45** | **93.3%** |

## Key Finding & Next Iteration
- **Failure Mode Caught (Q5):** False-negative refusal (`"Not found in the provided document."`) on high-risk financial use cases (`EU AI Act Annex III, Section 5(b)–(c)`), indicating a document-attachment/context-routing gap during that run.
- **Out-of-Scope Traps (Q11–Q15):** Properly refused nonexistent rules, penalties, formulas, and sections.

## Repository Contents
- `system_prompt.md` — Strict citation-grounded JSON system instruction
- `ai_risk_checklist.md` — Use-case risk assessment & control mapping
- `rag_evaluation_log.csv` — Full 15-row evaluation log, section mappings, and failure notes
