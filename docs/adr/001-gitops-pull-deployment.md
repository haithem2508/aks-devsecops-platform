<p class="eyebrow">Decision record</p>

# ADR-001: Deploy by GitOps pull

<div class="logochips" markdown>
![argo](../assets/logos/argo.png)
![gitlab](../assets/logos/gitlab.png)
![kubernetes](../assets/logos/kubernetes.png)
![helm](../assets/logos/helm.png)
</div>


**Status:** Accepted

<figure class="diagram" markdown>
![Related diagram](../assets/diagrams/d1-overview.svg)
</figure>

## Context
CI ran helm upgrade with cluster write access from any branch; manual kubectl edits persisted; deployed state could not be proven.

## Decision
The release job commits the chart and image digest to a dedicated GitOps repository after all checks; ArgoCD (auto-sync, prune, self-heal) applies it. CI holds only a deploy key for that repository and an account allowed to get/sync one application.

## Consequences

**Benefits**

- CI compromise no longer means cluster compromise
- Git history is the deployment history
- Rollback is git revert

**Trade-offs**

- One more repository and controller to operate
- Cut-over needed careful seeding to avoid a rollout
