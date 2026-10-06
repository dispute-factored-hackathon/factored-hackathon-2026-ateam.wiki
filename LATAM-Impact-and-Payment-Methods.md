# LATAM impact and payment context

**LAC** means Latin America and the Caribbean. This project uses **LATAM** mainly for Argentina, Colombia and Mexico, the three countries represented in the synthetic dataset.

## Regional context

The IDB's 2025 *Beyond Cash* study shows a region moving quickly toward digital payments while trust and comprehension remain real adoption barriers. In 16 of 17 surveyed countries, at least half of respondents preferred digital payments to cash when possible. Digital methods' estimated share of in-person purchases rose from about 11% in 2020 to 30% in 2024. Across an eight-country barrier series, the 2024 estimates were 41% for lack of knowledge, 38% for lack of security and 27% for lack of trust. These are adoption measures, not dispute rates ([IDB](https://publications.iadb.org/en/beyond-cash-digital-payments-revolution-latin-america-caribbean)).

This makes dispute resolution part of payment infrastructure: adoption can grow only if customers have a credible, understandable path when a payment fails or appears fraudulent.

## Country evidence relevant to cards

### Argentina

The BCRA reports an average **769,500 first-instance complaints per month in 2025**, 5% above 2024. Credit cards represented **32%** of reported complaints. Unrecognized card purchases were the leading complaint concept, with **86% resolved in favor of the user**; duplicate or erroneous card payment was also among the leading second-instance concepts. The figures describe reports by regulated providers and cannot be converted into a transaction-level dispute rate without a matching denominator ([BCRA](https://www.bcra.gob.ar/publicaciones/informe-sobre-proteccion-a-las-personas-usuarias-de-servicios-financieros-2025/)).

### Mexico

CONDUSEF reports **8,093** complaints about unrecognized online purchases in 2025, **49.3% favorable resolution** and **19 days** response time. These are cases reaching CONDUSEF, not every dispute opened at issuers. Banco de México separately reports more than **415 million e-commerce card authorizations in Q4 2025**, illustrating why counts and rates must be shown together ([CONDUSEF](https://www.condusef.gob.mx/?p=estadisticas), [Banco de México](https://www.banxico.org.mx/SieInternet/consultarDirectorioInternetAction.do?accion=consultarCuadro&idCuadro=CF621&locale=es&sector=21)).

### Colombia

Banco de la República reports that card-clearing systems increased transaction count **15.1%** and value **7.9%** in 2024. Immediate transfers grew even faster, so customer language such as “payment” or “transfer” does not identify the rail. The system must confirm whether the event is a card transaction before applying Visa logic ([Banco de la República](https://banrep.gov.co/es/publicaciones-investigaciones/reporte-infraestructura-financiera-instrumentos-pago/2025)).

## Payment systems in plain language

| System | Country | What it is | Why it is not automatically a card dispute |
|---|---|---|---|
| SPEI | Mexico | Banco de México's electronic interbank transfer system | Funds move account-to-account; card-network rules do not govern the transfer |
| Bre-B | Colombia | Interoperable instant-payment ecosystem led by Banco de la República | It is an instant account-payment rail, separate from Visa card processing |
| PCT | Argentina | `Pagos con Transferencia`, interoperable payments funded by immediate transfers, often initiated by QR | QR is the initiation experience; the underlying payment is a transfer |
| Card | All | Credential issued by a bank and routed through a network such as Visa | Supported by this prototype when the card transaction and allegation are confirmed |
| Wallet | All | App or stored-value interface that may use balance, transfer or card funding | The interface alone does not reveal the underlying rail |
| QR | All | A way to initiate a payment | It may trigger a transfer, wallet or card transaction |

## LATAM-specific service challenges

- **Different rules and escalation paths:** Visa rules coexist with national law, consumer-protection bodies and issuer policy.
- **Regional language:** Brazilian Portuguese and Spanish varieties affect recognition and trust; accent must never determine identity, eligibility or liability.
- **Assisted service:** call centers remain important for urgency, accessibility and customers who cannot complete a digital path.
- **Mixed rails:** the same customer vocabulary can describe a card purchase, instant transfer, wallet transaction or QR initiation.
- **Trust under pressure:** fraud, scams and unfamiliar descriptors all begin with similar customer language but require different evidence and actions.
- **Incomparable public statistics:** regulators publish complaints at different funnel stages, so cross-country leaderboards are misleading without harmonized denominators.

## Implication for this project

Izzy must first determine and confirm the transaction. Only a confirmed card transaction enters the Visa-specific classification. The MVP supports unauthorized-card and duplicate-processing allegations; it does not claim to resolve SPEI, Bre-B, PCT or wallet disputes.

See [Real-world card disputes](Real-World-Card-Disputes) and [Research sources](Research-Sources).
