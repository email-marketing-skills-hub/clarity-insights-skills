---
name: clarity-event-funnel-proof
description: "Validate Clarity dashboard smart-event or funnel aggregates with exact event definitions, ordered progression, coverage and separate business outcome before proposing conversion changes."
---

# Smart event and funnel evidence contract

## Workflow

1. Verify that the project actually supplies the event/funnel feature and exact definitions. Record step predicates, order, session/window grain and coverage. Distinguish event count, unique step participants and eligible starting sessions; do not assume a vendor funnel matches another analytics system.
2. Build a step ledger with numerator, denominator and whether steps form a nested ordered population. Only calculate stage conversion/drop-off when source data guarantees comparable ordered progression. Otherwise report parallel event totals.
3. Validate event changes, duplicate events, optional branches, completed transaction/confirmation definition, device filters and time window. If cross-domain checkout is outside measurement, label coverage gap.
4. Pair with authorized aggregate business outcomes (accepted registrations/purchases) using compatible period and source description, without joining user data. Contradictory metrics need instrumentation QA, not forced reconciliation.
5. Prioritize one step hypothesis, synthetic happy-path and failure-path test, then matched baseline outcome. No recording retrieval, event edits, tagging instrumentation, or actual form submission.

## Deliverable

Return event dictionary, step denominator checks, funnel only if justified, instrumentation gaps, prioritized test and business outcome guardrail.

## Worked fictional example

Fictional ordered funnel: 500 eligible starts, 300 step-2 participants, 150 validated completions. Progression 60% then 50%; overall 30%. If “step-2” is 300 click occurrences not unique ordered participants, withhold both stage rates. Ask for ordered event definition and a sanitized synthetic checkout proof.

## Official references

- [Microsoft Learn: Dashboard](https://learn.microsoft.com/en-us/clarity/insights/dashboard-features)
- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Microsoft Learn: Faq](https://learn.microsoft.com/en-us/clarity/faq)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
