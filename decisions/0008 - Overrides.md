# 0008 - Overrides (withdrawn)

| | |
|---|---|
| **Status** | Withdrawn 2026-12-12, before any vote. Replaced by sources and pins in [decision 0013](0013%20-%20Materialization%20workspaces%20and%20lockfiles.md#sources-and-pins). |
| **Layer / RFC** | — |
| **Decided by / date** | — |

## What it was

Explicit `gem_overrides[]` entries in `project.json`, from Monorepo-First §6, adopted unchanged by the Layered Object Model. Each entry named a gem, the path of a replacement, the replaced gem's `id`, a constraint and a required `reason`. A same-name copy without an entry was an error. It came with a CI audit and mandatory `public_tests[]`.

## Why it is withdrawn

Overrides solved a problem that this model no longer has.

- Monorepo-First's configure scanned engine gems and project gems into one scope, so a project gem could collide with an engine gem of the same name, and something had to break the tie.
- [Decision 0001](0001%20-%20Repository%20topology%20and%20layout.md) removes the tiers: every gem lives in its repository's `Gems/<GemName>`, so one tree can't hold two gems with the same name.
- Choosing which copy of a gem goes into a tree is a workspace choice made during acquisition, as a pin over sources ([decision 0013](0013%20-%20Materialization%20workspaces%20and%20lockfiles.md#sources-and-pins)). Configure then sees exactly one candidate per name ([decision 0007](0007%20-%20Dependencies%20and%20resolution.md)).
- The concern behind the audit, a project silently keeping a stale copy of a fixed gem, is covered by the lock recording each object's source and hash, and by the CLI reporting objects not taken from their default source.
- `project.json` stays free of source information, so a project builds unchanged from any set of sources.

The number 0008 is not reused.
