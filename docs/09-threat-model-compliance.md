<p class="eyebrow">Threat model & compliance</p>

# 9. Threat model & compliance

<div class="logochips" markdown>
![azure](assets/logos/azure.png)
![kubernetes](assets/logos/kubernetes.png)
![fastapi](assets/logos/fastapi.png)
![postgresql](assets/logos/postgresql.png)
![gitlab](assets/logos/gitlab.png)
</div>


## Threat model (STRIDE)

Built with **OWASP Threat Dragon**; two diagrams (general architecture; secrets, data and observability). **85 threats** identified, each tagged with
the SOC 2 criterion it affects and an owning team (application, pipeline, Kubernetes, cloud, process).

<div class="two" markdown>

| STRIDE category | Threats |
|---|---|
| Information disclosure | 22 |
| Tampering | 21 |
| Spoofing | 12 |
| Elevation of privilege | 12 |
| Repudiation | 9 |
| Denial of service | 9 |

| Severity | Threats |
|---|---|
| Critical | 6 |
| High | 45 |
| Medium | 27 |
| Low | 7 |

</div>

The pipeline and platform work addresses most pipeline-owned threats: unreviewed changes, unscanned or tampered images, leaked
secrets and unauthenticated internal traffic. The model is a living input: VEX statements cite it, and it drives the roadmap.

## SOC 2 control mapping

<div class="soc2note" markdown>
![SOC 2 Type II audit target](assets/diagrams/soc2-badge.png)

SOC 2 Type II is the **target framework** for customers' assurance requirements; this documentation maps controls to the Trust
Services Criteria and does not claim an issued report.
</div>

| Criterion | Implemented by |
|---|---|
| CC6.1 logical access | API key on every data endpoint, roles, tenant isolation |
| CC6.2 / CC6.3 provisioning & least privilege | per-tenant, per-role keys with expiry, rotation, revocation (all audited); scoped CI credentials |
| CC6.6 boundary protection | security headers, rate limiting, API docs hidden in production, admission control |
| CC7.1 vulnerability detection | SAST, SCA, image scan, DAST, IaC scan; DefectDojo history |
| CC7.2 monitoring | append-only audit trail, JSON access log, GitLab SIEM, Grafana, alerts |
| CC8.1 change management | reviewed merge requests, blocking gate, signed images, GitOps deployment history |
| A1.2 availability | probes, resource limits, rate limit, 3-instance PostgreSQL |
| C1.1 confidentiality | no secrets in repo/image, hashed API keys, secret manager for credentials |

## OWASP alignment

A developer guide maps **OWASP Top 10:2025** and **ASVS 5.0 (level 2)** to the code: for each risk, how it would appear, how the
code prevents it, and which tool or test catches a mistake, including a side-by-side of the four validation flaws and a pre-MR checklist.

| OWASP Top 10:2025 | Prevented by | Caught by |
|---|---|---|
| A01 Broken Access Control | tenant filter on every query, role check on every route | unit tests, ZAP |
| A02 Security Misconfiguration | security headers, docs off in production, hardened chart | Trivy config, Semgrep, ZAP |
| A03 Software Supply Chain Failures | pinned dependencies and base image, signed image | pip-audit, Trivy, cosign verify |
| A05 Injection | ORM-only queries, escaped search | Semgrep, Bandit, ZAP |
| A07 Authentication Failures | hashed, expiring API keys; generic `401` | gitleaks, unit tests |
| A10 Mishandling of Exceptional Conditions | bounded inputs | ZAP (found a real defect, [10](10-results-lessons.md)) |

## The application under protection

Multi-tenant REST API; every key belongs to one tenant with one role (`reader` < `writer` < `admin`); another tenant's object
answers `404` exactly like a missing one; keys are stored only as SHA-256 hashes, shown once, and expire (90 days by default);
writes, denied access and key changes are recorded in an append-only audit trail.
