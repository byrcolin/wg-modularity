# 0009 - Services

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-A |
| **Blocked by** | 0007 |
| **Reviewing SIGs** | SIG-Core |
| **Decided by / date** | — |

## Question

How do interchangeable gems exclude each other (for example two physics backends), and should gems declare the services they provide?

## Context

- 1.x has `provided_unique_service` on the PhysX gems; it is not enforced reliably (KylerSF in o3de#17505).
- Monorepo-First adds `unique_services[]`: a static check after resolution that more than one active provider is an error. It never selects a provider.
- Shauna proposed `provides_services[]`, so tooling can show which services a project has, flag duplicates, and warn when base services are missing.

## First leaning

- `unique_services[]`, migrated directly from `provided_unique_service`.
- `provides_services[]`, for display and discovery.
- Optionally `requires_services[]`, as warnings only.

None of them is ever a solver input at configure time. Acquisition may *suggest* providers for a missing service, and the user chooses.

## Open

The initial list of well-known service names: Renderer, Physics, and others.
