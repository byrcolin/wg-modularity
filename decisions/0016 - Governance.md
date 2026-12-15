# 0016 - Governance

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | TSC questions |
| **Blocked by** | — |
| **Reviewing SIGs** | TSC; SIG-Release; Linux Foundation counsel where legal |
| **Decided by / date** | — |

## Question

These are questions the TSC decides, not the schema. The WG writes up options and a recommendation for each.

## 1. Where the implementation branches live

The step branches currently live in `accesspointmg/o3de`, a company repository. Contributors may reasonably hesitate to work there, and it undercuts the charter's neutrality principle.

- **Options:**
  - (a) long-lived branches on `o3de/o3de` under a `wg/modularity/` prefix (for example `wg/modularity/step-01-monorepo-layout`), with o3de-stack run against `o3de/o3de`;
  - (b) a fork under the o3de organization;
  - (c) stay in `accesspointmg/o3de`.
- **Leaning:** (a). It needs the TSC and SIG-Build to agree on branch permissions, CI for the branches, and who may force-push during the regular syncs with `development`.

## 2. Where o3de-cli and o3de-pilot live

Today they are in `accesspointmg`.

- **Options:** move into the o3de organization (repo names, maintainers, release process), or stay external as a dependency.
- **Leaning:** move before RFC-A Phase 1 lands, because the engine's configure will depend on the CLI's resolution implementation.

## 3. Schema hosting and long-term owner

The canonical schemas must be served from the o3de organization's canonical.o3de.org ([decision 0004](0004%20-%20Descriptor%20format%20and%20schema%20bundle.md)). Who owns the schema after the WG closes: one SIG, or a cross-SIG maintainers team?

## 4. Curated index governance

Who vets entries in the official index, and against what criteria? Who may publish under a namespace such as `org.o3de`? Per-country indexes need input from Linux Foundation counsel; the 498 empty country indexes in the fork are proposed for deletion until that input exists.

## 5. Read-only projections

Whether to generate per-object read-only repositories from the monorepo, how often, and how the filter arguments are recorded so a run can be repeated. The 117 family repos extracted earlier are proposed for archiving as prior art.

## 6. Branch and release policy for object repositories

Whether the `branch-guard` release-flow check from the 2.0.0 work applies to any projected or independent object repositories.
