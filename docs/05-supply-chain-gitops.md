---
hide:
  - toc
---

<p class="eyebrow">Supply chain & GitOps</p>

# 5. Supply chain & GitOps

<div class="logochips" markdown>
![kaniko](assets/logos/kaniko.png)
![trivy](assets/logos/trivy.png)
![zap](assets/logos/zap.png)
![cosign](assets/logos/cosign.png)
![gitlab](assets/logos/gitlab.png)
![argo](assets/logos/argo.png)
![helm](assets/logos/helm.png)
![kubernetes](assets/logos/kubernetes.png)
</div>


## Why a digest

A tag (`:latest`, `:v1.4`) is a movable label; a **digest** (`sha256:…`) is the content itself. The release builds the image
once and refers to its digest from then on. What was scanned and attacked is therefore *byte for byte* what is signed and
deployed.

<figure class="diagram" markdown>
![One digest from build to the running pod.](assets/diagrams/d3-supply-chain.svg)
<figcaption>One digest from build to the running pod.</figcaption>
</figure>

## Signing and verification

- `cosign` signs the digest with a P-256 key held as a masked, protected CI variable; the signature is recorded in the public **Rekor** transparency log.
- A separate job verifies it against the **public key committed in the repository**. The release continues only if verification passes.
- At the cluster door, an admission policy independently refuses unsigned images ([08](08-runtime-security.md)).
- The base image is pinned by digest, so updating it is a deliberate, reviewed change.

## GitOps release flow

```mermaid
sequenceDiagram
  participant CI as Release pipeline
  participant G as GitOps repo
  participant A as ArgoCD
  participant K as AKS
  CI->>CI: scan · DAST · sign · verify (digest D)
  CI->>G: commit chart + image D (bot identity, deploy key)
  A->>G: poll / refresh
  A->>K: apply (auto-sync, prune, self-heal)
  CI->>A: refresh + wait (get/sync-only account)
  A-->>CI: revision matches, Healthy
  CI->>CI: mark GitLab environment "production"
```

- Application repo = **code + chart**. Deployed state lives in its **own repository and branch** (one repository per kind of truth).
- The release commit links the source commit and the pipeline: any running version traces back to the exact code and checks that produced it.
- ArgoCD runs **auto-sync, prune and self-heal**: a manual `kubectl` change is reverted, so Git always wins.
- The CI deployment trigger is an ArgoCD account limited to *get* and *sync* on one application.
- **Rollback is a `git revert`** of the last release commit.

## Hardened runtime configuration

Non-root user, read-only root filesystem (writable `/tmp` volume only), privilege escalation disabled, all Linux capabilities
dropped, seccomp `RuntimeDefault`, CPU/memory requests and limits, readiness and liveness probes.

## SBOM and VEX

A CycloneDX SBOM is generated from the same scan of the same digest. CVEs that cannot apply are recorded as **OpenVEX**
`not_affected` statements with a justification, so the image gate stays meaningful instead of being muted.
