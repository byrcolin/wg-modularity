# 0015 - Migration and 1.x compatibility

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | All, Phase 0 onward |
| **Blocked by** | 0004 |
| **Reviewing SIGs** | SIG-Core, SIG-Docs-Community, SIG-Release |
| **Decided by / date** | — |

## Question

How do existing 1.x users move over (engine, gems, projects, o3de-extras, the canonical index, third-party and commercial gems) without anything breaking before the TSC sets a deprecation date?

## First leaning

- Sidecars and selection per [decision 0004](0004%20-%20Descriptor%20format%20and%20schema%20bundle.md).
- Regenerated mapping files.
- Shadow validation in CI: 2.0 results compared with 1.x results for the same tree, reported first and blocking later.
- A fixed lookup table for old engine versions.
- Fix real 1.x data bugs found along the way, such as invalid SPDX expressions (`Apache-2.0 Or MIT`).
- Upgraded constraints that constrain nothing are dropped rather than faked.
- The upgrader never fills a missing field from a parent, licenses above all ([decision 0004](0004%20-%20Descriptor%20format%20and%20schema%20bundle.md), no inheritance). In the step 1 tree only `engine.json` and AutomatedTesting's `project.json` lack a license; their owners add one.
- User-level registrations get a per-entry report that suggests what to do, and never edit shared files automatically.
- o3de-extras pilots the `repo.json` changes, as suggested at the TSC on 2026-06-30.

## Salvage

- The o3de-cli upgrader and mapping files, once fixed.
- Monorepo-First §12.
