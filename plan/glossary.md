# Glossary

> **Status: draft.** These are the terms the WG documents use, with the meaning the WG intends. When a decision changes a meaning, this page changes with it. Terms are grouped by topic; within a group, each term builds on the ones above it.

## The four layers

Modularity is specified in four layers. Each becomes one RFC. The first three together are **the core**.

| Layer | RFC | In short |
|---|---|---|
| **Object layer** | RFC-A | What objects are and how they combine: descriptors, identity, versions, discovery, enablement and resolution. Every tool and every tree uses it. |
| **Module layer** | RFC-B | What a gem's code builds into and when it loads: modules, gem variants, load order, content mounting, and the module lists the runtime reads. |
| **Overlay layer** | RFC-C | Controlled additions on top of an existing object, such as platform-specific or restricted-platform files, and local patches. |
| **Distribution layer** | RFC-D | How objects are found, released, downloaded, verified and assembled into trees: indexes, release records, binaries, acquisition, materialization and lockfiles. Optional, and removable. |

**The core**: the Object, Module and Overlay layers. Configure and build use only the core. Deleting every Distribution layer document from a machine leaves configure and build unchanged.

## Objects

**Object**: a folder holding one O3DE thing, described by a descriptor file at its root. The object types are engine, project, gem, template, repo and overlay.

**Descriptor**: the JSON file that describes an object: `engine.json`, `project.json`, `gem.json`, `template.json`, `repo.json` or `overlay.json`. A descriptor describes only its own object, never another's.

**Gem**: a reusable unit of code, assets or tools. Every gem is the same kind of object, wherever it comes from. There are no "engine gems" and "project gems". All gems live in the `Gems/` folder of the repo that contains them.

**Repo object**: a tree described by a `repo.json` at its root. The descriptor's core part names the tree and declares its **children** by relative path. Its distribution part (index entries and remote advertisements) belongs to the Distribution layer. The engine monorepo, a game's repository, and a tree assembled from downloads are all repo objects.

**Children**: the objects a repo declares as contained in its tree, listed by relative path. Only a repo has children. An engine, project or gem never contains another object. An engine or project names the gems it uses as dependencies, which is a different relation. Children replace scanning `external_subdirectories`.

**Standard folders**: the fixed folders in a repo: `Engines/`, `Gems/`, `Projects/`, `Templates/`, and `Overlays/` when present. Each holds one object per subfolder, named after the object, with no nesting.

**Self-contained object**: an object whose folder holds everything it needs, and whose files don't reach outside its folder by relative path. It may depend on other objects only through declared dependencies. That is what lets one object be cut out of the monorepo with a single git path filter.

**No inheritance**: no descriptor value is inherited from another object. A field an object doesn't declare is simply not declared. It is never filled in from the repo, engine or project around it, or from anything it depends on. In particular, an object without `licenses` has no declared license; it does not take its repo's. Two things that look similar are not inheritance: a template's values are copied once, when an object is created, and the object owns them from then on; and dependencies are transitive, which is resolution, not inherited metadata. The Settings Registry's layered configuration is runtime settings, not descriptors, and is unaffected.

**Sidecar**: a 2.0 descriptor written beside a 1.x descriptor, named with its schema version (`gem.2-0-0.json`), so 1.x and 2.0 tools can share one tree during migration.

## Names and versions

**Name** (short name): an object's everyday name, for example `Atom_RPI`. It is used inside trees, in folder names and in CMake targets (`Gem::Atom_RPI`). It must be unique within one build.

**Namespace**: the organization part of an identity, for example `org.o3de` or `com.example`. It is written in reverse-DNS style but need not be a domain anyone owns. It is required for anything published.

**Reverse-DNS**: a naming style that writes an internet domain backwards, from the most general part to the most specific: `o3de.org` becomes `org.o3de`. Java packages use it, and so do Android apps (`com.example.app`). It gives each organization a prefix that is unlikely to collide with anyone else's.

**Canonical name**: the globally unique name used for releases, indexes and lockfiles, derived as `<namespace>.<type>.<lowercase name>`, for example `org.o3de.gem.atom_rpi`. Never written by hand.

**ID**: a UUID in lowercase hyphenated form, generated once per object and kept forever. It survives renames and ties the short name to the canonical name.

**Version**: an object's SemVer 2.0 version, for example `1.4.0` or `2.0.0-rc.1`. Engines also have a **display version**, such as `26.05`, which is shown to people and never used for compatibility.

**Constraint**: a condition on a version, such as `>=2.6.0 <3.0.0` or `^2.6.0`. The grammar is defined in [decision 0003](../decisions/0003%20-%20Versions%20and%20constraint%20grammar.md).

## Building

**Discovery**: finding the objects a tree contains, by reading its declared children. Being discovered never puts an object into a build. A tree contains at most one object with a given name; finding a second is an error.

**Enablement**: declaring that an object takes part in a build, normally by listing it as a dependency of the project.

**Closure**: the full set of objects a build needs: everything enabled, plus everything those depend on, transitively. Each name appears once.

**Resolution**: computing the closure from what is on disk and checking every constraint against the one copy of each object present. Resolution never downloads anything and never chooses between versions.

**Resolution artifacts**: the files resolution writes into the build directory for each build combination. They record which objects are in the build, where each one is, and why it is there. CMake, the runtime, the GUI and AI agents read them. They are deletable intermediates, not lockfiles.

**Build combination**: one platform, target and configuration, for example Windows, editor, profile.

**Configure**: the CMake step that turns a tree into a build. It is **hermetic**: it reads only files already on disk and never touches the network.

**Gem variant**: O3DE's existing name for the flavors of a gem's code made for different applications: `Clients`, `Servers`, `Unified`, `Tools`, `Builders`.

**Unique service**: a capability that only one gem in a build may provide, such as a physics backend. Two active gems providing the same unique service is an error.

## Distribution

**Monorepo**: the single O3DE engine repository, where the engine, its gems, projects and templates are developed together, so a change spanning several of them is one PR, one CI run and one revertible commit. It is a repo object.

**Index**: a published list of objects and their releases, in the open Distribution layer format. Anyone can host one. The canonical index is run by O3DE, and indexes may be curated or uncurated, public or entitlement-gated.

**Release record**: the data describing one released version of an object: where to get it, in which forms, for which platforms, and its hashes.

**Artifact form** (channel): a way a release can be obtained: a git reference, a source archive, or a prebuilt binary for a given platform.

**Source**: a pool of candidate objects a workspace can draw from: the monorepo, a game's repository, a studio's shared repository, or an index. The monorepo is a source like any other; its declared children are its catalog.

**Pin**: a workspace's fixed choice for one object: a version, a source, or both, such as "Atom_RPI from `../mygame`". Pins replace the overrides of earlier designs. They live in the workspace, never in `project.json`, and the lockfile records their result.

**Acquisition**: explicitly obtaining objects that aren't already on disk, with commands such as `o3de add` or `o3de install`. It chooses versions (the only place solving happens), downloads, verifies hashes, places the objects in a tree, and declares them as children. Its output is an ordinary tree.

**Solving**: choosing one version of each object, from several candidates, so that every constraint holds. It happens only during acquisition or an explicit upgrade, never during configure.

**Local store**: the per-user cache of downloaded and locally built objects, from which trees are assembled.

**Materialization**: assembling an ordinary repo-shaped tree from objects in the local store, hardlinked so many trees can share one copy on disk, and writing the tree's `repo.json`. After materialization, a tree looks exactly like a checkout and the tools can't tell the difference.

**Workspace**: a tree produced by materialization, together with its **workspace manifest** (the sources and pins: intent) and its lockfile (the result). The core sees only an ordinary tree; the manifest and lockfile are Distribution layer documents. The monorepo checked out and built in place is its own workspace.

**Lockfile**: a short, portable, committable list recording exactly which release of each object a tree was assembled from: canonical name, version, artifact form, source and hash. Configure never reads it. Acquisition reproduces a tree from it.

**Projection**: a read-only repository generated from the monorepo that contains one object or family, with its history, produced by git path filtering. Development still happens in the monorepo. Whether to publish projections is a TSC question.

**Family repo**: a repository holding one object or a closely related group of objects. The 117 `org.o3de.repo.*` repos extracted earlier are prior art, not current work.

**Content overlay / structural overlay**: the two kinds of overlay. A content overlay adds or replaces files and is applied at configure, when it has been explicitly enabled. A structural overlay can change build scripts and add targets, so it is applied only during materialization, before configure ever sees the tree.

## Working process

**Step**: one reviewable PR in the implementation sequence.

**Stack**: the chain of long-lived step branches, each built on the one before it, kept current with upstream `development` by o3de-stack.

**Shadow validation**: running the 2.0 logic alongside 1.x in CI and comparing results, before anything switches over.
