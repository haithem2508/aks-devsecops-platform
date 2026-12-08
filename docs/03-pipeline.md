<p class="eyebrow">Pipeline design</p>

# 3. CI/CD pipeline design

<div class="logochips" markdown>
![gitlab](assets/logos/gitlab.png)
![precommit](assets/logos/precommit.png)
![gitleaks](assets/logos/gitleaks.png)
![semgrep](assets/logos/semgrep.png)
![bandit](assets/logos/bandit.png)
![trivy](assets/logos/trivy.png)
![zap](assets/logos/zap.png)
![kaniko](assets/logos/kaniko.png)
![cosign](assets/logos/cosign.png)
![discord](assets/logos/discord.png)
</div>

<figure class="diagram" markdown>
![Before and after: a merge-request gate on branches, a release only from main.](assets/diagrams/pipeline-before-after.svg)
<figcaption>Before and after: a merge-request gate on branches, a release only from main.</figcaption>
</figure>

## Design rule

> A change is reviewed as **code**. The **artefact** is produced only from reviewed code.

This yields two pipelines with different jobs:

| Pipeline | Triggers on | Purpose |
|---|---|---|
| **Merge-request gate** | every push to a feature branch | Give a fast, enforced verdict on the *code* |
| **Release** | every merge to `main` | Build, verify and ship the *artefact* |

Nothing unreviewed is ever built into a release, and no branch other than `main` can deploy.

## Control points ("five layers")

```mermaid
flowchart LR
  A[1 · Editor<br/>Semgrep, SonarLint] --> B[2 · Commit<br/>gitleaks, Semgrep, Bandit,<br/>pip-audit, Trivy config]
  B --> C[3 · Push<br/>same hooks +<br/>re-scan of unpushed history]
  C --> D[4 · Merge request<br/>gate, tests, enforced]
  D --> E[5 · Release<br/>image scan, DAST,<br/>sign, verify, rollout health]
```

Layers 1–3 are fast feedback and can be bypassed; layers 4–5 are the enforced controls. The push stage deliberately re-scans
history, so a commit made with `--no-verify` is still caught before it leaves the machine.

## Merge-request gate

```mermaid
flowchart LR
  subgraph scan[Parallel scanners · always report]
    G[gitleaks]; S[Semgrep]; B[Bandit]; TC[Trivy config]; TD[Trivy deps]; UT[Unit tests<br/>PostgreSQL service]
  end
  scan --> GATE{{security-gate<br/>decides}}
  GATE -- pass --> DD[DefectDojo import]
  GATE -- pass --> OMR[Open / refresh MR<br/>with gate summary]
  GATE -- fail --> RED[Pipeline red · MR not opened<br/>Discord @everyone]
  DD --> N[Discord notification]
```

| Job | Purpose |
|---|---|
| ![](assets/logos/gitleaks.png){ .tlogo } gitleaks | Working tree plus only the commits the branch adds |
| ![](assets/logos/semgrep.png){ .tlogo } Semgrep | Four pinned rule packs (python, security-audit, secrets, dockerfile) |
| ![](assets/logos/bandit.png){ .tlogo } Bandit | Python-specific checks on application code |
| ![](assets/logos/trivy.png){ .tlogo } Trivy config | Dockerfile and the *rendered* Helm chart; a chart that does not render blocks |
| ![](assets/logos/trivy.png){ .tlogo } Trivy dependencies | Known CVEs in pinned requirements |
| Unit tests | pytest against a **PostgreSQL service**, i.e. the production engine; coverage measured and checked; JUnit and Cobertura output |
| security-gate | Applies thresholds to every report ([04](04-quality-gates.md)) |
| ![](assets/logos/defectdojo.png){ .tlogo } defectdojo | Imports findings; one engagement per branch |
| open-merge-request | Opens the MR to `main` or refreshes its description with the gate result |

## Release pipeline

```mermaid
flowchart LR
  BUILD[build-image<br/>kaniko → candidate tag] --> SCAN[scan-image<br/>Trivy on digest + VEX + SBOM]
  SCAN --> IG{image-gate}
  IG --> DAST[DAST<br/>ZAP API scan of candidate<br/>beside throwaway PostgreSQL]
  DAST --> DG{dast-gate}
  DG --> PROMO[promote-image<br/>re-tag, same digest]
  PROMO --> SIGN[sign-image<br/>cosign]
  SIGN --> VER[verify-signature<br/>against committed public key]
  VER --> REL[release-gitops<br/>commit digest to GitOps repo]
  REL --> DEP[deploy-production<br/>wait: ArgoCD on this commit + Healthy]
  DEP --> REP[defectdojo-image]
```

Properties worth noting:

- **Build once.** The image is built as a *candidate*; every later step refers to its digest. Promotion is a manifest copy, not a rebuild.
- **Scan what you ship.** Image scan and DAST run against the exact digest that will be signed and deployed.
- **Verify your own signature.** A separate job checks the signature against the public key committed in the repository; a silently failed signing step cannot lead to a deployment.
- **Deployment is confirmed, not assumed.** `deploy-production` waits for ArgoCD to report the new Git revision *Healthy* and fails fast on *Degraded*.
- **Serialised releases.** A resource group ensures two merges deploy in merge order.
- **Tool pinning.** Every tool image is pinned to a version, and the base image by digest, so a changed upstream tool cannot run with the pipeline's credentials.

## Pipeline configuration layout

| Concern | Where it lives (generic) |
|---|---|
| Stages, variables, includes | root pipeline file |
| MR gate jobs / release jobs / shared templates | three included files |
| All thresholds | one gate script, reviewed like any code |
| Notifications | one script run in `.pre` and `.post` stages, never blocking |
| Local hooks | `pre-commit` configuration using the same tool versions as CI |

## Notifications

Discord messages mark each milestone (gate started, MR ready, merged/release started, released to production) with role mentions
for the people concerned, and an **`@everyone` alert as soon as any blocking job fails**, listing the failed jobs.
