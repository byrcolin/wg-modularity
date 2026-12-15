# 0011 - Overlays and restricted platforms

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-C |
| **Blocked by** | 0005, 0010 |
| **Reviewing SIGs** | SIG-Platform, SIG-Core |
| **Decided by / date** | — |

## Question

How do restricted-platform code, platform-specific files and local patches combine with the object they extend?

## Context

- 1.x uses `restricted` folders registered per user.
- o3de-cli `split-platforms` turns platform folders into overlay objects, selected by criteria at compose time.
- Monorepo-First's same-tree overlays map files virtually and can append source files to existing modules, but can't add targets or build scripts.
- The Layered model has two kinds of overlay:
  - **content overlays**, applied at configure under explicit enablement;
  - **structural overlays** (toolchains, build scripts, new targets), applied only when a tree is assembled.

## First leaning

The Layered model's two kinds of overlay (content and structural), with explicit enablement. Restricted platforms are delivered only as structural overlays, through an entitlement-gated index, so the public tree and the public schema never contain restricted content.

## Salvage

- o3de-cli `split-platforms` and the overlay schema's precedence.
- Monorepo-First §9.3.1 (`module_sources[]`).
