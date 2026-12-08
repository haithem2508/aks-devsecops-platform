<p class="eyebrow">Decision record</p>

# ADR-003: DefectDojo + Grafana instead of SonarQube

<div class="logochips" markdown>
![defectdojo](../assets/logos/defectdojo.png)
![grafana](../assets/logos/grafana.png)
![loki](../assets/logos/loki.png)
![semgrep](../assets/logos/semgrep.png)
</div>


**Status:** Accepted

<figure class="diagram" markdown>
![Related diagram](../assets/diagrams/d4-reporting.svg)
</figure>

## Context
Centralisation needed across six report formats and per-branch results; SonarQube Community lacks branch analysis and covers only its own analysis; node capacity was constrained.

## Decision
Use DefectDojo (re-import with history) for findings and Grafana for pipeline and security events; keep Semgrep/Bandit for SAST and SonarLint in the IDE.

## Consequences

**Benefits**

- One place for all scanners with trends

**Trade-offs**

- No maintainability/duplication metrics
- SonarQube can be added later without changing the gate
