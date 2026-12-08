# AKS DevSecOps Platform

**Secure software delivery on Azure Kubernetes Service: from the developer's editor to a signed, GitOps-deployed production release.**

![Azure](https://img.shields.io/badge/cloud-Azure%20AKS-0078D4) ![GitOps](https://img.shields.io/badge/delivery-GitOps%20(ArgoCD)-EF7B4D) ![Supply chain](https://img.shields.io/badge/supply%20chain-cosign%20signed%20digests-2ea44f) ![Secrets](https://img.shields.io/badge/secrets-OpenBao%20%2B%20workload%20identity-black) ![Target](https://img.shields.io/badge/compliance%20target-SOC%202%20Type%20II-blueviolet)

**📖 Read the documentation site: https://haithem2508.github.io/aks-devsecops-platform/**

> This repository is the **public documentation** of the platform: architecture, design decisions, controls and results.
> Infrastructure code, environment configuration, credentials and internal identifiers are deliberately **not** published
> (see [Publication policy](docs/12-publication-policy.md)).

---

## The engagement in one paragraph

Stronghold Inventory is a multi-tenant B2B REST API whose customers require a **SOC 2 Type II** report. Its original pipeline
deployed code but proved nothing and blocked nothing: scanners ran in report-only mode, images were neither scanned nor signed,
unit tests never ran in CI, and **any push to any branch deployed to production**. I redesigned the delivery chain and the cloud
platform under it into a DevSecOps system in which **production can only receive an image that was built from reviewed code,
scanned, dynamically tested, signed and verified**, and where nothing, not even CI, holds a long-lived cloud or database password.

## Architecture at a glance

![Architecture at a glance](docs/assets/diagrams/d1-overview.svg)

![Security controls from the editor to production](docs/assets/diagrams/security-layers.svg)

<details><summary>Interactive diagram (Mermaid)</summary>

```mermaid
flowchart LR
  Dev([Developer]) -->|commit / push| Hooks[Local hooks<br/>gitleaks · Semgrep · Bandit<br/>pip-audit · Trivy config]
  Hooks --> GL[(GitLab)]
  GL -->|feature branch| MR[Merge-request gate<br/>SAST · SCA · IaC · secrets · tests]
  MR -->|reviewed merge to main| REL[Release pipeline<br/>build · image scan · DAST<br/>sign · verify]
  REL -->|digest committed| GO[(GitOps repository)]
  GO -->|pulled by| ARGO[ArgoCD]
  ARGO --> AKS[[AKS production]]
  AKS -. admission .- SR{{StackRox<br/>signature policy}}
  MR & REL --> DD[(DefectDojo)]
  MR & REL --> DC[Discord alerts]
  AKS --> OBS[Alloy → Loki → Grafana]
  GL --> SIEM[GitLab SIEM collector] --> OBS
  BAO[(OpenBao)] -. rotating DB creds, mTLS certs .-> AKS
  KV[(Azure Key Vault)] -. auto-unseal .-> BAO
```

</details>

## Headline results

| Indicator | Before | After |
|---|---|---|
| Security controls in CI | 2, report-only | 9 automated scanners and checks |
| Controls that can block a change | 0 | 12 (5 local hooks, MR gate, image gate, DAST gate, signature check, tests, coverage, rollout health) |
| Branches that can deploy | every branch | `main` only, after a reviewed merge |
| What production runs | a mutable `:latest`-style tag | an immutable, signed image **digest** recorded in Git |
| Unit tests in CI | none | every merge request, on the production database engine |
| Cluster write access from CI | yes | none: the cluster **pulls** its state (GitOps) |
| Database credentials | copied into a Kubernetes Secret | issued and **rotated every 24 h** by OpenBao, never stored |
| Cloud credentials | n/a | none stored: Azure **workload identity** |
| Findings & history | one JSON file | centralised in DefectDojo with history and trends |
| Notification | none | Discord at each milestone, `@everyone` on any failure |

Validation: four deliberately injected flaws (SQL injection, hard-coded token, vulnerable dependency, root container) were each
stopped by **at least two independent layers**; DAST found a real production-engine bug that review and unit tests had missed;
multiple releases ran end to end through the full chain.

## Documentation map

| # | Document | What it answers |
|---|---|---|
| 1 | [Overview](docs/01-overview.md) | Problem, objectives, scope, timeline |
| 2 | [Platform architecture](docs/02-architecture.md) | Cloud foundation, components, namespaces, network of trust |
| 3 | [CI/CD pipeline design](docs/03-pipeline.md) | MR gate vs release pipeline, stage by stage |
| 4 | [Quality gates & exemptions](docs/04-quality-gates.md) | Thresholds, fail-closed behaviour, exemption process |
| 5 | [Supply chain & GitOps](docs/05-supply-chain-gitops.md) | Digest promotion, signing, ArgoCD, rollback |
| 6 | [Secrets & machine identity](docs/06-secrets-and-identity.md) | OpenBao, workload identity, rotation, mTLS |
| 7 | [Observability & reporting](docs/07-observability-reporting.md) | Logging, dashboards, GitLab SIEM, DefectDojo, alerting |
| 8 | [Runtime security](docs/08-runtime-security.md) | Admission control, signature enforcement |
| 9 | [Threat model & compliance](docs/09-threat-model-compliance.md) | STRIDE, SOC 2 mapping, OWASP |
| 10 | [Results & lessons learned](docs/10-results-lessons.md) | Evidence, hard problems, silent failures |
| 11 | [Roadmap](docs/11-roadmap.md) | What comes next |
| 12 | [Publication policy](docs/12-publication-policy.md) | What is intentionally not published, and why |
| – | [Architecture decision records](docs/adr/) | Why each major choice was made |
| – | [Diagram index](diagrams/README.md) | All diagrams, as Mermaid |

## Toolchain

![The toolchain, grouped by role](docs/assets/toolchain.png)

<sub>Logos are trademarks of their respective projects and are used for identification only.</sub>

## Technology

**Cloud & platform:** Azure (AKS, Key Vault, Blob Storage, Managed Identities, Monitor, Logic Apps) · Kubernetes · Helm · ArgoCD · CloudNativePG · cert-manager
**Security:** gitleaks · Semgrep · Bandit · pip-audit · Trivy (deps, config, image, SBOM) · OWASP ZAP · cosign + Rekor · OpenVEX · StackRox · OpenBao · OWASP Threat Dragon
**Delivery & observability:** GitLab CI (in-cluster runners) · kaniko · skopeo · DefectDojo · Grafana · Loki · Alloy · custom GitLab SIEM collector · Discord
**Application:** Python · FastAPI · PostgreSQL

## My role

Sole architect and implementer: platform design and operation on Azure, pipeline and quality-gate engineering, secrets and
identity design, observability, threat modelling and documentation.

<!-- Add before publishing: your name, LinkedIn, and a license choice (CC BY 4.0 suits documentation). -->
