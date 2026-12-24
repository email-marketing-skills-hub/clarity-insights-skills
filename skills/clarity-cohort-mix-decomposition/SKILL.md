---
name: clarity-cohort-mix-decomposition
description: "Explain changes in aggregate Clarity behavior rates by separating within-cohort rates from changes in device, source or page-template composition using compatible numerator and denominator."
---

# Cohort composition and Simpson effects

## Workflow

1. Choose mutually exclusive, collectively covered cohorts with aligned metric definitions, scope and time windows. If segmentation overlaps or totals missing, do not decompose into a claimed whole.
2. For each period calculate flagged-session incidence r_i = flagged_i/base_i and weight w_i = base_i/sum(base). Verify weighted sum matches supplied overall rate within rounding. Missing or capped groups stay explicit.
3. Use a descriptive bridge from baseline to current: within-cohort component = sum(w_baseline*(r_current-r_baseline)); mix component = sum((w_current-w_baseline)*r_current). This convention exactly decomposes the difference, but is not causal attribution.
4. Review residuals, changed definitions, bot/consent coverage, tiny cohorts and rounding. If denominator or membership changed, report not comparable.
5. Recommend action only for independently supported within-cohort friction or meaningful traffic mix shifts, with controlled follow-up. Never infer individual transitions.

## Deliverable

Return weighted cohort table, arithmetic reconciliation, mix/within decomposition convention and caveats, one next evidence-led decision. No personal data or user matching.

## Worked fictional example

Fictional baseline mobile 100/500=20%, desktop 25/500=5%, overall 12.5%. Current mobile 160/800=20%, desktop 10/200=5%, overall 17%. Within-cohort contribution is 0; mix contributes 4.5 percentage points. A worse aggregate does not mean mobile UX regressed. Review why traffic composition changed and test matched segments.

## Official references

- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Microsoft Learn: Dashboard](https://learn.microsoft.com/en-us/clarity/insights/dashboard-features)
- [Microsoft Learn: Export](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
