# 0003 - Versions and constraint grammar

| | |
|---|---|
| **Status** | Draft, for discussion |
| **Layer / RFC** | RFC-A (shared by RFC-D) |
| **Blocks** | 0004 onward |
| **Reviewing SIGs** | SIG-Core, SIG-Release |
| **Decided by / date** | — |

## Question

What does an object's version look like, and how are constraints on versions written? The same grammar must serve both compatibility checks in the core (Object, Module and Overlay layers) and candidate selection during acquisition (Distribution layer).

## Context

- 1.x versions are loosely formatted. The engine has `version`, `display_version` (for example `26.05`), `O3DEVersion` and build numbers. Dependency strings sometimes carry a version suffix.
- rfcs#53 requires `major.minor.patch` and versioned dependencies such as `org.o3de.openxrvk>=1.2.0<=1.3.5`.
- The current schemas allow only `major.minor.patch` (no prerelease), and accept pip-style operators: `==`, `>=`, `>`, `<=`, `<`, `~=`, `!=`, with or without commas.
- Monorepo-First defines a restricted set: space-separated comparators (`>`, `>=`, `<`, `<=`, `=`), all of which must hold, with full SemVer 2.0 including prerelease. It adds a prerelease admission rule, so that `3.0.0-rc.1` is not accidentally allowed by `<3.0.0`. It keeps the engine's `version` (SemVer, used for compatibility) separate from `display_version` (`26.05`, display only).
- The test workspace's upgraded project depends on `org.o3de.gem.x>=0.0.0` for every gem. Mechanical migration can't invent real version contracts.
- The goal of a package-manager experience means `o3de add` must write a sensible default range, the way `npm install` writes `^1.2.3`.

## Proposal

### Versions

1. **Every object `version` is SemVer 2.0**, including prerelease and build metadata: `1.2.0`, `1.2.0-rc.1`, `1.2.0+sha.a1b2c3`. Build metadata never affects comparison.
2. **Engines also carry `display_version`**, such as `26.05`, which is never used for compatibility. Compatibility checks read `engine.version` only, and never fall back to `display_version`, `O3DEVersion` or build numbers. Migration maps old engine releases through a fixed lookup table, not arithmetic.
3. **Bump rules** follow SemVer: a breaking change bumps major, a backward-compatible addition bumps minor, a fix bumps patch, and `0.x` is pre-release. CI enforcement is planned per phase.
   - A gem that ships in the monorepo and makes no independent promise may have its version set by the engine release process.
   - Such a gem may omit `engine_compatibility`, meaning "same commit as the engine". Packaging it for independent release requires declaring compatibility explicitly ([vision](../plan/vision.md), "Releases declare compatibility").

### Constraints

4. **A constraint is one or more comparators separated by single spaces, and all must hold**: `>=2.6.0 <3.0.0`. The operators are `>`, `>=`, `<`, `<=` and `=`; a bare version means `=`. Every version is written in full (`1.2.0`, not `1.2`).
5. **`^` and `~` are shorthand**, expanded exactly as npm and Cargo do:

   | Shorthand | Means |
   |---|---|
   | `^1.2.3` | `>=1.2.3 <2.0.0` |
   | `^0.2.3` | `>=0.2.3 <0.3.0` |
   | `^0.0.3` | `>=0.0.3 <0.0.4` |
   | `~1.2.3` | `>=1.2.3 <1.3.0` |

   They expand before evaluation, so there is one semantics.
6. **Not supported:** `||` (alternatives), `!=`, wildcards (`1.x`, `*`), hyphen ranges, and implicit zero-filling. Each would either need a solver at configure time or make results ambiguous. A constraint that doesn't parse is an error with a stable code. It is never passed to another language's version library to interpret.
7. **Prerelease admission rule (from Monorepo-First):** a prerelease version satisfies a constraint only if some comparator names the same `major.minor.patch` with a prerelease tag. So `3.0.0-rc.1` does not satisfy `>=2.6.0 <3.0.0` or `^2.6.0`, but it does satisfy `>=3.0.0-rc.1 <4.0.0`.
8. **One grammar everywhere.**
   - In the core it is an assertion over the one copy on disk. If the assertion fails, the build fails; no other version is looked for.
   - In the Distribution layer the same grammar selects candidates during acquisition.
9. **Default range from tools.** `o3de add <gem>` writes `^<the version it chose>`. A human may write any legal constraint.
10. **Migration** converts pip-style constraints where the meaning is exact. `==1.2.0` becomes `=1.2.0`; commas become spaces; `~=1.2.0` becomes `~1.2.0`. `!=`, or anything else with no exact translation, is listed for a human to decide. A constraint that constrains nothing (`>=0.0.0`) is written as no constraint at all.

## Options considered

| Option | For | Against |
|---|---|---|
| Keep pip-style (current schemas) | Implemented | `!=` and alternatives need a solver; unfamiliar to C++, npm and Cargo users; no prerelease |
| Monorepo-First's restricted set only | Simple and exact | Missing the `^` and `~` that package-manager users expect |
| **Restricted set plus `^` and `~` shorthand (proposed)** | Familiar, exact, one meaning in both layers | `^` on `0.x` versions surprises some users; documented in the table above |
| Full npm grammar | Most familiar | `||`, `x` and hyphen ranges complicate assertions with no clear need |

## Salvage

- o3de-cli's comparator parsing, reworked to this grammar.
- Monorepo-First's §3.3 test cases, which become schema fixtures.

## Questions for the vote

1. Adopt `^` and `~` shorthand?
2. Adopt the prerelease admission rule?
3. Is `^` the default range `o3de add` writes, or exact pinning?
4. Is the version bump policy enforced by CI in RFC-A, or later?

## Sources

- [rfcs#53](https://github.com/o3de/rfcs/issues/53) item 5
- [Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24) §3.3 and §3.3.1
- [SemVer 2.0](https://semver.org/)
- npm [semver ranges](https://github.com/npm/node-semver#advanced-range-syntax), Cargo [dependency specifications](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)
- [Inventory §6 and §7](../plan/inventory.md)
