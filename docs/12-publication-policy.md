# 12. Publication policy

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
