# Central research document: issuer-side Visa disputes

This page integrates the September 2026 research document **Agentic Visa dispute resolution for an issuer** into the wiki. It is a research and product-design snapshot, not an operational Visa rulebook. The implementation pages describe the current prototype when they differ from this source.

## Scope and point of view

- **We are the issuer:** the bank or financial institution that issued the card and serves the cardholder.
- **Payment scope:** all card transactions in the prototype are treated as Visa because the synthetic dataset has no network field.
- **Out of scope:** transfers and non-card payment rails.
- **Geographic context:** Mexico, Colombia and Argentina, with country-specific consumer rules expected to coexist with Visa rules and issuer policy.
- **Channel emphasis:** assisted service and the call center, while retaining a path to digital self-service and human review.

## Executive evidence

| Signal | Calculated or external value | Correct interpretation |
|---|---:|---|
| Dispute-relevant complaint labels | **24,491 of 67,095 (36.50%)** are `Cargo no reconocido` or `Cobro indebido` | Intake signals, not confirmed fraud, chargebacks or Visa codes |
| Card-linked subset | **5,605** complaints link to credit- or debit-card products | The Visa-card proxy used for the central analysis |
| Open or in process | **70.40%** of the card-linked proxy | Snapshot share, not a cohort closure rate |
| Resolved or closed | **23.80%** of the card-linked proxy | Snapshot state, not causal solution performance |
| Escalated or rejected | **5.80%** of the card-linked proxy | Combined residual state reported in the executive brief |
| SLA breach | **20.62%** breached versus **79.38%** not breached | All-channel card-linked proxy; the call-center-only slice is different |
| Call-center intake | **50.40%** versus **49.60%** other channels | Supports an agent-assist focus without excluding self-service |
| Repeat complainants | **14.81%** repeat versus **85.19%** not repeat | Person-level signal, not proven same-case recontact |
| Global Visa scale | **106 million disputes in 2025, 35% more than 2019** | Global external evidence, not a LATAM estimate |

The combined complaint proxy contains **12,297 `Cargo no reconocido`** records and **12,194 `Cobro indebido`** records. Only **22.89%** of that pool links to cards; **33.62%** has no linked product, **36.86%** links to deposit accounts and **6.63%** links to other products. Product and transaction evidence therefore must narrow the scope before any Visa route is proposed.

## The issuer problem

A payment dispute starts when a cardholder asks the issuer to investigate or reverse a card transaction. The request may concern an unauthorized purchase, a duplicate or incorrect amount, non-delivery, cancellation, defective goods or a missing credit. A dispute is an allegation and formal process; it is not automatically fraud and is not the same as a merchant refund.

The issuer owns the first consequential decisions: identify the correct transaction, protect the credential when danger exists, distinguish fraud from processing or merchant problems, collect the right evidence, validate an applicable Visa condition, meet network and local deadlines, communicate fairly and reconcile the financial outcome. A weak process increases call time, repeat explanations, backlog, false denials, unnecessary card blocks, missed recovery and regulatory risk.

See [Definitions](Disputes-Fraud-Refunds-and-Chargebacks), [Economic impact](Economic-Impact-of-Payment-Disputes), [Stakeholders](Stakeholders-and-Responsibilities) and [Visa issuer lifecycle](Visa-Issuer-Dispute-Lifecycle).

## Two-stage classification principle

The customer describes an **allegation**. A Visa dispute condition is a **network-rule conclusion supported by transaction and case evidence**. The system may predict the first and propose the second, but deterministic policy and an authorized issuer workflow must validate eligibility.

Stage 1 uses six routing classes:

1. `UNAUTHORIZED_CARD`
2. `AUTHORIZATION_FAILURE`
3. `PROCESSING_ERROR`
4. `MERCHANT_DISPUTE`
5. `ACCOUNT_OR_DESCRIPTOR_CONFUSION`
6. `INSUFFICIENT_INFO`

Stage 2 maps supported facts to a Visa family or condition. The recommended research MVP covers **10.4** unrecognized card-absent, **12.6.1** duplicate processing, **13.1** not received, **13.2** cancelled recurring and **13.6** credit not processed. The current working demo implements a narrower subset; see [Izzy agent capabilities](Call-Agent-Capabilities) for the live boundary and [Visa classification and codes](Visa-Classification-and-Codes) for the complete reference.

## Proposed issuer-side system

| Component | Job | Control boundary |
|---|---|---|
| Intake agent | Understand multilingual customer language and ask minimal neutral questions | Cannot conclude fraud or promise an outcome |
| Transaction recognition | Explain descriptors and rank likely transactions | Cardholder confirmation before transaction-specific action |
| Allegation classifier | Propose Stage-1 label and Visa candidate | Calibrated confidence and abstention |
| Evidence assembler | Retrieve code-specific transaction, authorization, device and merchant facts | Provenance, freshness and explicit missingness |
| Policy engine | Validate rights, deadlines, required evidence and review | Deterministic, versioned rules; model cannot authorize itself |
| Workflow and tools | Protect credential, create case, file approved action and track responses | Least privilege, idempotency and authoritative states |
| Human review | Decide ambiguity, denial, suspected misuse and high-risk exceptions | Independent review, rationale, correction and appeal |
| Observability | Measure model, service, recovery, loss and safety outcomes | Fixed cohorts and slices; speed alone is not success |

The core control principle is: **models recommend, versioned rules authorize, tools return authoritative states and people approve high-risk outcomes**.

## Data priorities

| Priority | Data | Hackathon availability | Production dependency |
|---|---|---|---|
| P0 | Complaint and original statement | Synthetic complaints; descriptions are generic and origin links are missing | Case platform and CRM |
| P0 | Customer and card product | Customers and products; network brand absent | Customer, KYC and card-management systems |
| P0 | Candidate transaction | Transaction table; no dependable complaint-to-transaction key | Authorization and clearing ledger |
| P0 | Authorization and card-use evidence | Partial fields only; EMV, cryptogram and full authorization evidence absent | Processor, EMV/3DS, token and Visa research systems |
| P1 | Interaction and language | Interactions and transcripts; origin linkage is empty | Contact center, telephony and transcription services |
| P1 | Merchant and fulfillment evidence | Not supplied beyond limited transaction context | Merchant/acquirer evidence and enrichment APIs |
| P1 | Network case lifecycle | Not supplied | Issuer dispute platform, licensed rules and Visa/VROL |
| P2 | Outcome and experience | Complaint outcomes, interactions and surveys | Case ledger, general ledger, CRM and survey platform |

The recommended join begins with complaint `customer_id` to customer and `affected_product_id` to a card product, then ranks transactions using customer, approximate amount, currency, date window, merchant text and channel. A new immutable `case_id`, `origin_event_id` and confirmed `transaction_id` are needed because the source does not provide end-to-end lineage.

See [Dataset overview](Dataset-Overview-and-Data-Dictionary) and [System data and controls](System-Data-and-Controls).

## Evaluation gates

- Classification: macro F1 at least **0.85** and unauthorized-card recall at least **0.95** on an adjudicated set.
- Abstention and factuality: 100% of below-threshold cases clarify or escalate; unsupported material facts below **0.5%**; schema validity at least **99.5%**.
- Transaction match: top-1 at least **90%**, top-3 at least **98%**, with confirmation before action.
- Policy and safety: 100% policy check and mandatory review before denial, suspected misuse or irreversible action; zero critical bypasses.
- Reliability: authoritative accepted, pending, completed, rejected and reconciled states; duplicate actions below **0.01%**.
- Business outcomes: only after a matched Visa-card baseline or control exists, target SLA breach at or below **15%**, 14/30-day closure up **20% relative**, and same-case recontact down **20% relative** without worse safety, fairness, appeal, accessibility or CSAT.

These are proposed gates, not achieved results. See [Metrics and prototype](Metrics-and-Prototype) and [Functional and nonfunctional requirements](Functional-and-Nonfunctional-Requirements).

## Production boundary

The hackathon has synthetic files, not an authenticated bank session, live processor, merchant order system, acquirer connection, Visa/VROL tenant or regulator interface. The demo may show real conversation logic, ranking, structured classification, deterministic prototype rules, audit events and idempotent mock tools. It may not claim that it blocked a real card, filed a valid Visa dispute, reduced real loss, established national prevalence or complies with every applicable rule.

Current Visa rules, local law and issuer-approved policy remain authoritative. See [Glossary and limitations](Glossary-and-Limitations) and [Research sources](Research-Sources).

## Suggested end-to-end demonstration

A customer reports an unrecognized card-not-present charge, confirms the transaction, receives a Visa 10.4 candidate with missing-evidence warnings, triggers a mocked card-protection action, enters human review and receives a truthful case status. The audit view then shows the original language, retrieved data, model proposal, policy decision, tool state and human action.

The source document's twelve MVP stories are maintained and extended on [Call-center dispute user stories](User-Stories).
