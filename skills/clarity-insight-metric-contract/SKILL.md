---
name: clarity-insight-metric-contract
description: "Reconcile Clarity insight counts, flagged-session incidence, page views, clicks and nonadditive metrics before presenting behavior analytics or comparing CRO indicators."
---

# Behavior metric denominator contract

## Workflow

1. Record source surface, exact project alias, filter set, observation window (include timezone), grouping grain and displayed metric definition. Confirm whether the number represents clicks, page views, sessions with a flag, users or another unit. Keep source wording and raw value; do not rename ambiguous fields.
2. Build a numerator/denominator ledger. Use flagged sessions divided by the matching session base only where the source explicitly provides both. Raw dead-click count divided by sessions is events per session, not percent of affected sessions. Distinguish page-level and session-level flags.
3. Check comparable filter/coverage and bot handling; if numerator and denominator use different scopes, report them separately. Missing values, parse failures and suppressed totals stay unknown. Do not combine distinct visitors across segments or average percentages mechanically.
4. When computing rate differences, label percentage points versus relative change, include actual bases, and retain uncertainty. A heuristic flag is a behavior clue, not verified frustration or a conversion loss.
5. Establish the simplest testable explanation and one next evidence requirement. Escalate measurement ambiguity before recommending a UI change.

## Deliverable

Return a metric ledger (name, source meaning, numerator, denominator, scope, calculation, value, caveat), rejected calculations, matched comparisons, one action and measurement dependency.

## Worked fictional example

Fictional dashboard A: 120 rage-click events and 1,000 eligible sessions. This is 0.12 events/session; it is not a 12% rage-session rate. If a verified separate field says 60 sessions were flagged, incidence is 6%. Dashboard B shows 30 flagged sessions among 500, also 6%, despite differences in event counts. Ask for aligned scope before any comparison.

## Official references

- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)
- [Microsoft Learn: Dashboard](https://learn.microsoft.com/en-us/clarity/insights/dashboard-features)
- [Microsoft Learn: Export](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
