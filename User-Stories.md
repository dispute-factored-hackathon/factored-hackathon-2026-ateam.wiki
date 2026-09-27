# Call-center user stories

P0 supports the end-to-end prototype. P1 covers operational safety and continuity. P2 supports production governance.

## Call entry, language and routing

### US-01 P0 Describe the problem naturally

**As a cardholder, I want to explain the issue in ordinary language so that I reach the correct path without knowing Visa terms.**

- Preserve original words and identify possible urgency without declaring fraud.
- Allow the customer to ask for a human at any time.
- Carry collected context into the next step.

### US-02 P0 Choose and correct my language

**As a cardholder, I want to choose the language of service and correct the system if it misunderstands me.**

- Ask preferred language before relying on automatic detection.
- Show language candidates and confidence to the agent when useful.
- Clarify low confidence, mismatch or code-switching.
- Permit language change, interpreter/human request, slower pace and transcript correction.
- Never use accent to authenticate, infer nationality, score fraud or determine rights.

### US-03 P0 Prioritize active credential risk

**As a cardholder who fears continuing misuse, I want protection needs identified before ordinary case questions.**

- Tested urgent phrases enter protected routing.
- Protection remains separate from reimbursement and liability.
- Human can correct the route.

## Authentication

### US-04 P0 Verify without saying secrets aloud

**As a cardholder, I want to authenticate through a registered channel so that I never tell an agent my PIN, password, CVV or one-time code.**

- Use app confirmation, keypad-entered OTP or another approved factor.
- Human/model sees only result, assurance level and time.
- Caller ID and public/static facts are insufficient alone.
- Do not store authentication secrets in transcript, summary or logs.

### US-05 P0 Continue safely after verification failure

**As a caller who cannot complete normal verification, I want a human-assisted path that protects my information.**

- Transfer failed methods and accessibility/connectivity context, not secrets.
- Before verification, disclose no account data and perform no protected action.
- Offer an approved alternative path; repeated failures strengthen rather than weaken controls.

### US-06 P1 Step up only when risk requires it

**As a verified customer, I want extra verification only for sensitive actions.**

- Map each protected action to an assurance level.
- Step up a stale or anomalous session.
- Prevent a newly changed contact from immediately redirecting sensitive authentication or updates unless policy allows it.

## Understand and confirm

### US-07 P0 Tell the story once

**As a cardholder, I want my explanation preserved and summarized so that I do not repeat it after transfer.**

- Link original statement, editable summary and transcript provenance.
- Separate customer statement, system evidence and inference.
- Expose low transcription confidence and corrections.

### US-08 P0 Confirm the exact transaction

**As a cardholder, I want a privacy-safe candidate list so that the bank does not act on the wrong purchase.**

- Show masked instrument, date, amount, currency and normalized merchant.
- Abstain when no supported candidate exists.
- Record explicit confirmation before transaction-specific action.

### US-09 P0 Clarify an unfamiliar descriptor

**As a caller who may not recognize a merchant name, I want help identifying it before opening a fraud case.**

- Show allowed merchant/receipt context without unrelated data.
- Stop safely if customer recognizes purchase.
- Execute no unnecessary card control or dispute.

## Triage, protection and evidence

### US-10 P0 Receive a supported route

**As a support agent, I want a proposed allegation, Visa candidate and alternatives so that I ask the next useful question.**

- Separate allegation from Visa condition.
- Display confidence, support, conflicts and gaps.
- Low confidence clarifies or hands off.

### US-11 P0 Apply protection safely

**As a support agent, I want an approved reversible card control when ongoing misuse is plausible.**

- Check customer assurance, agent permission and policy.
- Show accepted, pending, completed, rejected or reconciled state.
- Make retries idempotent and confirm material action to customer.

### US-12 P0 Build evidence without fabrication

**As a dispute analyst, I want a condition-specific evidence checklist.**

- Separate present, missing, conflicting and unavailable evidence.
- Include source and freshness.
- Never invent authorization, EMV, merchant or Visa facts.

## Human handoff

### US-13 P0 Receive a usable handoff

**As a human agent, I want a concise summary so that I can continue without asking the customer to restart.**

- Include assurance level, selected/confirmed language, transcript quality, original request, confirmed transaction, alternatives, urgency, actions/results, evidence gaps, pending dependency, owner and next update.
- Exclude secrets and full card data.
- Expose provenance and uncertainty.
- Allow correction before accepting ownership.

### US-14 P0 Understand the transfer

**As a cardholder, I want to know why I am transferred, what follows me and whether I must remain on the line.**

- Explain reason and destination in plain language.
- Tell the customer what information transfers.
- Preserve context and offer reconnect if transfer fails.

### US-15 P1 Review sensitive decisions independently

**As a reviewer, I want evidence, policy, conflicts and actions together so that I can approve a high-risk recommendation responsibly.**

- Denial, suspected misuse, irreversible action, high-value ambiguity and exception require review.
- Initiator cannot self-approve configured dual-control actions.
- Record decision, edits, rationale and policy version.

## Updates, outcome and appeal

### US-16 P0 End the call with a clear plan

**As a cardholder, I want a case reference, owner, status, next action and update date before the call ends.**

- Perform read-back and confirm verified update preference.
- Never describe pending as complete.
- Link originating interaction and confirmed transaction.

### US-17 P1 Receive proactive updates

**As a cardholder, I want updates through my verified preferred channel so that I do not need to call for status.**

- Update at creation, material state/evidence/deadline change, final outcome and promised interval while pending.
- Omit sensitive details from SMS/email.
- Retry or use an approved alternate channel on delivery failure.
- Use confirmed language and provide a safe contact route.

### US-18 P1 Understand and appeal the outcome

**As a cardholder, I want a plain-language reason and appeal path.**

- Match authoritative decision and evidence considered.
- Require human approval for adverse messages.
- State appeal route, deadline and needed information.

## Prevent abuse

### US-19 P0 Restrict access to the active case

**As a customer and security owner, I want human and AI agents to access only necessary data and tools.**

- Role, purpose and case context determine access.
- Never expose full PAN, CVV, PIN, passwords or authentication secrets.
- Deny or alert unrelated search, bulk browsing and unapproved export.
- Model cannot expand its own or a human's permissions.

### US-20 P1 Detect and stop misuse

**As a security investigator, I want suspicious access and action detected quickly.**

- Monitor excessive lookups, unrelated customers, repeated overrides, unusual patterns, prompt injection and unapproved tools.
- Alerts identify actor, session, case, action and evidence.
- Authorized staff can revoke session, disable tool and activate kill switch while preserving evidence.

### US-21 P1 Reconstruct protected activity

**As an auditor, I want a tamper-evident history of who accessed or changed what and why.**

- Log reads, searches, recommendations, edits, approvals, tool calls and communications.
- Include actor/role, purpose, case, time, versions and result.
- Restrict and log audit access itself.

### US-22 P2 Improve service without rewarding unsafe speed

**As a product owner, I want journey metrics and guardrails.**

- Measure authentication completion/abandonment, language correction, transfer and repeat-story rates, handoff completeness, recontact, update delivery/comprehension and missed promises.
- Show wrong-match, unsafe action, override, appeal, fairness and abuse beside handling time.
- Compare matched cohorts and retain unresolved cases.

## End-to-end prototype scenario

1. Caller chooses Spanish and receives recording/AI notice.
2. Language detection agrees or asks for confirmation; accent is used only to monitor speech-recognition quality.
3. Customer confirms identity by app push or keypad-entered OTP; agent sees only the result.
4. Customer reports an unrecognized card-not-present purchase and confirms one ranked transaction.
5. System proposes `UNAUTHORIZED_CARD` and Visa 10.4, exposes gaps and recommends reversible protection.
6. Mock tool completes approved protection with an authoritative state.
7. Human reviewer receives the structured handoff, verifies evidence and accepts ownership.
8. Customer receives case reference and next-update date through a verified channel.
9. Audit view shows consent, assurance, provenance, edits, tool state and notification delivery without secrets.

Next: [Metrics and prototype](Metrics-and-Prototype)
