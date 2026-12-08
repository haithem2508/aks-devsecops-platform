# ADR-001: Deploy by GitOps pull

**Status:** Accepted

## Context
CI ran helm upgrade with cluster write access from any branch; manual kubectl edits persisted; deployed state could not be proven.

## Decision
The release job commits the chart and image digest to a dedicated GitOps repository after all checks; ArgoCD (auto-sync, prune, self-heal) applies it. CI holds only a deploy key for that repository and an account allowed to get/sync one application.

## Consequences
+ CI compromise no longer means cluster compromise; + Git history is the deployment history; + rollback is git revert; - one more repository and controller to operate; - cut-over needed careful seeding to avoid a rollout.
