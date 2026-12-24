---
name: clarity-script-error-release-triage
description: "Diagnose aggregate Clarity script-error and error-click trend changes around releases, browser versions and route changes without reading raw stack traces, recording content or private user data."
---

# Script error release regression review

## Workflow

1. Capture release chronology, exact route/browser/device scope, observation bounds, metric definitions and reporting coverage. Script error count and click-associated error can differ; separate occurrences from sessions with a flag.
2. Compare matched pre/post windows and comparable traffic volumes; account for rollout fraction, changed tracking, consent, bots, holidays and simultaneous releases. Calculate event intensity only with compatible base.
3. Find concentration in safe aggregate labels (route template, browser family, release version supplied). Do not include raw stack traces, query strings, IDs, form content or session recordings.
4. Use independently supplied sanitized logs or synthetic test evidence for reproducibility. Distinguish suspected regression, confirmed controlled reproduction and unknown mechanism. Do not automatically revert, deploy or alter scripts.
5. Draft a focused engineering handoff with one reproducible scenario, expected vs observed behavior, severity on actual task, rollback/correction decision criteria and post-fix verification.

## Deliverable

Return release/metric timeline, matched incidence/intensity table, evidence ladder, engineering hypothesis, safe repro requirements and validation criteria. Unknown errors not zero.

## Worked fictional example

Fictional release at Monday noon: script-error occurrences rise from 20 per 1,000 covered sessions to 180 per 1,500; intensities 0.02 and 0.12. This is sixfold events/session, not affected-user share. Concentration is in mobile checkout template. Ask for synthetic checkout on the changed component and sanitized aggregate error category; no stack/recording upload.

## Official references

- [Microsoft Learn: Export](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)
- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Microsoft Learn: Dashboard](https://learn.microsoft.com/en-us/clarity/insights/dashboard-features)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
