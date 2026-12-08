# 2. Platform architecture

Everything runs in **one AKS cluster**, organised by namespace and by node pool. GitLab is the single source of truth for every
change; the cluster pulls its desired state from Git.

```mermaid
flowchart TB
  subgraph SRC[Source & CI · GitLab]
    APP[Application repo<br/>code + Helm chart + pipeline]
    GITOPS[GitOps repo<br/>deployed state]
  end
  subgraph AZ[Azure]
    subgraph AKS[AKS cluster · OIDC issuer + workload identity]
      subgraph CI[ci namespace]
        RUN[GitLab Runner<br/>job pods]
        TRIVY[Trivy server<br/>vuln DB cache]
      end
      subgraph DEL[delivery]
        ARGO[ArgoCD]
      end
      subgraph WL[application namespace]
        API[Inventory API<br/>+ secret-agent sidecar]
        PG[(PostgreSQL<br/>3-instance, CloudNativePG)]
      end
      subgraph SEC[security & secrets]
        BAO[OpenBao]
        CM[cert-manager<br/>root + intermediate CA]
        ROX[StackRox<br/>Central · Sensor · Admission]
        DD[DefectDojo]
      end
      subgraph OBS[observability]
        ALLOY[Alloy DaemonSet]
        LOKI[Loki]
        GRAF[Grafana]
        SIEM[GitLab SIEM collector]
      end
    end
    KV[(Key Vault<br/>unseal key)]
    BLOB[(Blob Storage<br/>log chunks)]
    COST[Cost guard<br/>Logic App]
  end
  APP --> RUN
  RUN -->|release commit| GITOPS
  ARGO -->|pull| GITOPS
  ARGO -->|apply| API
  API --- PG
  BAO -->|rotating DB credential| API
  BAO -. unwrap via managed identity .-> KV
  CM -->|TLS cert| BAO
  LOKI --> BLOB
  ALLOY --> LOKI --> GRAF
  SIEM --> LOKI
  RUN --> DD
  ROX -. admission webhook .-> API
```

## Components and why they exist

| Component | Role | Rationale |
|---|---|---|
| **GitLab Runner** (in-cluster, one pod per job) | Executes CI | Jobs need in-cluster services (Trivy server, DefectDojo, ArgoCD) without exposing them publicly |
| **Trivy server** | Central vulnerability DB | Scans don't download the DB on every run; faster and consistent |
| **ArgoCD** | GitOps controller (auto-sync, prune, self-heal) | The cluster pulls its state; CI never writes to it |
| **CloudNativePG** | PostgreSQL operator, 3 instances | Availability of tenant data |
| **OpenBao** | Secret manager: dynamic/rotated DB credentials, PKI, auto-unseal via Key Vault | No secret in Git, CI or a plain Kubernetes Secret |
| **cert-manager** | Root + intermediate CA; certificates for platform TLS | The secret manager itself is reached over TLS; the root is never used to sign leaves |
| **DefectDojo** | Findings database with history | Every scanner, one place, with trends |
| **Alloy / Loki / Grafana** | Log collection over mTLS, storage in Azure Blob, dashboards | Visibility and security monitoring |
| **GitLab SIEM collector** | Converts GitLab activity into security events in Loki | GitLab's free tier has no audit-event API |
| **StackRox** | Kubernetes security platform with admission webhook | Enforces "only signed images" at the cluster door |
| **Cost guard** | Logic App watching daily Azure spend | Budget control with least-privilege roles |

## Azure foundation

| Resource | Design intent |
|---|---|
| AKS with OIDC issuer + workload identity | A pod proves its identity to Azure with its own service-account token. **No Azure key or secret is stored anywhere.** |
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
