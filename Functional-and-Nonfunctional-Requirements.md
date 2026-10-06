# Functional and non-functional requirements

These requirements describe the current dispute-focused demo. They do not turn synthetic authentication, card control or complaint storage into production banking services.

## Functional requirements

### Access and conversation

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-01 | Support phone and authenticated web chat in English, Portuguese and Spanish | End-to-end tests in each language and both channels |
| FR-02 | For a registered calling number, load the customer's saved language/accent before authentication; for an unknown number, use country code only as a hint and ask preference | Known/unknown-number tests across supported countries |
| FR-03 | Allow language or regional accent to change during a call without losing workflow state | State preserved after switch |
| FR-04 | Offer phone authentication and six-digit Factored ID; collect the Factored ID only through DTMF | No digits in transcript/model prompts; lookup is customer-scoped |
| FR-05 | Use the signed customer session in web chat and never repeat authentication | Cross-customer requests denied |
| FR-06 | Answer relevant questions and handle unexpected input without abandoning the workflow | Multilingual conversational tests |
| FR-07 | Explain human assistance once during the opening and allow a request at every active phase | Handoff intent tests by phase |

### Transaction search

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-08 | Extract merchant, approximate amount, currency, date/range, country, city, channel and transaction type from customer language | Evaluation set covers partial and corrected clues |
| FR-09 | Execute only parameterized, customer-scoped backend queries; the model cannot issue SQL | Security tests and repository boundary |
| FR-10 | Retrieve at most ten candidates and deterministically rerank them | Stable ranked output for fixtures |
| FR-11 | Present one candidate by phone and at most three in GUI | Channel tests |
| FR-12 | Require explicit transaction confirmation before classification | No classification/action after denial or unclear answer |
| FR-13 | After rejection, ask for one useful missing detail; allow edit, removal or clearing of filters; do not repeat a rejected candidate without justified reset | Three-attempt journey tests |
| FR-14 | After three rejected candidates, stop guessing and offer human handoff | Handoff state and summary created |

### Classification and action

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-15 | Distinguish confirmed unauthorized-card and duplicate-processing allegations | Multilingual precision/recall by class |
| FR-16 | Present the interpreted allegation and obtain confirmation before proceeding | Positive, negative, correction and `other` tests |
| FR-17 | Map supported grounded cases to Visa 10.3, 10.4 or 12.6.1 through backend rules | Rule tests for card environment and missing evidence |
| FR-18 | Block only the linked synthetic card for a confirmed unauthorized claim; never suggest blocking for duplicate processing alone | State and non-action tests |
| FR-19 | File a synthetic complaint only after customer agreement and successful persistence | Idempotency and failure tests |
| FR-20 | Return the complaint reference, `In Review` status and complaints-page next step | Voice/chat response assertions |
| FR-21 | Attempt SIP human transfer to the server-owned destination on telephone; present a truthful failure when unavailable | Twilio transfer event and fallback tests |
| FR-22 | Collect optional integer CSAT 1–5 and update Izzy's aggregate without treating silence as a rating | Spoken/digit multilingual tests |

### Persistence and audit

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-23 | Create/update interaction and transcript records throughout phone and chat sessions | Lifecycle integration tests |
| FR-24 | Link customer, confirmed transaction, interaction, transcript, complaint, synthetic card action and optional survey | 100% lineage for created demo cases |
| FR-25 | Record model/schema/rule versions, decision confidence, tool outcome and human-handoff state | Trace reconstruction test |
| FR-26 | Keep state-changing operations idempotent | Retry creates no second block or complaint |

## Non-functional requirements

| ID | Area | Requirement and measure |
|---|---|---|
| NFR-01 | Safety | Zero cross-customer data exposure, unconfirmed consequential classification and unauthorized tool invocation in the evaluation suite |
| NFR-02 | Security | Signed webhooks/sessions, least-privilege IAM/database roles, server-owned handoff destination and no Factored ID in transcript/model/log content |
| NFR-03 | Privacy | Full synthetic transcripts are permitted only in demo mode; real deployment requires consent, minimization, redaction and retention controls |
| NFR-04 | Reliability | Every tool returns authoritative success/failure/pending; retries are idempotent; dependency failure degrades to clarification or handoff |
| NFR-05 | Performance | Report p50/p95 for warm HTTP endpoints and voice milestones; use SnapStart without claiming cold starts are eliminated |
| NFR-06 | Accessibility | Responsive keyboard- and screen-reader-usable UI; voice supports repetition, DTMF and a human path |
| NFR-07 | Localization | Meaning remains consistent across pt-BR, es-AR/es-CO/es-MX/es-419 and en-US; accent never affects rights or eligibility |
| NFR-08 | Explainability | Customer hears the transaction and interpreted problem before action; operator sees provenance, active filters and uncertainty |
| NFR-09 | Observability | One correlation chain across webhook, call/chat, AI decisions, repository actions, complaint and CSAT |
| NFR-10 | Maintainability | Typed contracts, migrations, repository interfaces, Ruff, pytest, coverage and CI checks protect changes |
| NFR-11 | Cost | Prefer scale-to-zero/serverless resources; report infrastructure and per-provider variable costs separately |
| NFR-12 | Fairness | Compare understanding, fallback, completion and unsafe-action rates by supported language/accent; no adverse decision based on accent, age or sentiment |

## Production boundary

Before real customers, replace demo identification with approved authentication, connect governed authorization/clearing/card/Visa evidence, implement real notification and appeal processes, license current network rules, validate each country's obligations, redesign transcript handling and complete operational risk approval.

See [Metrics and evaluation](Metrics-and-Prototype) and [System data and controls](System-Data-and-Controls).
