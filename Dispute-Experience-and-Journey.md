# Dispute experience and journey

This page combines the earlier “current” and “future” journey pages. The former target journey is now partly implemented, so maintaining two competing maps caused drift.

## Real-world issuer journey

```mermaid
flowchart LR
    A[Notice a problem] --> B[Reach the issuer]
    B --> C[Authenticate]
    C --> D[Explain the issue]
    D --> E[Find and confirm the transaction]
    E --> F[Confirm the allegation]
    F --> G[Protect and collect evidence]
    G --> H[Create and route the case]
    H --> I[Investigate and update]
    I --> J[Outcome, explanation and appeal]
```

| Stage | Customer need | Issuer work | Frequent failure |
|---|---|---|---|
| Notice | Understand an unfamiliar charge | Make descriptors and transaction details intelligible | A legitimate purchase looks fraudulent |
| Reach | Find a fast, accessible channel | Route urgency and language | Long wait or inaccessible menu |
| Authenticate | Prove access without oversharing | Apply secure, risk-based authentication | Repeated questions or weak controls |
| Explain | Tell the story once | Preserve original words and identify missing facts | Narrative is compressed into the wrong category |
| Find | Identify the exact transaction | Retrieve and rank customer-scoped candidates | Exact-amount search or wrong match |
| Confirm allegation | Distinguish unauthorized, duplicate, scam and merchant problem | Ask one discriminating question at a time | “Fraud” is treated as a final finding |
| Protect/evidence | Stop further exposure and provide relevant evidence | Separate immediate protection from liability | Premature block or missing evidence |
| Create/route | Receive a reference and owner | Persist linked case and select the valid route | Call, transaction and complaint are disconnected |
| Investigate/update | Know status and next step | Gather external evidence and meet deadlines | Silence causes repeat contacts |
| Outcome | Understand decision and options | Explain evidence, credit, recovery and appeal | Technical language reduces trust |

## Implemented demo journey

```mermaid
flowchart TD
    A[Phone call or authenticated web chat] --> B{Channel}
    B -->|Phone| C[Load profile locale or confirm inferred language]
    C --> D[Choose registered phone or Factored ID]
    B -->|Web| E[Use signed customer session]
    D --> F[Authenticated synthetic customer]
    E --> F
    F --> G[Customer describes the transaction]
    G --> H[Retrieve up to 10 and deterministically rerank]
    H --> I[Present Top-1 by phone or up to 3 in GUI]
    I --> J{Customer confirms?}
    J -->|No| K[Ask for one useful detail and update filters]
    K --> H
    J -->|Three rejections| L[Human handoff path]
    J -->|Yes| M{Confirm problem}
    M -->|Unauthorized| N[Visa 10.3 or 10.4 candidate]
    M -->|Duplicate| O[Visa 12.6.1 candidate]
    M -->|Unclear| P[Ask one clarifying question]
    P --> M
    N --> Q[Block linked synthetic card]
    Q --> R[Create synthetic complaint]
    O --> R
    R --> S[Reference, status and complaints-page next step]
    S --> T[Optional CSAT and interaction closure]
```

## Channel differences

| Concern | Telephone | Web chat |
|---|---|---|
| Language | Registered phone loads profile locale/accent; unknown phone uses country code as a hint and asks preference | Uses authenticated profile language |
| Authentication | Caller deliberately chooses automatic registered-phone lookup or six-digit Factored ID through DTMF | Existing signed web session; no repeated authentication |
| Candidate presentation | One transaction at a time | Up to three customer-scoped candidates |
| Human support | SIP transfer to configured destination when available | Provides the configured phone path; no live SIP transfer inside chat |
| Interaction record | Call-center interaction and transcript | Web Chat interaction and transcript |

## Moments that require explicit confirmation

1. The exact transaction before classification.
2. Unauthorized use or duplicate processing before any consequential action.
3. Complaint filing after the read-back.
4. Optional satisfaction score before it changes the agent metric.

The customer can correct or clear transaction filters, ask for repetition, change language or request a human. Izzy should ask a question only when it expects the customer to answer next; it should not append new instructions after the question.

## What remains outside the demo

- Production-grade authentication and account recovery.
- Live authorization, EMV, 3-D Secure, merchant, acquirer and Visa/VROL evidence.
- Real provisional credit, refund, chargeback, card replacement and notification delivery.
- Broader dispute families such as non-receipt, cancelled recurring transactions and wrong amount.
- Formal adverse-decision and appeal workflow.

## Handoff package

A receiving person should get the selected language, authentication assurance, original customer statement, confirmed transaction, active filters, rejected candidates, confirmed allegation, proposed Visa condition, actions already completed, failures and the next recommended step. This avoids making the customer repeat the story.

Next: [Izzy capabilities](Call-Agent-Capabilities) · [System data and controls](System-Data-and-Controls)
