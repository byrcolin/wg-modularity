# 0002 - Object identity and naming

| | |
|---|---|
| **Status** | Draft, for discussion |
| **Layer / RFC** | RFC-A (identity), RFC-D (release identity) |
| **Blocks** | 0004 onward |
| **Reviewing SIGs** | SIG-Core, SIG-Build |
| **Decided by / date** | — |

## Question

How is an O3DE object identified, both inside a tree and across the whole ecosystem? What is its name, what makes it unique, and what survives a rename?

## Context

- 1.x identifies objects by `gem_name`, `project_name`, `engine_name` and so on. CMake targets derive from the gem name (`Gem::Atom_RPI`), and projects and gems reference those targets everywhere.
- 1.x projects have a `project_id` GUID in braced uppercase form (`{69FD7163-…}`); gems have no ID.
- Two engines with the same name can't be told apart, and registration fails silently when names collide (Genome Studios, TSC 2026-06-30).
- rfcs#53 proposed Java-style reverse-DNS names (`org.o3de.openxrvk`). It argued against putting the object type or its location into the name.
- The published 2.0.0 schemas and o3de-cli require reverse-DNS with a type segment everywhere: `org.o3de.gem.atom_rpi`. The 117 family repos and the canonical index use it (`org.o3de.repo.physx`). Adopting that in the tree would rename every CMake target and every reference in every project.
- Monorepo-First uses short names that only need to be unique within one build, an optional `namespace`, and a stable UUID `id`.
- The Layered model uses short names in the tree and a canonical `<namespace>.<type>.<name>` only at the release boundary (its rule D7).

## Options

### A. Reverse-DNS names everywhere

The current schemas and CLI.

- **For:** globally unique from day one; one name everywhere.
- **Against:**
  - Renames every CMake target and every reference in every project and gem.
  - Long names for humans to type and read.
  - Ties identity to domain names that organizations lose or change.

### B. Short names only, plus a UUID

Monorepo-First.

- **For:** no renames at all.
- **Against:** a registry can't tell apart two vendors who both ship a gem called `Water`, so a package-manager experience is impossible without more.

### C. Short name in the tree, canonical name for releases, UUID binding both (proposed)

The Layered model's rule D7, made concrete.

## Proposal

**Option C.** Every object descriptor carries three identity fields in its header:

| Field | Required | Example | Used for |
|---|---|---|---|
| `name` | always | `Atom_RPI` | References inside a tree, CMake targets (`Gem::Atom_RPI`), folder name |
| `namespace` | for anything published; optional otherwise | `org.o3de` | Organization; with `name` it forms the canonical name |
| `id` | always | `3f2a9c1e-5b7d-4e8a-9c0b-1d2e3f4a5b6c` | Stable identity across renames; ties the name to the canonical name |

Rules:

1. **`name`** keeps the 1.x pattern: `^[A-Za-z][A-Za-z0-9_-]{0,63}$`. It must be unique within one build. Two names that differ only by case are a conflict, because they collide on case-insensitive filesystems.
2. **The canonical name** is `<namespace>.<type>.<lowercase name>`, for example `org.o3de.gem.atom_rpi`. It is derived, never written by hand, and it is the key in indexes, release records and lockfiles. This keeps the names already used by the canonical index and the family repos. The type segment is kept, against rfcs#53's objection, because a gem and a template may legitimately share a name in one index.
3. **`namespace`** is lowercase dot-separated segments (`^[a-z0-9]+(?:[.-][a-z0-9]+)*$`). It need not be a real domain: `org.o3de`, `com.example`, `jane-doe` are all valid. Publishing to an index requires it, and the index decides who may publish under a namespace (governance, [decision 0016](0016%20-%20Governance.md)).
4. **`id`** is an RFC 4122 UUID in lowercase hyphenated form. Tools generate it once and commit it; it is never regenerated from a path.
   - Migration converts 1.x braced or uppercase GUIDs, such as `project_id`, to that form instead of replacing them.
   - Objects without one get a new UUID, written into the source once.
   - An empty `id` is invalid; today's upgrader writes empty IDs.
5. **Renames.** Renaming changes `name` (and the canonical name) but not `id`. An optional `name_aliases[]` lets references written against an old name keep resolving, which also covers a commercial fork that renames the engine.
6. **Engines** are identified by `id` plus `version`. Two checkouts of the same engine with different versions are both registered, keyed by path, and never overwrite each other. This fixes the 2026-06-30 collision report. The details belong to [decision 0005](0005%20-%20Discovery.md).
7. **What the tools show.** The GUI and CLI show `display_name` to humans, the short `name` in build contexts, and the canonical name in acquisition contexts.

## Salvage

- The canonical-name format and existing names from the canonical index and o3de-cli, as release identity.
- The UUID pattern in `o3de-patterns-2.0.0.json`, restricted to lowercase.

## Consequences

- No CMake target is renamed by modularity.
- `o3de-patterns-2.0.0.json`'s `objectName` pattern no longer applies to `name`. It becomes the canonical-name pattern for Distribution layer documents.
- The upgrader must stop writing reverse-DNS values into `name`.

## Questions for the vote

1. Option A, B or C?
2. Keep the type segment in canonical names?
3. Is `namespace` required only for published objects, or for every object?
4. Should `name_aliases[]` be in RFC-A, or deferred?

## Sources

- [rfcs#53](https://github.com/o3de/rfcs/issues/53) item 4, and Nick's review in [o3de#17505](https://github.com/o3de/o3de/issues/17505) suggesting namespaces that aren't tied to real domains
- [Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24) §3.2
- [Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7) rule D7
- TSC notes [2026-06-30](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20260630.md?plain=1#L32-L60): engine registration collisions
- [Inventory §4 and §6](../plan/inventory.md)
