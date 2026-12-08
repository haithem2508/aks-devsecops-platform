---
hide:
  - toc
---

<p class="eyebrow">Observability & reporting</p>

# 7. Observability & reporting

<div class="logochips" markdown>
![grafana](assets/logos/grafana.png)
![loki](assets/logos/loki.png)
![defectdojo](assets/logos/defectdojo.png)
![azure](assets/logos/azure.png)
![discord](assets/logos/discord.png)
![gitlab](assets/logos/gitlab.png)
![trivy](assets/logos/trivy.png)
![zap](assets/logos/zap.png)
</div>


## Logging pipeline

<figure class="diagram" markdown>
![The logging pipeline: mutual TLS from every node to Loki, storage in Azure Blob, dashboards in Grafana.](assets/diagrams/d6-observability.svg)
<figcaption>The logging pipeline: mutual TLS from every node to Loki, storage in Azure Blob, dashboards in Grafana.</figcaption>
</figure>

Alloy runs on every node (as a node-critical DaemonSet, so it is scheduled even when a node is full) and ships pod logs and
Kubernetes events through a mutually authenticated gateway. Loki stores to Azure Blob **without an account key**.

## Dashboards (generated from code)

| Dashboard | Answers |
|---|---|
| Kubernetes cluster · health & security | Warning events, rollouts, restarts, supply-chain events, state of security components |
| Application · security & ops | Traffic and latency, 401/429 by client, scanner and exploit-path probing, 5xx, access log as audit trail |
| GitLab SIEM · threat overview | Pushes, merges, pipelines, force-pushes, protected-branch and variable changes, with severities |
| GitLab audit trail & forensics | Who did what, when, on which project |
| Secret manager | Its own health |

Dashboards are built from a script, so they are versioned, reviewable and reproducible rather than hand-edited in a UI.

## GitLab SIEM: auditing the source of truth

Whoever changes GitLab settings changes production. GitLab's free tier exposes no audit-events API, so a purpose-built collector
snapshots project state and diffs it into events in Loki: protected-branch changes, CI-variable protection changes, new deploy
keys, force-pushes, pipeline outcomes and merges (including *merges without a green pipeline*), each with a severity.

<figure class="diagram" markdown>
![Where scan results go.](assets/diagrams/d4-reporting.svg)
<figcaption>Where scan results go.</figcaption>
</figure>

## Reporting and history

| Need | Where | Format |
|---|---|---|
| Raw scan reports | job artefacts, 30 days | JSON for every scanner, HTML for DAST, CycloneDX SBOM |
| Result in the merge request | MR description and test widget | gate summary, JUnit, Cobertura |
| Central findings database | **DefectDojo** | one engagement per branch + `main`; separate VEX and SBOM engagements |
| Trends | DefectDojo metrics, Grafana | opened/closed findings over time; pipeline outcomes |

DefectDojo receives a **re-import** on every pipeline: new findings are opened, vanished findings are closed, so each engagement
keeps the full life cycle of every finding.

## Why DefectDojo + Grafana instead of SonarQube

1. **One place for every scanner**: SonarQube covers its own static analysis only; DefectDojo imports and de-duplicates all report formats in use.
2. **Branch-level results** are where the gate matters; branch analysis is a paid SonarQube feature.
3. **SAST is already covered** in editor, hooks and CI; coverage is measured and enforced by the test job.
4. **Cluster capacity**: SonarQube's memory and database footprint did not fit the node budget.

Given up: maintainability/duplication metrics, which are quality indicators, not security controls. See [ADR-003](adr/003-defectdojo-over-sonarqube.md).

## Alerting

Discord receives milestone messages and an `@everyone` alert on any blocking failure; Azure Logic App alerts cover cost. Grafana
dashboards surface security events from the cluster, application and GitLab.
