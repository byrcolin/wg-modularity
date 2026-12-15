# 0004 - Descriptor format and schema bundle

| | |
|---|---|
| **Status** | Draft, for discussion |
| **Layer / RFC** | RFC-A, Phase 0 |
| **Blocks** | Phase 0 |
| **Reviewing SIGs** | SIG-Core, SIG-Build; SIG-Docs-Community and the canonical.o3de.org maintainers for hosting |
| **Decided by / date** | — |

## Question

What does a 2.0 descriptor look like on disk? How are the schemas written, versioned, hosted and used by tools? And how do 1.x and 2.0 files live side by side?

## Context

- 1.x descriptors have no real schema. "Schema 1.0.0" was a convention, and it added `_data` sections that copy child metadata into the parent (rfcs#53).
- The published 2.0.0 schemas in the canonical.o3de.org fork:
  - use draft-07 with relative `$id` values (`./o3de-gem-2.0.0.json`),
  - are served from `raw.githubusercontent.com/accesspointmg/...`,
  - put distribution fields (`releases`, `downloads`, `source_control`, `remote`, `peer_dependent`, `hooks`) in every core descriptor,
  - and contain none of the core concepts the Layered model adopts.
- **The tools and schemas disagree.** Upgrading the restructure tree's 149 1.x descriptors with o3de-cli 0.1.0 produced 145 sidecars, and **none of the 145 validates** against the published schemas. The upgrader writes `""` for optional fields, which the schemas' patterns reject. The license entry uses `oneOf`, which rejects a license that has both a path and a URL. IDs are empty or braced. The project's `engine` field is written as a string where the schema wants an object.
- Sidecar files (`gem.2-0-0.json` beside `gem.json`) let 1.x and 2.0 tools share one tree. Both the 2.0.0 line and Monorepo-First use them; Monorepo-First defines a precise rule for selecting between them.
- Nick's review in o3de#17505 noted that raw GitHub content is blocked in some countries.
- **How canonical.o3de.org is served today.** The upstream `o3de/canonical.o3de.org` repository's `publish.yml` runs `aws s3 sync src/` to an S3 bucket behind CloudFront on every push to `main` or `development`. Upstream `src/` holds only `repo.json`, `community_repos.json`, `NOTICES.txt` and the SPDX files. The 2.0.0 schemas exist only in the accesspointmg fork.
- **So canonical.o3de.org serves no schema.** Checked 2026-12-12: `https://canonical.o3de.org/repo.json` returns 200, while `/o3de-gem-2.0.0.json` and `/schema/2.0.0/o3de-gem.json` return 403, S3's answer for a missing file. That is why o3de-cli writes `https://raw.githubusercontent.com/accesspointmg/canonical.o3de.org/main/src/...` into the `$schema` of every descriptor it creates (9 source files). `$schema` URLs get committed with the files, so a wrong URL stays in a repository's history.
- **Nothing protects a published file.** The sync overwrites served files in place, and no check stops an edit to a schema that is already published.
- **o3de-cli inherits values today.** Its resolver copies `origin`, `licenses`, `source_control` and `documentation` from the first parent object that defines them into any child that doesn't (`INHERITABLE_PROPERTIES` in `core/resolver.py`). In the step 1 tree only two descriptors declare no license, `engine.json` and AutomatedTesting's `project.json`, and step 1 already gave the engine folder its own license files.
- **o3de-cli already validates offline.** It bundles the schemas as package data (`o3de_cli/schemas/`, 10 files, 797 KB), pinned to a fork commit recorded in `schemas/SOURCE`, and `O3DE_SCHEMA_DIR` points it at another copy for schema development.

## Proposal

### Files

1. **One JSON file per object**, named by type: `engine.json`, `project.json`, `gem.json`, `template.json`, `repo.json`, `overlay.json`. Strict JSON (RFC 8259): no comments, no trailing commas, no duplicate keys.
2. **Every 2.0 descriptor starts the same way:** `$schema`, `$schemaVersion`, then a header object named after the type that holds the identity from [decision 0002](0002%20-%20Object%20identity%20and%20naming.md):

   ```json
   {
     "$schema": "https://canonical.o3de.org/schema/2.0.0/o3de-gem.json",
     "$schemaVersion": "2.0.0",
     "gem": {
       "name": "Atom_RPI",
       "namespace": "org.o3de",
       "id": "3f2a9c1e-5b7d-4e8a-9c0b-1d2e3f4a5b6c",
       "version": "1.0.0",
       "display_name": "Atom RPI",
       "summary": "Render pipeline interface for Atom."
     },
     "origin": { "name": "The Linux Foundation", "url": "https://www.linuxfoundation.org" },
     "licenses": [
       { "spdx": "Apache-2.0 OR MIT", "path": "LICENSE.txt" }
     ]
   }
   ```

3. **Optional means omitted.** An absent field and an empty string are not the same thing, and tools never write `""` to mean "not set". This one rule fixes most of the 145 failures.
4. **Core descriptors carry no distribution data.** No `releases`, `downloads`, `source_control`, `remote` or `hooks`. Those live in Distribution layer documents ([decision 0012](0012%20-%20Distribution.md)). A core descriptor containing them is invalid.
5. **No copied data, in either direction.**
   - **Up:** no `_data` sections copying a child's metadata into its parent (rfcs#53). Children are referenced by relative path ([decision 0005](0005%20-%20Discovery.md)).
   - **Down: no inheritance.** No value is inherited from a containing repo, engine or project, or from a dependency. A field that is absent is not declared, never "same as the parent". Tools must not fill missing fields from elsewhere, not even for display: a tool may say "not declared", and may point out what the containing repo declares as a hint, but it never presents that as the object's own value.
   - Why: an object must stay correct when it is cut out of its tree with a git path filter ([decision 0001](0001%20-%20Repository%20topology%20and%20layout.md)); licensing must never be implied; and a reader, human or AI, can trust one file without walking up the tree.
   - A template's values are copied once, when an object is created from it. That is creation, not inheritance: the new object owns them.
6. **Licenses** are a list. Each entry has an SPDX expression (`spdx`, validated against an SPDX license list shipped with the tool) and at least one of `path` (inside the object) or `url`. Mutable SPDX facts, such as whether a license is deprecated or OSI-approved, come from the shipped list and are never written into descriptors. Every object carries its own licenses. An object without `licenses` has no declared license. Validation warns about it in a tree, and publishing refuses it ([decision 0012](0012%20-%20Distribution.md)).

### Schemas

7. **Use JSON Schema draft 2020-12**, which current validators support well.
8. **Every schema has an absolute, permanent `$id`** under `https://canonical.o3de.org/schema/<schema version>/`. The `$id` is an identifier, not a download address: validators resolve it from a local catalog, the way an XML namespace names a vocabulary without being fetched.
9. **The source of truth is the `o3de/canonical.o3de.org` repository**, never a personal or company fork, and never a raw GitHub URL. Schemas live in `src/schema/<version>/` and are served by the existing S3 and CloudFront publishing at the matching URL.
10. **A published version is frozen.** It is never edited; a fix is a new version. A CI check in the canonical repository rejects any change to a published version's folder. Because published bytes never change, every local copy is exact and can be verified by hash.
11. **Nothing is published at a permanent path before RFC-A is accepted.** Drafts are either unpublished or published under a prerelease version (`schema/2.0.0-rc.1/`). Tools in development point at a canonical checkout with `O3DE_SCHEMA_DIR`.

### Where copies live

12. **Tools ship the schemas and validate offline.** o3de-cli ships every published schema version with a catalog that maps each `$id` to its file and SHA-256 hash. Validation never makes a network request, and a `$ref` missing from the catalog is an error, not a download. A CLI release copies the schemas from a tagged canonical commit and checks them against the published hashes.
13. **The engine monorepo carries no copy.** The engine pins the CLI version it is tested with, and that pins the schemas too. Monorepo CI validates descriptors by installing the pinned CLI. A second copy would only be one more thing that can drift.
14. **Editors** follow each descriptor's `$schema` URL for hints when online. For offline hints, `o3de` may write an editor mapping (such as VS Code's `json.schemas`) to the bundled copy. Editor hints are a convenience outside the offline rule; validation is inside it.
15. **The schemas include valid and invalid fixtures**, run by the CLI, CMake integration and GUI alike.

### Side-by-side files and migration

16. **Sidecars.** A 2.0 file is written as `<type>.<major>-<minor>-<patch>.json` (for example `gem.2-0-0.json`) beside the 1.x file. 1.x tools keep reading the 1.x file.
17. **Selection rule** (adopted from Monorepo-First §12.1):
    - Tools read the highest `$schemaVersion` they support.
    - A sidecar always wins over a 1.x base file that has no version header.
    - Two candidates declaring the same version, or a file name that disagrees with the version inside it, is an error.
18. **Mapping files** (1.0.0 to 2.0.0) drive the upgrader, and are regenerated for these schemas.
19. **Phase 0's first gate:** upgrading every descriptor in the step 1 tree yields files that all validate against the bundle. The current result is 0 of 145. This test belongs in CI for the CLI and the schemas together.

## Options considered

| Option | For | Against |
|---|---|---|
| Fix the existing draft-07 schemas in place | Least work | They encode the package-manager model in every descriptor; the URLs and `$id` values point at a fork |
| **New 2.0 bundle on draft 2020-12, hosted in the o3de org (proposed)** | Matches the vision; offline; permanent IDs | Rewrite effort, partly offset by reusing the patterns and mapping machinery |
| No formal schema; validation in code only | Fast to change | Loses editor hints and validation for people writing JSON by hand, which rfcs#53 asked for |

Where the schemas live:

| Option | For | Against |
|---|---|---|
| Only on the web server; tools fetch at validation time | One copy | Breaks offline validation, which the charter requires; validation fails whenever the host is down or blocked (o3de#17505 reports raw GitHub blocked in some countries, and any single host carries that risk) |
| **Source in the canonical repo; served on the web; shipped inside o3de-cli with a hash catalog (proposed)** | Offline and exact, since published versions never change; one place to edit | A CLI release is needed to pick up a new schema version |
| Also vendored into the engine monorepo | The monorepo validates without the CLI | A second copy that drifts; the engine already pins the CLI, and 2.0 needs the CLI anyway |

## Salvage

- From the canonical.o3de.org fork: the header-object convention, shared patterns (paths, URLs, UUID), the SPDX list and its conversion tooling, and the mapping-file mechanism.
- From o3de-cli: sidecar writing, the `publish validate` command, the bundled schema copy with its `schemas/SOURCE` pin, and the schema directory override (`O3DE_SCHEMA_DIR`).
- From upstream canonical.o3de.org: the S3 and CloudFront publishing workflow, with a version-freeze check added.

## Questions for the vote

1. Write a new bundle on draft 2020-12, or fix the existing draft-07 schemas?
2. `$id` layout: `https://canonical.o3de.org/schema/2.0.0/o3de-gem.json`, or another scheme?
3. Should "optional means omitted" be normative?
4. Should "upgrade the whole tree and get 100% valid files" be the Phase 0 entry gate?
5. The engine monorepo carries no copy of the schemas and gets them through its pinned CLI: yes or no?
6. Freeze published versions with a CI check, and publish nothing at a permanent path before RFC-A is accepted: yes or no?
7. No inheritance of any descriptor value, licenses included: yes or no? And should a missing `licenses` be a warning in a tree and an error at publish, or an error everywhere?

## Sources

- [rfcs#53](https://github.com/o3de/rfcs/issues/53) and [o3de#17505](https://github.com/o3de/o3de/issues/17505): the case for a formal schema
- [Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24) §3.2 and §12.1
- [Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7) rule D1
- [Inventory §4 and §6](../plan/inventory.md)
