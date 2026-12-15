# O3DE Modularity: Vision

> **Status: draft for WG discussion.** This is the working group's statement of where modularity is going. It rewrites [A Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7) using what the WG has learned since: the step 1 restructure, the working o3de-cli and o3de-pilot code, the published schemas, and a test workspace. See the [inventory](inventory.md) for that evidence.
>
> The vision is short on purpose. Every point that can be argued about lives in its own [decision record](../decisions/readme.md), sized to be discussed and voted on in one meeting. When a decision changes, this page changes only its link. Terms such as *materialization*, *acquisition* and *reverse-DNS* are defined in the [glossary](glossary.md).

## What modularity is for

O3DE should be assembled the way modern software is assembled. A person or an AI agent should be able to:

- create a project,
- add the gems it needs,
- get exactly those objects at known versions, verified,
- build offline,
- share the result so anyone else can reproduce it.

Today O3DE is assembled by cloning one very large repository, registering paths by hand, and compiling everything. Engine identity collides when two engines share a name. Gems are found through a field (`external_subdirectories`) that also means "any CMake folder." And object management is implemented three times: in `scripts/o3de`, in the Project Manager's C++ code, and in CMake.

## Goals

1. **One object model.** Engines, projects, gems, templates, overlays and repos are all described the same way. Each has a stable identity, a version, its own licenses and validatable metadata.
2. **A package-manager experience, with C++ rules.** `init`, `add`, `install`, `update`, `lock` and `publish` should feel like npm or Cargo. But one build contains exactly one version of each object, because two versions of the same C++ library can't be linked into one build. "npm-like" describes the experience, not npm's nested-versions model.
3. **The CLI is the complete interface.** Everything can be done headless through the `o3de` CLI and its machine-readable output. That is how AI agents, CI and scripts drive O3DE. The GUI is a client of the CLI and can do nothing the CLI can't.
4. **Humans still edit.** Descriptors stay short, readable JSON that a person can write by hand with editor validation and hints. Tools write the same files a human would.
5. **Configure is offline and repeatable.** Configure, validation, build and runtime read only files already on disk. They never touch the network, never download, and never choose between candidate versions. The WG charter fixes this.
6. **The monorepo stays the development venue.** Engine development keeps one PR, one CI run, one revertible commit. Consumers can still obtain one object, or a prebuilt engine, without cloning everything.
7. **Prebuilt binaries are first-class.** A gem or engine can be released as a verified, platform-tagged binary and used in place of compiling its source, without changing anything else in the build.
8. **Nothing breaks for 1.x users** until the TSC approves a deprecation date. 1.x and 2.0 run side by side.
9. **Small steps.** Every change lands as a PR a reviewer can understand in one sitting, as a stack of branches each built on the last.

## Principles

- **Every object describes only itself, and inherits nothing.** No object copies another object's metadata into its own (rfcs#53), and no value flows down from a containing repo, engine or project. A gem with no license declared has no license declared; it does not get its repo's. What the file says is the whole truth about the object, so a gem cut out of the monorepo stays correct, and a person or an AI agent reading one file never has to walk up a tree to know what it means ([decision 0004](../decisions/0004%20-%20Descriptor%20format%20and%20schema%20bundle.md)).
- **Being found is not being enabled.** An object being present on disk doesn't put it in a build. Enablement is declared.
- **Every tree has the same shape.** The engine monorepo, a game's repository, and a tree assembled from downloads are all repo objects. Each declares its children and keeps them in standard folders: `Engines/`, `Gems/`, `Projects/`, `Templates/` ([decision 0001](../decisions/0001%20-%20Repository%20topology%20and%20layout.md)). The tools treat them identically.
- **A gem is a gem.** There are no engine gems and project gems. Every gem lives in its repo's `Gems/` folder, one folder per gem, never nested in another gem, an engine or a project. What a build includes is decided by enablement and dependencies, not by where a gem sits.
- **Every object can be cut out.** Each object's folder is self-contained, so a single git path filter extracts any gem from the monorepo, with its history, without cloning everything. That is what makes per-object releases and projections cheap.
- **Distribution is a separate, removable layer.** Release, index and download data never appears in core descriptors. Deleting every distribution document leaves configure and build unchanged.
- **Bad data fails loudly**, with a stable error code and the full chain of references that led to it.
- **One implementation.** The CLI, the GUI and CMake share one resolution implementation, as the charter requires.
- **Ideas are judged on merit.** The design documents this vision draws on are inputs, not authorities. O3DE is its own engine and doesn't copy any other engine's model.

## The model: four layers

| Layer | RFC | What it covers | Who reads it |
|---|---|---|---|
| **Object layer** | RFC-A | Descriptors, identity, versions, discovery through declared children, enablement, dependencies, services, resolution artifacts | Every tool, every tree |
| **Module layer** | RFC-B | What a gem's code builds into (gem variants and targets), load order, content mounting, the module lists the runtime reads | Build system, runtime, GUI |
| **Overlay layer** | RFC-C | Controlled additions to an existing object's files, including restricted-platform code and local patches | Platform owners, local patches |
| **Distribution layer** | RFC-D | Indexes, release records, hashes, binaries, acquisition, materialization, lockfiles, the engine as an installable object | CLI acquisition commands, GUI, index operators, vendors |

The Object, Module and Overlay layers are **the core**. The Distribution layer is optional, and these rules keep it separable:

- **Separate documents.** No distribution field appears in a core descriptor.
- **Hermetic configure.** Configure and build never read Distribution layer data or the network.
- **Acquisition only writes a tree.** Acquiring something places files in a tree and declares them as children. After that, the tree is valid with no memory of how it was made.
- **Solving happens only on request.** When every dependency has exactly one local candidate, resolution is just computing the closure and checking constraints. Choosing between candidates happens only inside explicit acquire or upgrade commands, and their output is a proposed change for the user to accept.
- **Releases declare compatibility.** An object released on its own must declare its engine compatibility. "Same commit as the engine" is a monorepo fact and doesn't travel.
- **Lockfiles belong to distribution.** Build artifacts are deletable intermediates; pinned sets of releases exist only in the Distribution layer.
- **Canonical names identify releases.** See [decision 0002](../decisions/0002%20-%20Object%20identity%20and%20naming.md).

## Who this is for

**An AI agent.** It installs the CLI, runs `o3de init`, `o3de add`, `o3de install` and `o3de build`, and reads `--json` results with stable error codes. When something fails, it reads the resolution artifacts to learn why a gem is in the build or why a module didn't load, and fixes the descriptor. It never needs a GUI, and it never needs to know where a human clicked.

**A human using o3de-pilot.** The same steps through a GUI. Pilot shows engines, projects, gems and their provenance, and runs CLI commands for every action. Anything a human does in pilot appears as a CLI command that can be replayed.

**An engine contributor.** Clones the monorepo and builds. The Distribution layer is never touched; the monorepo is a repo object whose children are the engine, its gems, projects and templates. Daily work is unchanged except that every gem lives in its own folder.

**A game team.** Their repository is a repo object too: their project under `Projects/`, their own gems under `Gems/`, beside any gems they acquired. Those gems are treated exactly like the engine's.

**A gem author or vendor.** Writes a `gem.json`, declares compatibility, and publishes source or binary releases to any index that uses the open format. A vendor that can't ship source ships a binary, verified by hash, optionally gated by entitlement.

**A licensed platform developer.** Authenticates to a partner index and acquires a restricted platform as an overlay. Acquisition builds a tree that happens to support that platform. The public schema and public repos never contain restricted content.

## What changed from the Layered Object Model

| Topic | Layered gist | This vision | Why |
|---|---|---|---|
| Shape of a tree | Engine tree plus project tree; a `repo.json` in a tree is inert distribution data | Every tree is a repo object whose `repo.json` declares children by relative path. Discovery reads it, locally and offline. | Matches the step 1 layout, rfcs#53's `children`, and what materialization produces |
| Kinds of gem | Engine gems and project gems, with layering rules between them | One kind of gem, in the repo's `Gems/` folder | Where a gem sits shouldn't change what it is. Resolution already keeps the engine buildable on its own: the engine's build contains only what it names. |
| Nesting | Allowed | Not allowed: one object per folder, and each folder self-contained | One git path filter extracts any object, which keeps per-object releases and projections cheap |
| Layers | Layers A to D | Object, Module, Overlay and Distribution layers ([glossary](glossary.md)) | Names say what each layer does |
| Naming | Short names in the tree; canonical names at release | Same, made concrete in [decision 0002](../decisions/0002%20-%20Object%20identity%20and%20naming.md) | The current schemas and CLI require reverse-DNS names everywhere, which would rename every CMake target |
| Versions | The restricted comparator set from Monorepo-First | That set plus `^` and `~` as shorthand | Familiar to anyone who has used npm or Cargo ([decision 0003](../decisions/0003%20-%20Versions%20and%20constraint%20grammar.md)) |
| Implementation status | "The implementation exists" | The existing code mostly implements the Distribution layer. The core is largely new work. | See the [inventory](inventory.md) |
| GUI | Pilot drives the same o3de-cli code paths | Pilot calls only CLI commands | Calling the library directly lets the GUI do things the CLI can't |
| Precision | Inherited Monorepo-First's full normative detail | Specify detail when an implementation needs it | Keep the RFCs reviewable |

## Decisions

| # | Decision | Blocks | Status |
|---|---|---|---|
| [0001](../decisions/0001%20-%20Repository%20topology%20and%20layout.md) | Repository topology and layout | everything | Draft |
| [0002](../decisions/0002%20-%20Object%20identity%20and%20naming.md) | Object identity and naming | 0004 onward | Draft |
| [0003](../decisions/0003%20-%20Versions%20and%20constraint%20grammar.md) | Versions and constraint grammar | 0004 onward | Draft |
| [0004](../decisions/0004%20-%20Descriptor%20format%20and%20schema%20bundle.md) | Descriptor format and schema bundle | Phase 0 | Draft |
| [0005](../decisions/0005%20-%20Discovery.md) | Discovery: what replaces `external_subdirectories` | Object layer | Stub |
| [0006](../decisions/0006%20-%20Enablement.md) | Enablement | Object layer | Stub |
| [0007](../decisions/0007%20-%20Dependencies%20and%20resolution.md) | Dependencies and resolution | Object layer | Stub |
| [0008](../decisions/0008%20-%20Overrides.md) | ~~Overrides~~: withdrawn, replaced by sources and pins in 0013 | — | Withdrawn |
| [0009](../decisions/0009%20-%20Services.md) | Services: unique and provided | Object layer | Stub |
| [0010](../decisions/0010%20-%20Modules%20and%20loading.md) | Modules and loading | Module layer | Stub |
| [0011](../decisions/0011%20-%20Overlays%20and%20restricted%20platforms.md) | Overlays and restricted platforms | Overlay layer | Stub |
| [0012](../decisions/0012%20-%20Distribution.md) | Distribution | Distribution layer | Stub |
| [0013](../decisions/0013%20-%20Materialization%20workspaces%20and%20lockfiles.md) | Materialization, workspaces and lockfiles: sources, pins, local sources | Distribution layer | Stub |
| [0014](../decisions/0014%20-%20Tooling%20contract.md) | Tooling contract: CLI, MCP, GUI | all | Stub |
| [0015](../decisions/0015%20-%20Migration%20and%201.x%20compatibility.md) | Migration and 1.x compatibility | Phase 0 | Stub |
| [0016](../decisions/0016%20-%20Governance.md) | Governance: where the branches and tools live, schema hosting, curation, projections | TSC | Stub |

## The path

The implementation lands as a stack of branches, each one a reviewable PR built on the one before. Step 1 is [`restructure/monorepo-layout`](https://github.com/accesspointmg/o3de/tree/restructure/monorepo-layout). [o3de-stack](https://github.com/accesspointmg/o3de-stack) keeps the stack current with upstream `development`. The branches currently live in `accesspointmg/o3de`; the proposal is to move them to branches on `o3de/o3de` so contributors work in the project's own repository ([decision 0016 §1](../decisions/0016%20-%20Governance.md#1-where-the-implementation-branches-live)). The sequence and each step's acceptance criteria are in [steps](steps.md).

## Sources

- [rfcs#53](https://github.com/o3de/rfcs/issues/53) and [o3de#17505](https://github.com/o3de/o3de/issues/17505)
- [O3DE 2.0.0 Object Model RFC](https://github.com/accesspointmg/o3de/blob/development/rfc/o3de-2.0.0.md)
- [Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24) ([o3de#19989](https://github.com/o3de/o3de/issues/19989))
- [A Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7)
- [Inventory of existing work](inventory.md)
- [Glossary](glossary.md)
