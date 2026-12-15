# 0010 - Modules and loading

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-B |
| **Blocked by** | 0007 |
| **Reviewing SIGs** | SIG-Core, SIG-Build |
| **Decided by / date** | — |

## Question

Should a gem's descriptor state which build targets its modules enter, how they link, and when they load, instead of leaving that only in CMake and C++?

## Context

- O3DE already has its own vocabulary and mechanism:
  - gem variants (`Clients`, `Servers`, `Unified`, `Tools`, `Builders`), created with `ly_create_alias`;
  - CMake-generated Settings Registry files that list which modules each application loads.
- Monorepo-First proposes module descriptors with types, linkage, load dependencies and an ordered list of load phases.

## First leaning

Describe modules in O3DE's own terms: its gem variants and application types, not a module type list imported from elsewhere. Generate the existing Settings Registry load lists from the resolution artifacts, so runtime behavior is unchanged at first. Derive any load phases from the real startup sequence of `ComponentApplication`, the Editor and the Asset Processor, ratified by SIG-Core (already in the WG backlog).

## Salvage

- The existing `ly_create_alias` and Settings Registry module lists.
- The ideas of Monorepo-First §8 (load dependency graph, per-build active-module manifests) where they fit O3DE's mechanism.
