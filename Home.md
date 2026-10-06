# Agentic Visa dispute resolution for the call center

This wiki is the shared knowledge base for the Factored AI and Data Hackathon project. It explains the banking problem in plain language, records what the synthetic dataset shows, maps the issuer workflow and defines the proposed agentic system.

Start with the [central research document](Central-Research-Document) for the issuer-side problem statement, headline evidence, design principles, data priorities, evaluation gates and production boundary extracted from the September 2026 PDF.

## Project scope

- The team represents the **card issuer**, the bank that serves the cardholder.
- The product focuses on **Visa credit- and debit-card disputes received through the call center**.
- Every linked card is treated as Visa because the dataset has no network field.
- External bank, merchant, acquirer and Visa services are mocked. The prototype does not move real money, block a real card or file a real dispute.

## Topic map

| Area | Pages |
|---|---|
| Central research narrative | [Issuer-side Visa disputes](Central-Research-Document) |
| Understand the problem | [Definitions](Disputes-Fraud-Refunds-and-Chargebacks) · [Economic impact](Economic-Impact-of-Payment-Disputes) · [LATAM context](LATAM-Impact-and-Payment-Methods) |
| Understand the ecosystem | [Stakeholders](Stakeholders-and-Responsibilities) · [Visa classification](Visa-Classification-and-Codes) · [Visa lifecycle](Visa-Issuer-Dispute-Lifecycle) |
| Understand the evidence | [Dataset overview](Dataset-Overview-and-Data-Dictionary) · [Problem and baseline](Problem-and-Baseline) · [Complaint taxonomy](Complaint-Categories-and-Classifier-Taxonomy) |
| Design the experience | [Personas](Customer-Personas) · [Value Proposition Canvases](Value-Proposition-Canvases) · [Current journey](Current-Call-Center-Journey) · [Future journey](Future-Journey-with-Agentic-AI) |
| Build and evaluate | [Izzy agent capabilities](Call-Agent-Capabilities) · [Architecture and technology stack](Solution-Architecture-and-Technology-Stack) · [Infrastructure costs](Infrastructure-Costs) · [Operational database and bootstrap](Operational-Database-and-Bootstrap) · [System and data](System-Data-and-Controls) · [Requirements](Functional-and-Nonfunctional-Requirements) · [Metrics](Metrics-and-Prototype) · [User stories](User-Stories) · [Application logs](Application-Logs-and-Traces) |
| Check assumptions | [Glossary](Glossary-and-Limitations) · [Research sources](Research-Sources) · [Document index](Project-Document-Index) |

## Evidence labels

| Label | Meaning |
|---|---|
| **Synthetic-data finding** | Calculated from the hackathon data; not national prevalence |
| **External evidence** | Published research or official data linked in the source page |
| **Product decision** | A team choice, such as treating every card as Visa |
| **Hypothesis or target** | A proposed design or acceptance gate still requiring validation |

## Headline synthetic baseline

- **24,491 of 67,095 complaints (36.50%)** are `Cargo no reconocido` or `Cobro indebido`.
- **5,605** of those records link to credit- or debit-card products.
- **2,825 of 5,605 (50.40%)** enter through the call center.
- The card-linked proxy has **20.62% SLA breach**, **70.40% open or in process**, and **14.81% repeat complainants**.
- The dataset has **no reliable complaint-to-transaction link** and **0% populated complaint-to-origin-interaction linkage**.

These are intake signals, not confirmed fraud, chargebacks or Visa codes.

## Main product decision

The system assists the agent and exposes uncertainty. An LLM interprets customer language. Code ranks transactions. A classifier proposes an allegation and Visa family. Versioned rules validate eligibility. Tools return authoritative states. A human approves ambiguous, adverse, high-risk or irreversible outcomes.

Quantitative baselines come from the supplied synthetic dataset. Personas are constructed design tools, and proposed targets are not achieved outcomes.
