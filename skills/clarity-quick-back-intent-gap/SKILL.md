---
name: clarity-quick-back-intent-gap
description: "Interpret Clarity quick-back signals by landing intent, referral/campaign context and page/navigation state; form testable content, performance or routing hypotheses."
---

# Quick-back and landing intent mismatch

## Workflow

1. Capture exact displayed quick-back definition/unit for this web project; Microsoft describes quick return behavior as a heuristic tied to short dwell time. Do not label all bounce or exit activity quick-back.
2. Match landing template, incoming source/medium, device, locale and time window. Verify campaign promise and destination using approved public marketing copy. Keep attribution and behavior grains separate.
3. Compute comparable flagged-session incidence only when both counts exist. If raw quickback-click counts differ from flagged sessions, report event intensity separately. Small volumes and redirect loops can distort comparison.
4. Build competing explanations: misleading promise, slow or erroring destination, legitimate quick lookup, wrong language/geo, expected navigation, cross-domain redirects. Tie each explanation to an independent aggregate or user-supplied test.
5. Prioritize one reversible evidence-led content/navigation change or synthetic QA. Define primary outcome (qualified completion, relevant next step) alongside quick-back proxy; never optimize the proxy alone.

## Deliverable

Return matched segment comparison, exact metric unit, campaign promise vs destination table, three competing hypotheses, one prioritized validation and a success/guardrail contract.

## Worked fictional example

Fictional paid segment: 90/600 sessions flagged quick-back (15%); organic 30/300 (10%) for the same mobile template and dates. Difference is 5 percentage points; not proof of paid traffic quality. The ad says free template, the destination opens a pricing page. Verify copy and redirect, then compare qualified template completions in a controlled test.

## Official references

- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Microsoft Learn: Intent](https://learn.microsoft.com/en-us/clarity/insights/user-intent-metrics)
- [Microsoft Learn: Export](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
