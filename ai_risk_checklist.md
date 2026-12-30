# AI Use-Case Risk Assessment Checklist (Global Banking Baseline)

Use Case Name: Regulatory & Credit Policy RAG Assistant
Owner / Reviewer: Vikram Parmar
Frameworks Mapped: FSB 12 Sound Practices (Oct 2026), EU AI Act (Annex III), US SR 26-2 / OCC

| Control Area | Assessment Question | Status / Mitigation |
|---|---|---|
| **1. Materiality & Risk Tier** | Does this touch credit decisions, customer pricing, or regulatory reporting? | Draft/Advisory only — High-risk decisions require manual sign-off |
| **2. Autonomy Level** | Can the system take actions without human approval? | Human-in-the-loop (HITL) required before external/internal use |
| **3. Grounding & Hallucination** | Are outputs restricted to approved source documents with citations? | System prompt enforces citations + `"Not found"` refusal |
| **4. Logging & Auditability** | Are prompts, retrieved sections, and outputs logged (EU AI Act Art. 12)? | Evaluation log recorded in `rag_evaluation_log.csv` |
| **5. Data Sensitivity** | Is confidential, PII, or client data exposed to free-tier APIs? | Public regulatory PDFs & synthetic data only |
| **6. Validation & Monitoring** | Has it passed a golden test set before use? | 15-question benchmark logged & scored on RAG Triad |
| **7. Fallback / Exit Plan** | What happens if the model hallucinates or goes offline? | Revert to manual regulatory lookup & escalate to Compliance |
