---
name: clarity-data-export-window-limit
description: "Review an authorized sanitized Microsoft Clarity Data Export API result or plan a secure bounded aggregate export contract; diagnose UTC rolling windows, three-dimension limit, quotas, row cap and missing coverage."
---

# Data Export API window, limits and completeness

## Workflow

1. Use only an already authorized sanitized aggregate extract or fictional fixture. Do not call an endpoint, request a JWT, inspect secrets or imply that Automations.app currently connects. Microsoft documents a project-admin-managed bearer token for its dashboard export; access is separate from permission to transfer or reuse.
2. Record the actual retrieval time, UTC, requested trailing duration and dimensions. Microsoft documents 1, 2 or 3 days relative to API call (24/48/72 hours), not arbitrary date-range history, and a ceiling of three breakdown dimensions. Daily quota is 10 requests per project, not per token or bot.
3. Document the 1,000-row nonpaginated response limit. At the cap, completeness is unproven; even below cap do not assume all displayed metric groups or filtered rows exist. No fabricated cursor, pagination, raw recording export or quota bypass.
4. Reconcile each metric group's schema and numeric/scoped denominator, preserving parse errors, unknown fields, bot handling and missing values. Sanitize URLs, referrers and labels; never ship query strings, IDs, or raw customer information. Do not sum rolling overlapping windows to create a week.
5. If authorized evidence is incomplete, recommend a narrower approved aggregate extract or alternate verified report prepared by the project owner; preserve daily quota, policy and consent. No background automation or network code.

## Deliverable

Return report evidence manifest with retrieval UTC, trailing window, dimensions, row counts/cap flags, metric/denominator coverage, overlapping-window check, quota/permission caveat and safe human next step.

## Worked fictional example

Fictional 72-hour snapshot at Dec 21 12:00Z and 24-hour at Dec 21 12:00Z overlap; never add them. A metric group returned 1,000 rows by URL×device×browser: mark potentially truncated, do not invent pagination. A 429 indicates quota exhaustion rather than zero behavior. Ask owner for a narrower sanitized report later; no token or extra call.

## Official references

- [Microsoft Learn: Export](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)
- [Microsoft Learn: Masking](https://learn.microsoft.com/en-us/clarity/clarity-masking)
- [Microsoft Learn: Terms](https://clarity.microsoft.com/terms)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
