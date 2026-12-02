# oss-risk-assessment

Independent security and privacy risk assessments of open-source software, written the way a GRC consultant would deliver them.

**Current assessment:** [Plausible Analytics Community Edition](assessments/plausible-ce/), a privacy-focused, self-hostable web analytics tool.

> Status: in progress. Phase 0 (engagement setup) and Phase 1 (foundations: [scoring scales](assessments/plausible-ce/methodology/risk-scoring.md), local lab, [scoping memo](assessments/plausible-ce/01-scoping-memo.md)) are done. See the [decision log](docs/decisions.md).

## What this assessment answers

Plausible says it is GDPR compliant without cookies or consent banners. This assessment tests that claim and the security of the system behind it, for the people who maintain it and the people who self-host it.

## Approach

| | |
|---|---|
| Client | The Plausible maintainers (independent assessment, no commercial relationship) |
| Law | GDPR |
| Risk method | 5×5 qualitative likelihood × impact, based on ISO 27005 |
| Primary framework | ISO 27001:2022 Annex A |
| Also used | OWASP ASVS (architecture, data protection, configuration), CISA Known Exploited Vulnerabilities |
| Decision matrices | Weighted, used to choose between alternative controls |

## Scope

**In scope:** the core data flow (tracking script → events API → ClickHouse → dashboard), data retention and deletion, release integrity, third-party dependencies, and the hosted service's public documents (reading only).

**Out of scope:** authentication and account management, hardening of individual installations, any testing of the hosted service, social engineering, denial of service.

## Rules of engagement

- Testing happens only on a local install of the Community Edition.
- No scanning or probing of plausible.io or anyone else's installation.
- Suspected vulnerabilities are reported privately to the maintainers before anything is published.

## Deliverables

| # | Deliverable | Status |
|---|---|---|
| 1 | [Scoping memo](assessments/plausible-ce/01-scoping-memo.md) | Done |
| 2 | [Data flow diagram](assessments/plausible-ce/02-data-flow-diagram.md) | Not started |
| 3 | [Threat model](assessments/plausible-ce/03-threat-model.md) | Not started |
| 4 | [Risk register](assessments/plausible-ce/04-risk-register.md) | Not started |
| 5 | [DPIA](assessments/plausible-ce/05-dpia.md) | Not started |
| 6 | [Control mapping](assessments/plausible-ce/06-control-mapping.md) | Not started |
| 7 | [Treatment roadmap](assessments/plausible-ce/07-treatment-roadmap.md) | Not started |
| 8 | [AI-use statement](docs/ai-use.md) | Started |

## Repository layout

```
assessments/plausible-ce/   the deliverables for this assessment
  methodology/              risk scoring scales and definitions
docs/                       decision log, AI-use statement
lab/                        how to run Plausible CE locally for the assessment
tools/                      supporting code (decision dashboard, later the dependency pipeline)
```
