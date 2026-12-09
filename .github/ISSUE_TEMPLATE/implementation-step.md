---
name: 'Implementation Step'
about: Propose a Schema 2.0.0 step PR (or a small series of them) for the WG-Modularity implementation plan
title: Proposed WG-Modularity Step =description=
labels: 'implementation-step, needs-triage'
assignees: ''

---

# WG-Modularity Implementation Step Template

### When using this template, you do not have to fill out every question below. The questions are there for guidance.

Use this template to propose a step in the [implementation plan](https://github.com/o3de/wg-modularity/blob/main/plan/readme.md). Every step follows the [rules for every step](https://github.com/o3de/wg-modularity/blob/main/plan/readme.md#rules-for-every-step). Once accepted, the step gets its own document in the [plan](https://github.com/o3de/wg-modularity/tree/main/plan) folder.

# ----- DELETE EVERYTHING FROM THE TOP TO THE SUMMARY LINE BELOW WHEN USING TEMPLATE ----- #

### Summary:
Single paragraph explanation of the step.

### RFC and phase
- [ ] Topology (monorepo layout)
- [ ] RFC-A: objects and resolution (phases 0–2)
- [ ] RFC-B: modules and loading (phases 3–4)
- [ ] RFC-C: overlays and override auditing (phases 5–6)
- [ ] RFC-D: distribution and releases (parallel track)
- [ ] Migration
- [ ] GUI (Project Manager replacement)

### Depends on
Earlier steps or decisions this step needs (links):

### Where it lands
- Repositories and branches:
- Code areas touched:
- Reviewing SIGs, and their named reviewers:

### Owner and size
- Owner:
- Size (files / lines, rough):
- Can a reviewer understand it in one sitting? If not, how will it be split?

### Rule checklist
- [ ] Kept current with `development`.
- [ ] Nothing breaks for 1.x users; 1.x and 2.0 run side by side.
- [ ] Configure and build stay offline and repeatable.
- [ ] Uses the single o3de-cli resolution implementation; no parallel logic.
- [ ] Tests included.

### Acceptance criteria
- Shadow validation against 1.x results:
- RFC acceptance tests that apply:
- Anything else that must be true before merge:

### Existing work
What already exists in o3de-cli, o3de-pilot or the `restructure/monorepo-layout` branch, and what must change to match the RFC?

### Are there any open questions?
- What are some of the open questions and potential scenarios that should be considered?
