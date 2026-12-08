<p class="eyebrow">Roadmap</p>

# 11. Roadmap

<div class="logochips" markdown>
![azure](assets/logos/azure.png)
![kubernetes](assets/logos/kubernetes.png)
![openbao](assets/logos/openbao.png)
![stackrox](assets/logos/stackrox.png)
![cosign](assets/logos/cosign.png)
![argo](assets/logos/argo.png)
</div>


Expressed as capability goals.

## Pipeline & governance
- Enforce "pipelines must succeed" and full branch protection on every repository in the delivery path.
- Keyless signing and signed SBOM attestations bound to each digest.
- Automated dependency updates so fixable CVEs arrive as merge requests.
- HTML reports for every scanner (today: DAST).
- Replace the archived image-build tool.

## Platform
- Highly available secret manager with a hardware-backed unseal key.
- Platform trust-store distribution so every client verifies the secret manager's certificate.
- Least-privilege, per-application database identities.
- Eliminate remaining legacy cluster access paths so the GitOps controller is the only deployer.
- Spread admission components across failure domains; extend capacity accordingly.

## Runtime
- Extend admission policy beyond the application namespace; verify third-party sidecars by signature.
- Runtime threat detection (unexpected shells, outbound connections).
- Network policies (policy engine), multi-replica application, disruption budgets.

## Observability
- Alerting rules from the SIEM dashboards to the on-call channel.
- Optional SonarQube for maintainability metrics, without changing the gate.
