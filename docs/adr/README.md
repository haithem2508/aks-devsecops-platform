<p class="eyebrow">Decision record</p>

# Architecture decision records

<div class="logochips" markdown>
![argo](../assets/logos/argo.png)
![cosign](../assets/logos/cosign.png)
![defectdojo](../assets/logos/defectdojo.png)
![openbao](../assets/logos/openbao.png)
![gitleaks](../assets/logos/gitleaks.png)
</div>


| ADR | Decision |
|---|---|
| [001](001-gitops-pull-deployment.md) | Deploy by GitOps pull; CI never writes to the cluster |
| [002](002-digest-promotion-and-signing.md) | Build once, promote by digest, sign and verify |
| [003](003-defectdojo-over-sonarqube.md) | DefectDojo + Grafana instead of SonarQube |
| [004](004-fail-closed-single-gate.md) | One fail-closed gate script decides |
| [005](005-openbao-workload-identity.md) | Identity-derived secrets: OpenBao + Azure workload identity |
