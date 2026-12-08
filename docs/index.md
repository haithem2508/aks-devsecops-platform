---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>
![SOC 2 Type II target](assets/diagrams/soc2-badge.png){ .badge }

<p class="eyebrow">Cloud · DevSecOps · Platform engineering</p>

# AKS DevSecOps Platform

<p class="lead">Secure software delivery on Azure Kubernetes Service, from the developer's editor to a signed, GitOps-deployed production release. Nothing reaches production unless it was reviewed, scanned, attacked, signed and verified.</p>

[Explore the architecture](02-architecture.md){ .md-button .md-button--primary }
[See the pipeline](03-pipeline.md){ .md-button }
[GitHub](https://github.com/haithem2508/aks-devsecops-platform){ .md-button }

<div class="logochips" markdown>
![Azure](assets/logos/azure.png)
![Kubernetes](assets/logos/kubernetes.png)
![GitLab](assets/logos/gitlab.png)
![Argo CD](assets/logos/argo.png)
![Trivy](assets/logos/trivy.png)
![cosign](assets/logos/cosign.png)
![OpenBao](assets/logos/openbao.png)
![Grafana](assets/logos/grafana.png)
![StackRox](assets/logos/stackrox.png)
</div>
</div>

<div class="stats">
  <div class="stat"><b>12</b><span>blocking controls</span></div>
  <div class="stat"><b>5</b><span>layers of defence</span></div>
  <div class="stat"><b>0</b><span>stored cloud credentials</span></div>
  <div class="stat"><b>24 h</b><span>database credential rotation</span></div>
  <div class="stat"><b>85</b><span>threats modelled (STRIDE)</span></div>
</div>

## The challenge

A multi-tenant B2B API needed to satisfy **SOC 2 Type II** expectations. Its pipeline built and deployed code, but scanners only reported, images were never scanned or signed, tests never ran in CI, and **any push to any branch deployed to production**.

## What the platform delivers

<div class="grid cards" markdown>

-   :material-shield-check: **Shift-left security**

    Editor feedback, five commit and push hooks, then an enforced merge-request gate.

    [:octicons-arrow-right-24: Pipeline design](03-pipeline.md)

-   :material-gate: **Fail-closed quality gates**

    One reviewed script decides. Missing evidence counts as failure. Exemptions live in Git.

    [:octicons-arrow-right-24: Quality gates](04-quality-gates.md)

-   :material-source-branch: **Signed GitOps releases**

    Build once, promote by digest, sign with cosign, deploy by ArgoCD pull. Rollback is a revert.

    [:octicons-arrow-right-24: Supply chain](05-supply-chain-gitops.md)

-   :material-key-chain: **Identity over secrets**

    Azure workload identity, OpenBao rotation, 72-hour mTLS certificates, Key Vault auto-unseal.

    [:octicons-arrow-right-24: Secrets & identity](06-secrets-and-identity.md)

-   :material-chart-timeline-variant: **Observability & SIEM**

    mTLS log pipeline, generated Grafana dashboards, a custom GitLab audit collector, DefectDojo history.

    [:octicons-arrow-right-24: Observability](07-observability-reporting.md)

-   :material-lock-check: **Admission enforcement**

    The cluster refuses unsigned images, even if one reaches a manifest.

    [:octicons-arrow-right-24: Runtime security](08-runtime-security.md)

</div>

## Architecture

<figure class="diagram" markdown>
![The platform at a glance.](assets/diagrams/d1-overview.svg)
<figcaption>The platform at a glance.</figcaption>
</figure>

<figure class="diagram" markdown>
![Five layers of control, from the editor to production.](assets/diagrams/security-layers.svg)
<figcaption>Five layers of control, from the editor to production.</figcaption>
</figure>

## Validated, not assumed

Four deliberately injected flaws (SQL injection, hard-coded token, vulnerable dependency, root container) were each stopped by **at least two independent layers**. Dynamic testing found a real production-engine defect that review and unit tests had missed. Several releases ran the full chain end to end. [Read the evidence :octicons-arrow-right-24:](10-results-lessons.md)

## Toolchain

<div class="toolchain" markdown>
![The toolchain, grouped by role](assets/toolchain.png)
</div>
<p class="toolnote">Logos are trademarks of their respective projects and are used here for identification only.</p>
