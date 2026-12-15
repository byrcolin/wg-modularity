# 0006 - Enablement

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-A |
| **Blocked by** | 0005 |
| **Reviewing SIGs** | SIG-Core |
| **Decided by / date** | — |

## Question

What puts a found object into a build, and how does the engine's baseline combine with what a project asks for?

## Context

- 1.x: the engine's `gem_names` are always on; the project's `gem_names` adds more.
- Monorepo-First separates discovered, enabled and active states. The engine has `required_gems` (can't be disabled) and `default_enabled_gems` (a project may turn them off), and projects list `gem_references[]`, each of which can be limited to certain platforms, targets or configurations.
- In a package manager there is no inherited "default on". The project's dependency list *is* what it uses, and defaults come from the template that created the project.

## Options

- (a) Keep the 1.x model.
- (b) Engine `required` plus `default` sets inherited at resolve time, with project references able to disable defaults (Monorepo-First).
- (c) **Explicit project dependencies.** The project's `dependencies` list is its enablement. The engine declares only a small `required` set. "Defaults" are written into new projects by templates, so every project states exactly what it uses.

## First leaning

(c). It is closest to the package-manager experience and the most readable for humans and AI agents: no hidden inherited set. It keeps the three states, and the ability to limit a reference to some platforms, targets or configurations. The cost is that adding a gem to the engine's defaults doesn't reach existing projects; `o3de upgrade` can propose the change instead.

## Salvage

- Monorepo-First §5.1–§5.3.
- The 1.x engine baseline list, as the input for splitting gems into `required` and template defaults.
