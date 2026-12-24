---
name: clarity-consent-coverage-discontinuity
description: "Identify whether a change in Clarity aggregate behavior trends plausibly reflects consent, masking, tracking or retention discontinuity rather than UX change; prescribe privacy-preserving measurement triage."
---

# Consent and coverage discontinuity diagnosis

## Workflow

1. Capture measurement chronology from approved nonpersonal documentation: project scope, consent/banner release, tag version and coverage or privacy policy changes. Do not inspect real recordings, raw data, individual consent state or private screenshots.
2. Record exact aggregate denominators and available data per period, page/device/region and known coverage limitations. A drop in tracked sessions or flags may reflect changed eligibility, not behavior in the underlying visitor population.
3. Compare approved aggregate traffic measures with separate conversion outcomes at aligned periods. Note source differences and avoid assuming untracked visitors behave like tracked visitors; no attempt to recover missing personal information.
4. Review whether masking changes affect future collection and whether older material could remain under documented retention. Never infer that masking retroactively deletes past data or that all sensitive data is reliably covered; avoid URL path/parameter examples containing personal IDs.
5. Draft measurement QA and human privacy-review requirements. Do not disable consent, weaken masking, identify people, reconstruct records, change tags, or use forbidden data for CRO. Report legitimate discontinuity as such before recommending UX tests.

## Deliverable

Return time-aligned evidence/coverage ledger, comparable cohort vs missing data assessment, privacy review blockers, cautious interpretation and measurement plan. Keep consent and privacy choices owner-controlled.

## Worked fictional example

Fictional after consent release, Clarity tracked sessions fell 1,000→600 and flagged sessions 80→42 (8%→7%). The observed subset changed; neither fall proves site improvement. A separate aggregate checkout completion count remained 100. Confirm lawful consent and tracking coverage, then compare compatible cohorts without attempting to re-identify excluded traffic.

## Official references

- [Microsoft Learn: Masking](https://learn.microsoft.com/en-us/clarity/clarity-masking)
- [Microsoft Learn: Retention](https://learn.microsoft.com/en-us/clarity/setup-and-installation/data-retention)
- [Microsoft Learn: Faq](https://learn.microsoft.com/en-us/clarity/faq)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Microsoft Learn: Terms](https://clarity.microsoft.com/terms)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
