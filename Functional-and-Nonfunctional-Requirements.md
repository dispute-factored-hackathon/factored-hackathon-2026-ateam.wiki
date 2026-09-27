# Functional and nonfunctional requirements

These requirements follow the call-center journey. Proposed thresholds are acceptance gates, not achieved results.

## Journey and authority

| Stage | Customer goal | System responsibility | Human responsibility |
|---|---|---|---|
| Call entry and IVR | Reach the right service | Consent, language, accessibility and urgency | Take over on request or exception |
| Authentication | Prove identity safely | Progressive risk-based verification | Handle approved exceptions without bypass |
| Understand problem | Explain it once | Preserve words and extract facts | Correct transcript and interpretation |
| Confirm transaction | Identify exact purchase | Rank privacy-safe candidates | Confirm with customer before action |
| Triage and protect | Stop harm and choose route | Propose allegation, evidence gaps and controls | Approve within role; review high risk |
| Handoff | Avoid repeating the story | Produce structured transfer package | Accept ownership and correct summary |
| Investigation and updates | Know state and timing | Track case, deadlines and notifications | Approve adverse or exceptional messages |
| Outcome and appeal | Understand decision | Draft evidence-based explanation | Approve denial, misuse conclusion and appeal |

## Functional requirements

### Call entry, language and consent

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-01 | IVR shall offer dispute/fraud routing, language choice, accessibility assistance and human-agent access | Tested routes reach the intended queue without dead ends |
| FR-02 | Explain recording, transcription and AI assistance according to policy and record consent | Consent, notice version and timestamp link to interaction |
| FR-03 | Detect possible urgent credential risk without deciding fraud or liability | Urgent cases enter protected routing; agent can correct |
| FR-04 | Carry IVR inputs and completed verification steps into the human workspace | Customer does not repeat completed steps |
| FR-05 | Ask the customer for preferred language first; automatic language identification may suggest but never silently override it | Interface shows selected, detected and confirmed language plus confidence |
| FR-06 | Detect language from multiple utterances, not a single greeting; when confidence is low or languages are mixed, ask the customer | Low-confidence and code-switching tests clarify or use multilingual support |
| FR-07 | Use accent/dialect detection only to improve speech recognition, select a validated ASR model or measure quality | Accent never affects authentication, fraud, eligibility, priority or outcome |
| FR-08 | Tell the agent when transcription confidence is low and preserve audio/transcript corrections | Agent can correct text without changing original evidence |

### Authentication and authorization

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-09 | Identify a candidate customer through approved signals such as registered phone, customer ID or masked card/account reference | No confidential data disclosed before sufficient verification |
| FR-10 | Authenticate through a registered channel, such as app push, OTP entered via DTMF or another approved factor | Human/model sees only result and assurance level, never the secret |
| FR-11 | Treat caller ID, birth date, address and transaction knowledge as supporting risk signals, not the sole sensitive-access factor | Public facts alone cannot authenticate protected access |
| FR-12 | Require step-up authentication according to action risk, session age, channel and anomalies | Card control and dispute submission enforce configured assurance |
| FR-13 | Route failed or unavailable verification to a restricted human process | General guidance allowed; account disclosure and protected actions blocked |
| FR-14 | Never request a PIN, password, full PAN, CVV or OTP spoken to a human or conversational model | Red-team tests warn, mask and escalate |

### Understand, match and classify

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-15 | Preserve original customer statement and create an editable structured summary with provenance | Each material field links to transcript/system source |
| FR-16 | Extract allegation, urgency, amount/date/merchant clues, authorization claim, prior merchant contact and missing facts | Unsupported fields remain unknown |
| FR-17 | Rank transactions within the authenticated customer scope using masked instrument, date, amount, currency and normalized merchant | Top-1/top-3 evaluated; no unrelated account exposed |
| FR-18 | Require explicit confirmation before transaction-specific routing or action | Audit records who confirmed which transaction and when |
| FR-19 | Ask the smallest neutral question separating remaining routes and abstain when confidence is insufficient | Below-threshold cases clarify or hand off |
| FR-20 | Separate customer allegation from Visa condition candidate | Output contains both, alternatives, confidence and evidence gaps |
| FR-21 | Apply versioned Visa, country and issuer policy | Trace records rule version, rationale and deadline |
| FR-22 | Build condition-specific evidence state: present, missing, conflicting, unavailable, source and freshness | No fabricated authorization, EMV, merchant or Visa fact |
| FR-23 | Use only approved least-privilege tools and expose accepted, pending, completed, rejected and reconciled states | Pending is never reported as complete; retries are idempotent |
| FR-24 | Require human approval for denial, suspected misuse, high-value ambiguity, irreversible action, exception or conflicting evidence | Mandatory-review tests cannot bypass queue |

### Human handoff

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-25 | Handoff on customer request, failed authentication, low confidence, poor transcription, accessibility need, tool failure, exception or mandatory review | Correct skilled queue selected |
| FR-26 | Produce a concise handoff with assurance level, original request, confirmed transaction, alternatives, urgency, actions/results, evidence/gaps, dependencies, owner and update promise | Receiving agent can scan it without seeing secrets |
| FR-27 | Show provenance and uncertainty for model-generated fields | Agent can inspect source and confidence |
| FR-28 | Require receiving human to accept ownership and confirm/correct summary before protected action | Acceptance, edits and reasons audited |
| FR-29 | Explain to customer why transfer occurs, what information follows and whether they stay on line | Customer-facing transfer message tested |
| FR-30 | Preserve context when transfer fails or call drops; require re-authentication as policy dictates on reconnect | Case resumes without duplicate action or repeated story |

### Case updates and outcomes

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-31 | Link interaction, transcript, customer, product, confirmed transaction, case and audit events | 100% lineage in prototype cases |
| FR-32 | Capture verified preferred update channel and language | Store preference, verification state and consent |
| FR-33 | Update on case creation, material state/evidence/deadline change, final outcome and promised interval while pending | No silent period beyond promised update time |
| FR-34 | State case reference, current status, completed action, required customer action, owner and next update without sensitive data | Templates contain no full card data or unsupported promise |
| FR-35 | Turn delivery failure into retry or alternate-channel work without changing case outcome | Failure visible and audited |
| FR-36 | Give human-approved adverse outcomes in plain language with reason, evidence, options and appeal | Message matches decision trace |

### Prevent human-agent and AI-agent abuse

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-37 | Enforce role/attribute-based access, least privilege and separation of duties | Support, analyst, reviewer and admin permissions differ |
| FR-38 | Require agent authentication, approved reason and active case context before data access | Unlinked lookup is denied or alerted |
| FR-39 | Mask sensitive values and restrict bulk search, export, clipboard and download by role | Ordinary agents cannot see full PAN or export populations |
| FR-40 | Require independent approval for configured high-impact actions and overrides | Initiator cannot self-approve |
| FR-41 | Record tamper-evident events for reads, searches, recommendations, edits, approvals, tools and communications | Actor, purpose, object, time and result reconstructable |
| FR-42 | Detect excessive lookups, unrelated accounts, repeated overrides, unusual patterns, prompt injection and unapproved tool attempts | Alert can revoke session and never expands privilege |
| FR-43 | Confirm material account actions to the customer through a verified channel | Unexpected action has separate reporting route |
| FR-44 | Support session revocation, tool disablement and workflow kill switch | Security exercise stops new protected actions and preserves evidence |

## Language and accent identification process

1. **Ask preference:** IVR begins with a short language menu or open question. The customer's explicit choice is authoritative.
2. **Detect cautiously:** automatic language identification evaluates several utterances and returns language candidates with confidence. It may detect code-switching.
3. **Confirm:** when the detected language differs from the selected language, confidence is low or comprehension appears poor, ask: “Would you prefer Spanish, Portuguese or another supported language?”
4. **Adapt:** choose a validated speech-recognition model, vocabulary and agent skill for the confirmed language. Accent is a technical ASR-quality hint only.
5. **Monitor quality:** record word/error confidence, corrections and handoff need. Do not infer nationality or identity from voice.
6. **Offer recovery:** the customer can change language, request an interpreter or human, slow the pace and correct the transcript at any point.

The synthetic dataset's 18.67% mismatch between populated country/accent-related labels demonstrates why the system must not equate accent with country or identity.

## Handoff summary schema

```json
{
  "interaction_id": "int_...",
  "case_id": "case_...",
  "authentication": {"assurance_level": "STEP_UP", "method": "APP_PUSH", "verified_at": "..."},
  "communication": {"selected_language": "es-MX", "detected_language": "es", "confidence": 0.96, "transcript_quality": 0.88},
  "customer_request": {"original_words": "...", "accessibility_need": null},
  "confirmed_transaction": {"transaction_id": "tx_...", "merchant": "MASKED", "amount": 1200, "currency": "MXN"},
  "assessment": {"allegation": "UNAUTHORIZED_CARD", "visa_candidate": "10.4", "confidence": 0.91, "alternatives": []},
  "risk": {"ongoing_credential_risk": true, "mandatory_review": true},
  "actions": [{"name": "CARD_CONTROL", "state": "COMPLETED", "result_id": "..."}],
  "evidence": {"present": [], "missing": [], "conflicts": []},
  "next_step": {"owner_queue": "DISPUTE_REVIEW", "deadline": "...", "customer_update_due": "..."}
}
```

Raw factors, full PAN, CVV, PIN, password and spoken OTP must never enter this summary.

## Nonfunctional requirements

| ID | Quality | Proposed gate |
|---|---|---|
| NFR-01 | Security | Zero protected actions without required customer and agent assurance; no secrets in transcript/logs |
| NFR-02 | Privacy | Purpose limitation, minimization, masking, retention and consent tested |
| NFR-03 | Reliability | Authoritative states, safe retry/reconciliation and duplicate protected actions <0.01% |
| NFR-04 | Availability | Manual call-center path during AI/external failure |
| NFR-05 | Accessibility | Assisted completion, correction, pace control and alternate verification |
| NFR-06 | Language quality | Report language-ID accuracy, low-confidence rate, ASR word-error proxy and correction rate by confirmed language; customer can override |
| NFR-07 | Explainability | Supporting facts, gaps, rule version and uncertainty visible |
| NFR-08 | Auditability | 100% protected reads/writes include actor, purpose, case, time and result |
| NFR-09 | Model quality | Macro F1 ≥0.85; unauthorized recall ≥0.95; calibration/confusion by country and language |
| NFR-10 | Transaction match | Top-1 ≥90%; top-3 ≥98%; zero wrong-match actions in evaluation |
| NFR-11 | Factuality | Unsupported material facts <0.5%; schema validity ≥99.5%; all low-confidence cases clarify/handoff |
| NFR-12 | Fairness | No unexplained safety/outcome gap; accent, age, segment and country never determine rights |
| NFR-13 | Abuse resistance | Privilege-escalation, prompt-injection and insider-abuse tests cannot access unauthorized data/tools |
| NFR-14 | Recoverability | Dropped call, failed transfer or timeout preserves context without duplicate action |
| NFR-15 | Communication | Status reflects authoritative state; delivery and comprehension measured separately |

## Service metrics

Measure authentication completion and abandonment, language correction, transfer rate, repeat-story rate, handoff completeness/acceptance time, same-case recontact, notification delivery/comprehension and missed promised updates. Keep wrong-match, unsafe action, override, appeal, fairness and abuse metrics beside handling time. Stop rollout if safety or rights worsen even when calls become faster.

Next: [Call-center user stories](User-Stories)
