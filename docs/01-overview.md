---
hide:
  - toc
---

<p class="eyebrow">Overview</p>

# 1. Overview

<div class="logochips" markdown>
![azure](assets/logos/azure.png)
![kubernetes](assets/logos/kubernetes.png)
![gitlab](assets/logos/gitlab.png)
![argo](assets/logos/argo.png)
![fastapi](assets/logos/fastapi.png)
![postgresql](assets/logos/postgresql.png)
![defectdojo](assets/logos/defectdojo.png)
</div>

<figure class="diagram" markdown>
![The delivery pipeline before and after the DevSecOps redesign. Thick borders mark blocking gates.](assets/diagrams/pipeline-before-after.svg)
<figcaption>The delivery pipeline before and after the DevSecOps redesign. Thick borders mark blocking gates.</figcaption>
</figure>

## Context

Stronghold Inventory is a multi-tenant B2B REST API (Python/FastAPI, PostgreSQL) running on Azure Kubernetes Service. Tenants
manage stock through it, and prospective customers ask for a **SOC 2 Type II** report: an independent audit that security controls
exist *and* keep working over time. Two of those controls concern delivery itself:

- **CC8.1 change management**: changes are reviewed and tested before release.
- **CC7.1 vulnerability detection**: vulnerabilities are found and handled.

The delivery pipeline is therefore in audit scope, not just a developer convenience.

## Starting point (baseline, 2026-10-28)

| Area | State |
|---|---|
| Security scanning | 2 scanners, both report-only; no scan of the container image; no dynamic test |
| Tests | present but never executed in CI |
| Deployment | every push on every branch ran `helm upgrade` against production |
| Artefacts | mutable tags, no signature, no SBOM |
| Secrets | database password copied by CI into a Kubernetes Secret |
| Visibility | no reporting, no history, no notifications, no audit trail of CI-platform changes |

Fifteen distinct weaknesses were catalogued (W1–W15) and tracked to closure.

## Objectives

1. **Shift security left**: feedback in the editor, refusal at commit and push.
2. **Automate every control type**: SAST, SCA, secrets, container image, DAST, IaC, SBOM.
3. **Quality gates** with justified thresholds that block automatically, separating blocking from informational findings.
4. **Report, centralise, alert**: reports per scan, history over time, notification on block.
5. **Make the platform trustworthy**: GitOps delivery, signed artefacts, no stored long-lived credentials, auditable changes.
6. **Document** so another team can understand, operate and reproduce it.

## Scope

From the developer workstation to production on AKS, plus the platform services the chain depends on (secret management,
certificate authority, observability, runtime admission control).

## Timeline

| Date | Milestone |
|---|---|
| 2026-10-28 | Baseline pipeline captured (as-is analysis) |
| 2026-11-03 | STRIDE threat model v2 (85 threats) |
| Early Nov | Local hooks, MR gate, release pipeline, DefectDojo, Grafana dashboards, Discord alerting |
| 2026-11-11 | **GitOps cut-over**: ArgoCD becomes the only deployer; validation with deliberately vulnerable code; first signed release in production |
| 2026-11-12 | **Signature enforcement at admission** live; admission control made fail-closed |
