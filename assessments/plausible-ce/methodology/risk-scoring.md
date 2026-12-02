# Risk scoring scales

Score = likelihood × impact. Method based on ISO 27005; no formal conformance is claimed.

## Ground rules

- **Time horizon:** Within 12 months
- **Whose impact counts:** Whichever of the two is harmed more (the self-hoster or the visitors being tracked)
- **Borderline scores:** Pick the level the evidence best supports, and write why

12 months is long enough to cover at least one Plausible release cycle, and short enough that a likelihood still means something. EPSS gives a 30-day probability, so I use it as an anchor, not as the measure itself.

Impact is judged for whoever is harmed more: the self-hoster (an ISO 27001 view) or the visitors being tracked (the GDPR view). A privacy product can harm visitors even when the operator loses nothing.

Borderline calls go to the level the evidence supports, with the reason written down and the risk flagged as borderline, as set out in [WP 0.4](../../../docs/decisions.md#wp-04-risk-scoring-method).

## Likelihood

| Level | Name | Definition | Non-attack risks |
|---|---|---|---|
| 1 | Rare | Needs conditions unlikely within 12 months: the attacker already has server or admin access, or must chain several unrelated flaws. No public exploit, not in CISA KEV, EPSS below 1%. | Happens only if the self-hoster deliberately configures against the documentation. |
| 2 | Unlikely | Needs an authenticated dashboard user or a non-default configuration. No public exploit, EPSS 1–10%. | Happens only if the self-hoster skips a documented step. |
| 3 | Possible | Reachable without authentication in some deployments, or through a common misconfiguration. A proof of concept exists or the weakness class is routinely exploited. EPSS 10–50%. | Happens with default settings in some environments. |
| 4 | Likely | Reachable from the internet in a default install. A public exploit exists, EPSS is 50% or more, or the CVE is in CISA KEV but I haven't confirmed the vulnerable code path is reachable in Plausible. | Happens with default settings in most installs. |
| 5 | Almost certain | In CISA KEV and the vulnerable code path is confirmed reachable in Plausible CE, or the issue already happens by design. | Happens in every default install, for example a default that keeps data indefinitely. |

## Impact

The impact score is the highest of the four dimensions.

| Level | Name | Confidentiality | Integrity | Availability | Privacy harm to individuals |
|---|---|---|---|---|---|
| 1 | Negligible | Aggregate stats exposed that the site owner could publish anyway. | Cosmetic error in stats that would not change any decision. | Dashboard unavailable under 1 hour; events still collected. | No data about identifiable people involved. |
| 2 | Minor | One site's non-public aggregate stats seen by someone unauthorised. | One site's stats wrong for a short, detectable period. | Events lost or dashboard down for up to 1 day on one install. | Data about a few visitors that cannot reasonably be linked to a person. |
| 3 | Moderate | Raw event data (pages, referrers, user agents, countries) or dashboard account emails exposed for one install. | Stats for many sites manipulated without detection, for example by injected events. | Up to 1 week of events lost, or the dashboard down for several days. | Pseudonymous data that could be linked to people with extra information; access or erasure requests hard to honour. |
| 4 | Major | Credentials, API keys or session tokens exposed, allowing takeover of one install. | The tracking script served to visitors is modified on one install, so attacker code runs in visitors' browsers. | All historic analytics lost for an install, or tracked websites slowed or broken by the script. | Visitors re-identified or followed across sites; a personal data breach notifiable to the regulator (GDPR Art. 33). |
| 5 | Severe | Data from many installs exposed, for example through a compromised release. | Malicious code in an official release or image, reaching every install that updates. | Every install that takes an update becomes unusable. | Large-scale tracking or profiling of visitors across many installs; a breach that must be reported to the people affected (GDPR Art. 34). |

## Bands

| Score | Band | What it means for the maintainers |
|---|---|---|
| 1–4 | Low | Record it; accept unless it is cheap to fix. |
| 5–9 | Medium | Plan into the roadmap, and add guidance to the self-hosting docs. |
| 10–16 | High | Fix within the next release cycle, with a documented workaround for self-hosters until then. |
| 20–25 | Critical | Fix before the next release, and report privately to the maintainers straight away. |

Possible scores are 1, 2, 3, 4, 5, 6, 8, 9, 10, 12, 15, 16, 20 and 25.

| Likelihood ↓ / Impact → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | 5 | 10 | 15 | 20 | 25 |
| **4** | 4 | 8 | 12 | 16 | 20 |
| **3** | 3 | 6 | 9 | 12 | 15 |
| **2** | 2 | 4 | 6 | 8 | 10 |
| **1** | 1 | 2 | 3 | 4 | 5 |

## Reference risk appetite

This is an assumption, since the maintainers have stated none:

- Low risks are accepted without treatment.
- Medium risks are accepted only with a written reason.
- High and critical risks need treatment.

Because Plausible sells itself on privacy, its appetite for privacy harm is lower: a medium risk whose impact comes from the privacy column also needs treatment.

## Known limitations

- The method multiplies ranks as if they were measurements. Likelihood 3 × impact 4 and likelihood 4 × impact 3 both score 12 but describe different risks, so the register always shows both factors, not only the score.
- No product falls between 17 and 19, so moving one step on either scale can jump a risk from high to critical. Risks near that boundary are flagged as borderline.
- The EPSS anchors are 30-day probabilities used against a 12-month horizon, so they are approximate.
- Several impact definitions rely on judgement, above all whether data could be linked to a person with extra information.
- There is no incident or loss data for Plausible. With it, the likelihood levels could be calibrated as frequencies, and the top risks could be quantified with FAIR.
- One assessor scores everything, so nobody cross-checks the scores.
