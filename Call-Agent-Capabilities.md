# Izzy agent capabilities

Izzy is the issuer-side dispute agent for the Factored Bank demonstration. The telephone channel guides a caller from language selection through synthetic identification, transaction retrieval, dispute classification and complaint creation. The authenticated web-chat channel reuses the same dispute domain without asking the customer to identify again.

> **Demo boundary:** Izzy uses synthetic customers, cards, transactions and complaints. It does not authenticate a real bank customer, move money, issue a refund, submit a chargeback to Visa/VROL or block a real card.

## Capability summary

| Capability | Current behavior | Authority |
|---|---|---|
| Receive a telephone call | Twilio routes SIP media to OpenAI Realtime; a signed webhook starts the AWS worker | Implemented |
| Handle authenticated web chat | Streams multilingual replies, presents up to three transaction options and reuses the call workflow for classification, card protection, complaint filing and CSAT | Implemented |
| Choose language and regional wording | A registered phone uses the profile's saved language/accent without a redundant question; an unknown phone uses its country code as an unverified hint and asks for confirmation | Implemented; switching remains available at any time |
| Identify the caller | Offers automatic registered-phone lookup or six-digit Factored ID entry through the telephone keypad | Implemented with synthetic data; not secure banking authentication |
| Understand open speech | OpenAI Realtime transcribes and interprets natural Portuguese, Spanish or English speech | Implemented |
| Make bounded decisions | Jev classifies choices such as language, authentication method, transaction confirmation, dispute type and satisfaction rating when confidence is sufficient | Implemented with fallback behavior |
| Search transactions | Retrieves up to ten customer-scoped candidates, ranks them and speaks only the top candidate | Implemented |
| Refine a search | Adds, edits or clears merchant, approximate amount, currency, date, country, city, channel and transaction-type filters | Implemented |
| Classify the dispute | Distinguishes an unauthorized card transaction from duplicate processing after the transaction is confirmed | Implemented for the MVP scope |
| Propose a Visa condition | Maps grounded evidence to Visa 10.3, 10.4 or 12.6.1 | Implemented as an issuer-review candidate |
| Protect the card | For an unauthorized transaction, blocks the linked synthetic card and reports only its last four digits | Implemented in the demo backend |
| File a complaint | Creates a synthetic complaint with the selected transaction and candidate Visa code | Implemented in the demo backend |
| Transfer to a human | A caller can request a person at any active stage; the backend validates and attempts a fixed SIP transfer | Implemented when the destination is configured and is not the caller's own number |
| Collect feedback | Requests an optional whole-number satisfaction rating from 1 to 5 and updates interaction metrics | Implemented |
| Record the interaction | Creates and updates call-center interaction, transcript and survey records over the call lifecycle | Implemented |
| Explain its role | Answers relevant questions about Izzy, the demonstration, identification, disputes, fraud and next steps | Implemented |
| Prevent misuse | Screens prompt abuse, limits available tools by phase, scopes data to the authenticated synthetic customer and keeps actions server-owned | Implemented |

## Customer journey

```mermaid
flowchart TD
    A[Incoming SIP call] --> B{Registered phone?}
    B -->|Yes| C[Load saved language and regional accent]
    B -->|No| D[Infer locale from calling code]
    D --> E{Keep or change language?}
    C --> F{Authenticate by registered phone or Factored ID?}
    E --> F
    F -->|Phone| G[Verify calling number]
    F -->|Factored ID| H[Collect six digits with keypad]
    G --> I[Authenticated synthetic profile]
    H --> I
    I --> J[Ask what transaction has a problem]
    J --> K[Retrieve up to 10 and rerank]
    K --> L[Speak Top-1 candidate]
    L -->|No, plus more detail| M[Update filters and rerank]
    M --> K
    L -->|No, three candidates exhausted| N[Human handoff]
    L -->|Yes| O{What is wrong?}
    O -->|Not authorized| P[Visa 10.3 or 10.4]
    O -->|Charged twice| Q[Visa 12.6.1]
    O -->|Unclear| R[Ask one clarifying question]
    R --> O
    P --> S[Block linked synthetic card]
    S --> T[File synthetic complaint]
    Q --> T
    T --> U[Ask optional CSAT 1–5]
    U --> V[Close interaction]
```

The caller can explicitly request a human at any active stage. Silence, noisy or incomplete audio, repeated invalid document input, exhausted transaction guesses and selected system failures also lead to a controlled fallback rather than an invented answer.

### Web-chat variation

The `/agent` page receives the customer from the authenticated web session and therefore does not repeat telephone language detection or synthetic identification. A chat can start from the Izzy menu or directly from a transaction's **Report** action. The server accepts only transactions belonging to that customer.

The chat uses a LangGraph workflow and the same backend services as the telephone agent. It searches only card purchases, offers no more than three customer-scoped matches, requires explicit selection and confirmation, maps supported claims to the same Visa candidate codes, blocks only the linked synthetic card for grounded unauthorized claims, and files a complaint only after the customer agrees. Interaction, transcript and satisfaction records use channel `Web Chat`. Live human SIP transfer is telephone-only; web chat offers the configured phone line instead.

## Language and voice behavior

Izzy supports three languages:

- Brazilian Portuguese, with `pt-BR` as the default for Brazil;
- Latin American Spanish, with regional handling for Argentina (`es-AR`), Colombia (`es-CO`) and Mexico (`es-MX`), plus `es-419` elsewhere in Latin America;
- US English (`en-US`) as the default outside supported Portuguese- and Spanish-speaking contexts.

When the complete calling number matches one active synthetic profile, Izzy uses that profile's saved language and regional accent, greets the caller and proceeds directly to authentication-method choice. This lookup supplies conversation preferences only; it does not authenticate the person. The available profile choices are American English, Brazilian Portuguese, Argentine Spanish, Colombian Spanish and Mexican Spanish.

When the number is unknown or ambiguous, its country calling code provides only an unverified locale hint. Izzy states the inferred language, asks whether to continue and then proceeds to authentication. The caller may change language or regional accent at any time in either path.

## Identification and privacy controls

Izzy never treats possession of the calling telephone as proof of identity. The caller chooses one of two synthetic paths:

1. **Phone lookup:** after the caller explicitly chooses phone authentication, the backend verifies the exact calling number in the customer repository. A pre-call match used for language selection is not authentication.
2. **Factored ID:** the caller types the six-digit Factored ID using DTMF, presses `#` to submit and may press `*` to clear the entry. Internally this resolves the synthetic `document_number`; Izzy does not use that database term with the caller.

Factored ID digits remain server-owned. They are not repeated aloud, placed in prompts, included in summaries or written to application logs. Failed lookup is limited to three attempts before handoff. These controls reduce exposure in the demonstration but do not constitute production-grade multifactor authentication.

## Transaction retrieval and ranking

Izzy asks the caller to describe whatever they remember. Supported clues include:

- merchant name or card-statement descriptor;
- approximate amount rather than exact-value-only matching;
- currency;
- date or date range, including relative dates such as “yesterday”;
- country and city;
- channel, such as online or point of sale;
- transaction type.

The backend—not the language model—performs customer-scoped retrieval. It returns at most ten candidates and deterministically reranks them against all collected clues. Only the top result is spoken. Izzy tells the caller which filters are active and allows a filter to be corrected, removed or cleared.

When a candidate is rejected, Izzy asks for one useful missing detail before searching again. The rejected transaction remains excluded so the system does not repeatedly suggest the same purchase. After three rejected candidates, it stops guessing and initiates the human-handoff path.

## Dispute classification and Visa codes

Classification begins only after the caller confirms the transaction. The MVP handles two scenarios:

| Customer meaning | Internal class | Candidate Visa condition | Additional action |
|---|---|---|---|
| “I did not make or authorize this purchase” | `UNAUTHORIZED_CARD` | 10.3 for card-present evidence or 10.4 for card-absent evidence | Block linked synthetic card and file complaint |
| “I recognize one purchase, but it was charged more than once” | `DUPLICATE_PROCESSING` | 12.6.1 | File complaint; do not suggest a card block |

Ambiguous statements, both claims at once or missing card-environment evidence produce a focused clarification. The language model does not choose a final liability outcome. Trusted backend rules validate the evidence and map it to a candidate code. A candidate code is not proof of fraud, a liability decision or a Visa chargeback submission.

## Actions and human handoff

For a grounded unauthorized-card classification, the backend attempts a reversible block of the linked synthetic card. Izzy reports only the card's last four digits and never claims success unless the tool confirms it. Duplicate processing does not trigger or suggest card blocking because it does not, by itself, indicate that the card is compromised.

Complaint creation stores the customer, confirmed transaction, allegation, candidate Visa condition, lifecycle status and interaction linkage. Izzy reads the complaint reference and `In Review` status only after persistence succeeds. No refund or provisional credit is issued.

Human handoff is available when:

- the caller explicitly asks for a human, operator, attendant or specialist;
- document identification exhausts its allowed attempts;
- three transaction candidates are rejected;
- the system reaches a configured controlled-failure path.

Izzy states during the opening that a human operator may be requested at any time. The `request_human` control remains available across language, authentication, transaction search, classification and satisfaction phases.

The server owns the destination number and refuses a transfer back to the same caller number. When transfer is unavailable, Izzy says so plainly rather than pretending that a person answered.

## Safety and control model

The AI interprets language; it does not own banking authority. Controls include:

- one workflow phase stored by the server for each call;
- only the tools valid for the current phase are exposed to the model;
- consequential tool calls require grounded caller speech and validated arguments;
- the model cannot directly query SQL, select another customer or invent transaction records;
- numeric transaction filters are validated before retrieval;
- explicit confirmation is required before classification;
- prompt-abuse and out-of-scope requests receive bounded responses;
- no action is announced before the backend confirms its result;
- repeated uncertainty ends in clarification or handoff, not silent guessing.

## Observability and performance

Each call has a `call_id` that connects:

- the signed webhook and asynchronous Lambda worker;
- Realtime connection and response events;
- completed customer and Izzy transcripts;
- language and identification transitions;
- transaction filters, ranking attempts and confirmation;
- classification, candidate Visa code, card action and complaint result;
- human-handoff state and CSAT.

CloudWatch stores structured operational events with short retention, while LangSmith captures AI workflow traces and evaluation runs. See [Application logs and traces](Application-Logs-and-Traces) for access and query examples.

Izzy also exists as the canonical `AGENT-IZZY` row in PostgreSQL `service_agents`. Alembic creates the initial row and every AWS database bootstrap idempotently verifies it, so a missing record is repaired without resetting an existing agent's accumulated metrics. Calls and web chats link their interaction, transcript and optional satisfaction survey to that record. Creating an interaction increments `total_monthly_interactions`; a valid 1–5 rating recalculates `avg_csat`.

The voice Lambda uses a published `live` alias with AWS Lambda SnapStart. This reduces runtime initialization without provisioned concurrency, scheduled warmers or always-on compute. It does not eliminate SIP routing, OpenAI acceptance, secret retrieval, database or first-model-response latency.

## Current limitations

- The supported dispute scope is limited to unauthorized-card and duplicate-processing claims.
- Identification is intentionally synthetic and is not safe for a real bank.
- Transactions, card blocks, complaints, ratings and handoffs use demonstration data and integrations.
- Visa/VROL, merchants, acquirers, external evidence, provisional credit and refund rails are not connected.
- The browser `/agent` experience is implemented, but live SIP human transfer remains telephone-only and active chat workflow state is still process-local.
- Private Aurora PostgreSQL is deployed and shared by voice, web chat and the web application. MotherDuck supplies the initial synthetic sample; new demo activity remains in PostgreSQL.

Related pages: [Dispute experience and journey](Dispute-Experience-and-Journey), [Solution architecture and technology stack](Solution-Architecture-and-Technology-Stack), [Operational database and bootstrap](Operational-Database-and-Bootstrap), [Visa classification and codes](Visa-Classification-and-Codes), [Functional and nonfunctional requirements](Functional-and-Nonfunctional-Requirements), and [System data and controls](System-Data-and-Controls).
