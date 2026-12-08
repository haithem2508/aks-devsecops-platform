<p class="eyebrow">Decision record</p>

# ADR-005: Identity-derived secrets

<div class="logochips" markdown>
![openbao](../assets/logos/openbao.png)
![azure](../assets/logos/azure.png)
![kubernetes](../assets/logos/kubernetes.png)
![certmanager](../assets/logos/certmanager.png)
</div>


**Status:** Accepted

<figure class="diagram" markdown>
![Related diagram](../assets/diagrams/d7-simple-secrets.svg)
</figure>

## Context
Passwords copied into Kubernetes Secrets and manual unseal were leak and availability risks.

## Decision
Use Azure workload identity for cloud access, OpenBao with Kubernetes auth for credentials (24 h rotation) and 72 h PKI certificates, and Key Vault for auto-unseal. Applications restart cleanly on rotation.

## Consequences

**Benefits**

- Nothing long-lived to leak
- Automated rotation

**Trade-offs**

- Consumers must handle rotation
- Secret manager availability becomes a dependency (HA on roadmap)
