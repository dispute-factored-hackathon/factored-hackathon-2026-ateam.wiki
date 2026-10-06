# Disputes, fraud, refunds and chargebacks

## Core definitions

| Term | Plain-language meaning | Important distinction |
|---|---|---|
| **Dispute** | A customer's request for the issuer to investigate a transaction and, when permitted, seek correction or reversal | It begins with an allegation; it does not prove fraud or liability |
| **Fraud** | Unauthorized use or deception intended to obtain money, goods or credentials | Fraud is a possible cause of a dispute, not a synonym for every dispute |
| **Scam** | Deception that persuades a person to take an action, often authorizing a payment | An authorized scam may follow a different process from an unauthorized card purchase |
| **Refund** | Money voluntarily returned by the merchant through the commercial relationship | The merchant initiates it; it does not require a chargeback |
| **Chargeback** | A card-network reversal initiated through the issuer when the applicable condition, evidence and deadlines are satisfied | It is one possible downstream outcome of a dispute |
| **Provisional credit** | Temporary credit while an investigation continues, when law/policy requires or permits it | It is not a final decision or proof the claim succeeded |
| **First-party misuse** | An authorized person disputes a legitimate transaction through confusion or deliberate misuse | Never accuse automatically; descriptor confusion and family use must be investigated |

## Stakeholders

- **Cardholder/customer:** reports the problem, confirms the transaction and supplies relevant facts.
- **Issuer:** serves the cardholder, protects the account, investigates and opens the network case when justified. This is the team's role.
- **Merchant/service provider:** accepted the payment and may refund or provide fulfillment evidence.
- **Acquirer/processor:** serves the merchant and transports merchant-side evidence.
- **Visa/payment scheme:** defines network rules, condition codes, time limits and case exchange.
- **Receiving bank/wallet/fintech:** may be relevant when the event is a transfer or wallet payment rather than a card purchase.
- **Regulator/consumer-protection body:** defines or enforces local customer rights and escalation routes.
- **Support, operations, fraud and dispute teams:** receive the story, perform protection, gather evidence and decide/escalate.
- **Technology and data teams:** maintain identity, transaction, case, model, audit and observability systems.

## Major card allegations

| Customer language | Initial allegation | Possible route after confirmation and evidence |
|---|---|---|
| “I didn't make this,” “this is fraud,” “I was hacked” | Unauthorized card use | Visa 10.x; this MVP supports 10.3/10.4 |
| “I paid once but it appears twice” | Duplicate processing | Visa 12.6.1; supported by this MVP |
| “The amount/currency is wrong” | Processing error | Visa 12.x; outside the current MVP |
| “The order never arrived” | Merchant dispute | Visa 13.1; outside the current MVP |
| “I cancelled the subscription” | Cancelled recurring transaction | Visa 13.2; outside the current MVP |
| “The merchant promised a refund” | Credit not processed | Visa 13.6; outside the current MVP |
| “The ATM debited me but gave no cash” | Cash-dispensation problem | Visa 13.9; outside the current MVP |
| “I don't recognize this merchant name” | Descriptor confusion until investigated | Explain details first; stop safely if recognized |

## Why the workflow separates allegation from code

The same phrase can support different routes. “Fraud” may mean an unauthorized card purchase, a scam the customer authorized, an unfamiliar descriptor or a merchant dispute. “Charged twice” may be two separate purchases, one authorization hold plus one settled transaction, or true duplicate processing. The system therefore:

1. finds and confirms the exact transaction;
2. confirms what the customer says is wrong;
3. checks card environment and other available evidence;
4. proposes a supported Visa condition;
5. acts only through authoritative backend rules.

See [Real-world card disputes](Real-World-Card-Disputes), [Visa classification](Visa-Classification-and-Codes) and [Stakeholders](Stakeholders-and-Responsibilities).
