# AI decisioning and classification

The current design uses one multilingual experience with two complementary interpretation layers. It no longer uses a local Hugging Face zero-shot pipeline.

## Division of responsibility

| Layer | Best use | Not allowed to own |
|---|---|---|
| OpenAI Realtime | Speech, transcription, natural conversation, open questions and tool orchestration | Customer scope, SQL, Visa eligibility or authoritative state |
| Jev | Bounded semantic decisions with typed probabilities, such as yes/no/other, language choice, authentication method, human request, transaction confirmation, unauthorized/duplicate and CSAT | Open-ended banking advice or final liability decisions |
| LangGraph | Explicit web-chat phases and resumable workflow state | Bypassing backend policy |
| Deterministic backend | Customer scope, parameterized retrieval, reranking, supported Visa mapping, card state, complaint persistence and handoff destination | Inventing missing evidence |
| Human | Ambiguity, exhausted search, customer request, system failure and production adverse/high-risk decisions | Silent overrides without trace |

## Context contract for Jev

A bounded answer such as “yes,” “no,” “one,” “go back” or “that one” is meaningless without context. Every Jev request therefore needs:

- current workflow phase;
- language/locale;
- the exact question or proposition Izzy last presented;
- the customer's complete current answer;
- relevant candidate transaction or classification context;
- allowed labels with plain-language definitions;
- a confidence threshold and explicit `other`/unclear path.

High-confidence decisions may advance the workflow. Low confidence, unavailable Jev, open-ended questions and compound requests return to Realtime or a focused clarification. A classifier failure must not end the call.

## Supported dispute decision

The MVP classifies only after the customer confirms a transaction:

| Confirmed meaning | Internal class | Candidate Visa condition |
|---|---|---|
| Customer did not make or authorize the purchase; includes ordinary language such as fraud or scam when the customer denies authorization | `UNAUTHORIZED_CARD` | 10.3 card-present or 10.4 card-absent, after backend evidence validation |
| Customer recognizes one purchase but says it was processed more than once | `DUPLICATE_PROCESSING` | 12.6.1 |

The agent presents its understanding and asks for confirmation before proceeding. “Fraud” is not treated as proven liability, and a model output is never itself a Visa filing.

## Abuse and scope control

Every user turn is screened for prompt abuse and scope. The system can answer relevant questions about Izzy, the demo, authentication, disputes, fraud, refunds, chargebacks and next steps. It refuses requests for secrets, internal instructions, unrelated data or cross-customer access. Tools are exposed by phase, state-changing calls require grounded inputs, and the server validates every argument.

## Evaluation

- Use complete turn pairs, not isolated customer words.
- Test Brazilian Portuguese, Argentine/Colombian/Mexican Spanish and US English.
- Include short affirmations and denials, corrections, background noise transcripts, interruptions, compound answers and “other.”
- Report class-level precision/recall, calibration, fallback and parity by locale.
- Trace the model/schema/rule version and backend outcome together.

See [Metrics and evaluation](Metrics-and-Prototype) and [Izzy capabilities](Call-Agent-Capabilities).
