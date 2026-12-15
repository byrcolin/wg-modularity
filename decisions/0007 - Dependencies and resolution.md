# 0007 - Dependencies and resolution

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-A |
| **Blocked by** | 0003, 0005, 0006 |
| **Reviewing SIGs** | SIG-Core, SIG-Build |
| **Decided by / date** | — |

## Question

How are dependencies declared, where does choosing between versions happen, and what exactly does configure read?

## Context

- o3de-cli runs a backtracking solver (resolvelib) over the user manifest, local objects and remote indexes, and writes a resolved manifest with absolute paths that the engine's CMake reads.
- The WG charter fixes configure as offline and repeatable.
- Monorepo-First computes the closure, checks constraints and writes per-build artifacts (`resolved-gems.json`) into the build directory. It never solves.

## Options

- (a) Solve at configure (o3de-cli today). This conflicts with the charter.
- (b) **Configure computes the closure and asserts constraints. The solver runs only inside explicit acquire and upgrade commands**, whose output is a proposed change to the tree and lock for the user to accept (Layered model).
- (c) Never solve, anywhere (Monorepo-First). This gives up the package-manager experience.

## First leaning

(b).
- Dependencies are `{name, constraint, kind: required | optional}`.
- Configure writes per-build artifacts into the build directory: which gems resolved, where they are, and why each is present.
- A missing dependency fails with the full chain of references; it never triggers a download.
- Dependency cycles are errors.
- Every name has exactly one candidate on disk ([decision 0005](0005%20-%20Discovery.md)), so resolution checks constraints against that one copy and never chooses. A constraint the copy doesn't meet is an error that suggests the acquisition command that would fix it.
- Where a gem sits gives it no special status ([decision 0001](0001%20-%20Repository%20topology%20and%20layout.md)). The engine stays buildable on its own because of closure, not because of tiers: its build contains only what it names. The monorepo's CI checks that every gem in it resolves using the monorepo alone.
- CMake reads only these artifacts.

## Salvage

- The o3de-cli resolver, solver, and `deps why`.
- The manifest-driven CMake work on the fork's `development` branch.
- Monorepo-First §4.3 (R1–R3) and §5.4–§5.6.
