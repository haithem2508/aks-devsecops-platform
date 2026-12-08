<p class="eyebrow">Publication policy</p>

# 12. Publication policy

<div class="logochips" markdown>
![azure](assets/logos/azure.png)
![kubernetes](assets/logos/kubernetes.png)
![gitlab](assets/logos/gitlab.png)
</div>


This documentation describes *what* was built and *why*. It intentionally omits the material that would let a reader locate,
impersonate or attack the running system.

**Published:** architecture, design rationale, control descriptions, thresholds, decision records, generalised results, lessons.

**Not published:**

- infrastructure-as-code, Helm values, pipeline definitions and scripts;
- hostnames, subscription/tenant identifiers, resource names, namespaces of the live environment;
- identifiers of individual pipelines, commits and releases;
- screenshots of live consoles (they leak names, URLs and identities);
- credentials, key material, or any history of credential handling;
- operational runbooks, emergency procedures and the detailed list of currently open hardening items.

Names that appear in this repository (components, roles, thresholds) are **generic or illustrative**. The roadmap
([11](11-roadmap.md)) is expressed at the level of capability, not as a list of exploitable gaps.
