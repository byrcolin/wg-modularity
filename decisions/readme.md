# O3DE WG-Modularity Decisions

This folder is the WG's record of decisions, with their reasoning, so nobody needs to have attended a meeting to follow them. WG decisions are recommendations: RFCs are accepted through o3de/rfcs and the owning SIGs, and governance questions go to the TSC.

Raise a new question with the [design question template](../.github/ISSUE_TEMPLATE/design-question.md). When it is settled, add a record here named `NNNN - <title>.md` that states the question, the options considered (including where Monorepo-First and the Layered Object Model differ), the decision, who decided it, and links to the discussion.

## Decision log

| # | Decision | Decided by | Date | Record |
|---|---|---|---|---|
| | *None yet* | | | |

## Proposed decisions

Each record is sized for discussion and a vote at one meeting. 0001 to 0004 block everything else, so they come first. The [vision](../plan/vision.md) links to each.

| # | Question | Status |
|---|---|---|
| [0001](0001%20-%20Repository%20topology%20and%20layout.md) | Repository topology and layout | Draft |
| [0002](0002%20-%20Object%20identity%20and%20naming.md) | Object identity and naming | Draft |
| [0003](0003%20-%20Versions%20and%20constraint%20grammar.md) | Versions and constraint grammar | Draft |
| [0004](0004%20-%20Descriptor%20format%20and%20schema%20bundle.md) | Descriptor format and schema bundle | Draft |
| [0005](0005%20-%20Discovery.md) | Discovery: what replaces `external_subdirectories` | Stub |
| [0006](0006%20-%20Enablement.md) | Enablement | Stub |
| [0007](0007%20-%20Dependencies%20and%20resolution.md) | Dependencies and resolution | Stub |
| [0008](0008%20-%20Overrides.md) | Overrides | Withdrawn: replaced by sources and pins in 0013 |
| [0009](0009%20-%20Services.md) | Services: unique and provided | Stub |
| [0010](0010%20-%20Modules%20and%20loading.md) | Modules and loading | Stub |
| [0011](0011%20-%20Overlays%20and%20restricted%20platforms.md) | Overlays and restricted platforms | Stub |
| [0012](0012%20-%20Distribution.md) | Distribution | Stub |
| [0013](0013%20-%20Materialization%20workspaces%20and%20lockfiles.md) | Materialization, workspaces and lockfiles | Stub |
| [0014](0014%20-%20Tooling%20contract.md) | Tooling contract: CLI, MCP, GUI | Stub |
| [0015](0015%20-%20Migration%20and%201.x%20compatibility.md) | Migration and 1.x compatibility | Stub |
| [0016](0016%20-%20Governance.md) | Governance: where the branches and tools live, schema hosting, curation, projections | Stub |

## Starting backlog

The open questions the WG starts with, from the Layered Object Model RFC (§9), the RFC threads and TSC meetings.

| # | Question | Goes to | Status |
|---|---|---|---|
| 1 | **Who owns RFC-A?** Asked by the Monorepo-First author: SIG-Platform or SIG-Core. | SIG-Core, SIG-Platform | Open |
| 2 | **Curated index governance.** Who vets entries in the official index, and what the acceptance criteria are. Discussed on 2026-10-13: possibly a small curated list of O3DE's own objects plus an uncurated community list. Needs Linux Foundation input. | TSC, LF counsel | Open |
| 3 | **Projection provenance.** How read-only per-object repos are regenerated from the monorepo, and how often. | TSC | Open |
| 4 | **ABI policy beyond glibc.** MSVC toolset floors and macOS deployment targets for binary releases. | SIG-Platform, SIG-Release | Open |
| 5 | **Loading phase ratification.** SIG-Core agrees the module loading phase list against real startup sequences. Must happen before RFC-B. | SIG-Core | Open |
| 6 | **Release record placement.** Whether per-object release records live only in the family `repo.json` or also next to the object. | SIG-Release | Open |
| 7 | **Distribution cadence.** How release lockfiles relate to the existing release process. | SIG-Release | Open |
| 8 | **Engine identity.** How engines get unique names and versions, so registration stops colliding (2026-06-30). | SIG-Core | Open |
| 9 | **Where the tools live.** Whether o3de-cli and o3de-pilot move into the o3de organization, and on what terms. | TSC | Open |

## Governance questions for the TSC

Some decisions belong to the TSC, not to a schema. For each, the WG writes up the options and a recommendation, and the TSC decides. These are due for the midpoint review at month 6 (2027-06).

| Question | Write-up | TSC decision |
|---|---|---|
| Repository layout | *TBD* | *Pending* |
| Read-only per-object repos (projections) | *TBD* | *Pending* |
| Whether o3de-cli and o3de-pilot move into the o3de organization | *TBD* | *Pending* |
| Who curates the official object index | *TBD* | *Pending* |
