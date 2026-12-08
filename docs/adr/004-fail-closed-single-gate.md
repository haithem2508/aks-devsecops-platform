<p class="eyebrow">Decision record</p>

# ADR-004: One fail-closed gate script decides

<div class="logochips" markdown>
![gitleaks](../assets/logos/gitleaks.png)
![semgrep](../assets/logos/semgrep.png)
![bandit](../assets/logos/bandit.png)
![trivy](../assets/logos/trivy.png)
![zap](../assets/logos/zap.png)
</div>


**Status:** Accepted

<figure class="diagram" markdown>
![Related diagram](../assets/diagrams/pipeline-before-after.svg)
</figure>

## Context
Scanner-native thresholds are scattered and silently skip on error; a crashed scanner looked like a pass.

## Decision
Scanners always report; a single reviewed script applies justified thresholds, treats missing/invalid reports as blocking, and emits a summary and JUnit.

## Consequences

**Benefits**

- Policy changes are one code review
- No silent pass

**Trade-offs**

- The script is critical code and must itself be tested and reviewed
