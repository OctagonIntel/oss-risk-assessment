# Decision log: Phase 0, engagement setup

Decisions made before the assessment started, with the reasoning behind each. Recorded with the decision dashboard in [`tools/decision-log/`](../tools/decision-log/).

## WP 0.1 Target system

**Question:** Which open-source system will you assess?

**Decision:** Plausible CE

Weights: 0 = ignore, 5 = critical. Scores: 1 = poor fit, 5 = strong fit. Total = Σ weight × score, maximum 115.

| Criterion | Weight | Plausible CE | Umami | Cal.com | Twenty CRM | Mattermost |
|---|---|---|---|---|---|---|
| GDPR depth | 5 | 3 | 2 | 5 | 5 | 3 |
| Manageable scope | 5 | 4 | 5 | 1 | 2 | 1 |
| Runs locally | 3 | 4 | 5 | 3 | 3 | 3 |
| Threat surface | 3 | 3 | 2 | 5 | 4 | 5 |
| Public evidence | 4 | 4 | 2 | 4 | 3 | 5 |
| Career signal | 3 | 4 | 2 | 4 | 3 | 4 |
| **Weighted total** | | **84** | 70 | 82 | 77 | 76 |

**Reasoning:** Plausible scores 84 against Cal.com's 82, so the matrix barely separates them. Its lead comes entirely from manageable scope: at 4–6 hours a week I can understand Plausible's architecture in about two weeks, while Cal.com's monorepo and integrations would take most of the engagement. If the scope weight drops from 5 to 4, Cal.com wins (81 against 80). The choice therefore rests on my time budget, and I would revisit it if I could give 10+ hours a week.

Plausible processes little personal data, so the DPIA will centre on one question: is the hashed, daily-salted visitor identifier personal data under GDPR Art. 4(1) and Recital 26? Dashboard user accounts are the other personal data. A low-risk conclusion is acceptable if the reasoning holds up.

## WP 0.2 Client framing

**Question:** Who is the report written for?

**Decision:** The project's maintainers

**Reasoning:** Writing for the maintainers keeps this an independent assessment of the software, rather than a fictional company's view of it. With no real client risk appetite, I will state a reference appetite as an explicit assumption.

Anything that looks like a vulnerability goes to the maintainers privately through their published security contact first.

The maintainers have no obligation to act, so recommendations are written as improvements with effort estimates, plus guidance for people who self-host.

## WP 0.3 Jurisdiction

**Question:** Which privacy laws bind the client?

**Decision:** GDPR (EU)

**Reasoning:** GDPR only. Plausible's company and hosted service are in the EU, and its main selling point is GDPR compliance without consent banners, so GDPR is the law that tests its central claim. POPIA is left out to keep the analysis deep rather than broad; it could become an appendix later.

Roles: whoever self-hosts the Community Edition is the controller for their visitors' data, and Plausible receives none of it, so there is no processor relationship. On the hosted service, the website owner is the controller and Plausible is the processor. The DPIA covers the self-hosted case and notes where the hosted case differs.

## WP 0.4 Risk scoring method

**Question:** How will you score risks?

**Decision:** 5×5 qualitative

**Reasoning:** Each risk is scored likelihood (1–5) × impact (1–5). Likelihood is anchored to evidence: how easily the weakness can be exploited, and whether it is known to be exploited (CISA KEV) for dependency risks. Impact is the highest of four dimensions: confidentiality, integrity, availability, and privacy harm to the people being tracked. Bands: 1–4 low, 5–9 medium, 10–16 high, 20–25 critical.

I chose qualitative scoring over FAIR because I don't have the loss data FAIR needs, and invented numbers would look precise without being accurate.

The known weakness of 5×5 matrices is that they multiply ranks as if they were measurements, and that very different risks end up with the same score. I limit this by defining every level in concrete terms, writing a reason for every score, and flagging risks that sit on a band boundary.

## WP 0.5 Where decision matrices are used

**Question:** Besides the target choice, where else will you use a weighted decision matrix?

**Decision:** Control selection

**Reasoning:** I use a weighted decision matrix only where a risk has two or more realistic controls. For example, for dependency risk: pinned versions with automated update PRs, against continuous SBOM monitoring. Criteria and weights: risk reduction (highest), implementation effort for maintainers, burden on people who self-host, and any side effect on privacy.

The default treatment for every other risk is to mitigate. Accepted risks are documented with a reason.

## WP 0.6 Scope

**Question:** What is in scope?

**Decision:** Core data flow; Backups and retention; CI/CD and release integrity; Hosted service (public docs only); Third-party dependencies

**Reasoning:** In scope:
- the core data flow: tracking script → events API → ClickHouse → dashboard
- data retention and deletion
- release integrity: how container images and releases are built and published
- third-party dependencies: SBOM, KEV and EPSS
- the hosted service's public documents (privacy policy, DPA, sub-processor list), reading only

These follow the personal data, which is where the GDPR questions are.

Out of scope: authentication and account management, hardening of individual installations, any testing of the hosted service, social engineering, and denial of service.

## WP 0.7 Frameworks

**Question:** Which frameworks will you map to?

**Decision:** OWASP ASVS; ISO 27001:2022 Annex A; CISA KEV catalogue

**Reasoning:** ISO 27001:2022 Annex A is the primary framework. It gives the register a control vocabulary that GRC employers recognise.

OWASP ASVS covers only the chapters on architecture, data protection and configuration. I don't use the authentication chapters because authentication is out of scope.

CISA KEV ranks the dependency vulnerabilities that are actually being exploited above those that only score high on CVSS.

ISO 27005 is cited as the basis of the risk method, without claiming formal conformance.

## WP 0.8 Deliverables

**Question:** What will the engagement produce?

**Decision:** Scoping memo; Data flow diagram; Threat model; Control mapping; Treatment roadmap; AI-use statement; DPIA; Risk register (without a heatmap)

**Reasoning:** _Not written yet_

## WP 0.9 Time budget

**Question:** How much time can you commit?

**Decision:** 4–6 hours a week (about 8 weeks)

**Reasoning:** _Not written yet_

## WP 0.10 Repo name

**Question:** What will the new repo be called?

**Decision:** oss-risk-assessment

**Reasoning:** _Not written yet_
