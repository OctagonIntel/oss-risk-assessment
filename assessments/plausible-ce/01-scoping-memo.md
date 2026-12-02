# Scoping memo

**Engagement:** Independent security and privacy risk assessment of Plausible Analytics Community Edition
**Version assessed:** v3.2.2 (community-edition commit `5ce37d8`), see [lab/VERSION.md](../../lab/VERSION.md)
**Date:** 2 December 2026
**Status:** Final

## Purpose of the assessment

Plausible describes itself as privacy-friendly analytics that is GDPR compliant without cookies or consent banners. This assessment tests that claim, and the security of the system behind it, for people who run the Community Edition themselves.

It answers three questions:

1. Does the self-hosted Community Edition process personal data, and if so, is that processing proportionate and well protected under GDPR?
2. Which security and privacy risks does a default self-hosted install carry, and how serious are they on a defined scale?
3. Which improvements would reduce those risks most for the least effort, for the maintainers and for self-hosters?

## Client and audience

The client is the Plausible maintainers. The assessment is independent: there is no commercial relationship, no access to internal systems, and no obligation on the maintainers to act.

A second audience is anyone who self-hosts the Community Edition and wants to know what risks they take on.

Recommendations are therefore written as improvements with effort estimates, plus practical guidance for self-hosters, not as compliance demands.

## System description

Plausible CE runs as three containers, started with Docker Compose from the upstream [community-edition](https://github.com/plausible/community-edition) repository.

| Component | Image | Role | Stores |
|---|---|---|---|
| `plausible` | `ghcr.io/plausible/community-edition:v3.2.2` | Elixir/Phoenix web app: serves the tracking script, receives events, runs the dashboard | Temporary files and generated data on a local volume |
| `plausible_db` | `postgres:16-alpine` | Application database | User accounts, sites, settings, API keys |
| `plausible_events_db` | `clickhouse/clickhouse-server:24.12-alpine` | Analytics database | Page views and events, with hashed visitor identifiers |

The core data flow is:

1. A website embeds Plausible's tracking script.
2. A visitor's browser loads the script from the Plausible server and sends an event for each page view.
3. The server derives a visitor identifier by hashing details of the request with a salt that changes daily, and stores the event in ClickHouse.
4. The site owner views aggregated statistics in the dashboard.

Optional integrations are configured through environment variables: email delivery (SMTP or an email API), Google Search Console, and IP geolocation databases.

In the lab, only the web app is reachable, on `127.0.0.1:8000`. The two databases are reachable only inside the Docker network.

## In scope

| Area | What is assessed |
|---|---|
| Core data flow | Tracking script → events API → ClickHouse → dashboard, including what personal data each step handles |
| Retention and deletion | What is kept, for how long, and how sites, users and events are deleted |
| Release integrity | How releases and container images are built, published and verified |
| Third-party dependencies | Software bill of materials, known exploited vulnerabilities (CISA KEV) and exploit likelihood (EPSS) |
| Hosted service documents | Privacy policy, data processing agreement and sub-processor list for plausible.io, reading only |

## Out of scope

- Authentication and account management (login, sessions, password reset, two-factor authentication)
- Hardening of individual self-hosted installations beyond the default configuration
- Any testing of the hosted service at plausible.io
- Social engineering
- Denial of service

## Rules of engagement

- All testing happens on my own local install of the Community Edition, bound to `127.0.0.1`.
- No scanning, probing or testing of plausible.io or anyone else's installation.
- Suspected vulnerabilities are reported privately to the maintainers first, through `security@plausible.io` as their [security policy](https://github.com/plausible/analytics/blob/master/SECURITY.md) asks, before anything about them is published.
- No real personal data is used in the lab. Test accounts use made-up details.

## Assumptions

- **Version:** the assessment covers v3.2.2. Upstream backports security fixes only to the latest major.minor version, so findings may not apply to later releases. Any finding is rechecked against the current release before it is reported.
- **Deployment:** a default install following the community-edition README, run behind TLS on a public domain. The lab runs on plain HTTP on localhost, so transport-security findings are reasoned from the documentation, not observed.
- **Configuration:** optional integrations are off unless a risk depends on one. Where it does, the risk states which integration.
- **Roles:** the self-hoster is the controller for their visitors' data. With the Community Edition, Plausible receives none of that data, so there is no processor relationship.
- **Evidence:** conclusions rest on public source code, documentation and behaviour observed in the lab. I have no access to the maintainers' internal processes, so anything about them is marked as unverified.

## Reference risk appetite

The maintainers have not stated a risk appetite, so this assessment assumes one, based on the [risk scoring scales](methodology/risk-scoring.md):

- Low risks (1–4) are accepted without treatment.
- Medium risks (5–9) are accepted only with a written reason.
- High (10–16) and critical (20–25) risks need treatment.
- Because Plausible sells itself on privacy, a medium risk whose impact comes from the privacy column also needs treatment.

## Evidence sources

| Source | Used for |
|---|---|
| [plausible/analytics](https://github.com/plausible/analytics) source code (AGPL-3.0) | Data flow, hashing, retention and deletion logic |
| [plausible/community-edition](https://github.com/plausible/community-edition) repository and wiki | Deployment, default configuration, upgrade process |
| Local lab install (v3.2.2) | Observed behaviour, stored data, container configuration |
| Plausible's public documentation and data policy | Stated design and privacy claims |
| plausible.io privacy policy, DPA and sub-processor list | Hosted-service comparison in the DPIA (reading only) |
| CISA KEV catalogue, EPSS and NVD | Dependency vulnerability likelihood |
| GDPR (Art. 4, 5, 25, 32, 33, 34, 35; Recital 26) and EDPB guidance | DPIA and privacy impact |
| ISO 27001:2022 Annex A, OWASP ASVS | Control mapping |

## First observations to test

These come from reading the default configuration. They are not findings yet: each needs evidence and a score before it enters the risk register.

- The default `compose.yml` sets the PostgreSQL password to `postgres`, and ClickHouse runs without user setup. Both databases are reachable only inside the Docker network by default, so the question is what happens if a self-hoster exposes them.
- Registration and email verification are controlled by environment variables. The defaults decide who can create accounts on a public install.
- The visitor identifier relies on a daily-rotating salt. Whether that makes it anonymous or only pseudonymous is the central DPIA question.

## Timeline

| Phase | Work | Target |
|---|---|---|
| 1. Foundations | Scoring scales, lab, this memo | 15 December 2026 |
| 2. Discovery | Data flow diagram, dependency scan, retention, release integrity, hosted service documents | 29 December 2026 |
| 3. Analysis | Threat model, risk register, DPIA, control mapping, control selection | 19 January 2027 |
| 4. Reporting | Treatment roadmap, private disclosure if needed, AI-use statement, final report | 31 January 2027 |
