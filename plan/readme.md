# O3DE WG-Modularity Implementation Plan

This folder holds the Schema 2.0.0 implementation plan: the phases, the step PRs in each phase, and who owns them. **Implementation plan v1** is due at month 2 (2027-02).

## Rules for every step

1. **Small steps.** Every change is a PR a reviewer can understand in one sitting. Step branches stay current with `development`.
2. **SIG review.** Every step PR needs the same approvals as any other PR from the reviewers and maintainers of the code it touches. The WG doesn't approve its own code.
3. **Nothing breaks for 1.x users.** 1.x and 2.0 run side by side until the TSC approves a deprecation date.
4. **Configure stays offline and repeatable.** Configure and build never read distribution data or the network.
5. **One implementation.** The CLI, the GUI and CMake share one resolution implementation.
6. **Tested before merge.** Each step ships with its tests, and passes shadow validation against 1.x results in CI.
7. **Regressions first.** A regression caused by a WG change is fixed before new step work continues.

## Phases

| Phase | RFC | Work | Reviewing SIGs | Status |
|---|---|---|---|---|
| Step 1 | Topology | Monorepo layout restructure: `repo.json` at the root, one folder per object type. Builds and runs on Windows, Linux and macOS: [`restructure/monorepo-layout`](https://github.com/accesspointmg/o3de/tree/restructure/monorepo-layout) | SIG-Build, SIG-Core | Ready for review |
| 0–2 | RFC-A | Schema documents and validators, 1.x sidecars and field mapping, resolution in o3de-cli, per-combination manifests, 1.x migration | SIG-Core, SIG-Build | Not started |
| 3–4 | RFC-B | Module descriptors, loading phases, active-manifest generation, engine runtime support for 2.0 manifests | SIG-Core, SIG-Build | Not started |
| 5–6 | RFC-C | Overlay model, `conflict_policy`, `module_sources[]`, override auditing, restricted-platform migration | SIG-Platform, SIG-Core | Not started |
| Parallel | RFC-D | Indexes, release records, hashes, platform/ABI tokens, acquisition, binary consumption, distribution lockfiles | SIG-Release, SIG-Security, SIG-Platform | Not started |
| Migration | All | o3de-extras and the canonical repo index (`repo.json` pilot first), third-party gem authors, engine identity and registration | SIG-Docs-Community, SIG-Release | Not started |
| GUI | All | Replace the Project Manager with a client of the single o3de-cli implementation | SIG-UI-UX | Not started |

## Acceptance

Each phase is checked before it merges:

- **Shadow validation.** 2.0 results match 1.x results for the same tree, in CI.
- **RFC acceptance tests**, as defined in each RFC. RFC-D adds at least:
  - *Removability:* deleting all distribution data leaves configure and build unchanged.
  - *Idempotent acquisition* with hash verification.
  - *Binary substitution:* consuming a binary release produces the same target graph, minus the compiled targets.
  - *Round trip:* monorepo to projection to acquisition gives a byte-identical tree.

## Existing work

| Component | Exists today | Must change to match the RFCs | New work |
|---|---|---|---|
| o3de-cli | *TBD* | *TBD* | *TBD* |
| o3de-pilot | *TBD* | *TBD* | *TBD* |
| CMake integration | *TBD* | *TBD* | *TBD* |
| Engine runtime | *TBD* | *TBD* | *TBD* |

## Step documents

Once accepted, each step gets its own document in this folder named `Step NN - <title>.md`, with its owner, size, reviewing SIGs, acceptance criteria and PR links. Propose a step with the [implementation step template](../.github/ISSUE_TEMPLATE/implementation-step.md).
