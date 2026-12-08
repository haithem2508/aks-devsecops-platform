# ADR-005: Identity-derived secrets

**Status:** Accepted

## Context
Passwords copied into Kubernetes Secrets and manual unseal were leak and availability risks.

## Decision
Use Azure workload identity for cloud access, OpenBao with Kubernetes auth for credentials (24 h rotation) and 72 h PKI certificates, and Key Vault for auto-unseal. Applications restart cleanly on rotation.

## Consequences
+ nothing long-lived to leak; + automated rotation; - consumers must handle rotation; - secret manager availability becomes a dependency (HA on roadmap).
