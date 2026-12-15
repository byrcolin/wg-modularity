# 0013 - Materialization, workspaces and lockfiles

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-D |
| **Blocked by** | 0001, 0007, 0012 |
| **Reviewing SIGs** | SIG-Release, SIG-Build |
| **Decided by / date** | — |

## Question

What does assembling a tree from sources produce, how does it choose which copy of each object to use, how does it include objects that are being edited locally, and what records the result?

## Context

The pilot test workspace ([inventory §7](../plan/inventory.md#7-test-workspace-composed-by-o3de-pilot-june-2026)):

- Hardlinking is cheap: 30,014 files cost about 23 MB.
- But the record is 6.5 MB of absolute paths that break when the folder moves.
- Gem placement had no single rule, and 20 gems arrived still nested inside `atom` and `atom_rhi`.
- The hardlinked files are writable. A file checked on 2026-12-12 had 4 links and no read-only flag. Editing it in place changes every tree that shares it, and the store copy too. An editor that saves by writing a new file and renaming it instead breaks the link, and that tree quietly diverges.

This decision also replaces the withdrawn [decision 0008](0008%20-%20Overrides.md). Monorepo-First needed explicit overrides because configure scanned engine gems and project gems into one scope, so two gems with the same name could collide there. With no gem tiers ([decision 0001](0001%20-%20Repository%20topology%20and%20layout.md)) and one folder per name, the tree being configured can't hold two copies of a gem. Choosing which copy goes into the tree is done here, in the workspace, before configure.

## Sources and pins

- **A source is a pool of candidate objects:** the monorepo, a game's repository, a studio's shared repository, an index. The monorepo is just a large source; its `repo.json` children are its catalog. It can hold hundreds of gems and projects, and only the ones a workspace needs are used.
- **A workspace lists its sources, in priority order, and its pins.** A pin fixes one object to a version, a source, or both: "Atom_RPI from `../mygame`", or "PhysX 4.0.0".
- **Solving runs over the sources, respecting the pins, and picks exactly one candidate per name.** Only the chosen candidates are placed in the tree. Configure then computes the closure over one candidate per name and has nothing left to choose ([decision 0007](0007%20-%20Dependencies%20and%20resolution.md)).
- **`project.json` never says where a gem comes from.** It names the gems it needs and their constraints. Sources and pins belong to the workspace, so the same project can be built from the monorepo, from an index, or against a studio fork without editing it.
- **The monorepo building itself is the same model:** the monorepo used as its own workspace, every object in place, one candidate per name guaranteed by the folder rule.
- **Visibility replaces Monorepo-First's override audit.** The lock records each object's source and hash. A command such as `o3de outdated` or `o3de why <gem>` shows any object not taken from its default source, and whether that source has a newer release. That covers the real concern behind audited overrides: a project quietly keeping a stale copy after the upstream copy got a fix.

## How a workspace includes an object

| Option | Live edits | Cost | Problems |
|---|---|---|---|
| (a) Copy | No | Full size | Goes stale immediately |
| (b) File hardlinks from the local store | Unsafe | Almost free | Writable links let one tree's edit change the store and every other tree; replace-on-save editors silently break the link; hardlinks can't cross volumes |
| (c) Directory links (symlinks, or junctions on Windows) to the source's folder | Yes | Free | Some tools resolve real paths and then see files outside the tree (file watchers, Asset Processor, debuggers); Windows symlinks need Developer Mode, junctions don't |
| (d) Reference in place: the workspace's generated `repo.json` lists the source folder's path | Yes | Free | Needs an exception to 0001's rule that child paths stay inside the repository; the tree only works on this machine |

## First leaning

- **Objects from the local store use (b), with the linked files made read-only.** Store objects are immutable releases, and an edit must fail loudly, not leak into other trees. To change one, the user moves it into a local source they own (a fork in their game repository), which is a deliberate step the lock records.
- **Objects from a local source under active development use (d).** A workspace is generated and machine-local anyway; only its lock is meant to travel. So 0001's rule binds source repositories (the monorepo, game repositories), which must stay portable, but not generated workspace trees. Such entries are recorded in the lock as `local`, flagged non-reproducible, and rejected by CI, as in [decision 0005](0005%20-%20Discovery.md) option (ii). (d) is preferred over (c) because tools see real paths and it needs no link permissions on any platform.
- **The output is a repository-shaped tree** with a generated `repo.json` ([decision 0001](0001%20-%20Repository%20topology%20and%20layout.md)): the engine under `Engines/`, every gem under `Gems/<GemName>` (acquired gems and the project's own alike, none left inside the engine or the project), and the project under `Projects/`.
- **The workspace manifest** holds only intent: the sources and the pins. It is a Distribution layer document and stays short and hand-editable.
- **The lock** holds the result: a short, portable, committable list. Each entry has the canonical name, version, artifact form (source or binary), source (index, URL or `local`) and hash. No absolute paths, and no list of files.
- Configure never reads the manifest or the lock. `o3de install` reproduces a tree from the lock, and `o3de verify` checks a tree against it.
- "Workspace" names an assembled tree together with its manifest and lock. It is not a core object: the core sees only an ordinary tree.

## Questions for the vote

1. Sources and pins in the workspace instead of override entries in `project.json`: yes or no?
2. Which of (a) to (d) for store objects, and which for local sources under development?
3. Does 0001's "child paths stay inside the repository" rule bind source repositories only, leaving generated workspace trees free to reference local sources?

## Salvage

- The o3de-cli store, hardlinking, and `workspace lock/verify-lock`.
- o3de-cli `workspace override <ws> <object> --version`: already a workspace pin that triggers a new solve.
- npm's `package.json` and `package-lock.json` split between intent and result; `npm link` as the UX reference for local sources.
