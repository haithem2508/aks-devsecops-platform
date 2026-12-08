---
hide:
  - toc
---

<p class="eyebrow">Results & lessons</p>

# 10. Results & lessons learned

<div class="logochips" markdown>
![gitlab](assets/logos/gitlab.png)
![trivy](assets/logos/trivy.png)
![zap](assets/logos/zap.png)
![defectdojo](assets/logos/defectdojo.png)
![discord](assets/logos/discord.png)
![argo](assets/logos/argo.png)
![cosign](assets/logos/cosign.png)
</div>

<figure class="diagram" markdown>
![The platform at a glance.](assets/diagrams/d1-overview.svg)
<figcaption>The platform at a glance.</figcaption>
</figure>

## Validation with deliberately vulnerable code

Four flaws were added to a throwaway branch of the clean application:

| Flaw | Local hooks | MR gate (hooks bypassed with `--no-verify`) |
|---|---|---|
| SQL injection in a search endpoint | Semgrep, Bandit: **refused** | Semgrep ERROR: **blocking** |
| Hard-coded access token | gitleaks: **refused** | gitleaks: **blocking** |
| Dependency with ~20 known advisories | pip-audit: **refused** | Trivy deps: **blocking** |
| Container running as root | Trivy config HIGH: **refused** | Trivy config: **blocking** |

The commit was refused by all five hooks, then forced through. The pipeline ran every scanner, the gate failed, no merge request
opened, findings landed in DefectDojo, and Discord raised an `@everyone` alert naming the failed job. **Blocked at the first and at
the last line of defence.** The demonstration is scripted and repeatable (preflight, hooks, blocked branch, clean branch, unsigned-image
denial, GitOps self-heal, secrets-not-in-Git, observability evidence).

## A real finding from DAST

On its first run ZAP found that `GET /items/<very large id>` returned **HTTP 500** on PostgreSQL: the value overflowed a 32-bit
integer column. Unit tests ran on SQLite then, which accepted it, and review hadn't noticed. Fix: bound the path parameter and add a
regression test; tests now run on **PostgreSQL**, the production engine. *Lesson: dynamic testing finds what reading code does not.*

## Production releases

Multiple releases ran the complete chain (build → scan → DAST → sign → verify → GitOps commit → ArgoCD → health check → notify), each
recorded in the CI platform's `production` environment history with links to its pipeline and merge commit; ArgoCD reported
**Synced and Healthy** on the released revision.

## The four hardest problems

| # | Problem | Outcome |
|---|---|---|
| 1 | **Git as the single source of truth**: CI ran `helm upgrade` from any branch, `kubectl` edits stayed | every change is a reviewed merge; the deployed state is a Git commit; self-heal reverts anything else |
| 2 | **No manual configuration**: passwords copied around, manual certificates, manual unseal | sidecar-injected secrets, short-lived PKI, Key Vault auto-unseal, workload identity |
| 3 | **Auditability**: no record of platform setting changes, no link from running image to pipeline | SIEM collector; release commits link source and pipeline; findings history in DefectDojo |
| 4 | **Smooth integration**: a rotated password broke the app; a deploy could precede signing | one ordered chain; the app restarts cleanly on rotation |

## Design lessons

- **The order of controls is a control.** The first GitOps design auto-synced `main`, so a merge deployed *before* signing. Deployed state moved to a separate repository, written only after verification.
- **One repository per kind of truth.** A bot committing image tags into the code repository mixed code with state and caused pipeline loops.
- **Give automation its own, smallest identity.** A dedicated CI account that can only *get* and *sync* one application.
- **Move the boundary first, change behaviour after.** The GitOps branch was seeded with exactly the running image, so cut-over changed nothing; the pod was verified not to restart.
- **Rotation is only real if consumers survive it.**
- **Test credentials exactly as the job uses them**; a deploy-key test that passed with a personal key hid a failing job.
- **The source of truth needs its own monitoring.**

## Silent failures found and fixed

| Symptom | Cause | Lesson |
|---|---|---|
| Release pipelines refused with a bare "yaml invalid" | a stage name reserved by the CI platform | when a platform gives no error, bisect against the real platform |
| Push-time secret scan checked 0 commits | wrong revision-range ordering | test that a check *sees something*, not only that it passes |
| Clean IaC report for a chart never scanned | un-renderable chart skipped without error | fail closed: missing evidence counts as failure |
| A 500 invisible to tests | SQLite more permissive than PostgreSQL | test on the production engine |
| Merge landed on the wrong branch | project default branch differed from release branch | never rely on a UI default for what reaches production |

## Platform constraints worked through

Rootless image builds on AKS (buildah → kaniko); CPU-request pressure on small nodes (add-on trimmed, requests reduced, security
tooling given its own node pool); pre-commit tooling pinned to a compatible Python; CI-only test failures from leaked environment
variables; slow scans from a large historic commit (scans limited to new commits); policy-as-code quirks of the admission
platform; Spot-node instability (admission and sensor components moved to the regular pool).

## What I would tell another team

Decide in one place, fail closed, exempt in the open, and give developers the answer before the pipeline does.
