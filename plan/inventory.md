# Inventory of existing work

> **Status: draft.** This lists what exists today, where it is, and what the working group proposes to do with it. It fills in the "Existing work" table in the [implementation plan](readme.md). Each row names the decision record that settles its fate.

Modularity has been attempted several times since [rfcs#53](https://github.com/o3de/rfcs/issues/53). None of the attempts is complete, and several contradict each other. They still hold a lot of working code and hard-won lessons. The point of this inventory is to reuse what works, and to say plainly what doesn't.

Verdicts:

- **Keep**: use as is, apart from small fixes.
- **Rework**: the idea or code is useful, but it must change to fit the decisions.
- **Relocate**: keep it, but move it to the distribution layer (decision 0012) so the core never depends on it.
- **Drop**: don't carry it forward.

Facts below were checked on 2026-12-12.

## 1. Sources

| Source | What it is | Where |
|---|---|---|
| rfcs#53 and o3de#17505 (2024) | The original Schema 2.0.0 proposal: a formal schema, no duplicated `_data` sections, grouped fields, a list of licenses, `children` and `remote` groups, and separating `external_subdirectories` from gems | [rfcs#53](https://github.com/o3de/rfcs/issues/53), [o3de#17505](https://github.com/o3de/o3de/issues/17505) |
| O3DE 2.0.0 Object Model RFC | The package-manager design and its implementation status | [accesspointmg/o3de `development`: rfc/o3de-2.0.0.md](https://github.com/accesspointmg/o3de/blob/development/rfc/o3de-2.0.0.md) |
| Monorepo-First (August 2026) | A single-repo design: gems found in the engine and project trees, a separate enablement step, explicit overrides, module descriptors, offline configure. Its author is not taking part in the WG. | [gist](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24), [o3de#19989](https://github.com/o3de/o3de/issues/19989) |
| A Layered Object Model (August–October 2026) | A synthesis: Monorepo-First as the core plus an optional distribution layer. **The working baseline for the vision.** | [gist](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7) |
| `restructure/monorepo-layout` | Step 1: the engine at `Engines/o3de`, gems flattened to one folder each under `Gems/`, projects under `Projects/`. **The starting point for the engine.** | [accesspointmg/o3de](https://github.com/accesspointmg/o3de/tree/restructure/monorepo-layout) |
| o3de-stack | Tooling that keeps a stack of step branches current with upstream `development` | [accesspointmg/o3de-stack](https://github.com/accesspointmg/o3de-stack) |
| o3de-cli | A Python CLI and MCP server implementing the 2.0.0 object model | [accesspointmg/o3de-cli](https://github.com/accesspointmg/o3de-cli) |
| o3de-pilot | A Qt6 GUI meant to replace the Project Manager | [accesspointmg/o3de-pilot](https://github.com/accesspointmg/o3de-pilot) |
| canonical.o3de.org fork | The published 2.0.0 JSON schemas, upgrade mapping files and repo indexes | [accesspointmg/canonical.o3de.org](https://github.com/accesspointmg/canonical.o3de.org) |
| Engine `development` branch of the fork | 157 commits not in upstream: a manifest-driven CMake build, per-object `Config.cmake` packages, the `scripts/o3de` retirement, and extraction into family repos (later restored) | [accesspointmg/o3de `development`](https://github.com/accesspointmg/o3de/tree/development) |
| 117 `org.o3de.repo.*` family repos | Object families extracted from the engine with `git filter-repo` | accesspointmg GitHub organization |
| Test workspace (June 2026) | A workspace composed by o3de-pilot from an engine checkout and a test project | local test machine; findings below |

## 2. Engine: `restructure/monorepo-layout` (step 1)

17 commits on upstream `development` at `0e3bc3e558`, touching 19,298 files (almost all of them renames). The renames commit is generated, not hand-made. The tree builds, and the test suites pass on Windows apart from a known list of failures that also happen on plain upstream.

| Item | Verdict | Notes | Decision |
|---|---|---|---|
| The engine object at `Engines/o3de`, gems at `Gems/<name>`, projects at `Projects/`, templates at `Templates/` | **Keep** | The layout every later step builds on | 0001 |
| The 36 nested gems flattened out of their parents (for example `Gems/Atom/RPI` becomes `Gems/Atom_RPI`) | **Keep** | One object per folder is what makes per-object releases and projections possible | 0001 |
| Fixes to shader includes, the `@gemroot:<gem>@` aliases, relative paths, and the install layout | **Keep** | Real portability fixes, worth having even without modularity | 0001 |
| A project beside the engine declares its engine, and the build records the engine path in `user/project.json` | **Keep** | | 0005 |
| `<build>/engine.json.location` so a build tree can live outside the engine | **Keep** | | 0005 |
| Test code that finds projects and gems through `engine.json` `projects` and `external_subdirectories` | **Rework later** | Works, but it adds new readers of 1.x fields that 2.0 replaces. Redo it when decision 0005 lands. | 0005 |
| `engine.json` lists every gem as `../../Gems/<name>` | **Keep for step 1** | Valid 1.x. Under decision 0001, paths may climb to the repository root but not beyond it. | 0001 |
| GitHub workflows still run `scripts/build/ci_build.py` from the repo root | **Must fix before review** | The automated review build (`ar.yml`, GitHub Actions) would fail on its first run | 0001 |
| The Jenkinsfile moved to `Engines/o3de/scripts/build/Jenkins/` | **Probably moot**, to confirm with SIG-Build | Nothing in upstream reads it, and it last changed on 2023-09-22; O3DE's CI appears to be GitHub Actions only | 0001 |
| The WG plan describes step 1 as "`repo.json` at the root", but there is none | **Must fix or reword** | Decision 0001 proposes what the root `repo.json` is | 0001 |
| Builds on Linux and macOS | **Unverified** | The charter says it builds on Windows, Linux and macOS. Attach CI evidence to the step 1 PR. | — |
| Only the first commit is generated. The other 17 (176 files, +1,281 / −655) are hand-made fixes, replayed by o3de-stack, not regenerated | **Keep, and say so** | The TSC validates the script for the renames; the 17 fix commits need normal review. The reviewer guide must say which is which | 0001 |
| The one-off scripts that drafted some of the fix commits lived only in a scratch folder | **Relocated** (2026-12-12) | Now in o3de-stack's `stacks/o3de-restructure/history/`, as a record; not needed to recreate the branch | 0001 |
| LyTestTools' `assetprocessorbatch_check_output` passes the project's name as a relative `project_path`, which resolves to `Engines/o3de/AutomatedTesting`, a folder with no project. `APTests.Batch_2_Main` passed against it on 2026-12-09 | **Fixed** 2026-12-12, not yet retested | Part B commit resolves the project through the workspace; both callers use the helper. Rerun the APTests before review | 0001 |

## 3. o3de-stack

| Item | Verdict | Notes |
|---|---|---|
| `stack.py`: status, new, sync, continue, abort, adopt, push | **Keep** | Backs up every branch, replays commits with `git replay`, falls back to a rebase with rerere |
| Regenerating the renames commit from `layout.json` instead of replaying it | **Keep** | This is what keeps a 19,000-file move current with upstream. It is also the right thing for reviewers to review: the generator, not the diff. |
| Sync report: layout coverage, new upstream lines that use old paths, files changed on both sides | **Keep** | Catches what git can't |
| A migration script for forks and in-flight PRs | **New work** | Step 1 breaks every open upstream PR that touches moved paths. Downstream forks need the same remap tool. |

## 4. o3de-cli

About 25,500 lines of Python, 69 commits; the README reports 1,126 tests. It implements the **2.0.0 package-manager model**, not the Layered core. A search finds none of the core concepts the Layered model adopts: `required_gems`, `default_enabled_gems`, `gem_references`, `gem_overrides`, `unique_services`, `gem_roots`, `build_roots`, `modules`/`loading_phase`, `resolved-gems.json`, `engine_compatibility`. RFC-A is therefore mostly new work. What exists maps mostly onto RFC-D.

| Item | Verdict | Notes | Decision |
|---|---|---|---|
| `--json` output: one document on stdout, `{status, data, warnings}` / `{status, error, code}` | **Keep** | The machine contract for AI agents and the GUI | 0014 |
| MCP server (18 tools) | **Keep** | Should be generated from the same command set, so it can't drift from the CLI | 0014 |
| Download safety: HTTPS only, SHA-256 checked before unpacking, path-escape checks, hooks never run silently | **Keep** | | 0012 |
| Sidecar upgrades (`gem.2-0-0.json`) driven by mapping files | **Rework** | The mechanism is right, but its output fails the schemas (section 6) | 0004, 0015 |
| Bundled schema copy (`o3de_cli/schemas/`, 10 files, 797 KB, pinned by commit in `schemas/SOURCE`), offline validation, and the `O3DE_SCHEMA_DIR` override | **Keep** | Add a catalog mapping each `$id` to its file and hash, and ship every published version | 0004 |
| Resolver that builds a resolved manifest with absolute paths, from the user manifest plus remote indexes | **Rework** | Configure must only read local trees. The resolver's output becomes the core resolution artifacts. | 0007 |
| resolvelib solver with backtracking | **Relocate** | Runs only inside explicit acquire and upgrade commands, never at configure | 0007, 0012 |
| Release channels (git ref, source archive, binary), platform/ABI tokens, glibc floors | **Relocate** | Moves out of core descriptors | 0012 |
| Local object store, `~/.o3de/BuiltPackages`, hardlinked materialization | **Relocate** | Hardlinking proved cheap (section 7) | 0013 |
| Workspaces and `workspace.lock.json` | **Rework** | Output must become an ordinary tree with a small, portable lock | 0013 |
| `object build/install/package` and binary consumption through `<name>Config.cmake` | **Relocate** | The binary channel | 0012 |
| `object split-platforms` (platform folders into overlay objects) | **Rework** | | 0011 |
| `object hoist` (filter-repo extraction into family repos) | **Rework** | Becomes the projection generator, and must record its filter arguments so a run can be repeated | 0016 |
| Overlays selected by criteria at compose time | **Drop** in the core | Enablement becomes explicit; criteria survive only as an acquisition convenience | 0011 |
| Resolver property inheritance: `origin`, `licenses`, `source_control` and `documentation` copied from the first parent that defines them (`INHERITABLE_PROPERTIES`) | **Drop** | An object inherits nothing. Report missing fields as not declared instead, and never imply a license | 0004 |
| `register`/`unregister`, manifest editing, `deps tree/why`, `audit`, `publish` | **Rework** | Keep the commands; change what they read and write | 0005, 0012 |
| Crash on a default Windows console: printing `→` raises `UnicodeEncodeError` after files are already written | **Fix** | The exit status then misreports partial success, which breaks AI agents | 0014 |

## 5. o3de-pilot

95 commits; a PySide6/Qt6 GUI with a catalog, an inspector, a workspace solver, a terminal panel and AI assistance panels.

| Item | Verdict | Notes | Decision |
|---|---|---|---|
| UI: catalog, filters, inspector, workspace view | **Keep** | | 0014 |
| Calls into o3de-cli internals in-process: 72 non-test imports, including the private `_read_workspace_meta`, the solver, `Resolver` and `Store` | **Rework** | The GUI must do only what the CLI can do. It talks to the CLI through `--json` commands and nothing else. | 0014 |
| AI assistance (a coordinator session plus specialist sessions) | **Keep, constrained** | Every action an AI takes in the GUI goes through CLI commands, so headless agents get the same abilities | 0014 |
| Provider API keys stored as plaintext YAML | **Fix** | Use the OS keychain | 0014 |
| Replacing the Project Manager | **Keep as the goal** | Coordinate with SIG-UI-UX | 0014 |

## 6. canonical.o3de.org fork (schemas and indexes)

| Item | Verdict | Notes | Decision |
|---|---|---|---|
| Schemas `o3de-{engine,project,gem,template,repo,overlay,manifest,workspace}-2.0.0.json` and `o3de-patterns-2.0.0.json` | **Rework (rewrite)** | They encode the package-manager model: `releases`, `downloads`, `source_control`, `remote`, `peer_dependent` and `hooks` in every core descriptor. They contain none of the core concepts. They use draft-07 with relative `$id` values, require reverse-DNS names everywhere, and allow no prerelease versions. | 0002–0004 |
| Upgrade mapping files (0.0.0 to 1.0.0 to 2.0.0) | **Keep the idea** | Regenerate them for the new schemas | 0004, 0015 |
| The upgrader and schemas disagree. Upgrading the restructure tree's 149 descriptors with o3de-cli 0.1.0 produced 145 sidecars; **0 of 145 validate.** | **Fix as Phase 0's first gate** | Causes: empty strings written for optional fields; the license entry uses `oneOf` where it needs `anyOf`; empty and braced IDs; `engine` written as a string where the schema expects an object; template `createDirectories` mismatches | 0004 |
| Real 1.x data bugs those runs exposed, such as the SPDX expression `Apache-2.0 Or MIT` (`OR` must be uppercase) | **Fix** | 141 of the 145 fail on the license identifier | 0015 |
| SPDX license list and its conversion tooling | **Keep** | | 0004 |
| Curated and uncurated repo indexes | **Rework** | | 0012, 0016 |
| 498 country indexes (249 countries, curated and uncurated each): all empty, and their own `url` returns 404 (`countries/us/` versus the actual folder `countries/US/`) | **Drop** | Restore if a real need appears; per-country curation is also a question for Linux Foundation counsel | 0016 |
| Every schema URL points at `raw.githubusercontent.com/accesspointmg/...`, and o3de-cli writes that URL into the `$schema` of every descriptor it creates (9 source files) | **Rework** before any 2.0 descriptor is committed to a shared repository | Schema identity must live in the o3de organization. `$schema` URLs are committed with the files, so a fork URL would stay in history | 0004, 0016 |
| canonical.o3de.org serves only upstream `src/` (`repo.json`, `community_repos.json`, `NOTICES.txt`, SPDX files). The schemas exist only in the fork, so every schema URL on canonical.o3de.org returns 403 (checked 2026-12-12) | **Fix** | Send the new schemas to `o3de/canonical.o3de.org` under `src/schema/<version>/`, at a permanent path only after RFC-A is accepted | 0004, 0016 |
| Upstream `publish.yml`: `aws s3 sync src/` to S3 and CloudFront on every push to `main` and `development` | **Keep**, and add a check | Nothing stops an edit to a published file. Add a CI check that rejects changes to a published version's folder | 0004 |

## 7. Test workspace composed by o3de-pilot (June 2026)

| Finding | Verdict | Decision |
|---|---|---|
| A hardlinked composition of 30,014 files costs about 23 MB of real disk against a 5.1 GB engine | **Keep the technique** | 0013 |
| The workspace record is 6.5 MB of absolute paths; copying or renaming the folder breaks it | **Rework**: the record should be a short list of objects, versions and hashes | 0013 |
| 61 gems were resolved: 39 were placed with lowercase names in `Gems/`, and 22 stayed in CamelCase folders under `Engines/o3de/Gems`. 48 unresolved gems were linked in too. 20 gems are still nested inside `Gems/atom` and `Gems/atom_rhi`, carried over from the June engine's nested layout. | **Rework**: every gem goes in `Gems/<GemName>`, none nested or left inside the engine, and only the closure is linked | 0001, 0013 |
| The hardlinked files are writable (checked 2026-12-12: 4 links, no read-only flag), so an edit in one workspace changes the store and every workspace sharing the file | **Fix**: make store-linked files read-only; edit through a local source | 0013 |
| The project's own gem was moved out of the project into the workspace's `Gems/` | **Keep**: all gems are just gems and live in `Gems/` (the folder name should keep the gem's case) | 0001, 0013 |
| The upgraded project's dependencies are all `org.o3de.gem.x>=0.0.0`, which constrain nothing | **Lesson**: a mechanical upgrade can't invent version contracts | 0003, 0015 |

## 8. Engine `development` branch of the fork (157 commits not in upstream, 313 behind)

| Item | Verdict | Decision |
|---|---|---|
| Manifest-driven CMake build: gem subdirectories added from a manifest, `CMAKE_PREFIX_PATH`, binary import | **Rework** into later steps, driven by the core resolution artifacts | 0007, 0010 |
| Per-object `<name>Config.cmake` packages and version-agnostic `Gem::<name>` aliases | **Relocate** (binary channel) and keep the aliases | 0012 |
| About 19,000 lines of duplicated object management removed from `scripts/o3de`, with the engine keeping only `resolve` and engine-specific commands | **Rework** into later steps | 0014 |
| The Project Manager no longer built | **Rework**: only after pilot replaces it, coordinated with SIG-UI-UX | 0014 |
| `branch-guard` CI check that enforces the release flow | **Keep the idea** | 0016 |

## 9. The 117 `org.o3de.repo.*` family repos

They were extracted with `git filter-repo`, then the engine tree was restored and the families declared regenerated outputs. They are now behind upstream, and the filter arguments needed to regenerate them were never recorded. **Proposed: archive them and label them clearly as prior art,** so reviewers don't mistake them for current work. Regenerate projections only when decision 0016 is settled.

## 10. Ideas from the design documents, judged on merit

The design documents are inputs, not authorities. Each idea below is carried forward or dropped on its merits for O3DE, whoever proposed it.

| Idea | Origin | Verdict | Decision |
|---|---|---|---|
| A formal JSON Schema, `$schema`/`$schemaVersion`, no duplicated `_data`, grouped fields, a list of licenses, every object carries its own license | rfcs#53 | **Keep**, extended: no value is inherited either | 0004 |
| `children` declared by relative path; separating `external_subdirectories` from gems | rfcs#53 | **Keep**: it becomes the basis of discovery | 0001, 0005 |
| Separate `remote` advertisements from children | rfcs#53 | **Relocate** | 0012 |
| Configure, validate, build and runtime never touch the network | Monorepo-First, Layered; fixed in the WG charter | **Keep** | 0007 |
| Discovered, enabled and active as separate states | Monorepo-First | **Keep** | 0006 |
| Engine baseline split into required and default gems; structured project references | Monorepo-First | **Keep, subject to vote** | 0006 |
| Explicit, audited overrides (`gem_overrides[]`) instead of same-name shadowing | Monorepo-First | **Drop**: they existed because two-tier discovery let same-name gems collide. Without tiers, a tree holds one gem per name, and the workspace picks the copy with a pin. The stale-copy concern is covered by the lock and the CLI | 0013 (0008 withdrawn) |
| `unique_services` migrated from 1.x `provided_unique_service`, checked statically; extended with provided services (Shauna) | Monorepo-First, WG discussion | **Keep** | 0009 |
| Module descriptors, load dependencies and load phases for O3DE's dynamic modules | Monorepo-First | **Rework**: phases derived from O3DE's real startup sequence; the module type list not copied from elsewhere | 0010 |
| Per-build-combination resolution artifacts | Monorepo-First | **Keep**: also the most useful artifacts for AI agents | 0007 |
| Sidecar selection algorithm | Monorepo-First | **Keep** | 0004 |
| Stable error codes with full reference chains | Monorepo-First | **Keep** | 0014 |
| Shadow validation against 1.x and a phased rollout | Monorepo-First | **Keep** | plan |
| Pinned Unicode tables, JCS digests, ABI fingerprint byte format, 40+ normative error codes | Monorepo-First | **Defer**: specify only once an implementation needs it | — |
| No search roots outside the tree; two fixed tiers (engine gems and project gems) | Monorepo-First | **Keep** the first, **drop** the tiers: roots stay inside the containing repository, and every gem lives in that repository's `Gems/` | 0001, 0005 |
| A separable distribution layer with open formats; acquisition only writes files into a local tree | Layered | **Keep** | 0012 |
| Read-only projections of the monorepo | Layered | **Keep, as a governance question** | 0016 |
| Structural overlays applied at materialization; content overlays at configure | Layered | **Keep, subject to vote** | 0011 |
| Canonical identity only at the release boundary | Layered | **Rework** | 0002 |
| Engine as a releasable object | 2.0.0, Layered | **Keep** | 0001, 0012 |
| Repo split as the end state | 2.0.0 | **Drop**: topology is governance | 0001, 0016 |
