---
hide:
  - toc
---

<p class="eyebrow">Runtime security</p>

# 8. Runtime security

<div class="logochips" markdown>
![stackrox](assets/logos/stackrox.png)
![cosign](assets/logos/cosign.png)
![kubernetes](assets/logos/kubernetes.png)
![argo](assets/logos/argo.png)
![azure](assets/logos/azure.png)
</div>

<figure class="diagram" markdown>
![Security controls from the editor to production.](assets/diagrams/security-layers.svg)
<figcaption>Security controls from the editor to production.</figcaption>
</figure>

The pipeline guarantees what is *shipped*. The runtime layer guarantees what is *admitted and running*.

## Signature enforcement at admission

```mermaid
flowchart LR
  U[kubectl / ArgoCD / any client] --> API[Kubernetes API]
  API --> W{{StackRox admission webhook}}
  W -->|signed by release key + Rekor| OK[Admitted]
  W -->|unsigned or other signer| NO[Denied]
```

- A signature integration holds the **public** release key (with transparency-log verification).
- A policy, **kept as code**, requires images in the application namespace to be signed by that key; violating workloads are denied at deploy time.
- The webhook is **fail-closed**, emergency bypass annotations are disabled, and admission runs with multiple replicas.

Verified behaviour: the pipeline-signed application image is admitted; an unsigned public image deployed by hand is denied with the
policy name and violating container in the error, including when attempted directly with `kubectl`.

This closes the gap that ArgoCD, by itself, applies whatever Git says: a bad or tampered image can no longer be admitted just
because it reached a manifest.

## Runtime visibility

StackRox collectors (eBPF) run on every node. Security tooling is isolated on its own node pool; admission components run on the
regular pool so the data path does not depend on a pre-emptible node.

## Defence in depth for this chain

| Attack | Layers that stop it |
|---|---|
| Secret committed to the repo | editor/hook (commit) → hook (push) → MR gate |
| Vulnerable dependency or code pattern | hook → MR gate → image gate |
| Tampered or unreviewed image | digest promotion → cosign verify → admission policy |
| Manual change to production | ArgoCD self-heal → GitLab SIEM alert |
| Unsigned image deployed by hand | admission denial |
| Stolen service certificate | 72-hour lifetime |
| Stolen database credential | 24-hour rotation |

See [11 · Roadmap](11-roadmap.md) for the next steps (wider policy scope, runtime threat detection, network policies).
