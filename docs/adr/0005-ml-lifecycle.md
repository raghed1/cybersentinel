# ADR 0005: ML lifecycle and outcome semantics

- **Status:** Accepted
- **Context:** Detection scores can be uncertain and are not equivalent to business impact or confirmed response cases.
- **Decision:** Training/evaluation is separate from Python inference deployment. Detection results, risk assessments, and incidents have distinct schemas, ownership, and lifecycle. Begin with a reproducible Isolation Forest baseline only when representative fixtures and evaluation exist; choose XGBoost/SHAP only when justified.
- **Consequences:** Model provenance and limitations travel with results; risk policies remain explainable and versioned; incident creation requires explicit policy or analyst action.
- **Alternatives:** Training inside the inference request path impairs reproducibility and reliability. Treating a score as a confirmed incident creates misleading operations and is rejected.
