# Agentic Visa dispute resolution for LATAM

This wiki is the canonical research, product and engineering knowledge base for the Factored AI and Data Hackathon solution. It explains the card-dispute problem in plain language, separates real-world evidence from synthetic findings and documents what the deployed prototype actually does.

## Start here

1. Read [Real-world card disputes](Real-World-Card-Disputes) for the business problem, LATAM evidence and the metrics that matter.
2. Read [Problem and baseline](Problem-and-Baseline) for measurements calculated from the synthetic hackathon dataset.
3. Read [Izzy agent capabilities](Call-Agent-Capabilities) and [Solution architecture](Solution-Architecture-and-Technology-Stack) for the implemented experience.
4. Read [Dispute experience and journey](Dispute-Experience-and-Journey) for the customer path and control points.

## Current scope

- The team represents the **issuer**, the institution serving the cardholder.
- The implemented dispute scope is **Visa unauthorized-card and duplicate-processing intake** through phone and authenticated web chat.
- The browser experience includes Factored Bank, Izzy chat and Shady Business, a synthetic transaction/anomaly simulator.
- Web and voice share a private PostgreSQL operational database. Customers, cards, transactions, interactions, transcripts, surveys and complaints are synthetic.
- External merchant, acquirer, Visa/VROL and real core-banking services are not connected. The prototype does not move money, issue a refund, submit a real chargeback or block a real card.
- The dataset has no card-network field, so treating linked card products as Visa is a **hackathon modeling assumption**, not a claim about the source data.

## Topic map

| Area | Pages |
|---|---|
| Real-world problem | [Real-world card disputes](Real-World-Card-Disputes) · [Definitions](Disputes-Fraud-Refunds-and-Chargebacks) · [Economic impact](Economic-Impact-of-Payment-Disputes) · [LATAM context](LATAM-Impact-and-Payment-Methods) |
| Issuer ecosystem | [Stakeholders](Stakeholders-and-Responsibilities) · [Visa classification](Visa-Classification-and-Codes) · [Issuer lifecycle](Visa-Issuer-Dispute-Lifecycle) |
| Project evidence | [Dataset overview](Dataset-Overview-and-Data-Dictionary) · [Synthetic baseline](Problem-and-Baseline) · [Complaint taxonomy](Complaint-Categories-and-Classifier-Taxonomy) |
| Experience design | [Personas](Customer-Personas) · [Value Proposition Canvases](Value-Proposition-Canvases) · [Dispute journey](Dispute-Experience-and-Journey) |
| Product and evaluation | [Izzy capabilities](Call-Agent-Capabilities) · [Requirements](Functional-and-Nonfunctional-Requirements) · [User stories](User-Stories) · [Metrics](Metrics-and-Prototype) |
| Engineering and operations | [Architecture](Solution-Architecture-and-Technology-Stack) · [AI decisioning](AI-Decisioning-and-Classification) · [System data and controls](System-Data-and-Controls) · [Operational database](Operational-Database-and-Bootstrap) · [Logs and traces](Application-Logs-and-Traces) · [Infrastructure costs](Infrastructure-Costs) |
| Reference | [Glossary and limitations](Glossary-and-Limitations) · [Research sources](Research-Sources) · [Document index](Project-Document-Index) |

## How to read the evidence

| Label | Meaning |
|---|---|
| **Synthetic-data finding** | Calculated from the supplied hackathon data; it is not national prevalence or production performance |
| **External evidence** | Published network, regulator, central-bank, multilateral or scientific evidence linked to its source |
| **Implemented** | Verified in the current repository or deployed design |
| **Mocked external action** | State exists in the demo, but no real third-party or financial action occurs |
| **Target** | Proposed acceptance threshold; not an achieved result |

## Headline evidence

### Real world

- Visa processed **106 million disputes globally in 2025**, 35% more than in 2019.
- Mastercard/Datos Insights forecasts **324 million chargebacks in 2028** and **22% volume growth in Latin America from 2025 to 2028**.
- Argentina's 2025 regulator report identifies unrecognized card purchases as the leading complaint concept; Mexico's CONDUSEF recorded 8,093 escalated complaints about unrecognized online purchases in 2025.

These sources use different definitions and denominators. See [Real-world card disputes](Real-World-Card-Disputes) before comparing them.

### Synthetic dataset

- **24,491 of 67,095 complaints (36.50%)** carry `Cargo no reconocido` or `Cobro indebido` labels.
- **5,605** of those complaints link to credit- or debit-card products; **2,825 (50.40%)** entered through the call center.
- The card-linked proxy has **20.62% SLA breach**, **70.40% open or in process**, and **14.81% repeat complainants**.
- The source lacks a dependable complaint-to-transaction link and has **0% populated complaint-to-origin-interaction linkage** for the proxy.

These are intake signals, not confirmed fraud, chargebacks or Visa conditions.

## Product principle

The model interprets language; the backend owns authority. A customer confirms the transaction and the allegation. Jev and OpenAI help interpret bounded or open language. Deterministic services scope data, rank transactions, validate evidence, select the supported Visa candidate, execute synthetic actions and persist authoritative state. Uncertainty, failure or customer choice can route to a human.
