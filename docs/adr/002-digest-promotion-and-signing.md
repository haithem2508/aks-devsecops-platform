# ADR-002: Build once, promote by digest, sign and verify

**Status:** Accepted

## Context
Mutable tags let what was scanned differ from what runs.

## Decision
Build a candidate, scan and DAST that digest, re-tag (no rebuild), sign with cosign (Rekor), verify against a committed public key, and record the digest in Git. Enforce signatures again at admission.

## Consequences
+ scanned = signed = deployed; + independent verification at two points; - private signing key must be protected (keyless signing is on the roadmap).
