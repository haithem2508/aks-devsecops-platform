---
hide:
  - toc
---

<p class="eyebrow">Secrets & identity</p>

# 6. Secrets & machine identity

<div class="logochips" markdown>
![openbao](assets/logos/openbao.png)
![azure](assets/logos/azure.png)
![certmanager](assets/logos/certmanager.png)
![kubernetes](assets/logos/kubernetes.png)
![postgresql](assets/logos/postgresql.png)
</div>

<figure class="diagram" markdown>
![How the application gets its database password, in four steps.](assets/diagrams/d7-simple-secrets.svg)
<figcaption>How the application gets its database password, in four steps.</figcaption>
</figure>

**Goal: nothing that can leak is stored where it can leak.** No long-lived cloud credential, no database password in Git, CI or a
Kubernetes Secret.

## Application database credentials

```mermaid
sequenceDiagram
  participant Pod as App pod
  participant Inj as Injector (webhook)
  participant Ag as Agent sidecar
  participant B as OpenBao
  participant DB as PostgreSQL
  Inj->>Pod: add init + sidecar agent at pod creation
  Ag->>B: log in with pod service-account token
  B->>B: token review against AKS · bind to role
  B-->>Ag: short-lived token limited to one read policy
  Ag->>B: read current credential
  Ag->>Pod: render to in-memory file
  loop every 24 h
    B->>DB: set new password for the DB user
    Ag->>Pod: re-render file
    Pod->>Pod: watcher stops process (SIGTERM) → clean restart
  end
```

- **Role binding:** the application's role is bound to *one* service account in *one* namespace; another pod, even in the same cluster, cannot log in as the application.
- **Least privilege policy:** the role can read its own credential and nothing else.
- **Rotation without broken connections:** the application reads credentials at startup, so a watcher restarts it cleanly on rotation, rather than letting connections fail with an authentication error.

<figure class="diagram" markdown>
![Secrets, identity and sidecar injection: unseal through Azure, login and rotation.](assets/diagrams/d5-secrets.svg)
<figcaption>Secrets, identity and sidecar injection: unseal through Azure, login and rotation.</figcaption>
</figure>

## Secret manager hardening

- TLS only, certificate issued by the platform's own intermediate CA.
- **Auto-unseal through Azure Key Vault**: the secret manager authenticates as a managed identity via workload identity and has Key Vault unwrap its master key. Nobody enters a key; the master key never leaves Azure.
- Secrets engines in use: database (rotated credentials), two PKI engines (service certificates), KV (a read-only token for the SIEM collector).

## Machine identity & mutual TLS

| Certificate | Issued by | Lifetime | Used for |
|---|---|---|---|
| Root CA | cert-manager (bootstrap) | 10 years | signs the intermediate only |
| Intermediate CA | cert-manager | 3 years | issues leaf certificates; root never used directly |
| Secret-manager server cert | intermediate CA | 90 days | TLS for its API |
| Log-shipper client cert | secret-manager PKI | **72 h**, auto-renewed | proves the shipper's identity to the log gateway |
| Log-gateway server cert | secret-manager PKI | **72 h**, auto-renewed | proves the gateway's identity to the shipper |

The logging path is **mutually authenticated**: a pod cannot push logs without a valid client certificate, and the shipper will
not send to anything but the real gateway. A stolen certificate is useless after three days.

## Pipeline secrets

| Secret | Protection | Scope |
|---|---|---|
| Image-signing key | masked + protected CI variable | `main` only |
| GitOps deploy key | masked + protected | write access to the GitOps repo only |
| ArgoCD token | masked + protected | *get* and *sync* on one application |
| Scanner/report/notification tokens | masked | one purpose each |

Further measures: a per-pipeline throwaway API key for DAST; the GitLab host key pinned in the release job so the deploy key can't
be sent to a spoofed host; only the *public* signing key is committed; the secret scanner protects the pipeline from its own leaks.
