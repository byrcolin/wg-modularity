# 0001 - Repository topology and layout

| | |
|---|---|
| **Status** | Draft, for discussion |
| **Layer / RFC** | Topology (step 1), feeding RFC-A |
| **Blocks** | Every other decision; step 1 review |
| **Reviewing SIGs** | SIG-Build, SIG-Core; the TSC for governance aspects |
| **Decided by / date** | — |

## Question

O3DE will to be a monorepo going forward, with other canonical repos like o3de-extras. What shape should the canonical repositories take that would be conducive for a monorepo if we want to have projections using git filtering?

## Context

- In today's layout the repository root is the engine object root. Gems are nested inside a sub folder under the engine object and are children of the engine object. Other gems (`Gems/Atom/RPI`, `Gems/Atom/Feature/Common`) and projects like `AutomatedTesting` sits inside the engine too. The engine finds gems through `external_subdirectories`, which also means "any CMake folder" (rfcs#53 item 22).
- Step 1, [`restructure/monorepo-layout`](https://github.com/accesspointmg/o3de/tree/restructure/monorepo-layout), builds and passes the Windows test suites. It moves:
  - the engine to `Engines/o3de`,
  - every gem to its own `Gems/<name>` folder: 115 gems, of which 79 were already top-level and 36 were nested and are flattened out,
  - `AutomatedTesting` to `Projects/`,
  - all 25 templates to `Templates/`.

  Registration is unchanged from 1.x; only the paths changed. `engine.json` still lists every gem in `external_subdirectories` (115 entries, `../../Gems/<name>`), plus `../../Projects/AutomatedTesting` and 17 templates. That is the 1.x mechanism, kept so 1.x tools keep working, and it still has the engine claim every gem as if the gems belonged to it. Under Option B the repository declares the gems, not the engine (see the proposal, item 4).

  Upstream doesn't list everything either, and step 1 keeps that as it is: `Gems/AWSCore` and `Gems/AudioEngineWwise` hold only a README pointing elsewhere, and 7 class-wizard templates were never listed in upstream's `engine.json`.
- The 2.0.0 object model extracted 117 family repos, then restored the single tree. Those repos are now stale ([inventory §9](../plan/inventory.md#9-the-117-orgo3derepo-family-repos)).
- Monorepo-First requires gem search roots to resolve inside the engine tree. That makes every `../../Gems` entry in step 1 an error.
- The Layered model treats a `repo.json` found in a tree as distribution data that configure never reads, so it can't be the thing that declares a tree's contents.
- The pilot test workspace placed gems inconsistently: some inside the engine folder, some flattened into a shared `Gems/` ([inventory §7](../plan/inventory.md#7-test-workspace-composed-by-o3de-pilot-june-2026)).

## Options

### A. Engine root stays the repository root; only flatten nested gems

Keep the root as the engine, and flatten the nested gems in place under `<root>/Gems/`.

- **For:** a smaller diff, and closest to today.
- **Against:**
  - The engine never becomes a separable object; its files stay mixed with every gem, project and template.
  - Installing, packaging, or releasing the engine as an object needs special cases forever.
  - It doesn't match what a downloaded tree looks like.

### B. Step 1 layout, with the repository itself as a repo object that declares its children (proposed)

Use the step 1 layout. A `repo.json` at the repository root describes the repository as an object. Its `children` list the engines, gems, projects and templates it contains, as relative paths (the `children` group from rfcs#53 item 23). Configure reads it: it is a local file, inside the tree.

- **For:**
  - Every tree has one shape. The monorepo, a project tree and a downloaded tree are all repo objects with children, so the tools handle them the same way.
  - The engine is a real object beside its gems, so it can be built, installed and released like any other.
  - The rule for search roots becomes "stay inside the containing repository". Step 1's `../../Gems` paths satisfy it.
  - Every gem sits in the same place, `Gems/<GemName>`, so a single git path filter extracts any gem with its history.
  - It matches what o3de-cli materialization already does: engine, gems and projects as siblings.
- **Against:**
  - It reverses the Layered model's statement that a `repo.json` in a tree is inert. The `repo.json` format must split into a core part (identity and children) and a distribution part (remote advertisements, indexes, releases), see [decision 0012](0012%20-%20Distribution.md).
  - It is a large rename, and it breaks open upstream PRs and downstream forks that touch moved paths.

### C. Step 1 layout, with a workspace object at the root

Use the o3de-cli `workspace.json` as the root descriptor.

- **Against:** a workspace record is a materialization output, today 6.5 MB of absolute paths. It records how a tree was assembled, not what the tree contains. A development repository should not depend on one.

### D. Split the repository into per-object or per-family repositories

The 2.0.0 Phase D end state.

- **For:** each gem gets its own release cadence and history.
- **Against:**
  - It loses the atomic cross-component commit, which is O3DE's main regression barrier.
  - Every repository would need its own CI, maintainers and triage, which the SIGs can't staff.
  - Topology is a governance question for the TSC, not a schema question.

## Proposal

**Option B.**

1. **Development stays in one repository.** One PR, one CI run, one revertible commit. Per-object repositories, if ever wanted, are generated read-only projections, decided under [decision 0016](0016%20-%20Governance.md). The schema neither requires nor forbids them. Where the step branches officially live (today `accesspointmg/o3de`; proposed: branches on `o3de/o3de`) is [decision 0016 §1](0016%20-%20Governance.md#1-where-the-implementation-branches-live).
2. **The layout is:**

   ```text
   o3de/                         repository root: a repo object
   ├─ repo.json                  identity, licenses, children
   ├─ Engines/o3de/              the engine object (engine.json, Code, cmake, python, scripts, Registry, Assets, Tools)
   ├─ Gems/<GemName>/            one gem per folder; folder name = gem name; no nesting
   ├─ Projects/<ProjectName>/    projects that ship with the engine (AutomatedTesting)
   └─ Templates/<TemplateName>/  templates
   ```

3. **The root `repo.json` declares children by relative path.** Paths may not climb above the repository root. This binds source repositories, which must stay portable. Whether a generated workspace tree may reference a local source outside itself is asked in [decision 0013](0013%20-%20Materialization%20workspaces%20and%20lockfiles.md#how-a-workspace-includes-an-object). How children are listed (each one, or folders that are scanned) is settled in [decision 0005](0005%20-%20Discovery.md).
4. **All gems are just gems.** There are no engine gems and project gems. Every gem lives in its repository's `Gems/` folder, whoever wrote it and whatever uses it. **Only a repository has children.** The engine and projects contain no objects. The engine names the gems it requires as dependencies ([decision 0006](0006%20-%20Enablement.md)), the same way a project does, so the engine's `external_subdirectories` list of gems goes away. A game's repository follows the same layout: its project under `Projects/`, its gems under `Gems/`. No object is nested inside another: no gems inside gems, inside the engine, or inside a project. What a build includes is decided by enablement and dependencies ([decisions 0006](0006%20-%20Enablement.md) and [0007](0007%20-%20Dependencies%20and%20resolution.md)), never by where a gem sits.
5. **Every object is self-contained.** Nothing in an object's folder refers to a path outside it. An object reaches other objects only through declared dependencies, and reaches the engine only through variables and targets the engine exports. The test is that `git filter-repo --path Gems/<GemName>` (or a sparse checkout of that path) produces a complete gem. This is what keeps per-object releases and projections cheap ([decision 0016](0016%20-%20Governance.md)).
6. **The engine finds its repository** by walking up from the engine root to the first `repo.json` that lists the engine as a child. An engine installed on its own (for example a binary install) is its own root, and the installer writes its `repo.json`.
7. **Gem folders keep the gem's name** (`Gems/Atom_RPI`, not `Gems/atom_rpi`), so CMake target names and paths stay recognizable. Naming is settled in [decision 0002](0002%20-%20Object%20identity%20and%20naming.md).
8. **The 117 extracted family repos are archived** and labeled as prior art.

### How close step 1 is to self-contained

A scan of the step 1 branch on 2026-12-12 looked at the gems' CMake files, `gem.json` files, and deep relative `#include` paths. It is not a full audit: it doesn't parse include directories or asset references.

| Finding | Gems | Fix |
|---|---|---|
| Build files reach engine files through `${LY_ROOT_FOLDER}` (AzNetworking AutoGen templates, `cmake/Platform/*/RPathChange.cmake`, the test engine root, 3rdParty install paths) | LmbrCentral, Multiplayer, RemoteTools, EditorPythonBindings, RecastNavigation | The engine exports these as named variables or targets. This works today but ties the gem to the engine's internal layout. |
| `ComputePass.cpp` includes `IndirectRendering.azsli` from Atom_Feature_Common, which itself depends on Atom_RPI | Atom_RPI | A hidden reverse dependency. Move the shared file into Atom_RPI, or into a gem both depend on. |
| The engine's own `engine.json` lists all 115 gems as `../../Gems/<name>` | the engine | The 1.x registration, kept so 1.x tools work. In RFC-A Phase 1 the root `repo.json` declares the gems, and the engine names only the gems it requires, as dependencies ([decisions 0005](0005%20-%20Discovery.md) and [0006](0006%20-%20Enablement.md)). |

None of these block step 1, which only moves files. They are what a later step must fix before per-gem extraction is promised.

## What this asks of step 1

Step 1 stays a 1.x-compatible layout change: no tool reads anything new.

### How step 1 is reviewed

The TSC asked to validate the script that transforms the repository, not the 19,000-file diff. The branch has two parts, and each is reviewed differently:

| Part | Commits | Size | How it is reviewed |
|---|---|---|---|
| A. Moves | The first commit | 19,255 pure renames, plus 6 rewritten `.gitattributes` lines (the path-scoped LFS rules follow their files) | Review `layout.json` and o3de-stack's `generators/remap_layout.py`. Then run the generator against the stated upstream commit and check that the resulting tree hash equals the PR's first commit. The generator builds the tree from git objects only, never from a working tree, so the result is exact and repeatable. |
| B. Fixes | The 17 commits after it | 176 files, +1,281 / −655 lines | Reviewed as normal code, commit by commit. These are hand-made fixes: references that followed the old paths, shader include roots, LyTestTools project and gem lookup, install layout, and the engine's own license files. |

The PR description must say this plainly, so nobody reviews part B believing it is script output. The one-off scripts that first drafted some part B commits are kept as a record in o3de-stack's `stacks/o3de-restructure/history/`. Recreating the branch doesn't need them: part B is replayed from its commits.

### Before it goes up for review

- [ ] GitHub workflows updated for the new paths. They are the real CI: `ar.yml` drives the per-platform workflows, which run `ci_build.py` (`Engines/o3de/scripts/build/ci_build.py`, `Engines/o3de/python/…`, `Projects/AutomatedTesting/Cache`). Only `.github/CODEOWNERS` was updated so far.
- [ ] Confirm with SIG-Build that Jenkins is retired. In upstream, nothing outside `scripts/build/Jenkins/` refers to that folder, the `Jenkinsfile` last changed on 2023-09-22, and the automated review build (`ar.yml`) runs on GitHub Actions. If it is retired, step 1 needs no Jenkins change. Deleting the folder is a separate upstream cleanup.
- [ ] A root `repo.json` that declares the children, written in the current 1.x repo format so 1.x tools ignore it safely. It becomes authoritative when RFC-A Phase 1 lands. Alternatively, drop "`repo.json` at the root" from the step 1 description in the plan.
- [ ] Linux and macOS build and test evidence attached to the PR.
- [ ] A reviewer guide covering both parts as described above, with the exact upstream commit, the command that regenerates part A, and the expected tree hash.
- [ ] A remap script for forks and in-flight PRs, generated from the same `layout.json`.
- [x] **Fix the AssetProcessorBatch tests that still point at a project inside the engine.** LyTestTools' `assetprocessorbatch_check_output` passes the project's *name* as `/Amazon/AzCore/Bootstrap/project_path`. AzCore makes a relative project path absolute against the working directory, and the tests run from the engine root, so AssetProcessorBatch processes `Engines/o3de/AutomatedTesting`, a folder with no project in it. Upstream this worked by accident, because the repository root was the engine root. Found 2026-12-12 from stray `Engines/o3de/AutomatedTesting/user/Metrics` files written during the 2026-12-09 test pass, in which `APTests.Batch_2_Main` still passed. Fixed 2026-12-12 in a part B commit ("AssetProcessorBatch tests pass the project as an absolute path"): the helper now resolves the project through the workspace. Both callers, `asset_processor_batch_tests.py` and `asset_processor_batch_tests_2.py`, go through it. The APTests have not been rerun yet.
- [ ] Rerun the APTests, and re-check that the Windows test results still hold after that fix. A test that passed against the wrong project wasn't testing what it claims.

## Salvage

- `restructure/monorepo-layout`, all 17 commits.
- o3de-stack, and its `layout.json` and `remap_layout.py`.
- The o3de-cli materialization layout, as evidence that the sibling shape works for downloaded trees.

## Consequences

- Decision 0005 replaces `external_subdirectories` for gem discovery with declared children.
- Decision 0012 splits `repo.json` into a core part and a distribution part.
- Test code added in step 1 that reads `engine.json` `projects` and `external_subdirectories` is redone when 0005 lands.

## Questions for the vote

1. One repository for development, with projections deferred to the TSC: yes or no?
2. Option A, B, C or D?
3. Should the root `repo.json` be part of step 1, or arrive with RFC-A Phase 1?
4. Do gem folders keep the gem name's case?
5. All gems in `Gems/`, with no engine and project tiers and no nesting: yes or no?
6. Should self-containment be enforced by a CI check (extract each gem with a path filter and configure it against the engine), and from which step?

## Sources

- [rfcs#53](https://github.com/o3de/rfcs/issues/53) items 22 and 23
- [Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7), Preface §1 and §3.1
- [Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24), §4
- [O3DE 2.0.0 Object Model](https://github.com/accesspointmg/o3de/blob/development/rfc/o3de-2.0.0.md), "The endgame"
- [Inventory §2, §7 and §9](../plan/inventory.md)
