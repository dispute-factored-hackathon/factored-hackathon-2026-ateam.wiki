# Real-world card disputes: problem, evidence and metrics

Card disputes are not one problem. They are a controlled investigation that begins with a customer's allegation, connects it to a specific transaction, determines what evidence is available, protects the customer when necessary and only then selects a network route. A dispute may involve third-party fraud, duplicate processing, a merchant-service failure, descriptor confusion or a legitimate purchase that the customer initially did not recognize.

This distinction matters: **a dispute is the investigation; fraud is one possible cause; a refund is initiated by the merchant; and a chargeback is a network-governed reversal available only when its rules and evidence support it.**

## Why the problem is economically material

| Signal | Finding | What it means | Scope and caveat |
|---|---:|---|---|
| Visa disputes | **106 million in 2025**, **35% more than 2019** | Intake and evidence operations must absorb sustained growth | Global VisaNet count; not a LATAM estimate ([Visa, 2026](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/dispute-resolution-services.html)) |
| Chargeback forecast | **324 million in 2028**, **24% growth from 2025** | Traditional manual workflows face growing scale pressure | Mastercard-commissioned Datos Insights research across the US, UK, Brazil and Australia ([Mastercard, 2025](https://www.mastercard.com/us/en/news-and-trends/Insights/2025/2025-global-chargebacks-outlook.html)) |
| LATAM chargeback forecast | **22% volume growth, 2025–2028**; **US$8.49B** forecast value in 2028 | The region is not a secondary edge case | Industry forecast, not regulatory reporting; definitions follow the study ([Mastercard/Datos Insights](https://www.mastercard.com/sea/en/news-and-trends/Insights/2025/what-s-the-true-cost-of-a-chargeback-in-2025.html)) |
| Issuer processing cost | **US$9.08–US$10.32 per disputed transaction** | Small operational inefficiencies compound at scale | Study average for financial institutions, not a LATAM salary model ([Mastercard/Datos Insights](https://www.mastercard.com/sea/en/news-and-trends/Insights/2025/what-s-the-true-cost-of-a-chargeback-in-2025.html)) |
| Digital purchase mix | **63%** of merchant transactions in the study | Card-not-present evidence and descriptor clarity become central | Surveyed merchants; not a population estimate for all LATAM commerce ([Mastercard, 2025](https://www.mastercard.com/us/en/news-and-trends/Insights/2025/2025-global-chargebacks-outlook.html)) |

The disputed amount is only one cost. Issuers also incur contact-center time, investigation and evidence work, provisional-credit funding, missed-recovery risk, card replacement, compliance work, repeat contacts and customer attrition. Merchants and acquirers face evidence preparation, fees, reversed revenue and monitoring exposure. Customers face uncertainty, unavailable funds, repeated explanations and the risk that a compromised credential remains active.

## Why cards remain important in LATAM

The region is digitizing rapidly, increasing both the value of reliable redress and the volume of transactions that may need investigation. The IDB reports that in 16 of 17 surveyed Latin American and Caribbean countries at least half of respondents preferred digital payments to cash when possible. It also estimates that digital methods' share of in-person purchases rose from about **11% in 2020 to 30% in 2024**. At the same time, its eight-country evidence identifies lack of security (**38%**), knowledge (**41%**) and trust (**27%**) as material adoption barriers in 2024. These are adoption-barrier indicators, not dispute rates ([IDB, *Beyond Cash*, 2025](https://publications.iadb.org/en/beyond-cash-digital-payments-revolution-latin-america-caribbean)).

Country evidence reinforces the operational relevance:

| Country | Current evidence | Design implication |
|---|---|---|
| Argentina | Financial providers recorded an average **769,500 first-instance complaints per month in 2025**, 5% above 2024. Credit cards represented **32%** of complaints; unrecognized card purchases were the leading complaint concept, and **86%** of those cases were resolved in the user's favor. Duplicate or erroneous card payment was also among the five leading second-instance complaint concepts. | The workflow must distinguish unauthorized and duplicate claims, preserve evidence and explain status clearly. ([BCRA, 2025 report](https://www.bcra.gob.ar/publicaciones/informe-sobre-proteccion-a-las-personas-usuarias-de-servicios-financieros-2025/)) |
| Mexico | CONDUSEF recorded **8,093** complaints about unrecognized online purchases in 2025, with **49.3% favorable resolution** and **19-day** response time. Its 2025 state-level reporting also shows unrecognized transfers and purchases as recurring leading causes. | Card-not-present search, exact transaction confirmation and transparent timelines are material service problems. ([CONDUSEF statistics](https://www.condusef.gob.mx/?p=estadisticas)) |
| Colombia | Card-clearing systems' transaction count rose **15.1% in 2024**, while value rose 7.9%. Faster growth expands the absolute surface for service, fraud and processing-error cases even when the dispute rate is stable. | Monitor dispute counts and rates together; raw counts alone can confuse payment growth with deteriorating quality. ([Banco de la República, 2025](https://banrep.gov.co/es/publicaciones-investigaciones/reporte-infraestructura-financiera-instrumentos-pago/2025)) |

The figures above are not directly comparable. Argentina reports provider complaints, Mexico reports cases reaching CONDUSEF, Colombia reports payment activity, and the global network studies use their own samples and definitions. Their common message is directionally useful: card usage and dispute workload are economically meaningful, but local denominators and procedures must be preserved.

Academic evidence also supports treating complaint experience as a business outcome. A peer-reviewed Brazilian study of **3,339 customers** who had complained about online purchases found that interpersonal treatment improved perceptions of service recovery and that satisfaction with complaint handling strongly influenced trust in the retailer's website; trust was in turn associated with repurchase intention and word of mouth ([dos Santos & Fernandes, 2011](https://doi.org/10.1590/S1807-76922011000300002)). It is not a card-dispute prevalence study, but it supports measuring explanation quality, perceived fairness and continuity—not only processing time.

## The operational failure modes

1. **Wrong transaction:** a vague merchant name, approximate amount or unfamiliar descriptor is linked to the wrong purchase.
2. **Wrong allegation:** “fraud,” “scam,” duplicate processing and merchant non-performance are treated as synonyms.
3. **Premature action:** a card is blocked or a case is filed before the customer confirms the transaction and problem.
4. **Missing evidence:** authorization, card-present/card-absent, merchant, delivery, refund and network-state evidence is absent or contradictory.
5. **Broken continuity:** the call, transcript, transaction, complaint and later review are not linked, so the customer repeats the story.
6. **Missed deadline or promise:** operational queues and unclear ownership reduce recovery and trust.
7. **Unsafe automation:** model confidence is treated as authority instead of a signal for deterministic validation or human review.
8. **Poor regional fit:** language, accent, connectivity, accessibility and country-specific consumer rules are ignored.

## Metrics that can stand on their own

A single count rarely explains performance. Each metric needs a numerator, denominator, cohort, time window and segment.

| Outcome | Metric and formula | Guardrail or companion metric |
|---|---|---|
| Demand | Dispute rate = eligible disputes / eligible settled card transactions | Report count, value and basis points by country, card-present/card-not-present and claim type |
| Financial loss | Net dispute loss = customer credits + operations + fees − recoveries | Recovery rate, representment win rate and prevented fraud loss |
| Customer effort | Same-case repeat-contact rate = cases with another contact in window / cases opened | First-contact resolution, transfer rate and repeat-story rate |
| Speed | Median and p90 time from first contact to protection, case creation and final resolution | SLA-breach rate and aging by case state; never report only the mean |
| Transaction search | Confirmed Top-1 match rate; attempts to confirmation | Wrong-match escapes and handoff after three rejected candidates |
| Classification | Precision, recall and confusion matrix for unauthorized vs duplicate | Abstention, human correction and performance by language/accent |
| Evidence | Cases complete at first submission / cases filed | Rework, invalid filing and missing-evidence reasons |
| Automation | Straight-through completion / eligible cases | Unsafe-action rate, reversal rate and human override rate |
| Card protection | Confirmed compromised cards blocked correctly / confirmed compromised cards | Unnecessary block rate and time to block |
| Operations | Cost per resolved case and productive minutes per case | Quality, recovery and customer outcomes; handling time alone is unsafe |
| Trust | CSAT and next-step comprehension | Complaint escalation, appeal and abandonment rates |
| Reliability | Successful authoritative tool actions / attempted actions | Duplicate action, timeout, reconciliation and degraded-mode rates |

For this project, production-like improvement means better resolution **without** more wrong matches, false fraud classifications, unnecessary card blocks, invalid Visa routes, language disparities or hidden handoffs. See [Metrics and prototype](Metrics-and-Prototype) for the synthetic baseline and evaluation gates.

## Evidence discipline

- Network and commissioned industry studies are useful for scale and directional trends, but they are not substitutes for an issuer's own denominator.
- National complaint sources measure different stages of the escalation funnel.
- The hackathon dataset is synthetic; its percentages characterize the supplied data only.
- A customer statement is an allegation, not proof of fraud or liability.
- Visa rules and local law change. Production decisions require the current licensed rules, local legal review and issuer policy.

Next: [Definitions](Disputes-Fraud-Refunds-and-Chargebacks) · [LATAM context](LATAM-Impact-and-Payment-Methods) · [Problem and baseline](Problem-and-Baseline)
