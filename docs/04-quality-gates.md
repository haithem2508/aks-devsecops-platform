---
hide:
  - toc
---

<p class="eyebrow">Quality gates</p>

# 4. Quality gates & exemptions

<div class="logochips" markdown>
![gitleaks](assets/logos/gitleaks.png)
![semgrep](assets/logos/semgrep.png)
![bandit](assets/logos/bandit.png)
![trivy](assets/logos/trivy.png)
![zap](assets/logos/zap.png)
![defectdojo](assets/logos/defectdojo.png)
</div>

<figure class="diagram" markdown>
![Where each control runs and what it blocks: the later the fix, the higher the cost.](assets/diagrams/security-layers.svg)
<figcaption>Where each control runs and what it blocks: the later the fix, the higher the cost.</figcaption>
</figure>

Scanners only scan. **One script decides.** Changing the security policy is therefore a code review of a single file, not a
configuration scattered across tools.

## Thresholds

| Scanner | Blocks | Reported only | Rationale |
|---|---|---|---|
| ![](assets/logos/gitleaks.png){ .tlogo } gitleaks | any finding | – | A leaked credential is an incident whatever its severity; it must be revoked |
| ![](assets/logos/semgrep.png){ .tlogo } Semgrep | `ERROR` | `WARNING`, `INFO` | ERROR rules are exploitable patterns (injection, root container); audit hints shouldn't stop delivery |
| ![](assets/logos/bandit.png){ .tlogo } Bandit | `HIGH` | `MEDIUM`, `LOW` | HIGH = dangerous API with high confidence; lower levels are noisy and Semgrep covers the same SQL-injection class at ERROR |
| ![](assets/logos/trivy.png){ .tlogo } Trivy (deps, image) | `CRITICAL`/`HIGH` **with a fixed version** | unfixed, `MEDIUM` and below | CVSS ≥ 7.0 *and* an action exists; unfixable CVEs are documented in VEX instead of freezing every release |
| ![](assets/logos/trivy.png){ .tlogo } Trivy config | `CRITICAL`/`HIGH` | `MEDIUM` and below | Root user / writable filesystem are directly exploitable after a breakout |
| ![](assets/logos/zap.png){ .tlogo } OWASP ZAP | `High` alerts | `Medium`, `Low` | High = exploitable in the running app; the rest are hardening items |

Blocking only on *fixable* HIGH/CRITICAL vulnerabilities is deliberate: a gate that blocks on every CVE trains teams to bypass it.

## Fail closed

Each gate mode (`code`, `image`, `dast`) expects a list of reports. **A missing, empty or invalid report blocks** as if it had
findings, so a crashed scanner can never mean "passed". For IaC the gate additionally checks that *both* targets (Dockerfile and
chart) were actually scanned: a chart that cannot be rendered is otherwise skipped silently.

## Readable output

- `gate-summary.md`: one line per scanner, blocking findings listed; becomes the merge-request description.
- `gate-junit.xml`: each blocking finding is a failed test in the GitLab test-report widget.

## Exemption process

False positives and accepted risks are handled **in the repository**, so each exemption is reviewed in a merge request and stays
in Git history (who, when, why).

| Scanner | Mechanism | Rule |
|---|---|---|
| ![](assets/logos/gitleaks.png){ .tlogo } gitleaks | fingerprint in an ignore file | comment with the reason; a real secret is revoked, never ignored |
| ![](assets/logos/semgrep.png){ .tlogo } Semgrep | inline `nosemgrep: <rule-id>` | reason required on the same line |
| ![](assets/logos/bandit.png){ .tlogo } Bandit | inline `nosec <test-id>` | reason required |
| Trivy deps/config | ignore file | `statement` and `expired_at` (≤ 90 days) required; after expiry it blocks again |
| Trivy image | OpenVEX statement (`not_affected` + justification) | justification traced to the threat model |
| ZAP | rules file | rule id, `IGNORE`, reason |

`--no-verify` is never an exemption: the push hook and the CI gate scan the same content again.
