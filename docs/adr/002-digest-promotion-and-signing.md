<p class="eyebrow">Decision record</p>

# ADR-002: Build once, promote by digest, sign and verify

<div class="logochips" markdown>
![kaniko](../assets/logos/kaniko.png)
![trivy](../assets/logos/trivy.png)
![cosign](../assets/logos/cosign.png)
![argo](../assets/logos/argo.png)
</div>


**Status:** Accepted

<figure class="diagram" markdown>
![Related diagram](../assets/diagrams/d3-supply-chain.svg)
</figure>

## Context
Mutable tags let what was scanned differ from what runs.

## Decision
Build a candidate, scan and DAST that digest, re-tag (no rebuild), sign with cosign (Rekor), verify against a committed public key, and record the digest in Git. Enforce signatures again at admission.

## Consequences

**Benefits**

- Scanned = signed = deployed
- Independent verification at two points

**Trade-offs**

- Private signing key must be protected (keyless signing is on the roadmap)
