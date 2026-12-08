---
hide:
  - toc
---

<p class="eyebrow">Architecture</p>

# 2. Platform architecture

<div class="logochips" markdown>
![azure](assets/logos/azure.png)
![kubernetes](assets/logos/kubernetes.png)
![argo](assets/logos/argo.png)
![gitlab](assets/logos/gitlab.png)
![openbao](assets/logos/openbao.png)
![certmanager](assets/logos/certmanager.png)
![cloudnativepg](assets/logos/cloudnativepg.png)
![grafana](assets/logos/grafana.png)
![loki](assets/logos/loki.png)
![defectdojo](assets/logos/defectdojo.png)
![stackrox](assets/logos/stackrox.png)
![trivy](assets/logos/trivy.png)
</div>


Everything runs in **one AKS cluster**, organised by namespace and by node pool. GitLab is the single source of truth for every
change; the cluster pulls its desired state from Git.

<figure class="diagram" markdown>
![Platform architecture: components grouped by role, inside and outside the AKS cluster.](assets/diagrams/d2-platform.svg)
<figcaption>Platform architecture: components grouped by role, inside and outside the AKS cluster.</figcaption>
</figure>

## Components and why they exist

| Component | Role | Rationale |
|---|---|---|
| ![](assets/logos/gitlab.png){ .tlogo } **GitLab Runner** (in-cluster, one pod per job) | Executes CI | Jobs need in-cluster services (Trivy server, DefectDojo, ArgoCD) without exposing them publicly |
| ![](assets/logos/trivy.png){ .tlogo } **Trivy server** | Central vulnerability DB | Scans don't download the DB on every run; faster and consistent |
| ![](assets/logos/argo.png){ .tlogo } **ArgoCD** | GitOps controller (auto-sync, prune, self-heal) | The cluster pulls its state; CI never writes to it |
| ![](assets/logos/cloudnativepg.png){ .tlogo } **CloudNativePG** | PostgreSQL operator, 3 instances | Availability of tenant data |
| ![](assets/logos/openbao.png){ .tlogo } **OpenBao** | Secret manager: dynamic/rotated DB credentials, PKI, auto-unseal via Key Vault | No secret in Git, CI or a plain Kubernetes Secret |
| ![](assets/logos/certmanager.png){ .tlogo } **cert-manager** | Root + intermediate CA; certificates for platform TLS | The secret manager itself is reached over TLS; the root is never used to sign leaves |
| ![](assets/logos/defectdojo.png){ .tlogo } **DefectDojo** | Findings database with history | Every scanner, one place, with trends |
| ![](assets/logos/grafana.png){ .tlogo } **Alloy / Loki / Grafana** | Log collection over mTLS, storage in Azure Blob, dashboards | Visibility and security monitoring |
| ![](assets/logos/gitlab.png){ .tlogo } **GitLab SIEM collector** | Converts GitLab activity into security events in Loki | GitLab's free tier has no audit-event API |
| ![](assets/logos/stackrox.png){ .tlogo } **StackRox** | Kubernetes security platform with admission webhook | Enforces "only signed images" at the cluster door |
| ![](assets/logos/azure.png){ .tlogo } **Cost guard** | Logic App watching daily Azure spend | Budget control with least-privilege roles |

## Azure foundation

| Resource | Design intent |
|---|---|
| ![](assets/logos/azure.png){ .tlogo } AKS with OIDC issuer + workload identity | A pod proves its identity to Azure with its own service-account token. **No Azure key or secret is stored anywhere.** |
| Two node pools | A regular pool for platform and application; a separate pool for the heavy security tooling so it cannot starve the application |
| User-assigned managed identities | One per workload that needs Azure (secret-manager unseal, log storage), each federated to exactly one service account |
| Key Vault (RBAC, soft-delete, purge protection) | The secret manager's master key never leaves Azure and cannot be destroyed by mistake |
| Blob Storage | Durable logs outside the cluster, written without account keys |
| Cost guard | Scheduled spend query → metric → alert on threshold breach, plus an alert if the watcher itself fails; *Cost Management Reader* and *Monitoring Metrics Publisher* only |

## Trust model

```mermaid
flowchart LR
  P[Pod] -- "service-account token" --> K8S[AKS API / OIDC]
  K8S -- "federated identity" --> AAD[Entra ID]
  AAD -- "scoped token" --> AZR[Key Vault · Blob]
  P -- "token review" --> BAO[OpenBao]
  BAO -- "role-bound, short-lived credential" --> P
```

Principles applied throughout:

1. **Identity over secrets.** Where a workload needs a credential, it is derived from its platform identity at runtime.
2. **Pull over push.** The cluster fetches desired state; CI has no write path into it.
3. **One identity per purpose, smallest scope.** The CI deployment trigger can *get* and *sync* one application and nothing else.
4. **Short lifetimes.** Service certificates live 72 hours; database credentials rotate daily.
5. **Separation of environments by node pool and namespace**, with admission control at the boundary.
