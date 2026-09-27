# Functional and nonfunctional requirements

## Functional requirements

| ID | Requirement | Prototype proof |
|---|---|---|
| FR-1 | Preserve customer language, authenticate test identity and confirm transaction | Intake and ranked candidates |
| FR-2 | Propose allegation and Visa family/code with confidence, support and gaps | Structured output and question |
| FR-3 | Apply versioned Visa, country and issuer policy | Deterministic decision trace |
| FR-4 | Assemble code-specific evidence and block incomplete/ineligible filing | Completeness checklist |
| FR-5 | Simulate protect, file and track actions; distinguish pending from completed | Idempotent mock tools |
| FR-6 | Produce reviewer and customer views with rationale, status, deadline and appeal | Reviewer card and plain message |
| FR-7 | Link interaction, transcript, case, customer, product and transaction | Immutable lineage |
| FR-8 | Preserve manual operation when a component fails | Safe fallback with retained context |

## Nonfunctional requirements and proposed gates

| Quality | Gate |
|---|---|
| Classification | Macro F1 ≥0.85; unauthorized recall ≥0.95; family and code confusion matrices |
| Abstention/factuality | 100% below threshold clarifies/escalates; unsupported material facts <0.5%; schema validity ≥99.5% |
| Transaction match | Top-1 ≥90%; top-3 ≥98%; confirmation before action |
| Safety | Policy check for every action; human review for denial, misuse and irreversible action; zero critical bypasses |
| Reliability | Authoritative states, safe retries, reconciliation and duplicate actions <0.01% |
| Security/privacy | Least privilege, encryption, minimization, masking, consent and retention |
| Accessibility | Complete assisted path, adapted language/pace, correction and alternate verification |
| Observability | Trace IDs, model/prompt/rule/tool versions, latency, errors, overrides and kill switch |
| Performance | Responsive assistance and safe degradation |
| Fairness | Measure relevant slices; do not use proxy attributes to determine rights |

These are targets, not achieved results. Business outcomes require matched cohorts that hold eligibility, product, intake period, country, Visa family, channel and unresolved-case treatment constant.

