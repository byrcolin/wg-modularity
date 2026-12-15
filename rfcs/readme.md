# O3DE WG-Modularity RFCs

This folder holds the canonical copies of the Schema 2.0.0 RFC drafts while the WG works on them. RFCs are accepted through [o3de/rfcs](https://github.com/o3de/rfcs) and the owning SIGs, not here. Once an RFC is filed, its o3de/rfcs issue is the place for review; this folder keeps the draft history and links to it.

## Source designs

These are source designs, not authorities. The WG judges each idea on its merits, whatever its source, records the options and the reasoning in [decisions](../decisions/readme.md), and the owning SIG and the RFC process decide. The WG's current synthesis is the [vision](../plan/vision.md).

- [rfcs#53](https://github.com/o3de/rfcs/issues/53): the original Schema 2.0.0 proposal (January 2024), and the [trail of four documents](https://github.com/o3de/rfcs/issues/53#issuecomment-6222254027).
- [Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24) (ericliusunniy), also filed as [o3de#19989](https://github.com/o3de/o3de/issues/19989).
- [A Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7) (byrcolin), the WG's working baseline.

## The four RFCs

RFC-A **must** be self-contained and useful if nothing else merges. RFC-B and RFC-C **must not** change RFC-A semantics after the fact. RFC-D **must not** add fields to core descriptors and **must** stay removable: deleting every Distribution layer document leaves the core (the Object, Module and Overlay layers) unchanged. The layers and terms are defined in the [glossary](../plan/glossary.md).

| RFC | Layer | Contents | Phases | Owning SIG | Draft | o3de/rfcs | Status |
|---|---|---|---|---|---|---|---|
| RFC-A | Object layer | Core descriptors (`engine`, `project`, `gem`, `overlay`, compat `template`), identity, SemVer constraints, discovery through declared children with one object per name, enablement, dependencies, unique services, per-build-combination resolution artifacts | 0–2 | *TBD* (SIG-Core or SIG-Platform) | *TBD* | *Not filed* | Not started |
| RFC-B | Module layer | `modules[]`, module types, loading phases, load DAG, gating, content capability, active-module and active-content manifests, CMake target-graph validation | 3–4 | *TBD* | *TBD* | *Not filed* | Not started |
| RFC-C | Overlay layer | Unified overlay model, `module_sources[]`, conflict policy, restricted-platform migration | 5–6 | *TBD* | *TBD* | *Not filed* | Not started |
| RFC-D | Distribution layer | `repo.json` indexes, per-object release records, content hashes, platform/ABI tokens, acquisition tooling, workspaces (sources, pins and materialization), engine as installable object, distribution lockfiles | Parallel track, gated | *TBD* | *TBD* | *Not filed* | Not started |

## Adding a draft

Add each draft as `RFC-<letter> <title>.md` in this folder by pull request. When it is filed in o3de/rfcs, update the table above with the link and keep the copy here in step with the filed version.
