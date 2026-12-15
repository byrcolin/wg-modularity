# 0005 - Discovery

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-A |
| **Blocked by** | 0001, 0002, 0004 |
| **Reviewing SIGs** | SIG-Core, SIG-Build |
| **Decided by / date** | — |

## Question

How do tools find the objects in a tree, what replaces `external_subdirectories`, and how do objects outside the tree take part? Examples of outside objects: o3de-extras, a studio's shared gems, a project that lives somewhere else.

## Context

- `external_subdirectories` means both "a gem is here" and "add this CMake folder". Tools scan it and discard folders without a `gem.json` (rfcs#53 item 22).
- Users register gem folders machine-wide (`o3de register --all-gems-path <extras>/Gems`, and user-level `external_subdirectories`). One machine's paths then change what a build contains, invisibly to teammates.
- [Decision 0001](0001%20-%20Repository%20topology%20and%20layout.md) proposes that every tree is a repo object declaring its children by relative path.
- Engine registration collides when two engines share a name (TSC 2026-06-30).
- Step 1 already writes the engine path into `user/project.json` and adds `<build>/engine.json.location`.

## Options

- **How children are listed:**
  - (a) each object listed explicitly;
  - (b) entries may also name a folder, which is scanned one level deep for descriptors;
  - (c) fixed default folders (`Gems/`), scanned recursively.
- **Non-object CMake folders:** a separate `build_roots[]` list, never scanned for objects (rfcs#53, Monorepo-First).
- **Objects outside the tree:**
  - (i) only by bringing them into the tree (submodule, vendored copy, or acquisition);
  - (ii) also user-registered repository roots, allowed in development mode only, recorded in the build artifacts as non-reproducible and rejected by CI;
  - (iii) project-declared external paths.

## First leaning

(b) plus `build_roots[]`, with (i) as the reproducible path and (ii) to keep today's o3de-extras workflow during migration. Engines are registered by path, carrying `id` and `version`. Two checkouts of the same engine never overwrite each other, and a project selects one explicitly when more than one matches.

**One object per name.** A tree being configured contains at most one object with a given name. Discovering a second is an error that names both paths. Choosing between copies happens before configure, in the workspace ([decision 0013](0013%20-%20Materialization%20workspaces%20and%20lockfiles.md#sources-and-pins)), never by precedence rules during discovery.

## Salvage

- Step 1's `engine_path` handling and `engine.json.location`.
- o3de-cli `register`.
- Monorepo-First §4, §11.1 and §12.5 (the disposition of user-level registrations, including o3de-extras).
