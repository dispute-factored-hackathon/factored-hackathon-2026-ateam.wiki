# User stories

| ID | Priority | User story | Acceptance criteria |
|---|---|---|---|
| US-01 | P0 | Cardholder describes the problem in Spanish without knowing Visa terms | Preserve wording, extract facts and ask neutral questions |
| US-02 | P0 | Cardholder recognizes and confirms the transaction | Rank candidates, abstain if ambiguous and require confirmation |
| US-03 | P0 | Support agent receives a structured summary | Valid schema, missing fields and provenance |
| US-04 | P0 | Support agent sees urgent credential risk | Policy/auth checks and explicit protection state |
| US-05 | P0 | Analyst receives allegation and Visa candidate | Confidence, supporting facts, gaps and abstention |
| US-06 | P0 | Analyst validates eligibility and deadline | Versioned rule, rationale and invalid-filing block |
| US-07 | P0 | Analyst receives a code-specific evidence package | Present/missing/unavailable evidence with provenance |
| US-08 | P0 | Operations sees owner, next action, dependency and deadline | Authoritative state and idempotency |
| US-09 | P1 | Reviewer sees evidence, rule and conflicts | Mandatory review and recorded override reason |
| US-10 | P1 | Cardholder receives plain status and appeal | Transaction, state, next action and timing without false promises |
| US-11 | P1 | Technology/risk owner audits recommendations and actions | Immutable IDs, versions, state transitions and kill switch |
| US-12 | P2 | Product owner measures comparable outcomes | Quality, SLA, closure, recontact, recovery/loss and CSAT |

## Demo trace

A customer reports an unrecognized card-not-present charge, confirms the transaction, receives a 10.4 candidate with missing-evidence warnings, triggers a mocked protection action, enters human review and receives a truthful status. The audit view exposes every recommendation, policy check and tool state.

