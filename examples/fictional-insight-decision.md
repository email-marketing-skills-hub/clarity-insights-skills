# Fictional evidence review: pricing-page behavior
All numbers are fabricated, not client data. No recordings, identifiers, private URLs, credentials or screenshots.

| Period / cohort | Covered sessions | Rage-flagged sessions | Dead-flagged sessions |
|---|---:|---:|---:|
| Baseline mobile | 500 | 100 | 55 |
| Baseline desktop | 500 | 25 | 20 |
| Current mobile | 800 | 160 | 72 |
| Current desktop | 200 | 10 | 8 |

Assume identical flag definitions, filters and mutually exclusive device groups. Baseline rage incidence = 125/1,000 = 12.5%; current = 170/1,000 = 17%. Mobile remains 20% and desktop 5%. The increase of 4.5 percentage points is due to device mix in this constructed example, not an established behavioral regression. Current rage/dead flags could overlap: total dead-flagged 80, rage 170; union 170–250 (17%–25%), not necessarily 250.

Mobile CTA anchor reach is 42% in the fictional aggregate map. This is a visibility opportunity proxy, not confirmed CTA exposures or lost conversions. An independent fictional synthetic test suggests a less prominent CTA. Proposed change: a clear mobile CTA summary. Primary metric: eligible trial starts with predetermined observation window; guardrail: error incidence and completed task rate. Do not claim a causal lift before a valid experiment.

## Export quality example
A sanitized fictional trailing-72h dashboard export and trailing-24h export at the same UTC time overlap. Avoid summing them. If a metric group reaches 1,000 rows, flag potential truncation; no pagination is documented. Include selected breakdowns and retrieval timestamp. Reject an attempted "all historical recordings" request: it is not this dashboard export nor a supported skill input.

## Handoff
- Descriptive facts, compatible bases, provider definitions, hypotheses and next human validation are separate.
- No identifying data, live changes or provider calls.
- Review provider/data-use permission and applicable consent before using any authorized aggregate in a host.
