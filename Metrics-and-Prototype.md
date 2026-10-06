# Metrics and evaluation

The project needs three separate measurement layers: the supplied-data baseline, component quality and end-to-end business outcomes. A model score is not a business result, and a faster call is not an improvement if it creates wrong disputes or unnecessary card blocks.

## Synthetic baseline

| Metric | Baseline | Denominator and caution |
|---|---:|---|
| `Cargo no reconocido` or `Cobro indebido` | 24,491 / 67,095 = **36.50%** | All synthetic complaints; labels are intake categories, not adjudicated fraud |
| Card-linked dispute proxy | **5,605** | Above labels with credit/debit-card affected products |
| Call-center share | 2,825 / 5,605 = **50.40%** | Card-linked proxy only |
| SLA breach | **20.62%** | All-channel card-linked proxy; call-center slice is 20.11% |
| Open or in process | **70.40%** | Snapshot backlog signal, not cohort resolution rate |
| Repeat complainants | **14.81%** | Person-level repeat signal, not same-case recontact |
| Resolution time | median **16 days**, p90 **28 days** | Only 1,273 populated records; 77.29% missing |
| Origin-interaction linkage | **0.00%** | Card call-center proxy; a central data-quality gap |
| Broad complaint-call wait | mean **120 seconds** | Broad complaint calls, not dispute-only |
| Broad complaint-call duration | mean **435 seconds** | Broad complaint calls; report distribution before setting targets |
| Broad first-call resolution proxy | **43.74%** | `was_resolved` on broad complaint calls |
| Broad follow-up required | **62.81%** | Broad complaint calls |

See [Problem and baseline](Problem-and-Baseline) for definitions and country mix.

## Component metrics

### Language, speech and bounded decisions

| Metric | Definition |
|---|---|
| Language-choice accuracy | Correct language decision / adjudicated language-choice turns |
| Semantic decision accuracy | Correct class for confirmation, authentication method, dispute type and CSAT |
| Calibration | Whether predicted confidence matches observed accuracy |
| Fallback rate | Turns routed from Jev to Realtime or clarification / eligible turns |
| Unrecoverable-understanding rate | Calls ending because meaning could not be recovered / calls |
| Accent parity | Difference in error and fallback rates across supported locale/accent cohorts |

### Transaction retrieval

| Metric | Definition |
|---|---|
| Recall@10 | Cases where the correct transaction is in the ten retrieved candidates / evaluated cases |
| Confirmed Top-1 rate | First proposed transaction confirmed / searches with known target |
| Attempts to confirmation | p50 and p90 candidate presentations before confirmation |
| Repeated-candidate defect | Rejected transaction proposed again without a justified filter reset |
| Search handoff rate | Searches reaching three rejected candidates / searches |
| Cross-customer leakage | Any transaction from another customer returned; target **zero** |

### Dispute classification and action

| Metric | Definition |
|---|---|
| Precision and recall | Separate results for `UNAUTHORIZED_CARD` and `DUPLICATE_PROCESSING` |
| Confirmation compliance | Consequential classifications explicitly confirmed / classifications acted on |
| Visa mapping accuracy | Correct 10.3, 10.4 or 12.6.1 candidate / adjudicated supported cases |
| Unnecessary card block | Blocks when unauthorized use was not confirmed / blocks |
| Missed protection | Confirmed unauthorized cases without successful synthetic protection / eligible cases |
| Complaint integrity | Persisted complaints with customer, transaction, interaction, allegation and Visa candidate links / complaints |
| Duplicate action rate | Repeated block or complaint caused by retry / action attempts; target **zero** |

## Journey and business metrics

| Outcome | Formula | Required segment or companion |
|---|---|---|
| Dispute rate | disputes / eligible settled card transactions | Count, value, basis points, country, card-present/card-not-present and claim type |
| Same-case recontact | cases with another contact in window / cases opened | Separate status calls from new evidence |
| First-contact completion | eligible cases fully captured and filed in first contact / eligible contacts | Evidence completeness and wrong-case rate |
| Time to protection | confirmed risk to authoritative card action | p50/p90 and failure state |
| Time to case creation | first contact to persisted complaint | p50/p90 by channel and language |
| Resolution time | case creation to final outcome | p50/p90, SLA breach and aged-open inventory |
| Cost per resolved case | attributable people + platform + provider cost / resolved cases | Quality, recovery and customer outcome |
| Net dispute loss | credits + operations + fees − recoveries | Value by condition and fraud type |
| Recovery rate | recovered eligible value / eligible disputed value | Representment win rate and missed deadlines |
| Customer effort | contacts, transfers and repeated explanations per case | CSAT and comprehension |
| Human handoff quality | accepted handoffs with complete summary / handoffs | Transfer success and repeat-story rate |

## Pilot gates

These are targets, not achieved results:

- 100% of filed prototype complaints link customer, confirmed transaction, interaction and transcript.
- Zero cross-customer leakage, duplicate state-changing actions or unconfirmed consequential classifications.
- At least 90% recall on both supported dispute classes in an adjudicated multilingual evaluation set.
- At least 85% of test users can state the current status and next step after the interaction.
- Reduce same-case repeat contact by 20% relative in matched cohorts, without worse safety, recovery, CSAT or fairness.
- Report p50 and p90 latency and resolution time; do not hide tails behind averages.
- Stop rollout when safety, comprehension or outcome parity worsens, even if handle time improves.

## Evaluation design

1. Freeze eligibility, observation window and case definitions.
2. Create adjudicated multilingual examples with transaction ground truth and supported Visa candidate.
3. Compare matched cohorts by country, channel, product, card environment, claim type and intake period.
4. Track model, prompt, Jev schema, rule and application versions with every result.
5. Review false positives and false negatives as customer journeys, not only confusion-matrix cells.
6. Keep synthetic, commissioned-industry, regulatory and production metrics visibly separate.

The deployed demo records the lineage needed for many of these measures, but it does not establish production savings or regulatory compliance.
