# System data and controls

## Authoritative component map

| Component | Current role | Authority boundary |
|---|---|---|
| Twilio + OpenAI Realtime | Connect the call, transcribe speech, generate voice and invoke phase-appropriate tools | Cannot choose customer scope, SQL or a final banking outcome |
| Web session + LangGraph | Preserve authenticated chat state and orchestrate the GUI journey | Cannot access another customer or bypass backend validation |
| Jev | Classify bounded turns using current question, phase, context and typed labels | Low confidence returns to clarification/Realtime; it does not own liability |
| Customer repository | Resolve registered phone or Factored ID to one active synthetic customer | No fuzzy identity match; lookup result fixes `customer_id` |
| Transaction repository and ranker | Execute parameterized customer-scoped filters, return up to ten and rerank | Rejected candidates remain excluded; model never runs SQL |
| Dispute policy service | Validate supported allegation and map card environment to Visa 10.3, 10.4 or 12.6.1 | Candidate route only; no real Visa filing |
| Card service | Block the linked synthetic card for confirmed unauthorized use | No block for duplicate processing alone; real processor not connected |
| Complaint repository | Persist a synthetic issuer complaint and lineage | No refund, provisional credit or network chargeback |
| Handoff service | Validate fixed destination and attempt telephone transfer | Destination is server-owned; web chat cannot initiate SIP transfer |
| Interaction/transcript/survey repositories | Record lifecycle, completed utterances and optional CSAT linked to `AGENT-IZZY` | Synthetic demo retention; real transcripts require redesign |

## Operational data and where it lives

| Data | Current source | Important fields for disputes |
|---|---|---|
| Customer | PostgreSQL `customers` seeded from MotherDuck | `customer_id`, registered phone, internal `document_number`/Factored ID, country, preferred language/accent, active state |
| Product/card | PostgreSQL products/cards | product ID/type, card link, status and last four digits |
| Transaction | PostgreSQL `transactions` | ID, customer/product, timestamp, amount/currency, merchant/descriptor, country/city, channel, type and card environment when available |
| Complaint | PostgreSQL `complaints` | ID, customer, affected product, confirmed transaction, allegation, candidate Visa condition, status, dates and origin interaction |
| Interaction | PostgreSQL `call_center_interactions` | channel/type, service agent, wait/duration, resolution, escalation, follow-up and sentiment fields |
| Transcript | PostgreSQL `call_transcripts` plus CloudWatch demo events | interaction, speaker, utterance, timing and derived intent/topic fields |
| Satisfaction | PostgreSQL `satisfaction_surveys` | interaction, survey type and 1–5 rating |
| Service agent | PostgreSQL `service_agents` | canonical `AGENT-IZZY`, type, languages, interactions and average CSAT |
| AI/operations trace | LangSmith and CloudWatch | call/chat correlation, phase, classifier context/result, tools, latency, errors and handoff state |

Private Aurora PostgreSQL is the shared operational store for web and voice. MotherDuck is a read-only source for the initial synthetic seed; SQLite/in-memory adapters remain test fixtures, not the deployed system of record.

## Identity boundary

- A registered telephone can supply language/accent context before authentication, but possession of the number is not silently accepted as identity.
- The caller chooses automatic registered-phone lookup or the six-digit **Factored ID** entered via DTMF.
- `document_number` is the internal database field; caller-facing language should say Factored ID.
- Web chat uses the signed browser session and does not ask again.
- The resolved backend session fixes `customer_id`; the model and browser cannot replace it.
- This is hackathon authentication and is not sufficient for a real bank.

## Minimum linked case

- customer, card product, confirmed transaction, originating interaction and transcript;
- original statement, confirmed allegation and candidate Visa condition;
- active search filters, rejected candidates and confirmation events;
- evidence present, missing or unavailable;
- synthetic card action, complaint state, owner and next step;
- model/schema/rule versions, confidence, tool results and human handoff state;
- optional satisfaction record linked to the interaction and `AGENT-IZZY`.

## Control rules

1. Preserve original customer language alongside normalized fields.
2. Never classify before the exact transaction is confirmed.
3. Never act on unauthorized or duplicate interpretation before customer confirmation.
4. Never announce success before the authoritative tool returns success.
5. Use idempotency for card block, complaint creation and survey updates.
6. Treat `other`, low confidence, contradictory evidence and repeated rejection as clarification or handoff.
7. Keep Visa, merchant and acquirer evidence explicitly unavailable rather than invented.
8. Treat accent, age, sentiment and country as experience/context fields, never liability or eligibility signals.

## Demo versus production

| Capability | Current demo | Production requirement |
|---|---|---|
| Authentication | Registered-phone or Factored ID lookup | Approved multifactor/risk-based bank authentication and recovery |
| Transactions | Synthetic PostgreSQL records | Live authorization/clearing ledger with governed access |
| Visa condition | Supported candidate mapping | Licensed current rules, complete evidence and specialist governance |
| Card block | Synthetic database state | Processor/core API, reconciliation, replacement and notifications |
| Complaint | Synthetic issuer record | Operational case management, regulatory SLAs, credit and appeal |
| Handoff | Fixed telephone transfer | Queue/skill routing, availability, ownership and recording controls |
| Transcript | Full synthetic demo transcript allowed | Consent, minimization, redaction, retention and restricted access |

See [Operational database and bootstrap](Operational-Database-and-Bootstrap), [AI decisioning](AI-Decisioning-and-Classification) and [Application logs and traces](Application-Logs-and-Traces).
