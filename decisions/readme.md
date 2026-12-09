# O3DE WG-Modularity Decisions

This folder is the WG's record of decisions, with their reasoning, so nobody needs to have attended a meeting to follow them. WG decisions are recommendations: RFCs are accepted through o3de/rfcs and the owning SIGs, and governance questions go to the TSC.

Raise a new question with the [design question template](../.github/ISSUE_TEMPLATE/design-question.md). When it is settled, add a record here named `NNNN - <title>.md` that states the question, the options considered (including where Monorepo-First and the Layered Object Model differ), the decision, who decided it, and links to the discussion.

## Decision log

| # | Decision | Decided by | Date | Record |
|---|---|---|---|---|
| | *None yet* | | | |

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
