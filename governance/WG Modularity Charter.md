# WG-Modularity Charter

This charter records the Modularity Working Group as proposed in [o3de/tsc#160](https://github.com/o3de/tsc/issues/160) and approved by the TSC on 2026-12-08 ([notes](https://github.com/o3de/tsc/blob/main/meetings/notes/tsc-meeting-20261208.md)). The TSC charter allows it to create ["sub-committees or working groups to focus on cross-project technical issues and requirements"](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/README.md?plain=1#L97-L109).

Team information is in the [README](../README.md).

# Overview of WG

Plans and implements Schema 2.0.0: takes it from competing proposals to working code in `development`, then hands it to the SIGs to maintain.

- **Formed:** 2026-12-08
- **Lifespan:** 12 months from formation, with a TSC review at month 6. The WG ends when Schema 2.0.0 is implemented in `development` and long-term ownership has been handed to the SIGs. The TSC can extend the WG by vote if the work isn't finished.

# Background

Schema 2.0.0 replaces the JSON descriptors that define every O3DE object: engines, projects, gems, templates and repos. It also changes how those objects are found, enabled, loaded, versioned and delivered. It was first proposed in [rfcs#53](https://github.com/o3de/rfcs/issues/53) in January 2024.

Two detailed designs exist:

* **[Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24)** (ericliusunniy, August 2026), also filed as [o3de#19989](https://github.com/o3de/o3de/issues/19989).
* **[A Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7)** (byrcolin, August–October 2026). It adopts most of Monorepo-First and splits Schema 2.0.0 into four RFCs (A–D).

| Date | What happened |
|---|---|
| 2024-01-23 | [rfcs#53](https://github.com/o3de/rfcs/issues/53) opened: Schema 2.0.0 for O3DE objects. |
| 2024-02-13 | [o3de#17505](https://github.com/o3de/o3de/issues/17505) opened with the technical case in the engine repo. |
| 2026-06-30 | Genome Studios reports that engine registration can't tell engines apart: they share the same name, and registration fails silently when names collide. Shauna suggests piloting Schema 2.0 with `repo.json`. ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20260630.md?plain=1#L32-L60)) |
| 2026-07-07 | "The schema 2.0 stuff is way too large to merge piecemeal." Proposed: start making `repo.json` in o3de-extras follow a spec. ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20260707.md?plain=1#L64-L80)) |
| 2026-07-14 | Suggestion to land parts of Schema 2.0, such as versioning, before the rest. ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20260714.md)) |
| 2026-07-28 | Demo of the working object system, o3de-pilot, the per-object repos and platform overlays. ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20260728.md)) |
| 2026-08-04 | Suggestion to run 2.0 in parallel with 1.0. ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20260804.md)) |
| 2026-08-07 to 08-10 | Monorepo-First published; the Layered Object Model is written as a response and synthesis. |
| 2026-08-11 | TSC asked to review both proposals, especially people building commercial products on the engine. ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20260811.md)) |
| 2026-10-13 | Long discussion of versioning, hashes, curated and uncurated indexes, and inconsistent `repo.json` data. ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20261013.md?plain=1#L42-L100)) |
| 2026-10-16 | Shauna posts the [trail of four documents](https://github.com/o3de/rfcs/issues/53#issuecomment-6222254027) because the discussion "has started sprawling into gists and whatnot". |
| 2026-10-20 | colinb asks the TSC to "get a workgroup going". ([notes](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20261020.md?plain=1#L104-L105)) |
| 2026-11-04 | [o3de/tsc#160](https://github.com/o3de/tsc/issues/160) filed: the WG-Modularity proposal. |
| 2026-12-01 | Two nominations received; the TSC extends nominations by a week. ([notes](https://github.com/o3de/tsc/blob/main/meetings/notes/tsc-meeting-20261201.md)) |
| 2026-12-08 | TSC approves WG-Modularity. ([notes](https://github.com/o3de/tsc/blob/main/meetings/notes/tsc-meeting-20261208.md)) |

# Why a working group

* **Schema 2.0.0 cuts across most SIGs.** It touches SIG-Core, SIG-Build, SIG-Platform, SIG-Release, SIG-UI-UX, SIG-Security and SIG-Docs-Community.
* **Ownership was unclear.** [o3de#17505](https://github.com/o3de/o3de/issues/17505) is labeled `sig/platform`, and [o3de#19989](https://github.com/o3de/o3de/issues/19989) is labeled `sig/build`, `sig/core` and `tsc`. The WG answers which SIG owns each part, so every PR has a clear set of reviewers.
* **The work needs a dedicated team.** Schema 2.0.0 is too large to merge at once. Landing it as a long series of step PRs, each kept current with `development`, needs a team that owns the whole sequence. The TSC has said before that ["working groups can also work on code"](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20230214.md?plain=1#L90-L91).
* **The discussion needs one home.** It spanned an RFC issue, two engine issues, two gists, Discord and TSC meetings. This repo gives one current version and one record of decisions.
* **The work has a natural end.** In the [2022-11-01 TSC discussion that formed the Mobile WG](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20221101.md?plain=1#L58-L115), members noted that a WG is quicker to stand up than a SIG and is meant to have a fixed lifespan. Once Schema 2.0.0 is implemented, the SIGs maintain it like any other code and the WG closes.

# Goals

1. **Decide.** Take the [Layered Object Model RFC](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7) as the working baseline, and bring each of its four RFCs to a decision through the normal o3de/rfcs process.
2. **Plan.** Turn the RFCs into a sequenced implementation plan, with owners and acceptance criteria for each step.
3. **Implement.** Write the code and land it in `development` as a series of small, reviewable step PRs. Each step is reviewed and approved by the SIGs that own the affected code.
4. **Migrate.** Move existing users over: 1.x descriptors, o3de-extras, the canonical repo index, third-party gem authors and commercial users.

# Scope

## In scope

**1. Bring the RFCs to a decision.**

* File RFC-A to RFC-D from the Layered Object Model in o3de/rfcs as separate RFCs. RFC-A (objects and resolution) goes first, because it must stand alone and be useful even if nothing else merges.
* Treat Monorepo-First as a source design. Its ideas are adopted, reworked or dropped on merit, and each decision records which and why. Where designs differ, record the options and the reasoning, and let the owning SIG and the RFC process decide.
* Work through the RFC's open questions (§9). See the [starting backlog](../decisions/readme.md#starting-backlog).

**2. Plan the implementation.**

* Turn the RFC phases (0–6, plus the parallel distribution track) into an implementation plan with an owner, a size and acceptance criteria for each step.
* Define how each phase is checked before it merges: shadow validation against 1.x results, and the RFC's acceptance tests (for example, deleting all distribution data must leave configure and build unchanged).
* List what already exists in o3de-cli and o3de-pilot, what must change to match the RFCs, and what is new work.

**3. Implement.**

* Write the code: schema documents and validators, the resolution implementation in o3de-cli, CMake integration, engine runtime support for 2.0 manifests, migration tools, and the replacement GUI for the Project Manager.
* Deliver it as a stack of small step PRs, each reviewable on its own and kept current with `development`. Step 1, the monorepo layout restructure, already builds and runs on Windows, Linux and macOS: [`restructure/monorepo-layout`](https://github.com/accesspointmg/o3de/tree/restructure/monorepo-layout).
* Write and maintain the tests for each step, including shadow validation in CI.
* Fix regressions caused by WG changes as a priority.

**4. Assign reviewers and long-term owners.** Agree with each SIG which parts it reviews now and maintains after the WG closes.

**5. Migrate existing users.**

* 1.x to 2.0 migration: sidecar files, field mapping, and a period when 1.x and 2.0 run side by side.
* o3de-extras and the canonical repo index. A `repo.json` pilot, as suggested on 2026-06-30, is a likely first step.
* Third-party gem authors and commercial users, including teams that ship gems as binaries.
* Engine identity and registration, the problem Genome Studios raised on 2026-06-30.
* Retiring the Project Manager, coordinated with SIG-UI-UX.

**6. Prepare governance questions for the TSC.** Some decisions belong to the TSC, not to a schema: repository layout, read-only per-object repos (projections), whether o3de-cli and o3de-pilot move into the o3de organization, and who curates the official object index. The WG writes up the options and a recommendation for each, and the TSC decides.

**7. Communicate and document.** Keep one current status page and one canonical copy of each document. Report to the TSC monthly. Write the user docs and migration guides with SIG-Docs-Community.

## Out of scope

* **Accepting RFCs on a SIG's behalf.** RFCs are accepted through o3de/rfcs and the owning SIGs.
* **Bypassing SIG review.** Every WG PR needs the same approvals as any other PR from the reviewers and maintainers of the code it touches.
* **Merging large changes.** All work lands as reviewable step PRs, with no single large merge.
* **Building a store or marketplace product.** The WG specifies the open index format. Products built on it are separate.
* **Changing release schedules,** which stay with SIG-Release.
* **Legal decisions.** Questions about curation, licensing or export rules go to Linux Foundation counsel.

## Cross-cutting processes

The WG writes the code. The SIGs review it and approve it in their areas, then maintain it after the WG closes. The WG doesn't replace any SIG.

| SIG | Reviews and approves |
|---|---|
| SIG-Core | RFC-A and RFC-B, the engine runtime changes, and the module loading phases. |
| SIG-Build | CMake wiring, the manifest-driven configure, and CI for shadow validation. |
| SIG-Platform | Overlays and restricted platforms (RFC-C), and platform tokens for binaries. |
| SIG-Release | Versioning, release lockfiles, and release cadence for distributed objects (RFC-D). |
| SIG-UI-UX | The Project Manager replacement. |
| SIG-Security | Hash verification, registry trust and supply-chain review. |
| SIG-Docs-Community | User docs, migration guides and the canonical repo index. |
| All SIGs | Can name a liaison. Keep final say over changes in their own areas. |

Review capacity is the project's main bottleneck. The WG asks each affected SIG to name one reviewer for WG PRs, so step PRs don't wait for a first review.

# Working principles

1. **Small steps.** Every change is a PR a reviewer can understand in one sitting. Step branches stay current with `development`.
2. **Nothing breaks for 1.x users** until the TSC approves a deprecation date. 1.x and 2.0 run side by side through migration.
3. **Configure stays offline and repeatable.** This is a rule in both designs, and the WG treats it as fixed.
4. **One implementation.** The CLI, the GUI and CMake share one resolution implementation, as both designs require.
5. **Decisions are written down** in the WG repo with their reasoning, so nobody needs to have attended a meeting to follow them.
6. **Neutrality.** The proposer wrote one of the two designs, and the reference implementation lives in Access Point Media Group repositories. To keep the WG balanced, every idea is judged on its merits, whatever its source; each decision records the options considered and the reasoning; leadership spans several organizations; and decisions follow the owning SIG, not the author.

# Deliverables and timeline

| Month | Deliverable |
|---|---|
| 1 | WG formed: leadership confirmed, WG repo and #wg-modularity Discord channel set up, meeting cadence set. The document trail is consolidated into the WG repo. SIG liaisons named. Monorepo-First author invited to take part (invited; has not taken part). |
| 2 | **RFC-A** filed in o3de/rfcs, with its owning SIG agreed. **Implementation plan v1**: phases, step PRs, owners and acceptance criteria. Step 1 (monorepo layout) up for review. |
| 3 | RFC-A decision. Step 1 reviewed with SIG-Build and SIG-Core and merged. `repo.json` pilot in o3de-extras. |
| 3–6 | **Phases 0–2 (RFC-A) implemented**: schemas, validators, resolution and 1.x migration land as step PRs with shadow validation. RFC-B (modules and loading) and RFC-C (overlays) filed. SIG-Core ratifies the loading phase list. |
| 6 | Midpoint review with the TSC. RFC-D (distribution) and the governance questions in scope item 6 presented to the TSC. |
| 6–9 | **Phases 3–6 implemented**: module descriptors and loading (RFC-B), then overlays (RFC-C). |
| 9–12 | **Distribution track implemented** (RFC-D), if accepted. o3de-extras and the canonical index migrated. Project Manager replaced. User docs published. A 1.x deprecation date proposed to the TSC. Maintenance handed to the SIGs, and the WG closes. |

# How progress is measured

* RFCs filed, decided and assigned to an owning SIG.
* Phases merged, each passing its acceptance criteria.
* Open questions resolved, out of the starting backlog.
* Review time for step PRs, from opening to merge.
* Regressions found by shadow validation that reached `development` (target: zero).
* Objects in o3de-extras and the canonical index that pass 2.0 validation.

# WG links and lists

- Repository: [o3de/wg-modularity](https://github.com/o3de/wg-modularity)
- GitHub team: `@o3de/wg-modularity`, maintained by the leadership team
- Discord: [#wg-modularity](https://discord.com/channels/805939474655346758/1579978841248636938) for async discussion, [wg-modularity voice channel](https://discord.com/channels/805939474655346758/1579980551375421450) for meetings
- Issues / PRs: [issues](https://github.com/o3de/wg-modularity/issues), [pull requests](https://github.com/o3de/wg-modularity/pulls)
- Label: `wg/modularity` on o3de/o3de, o3de/o3de-extras and o3de/rfcs
- Meeting agendas & notes: [meetings](../meetings/readme.md)
- Formation: [o3de/tsc#160](https://github.com/o3de/tsc/issues/160)

# Roles and Organization Management

## Leadership team

**Leadership is a commitment to do work. It is not authority.**

The leadership team are people who have volunteered to be responsible for the WG's products and deadlines. Leads commit to:

* attend every WG meeting,
* run the meetings,
* see that the deliverables are written and delivered on time, including reporting to the TSC and keeping the paper trail,
* merge pull requests to this repository, since they hold merge permission on it.

That is the whole of the role. Being a lead gives no special authority over the WG's decisions. Leads take part and vote the same as anyone else, with one voice each. The leads decide among themselves who is responsible for what, and record it in the [README](../README.md). They pick a chair and co-chair from among themselves: the chair runs meetings, keeps the paper trail and reports to the TSC, and the co-chair stands in for the chair. All leads share planning, implementation, review coordination and SIG outreach.

Leadership should come from more than one SIG and more than one organization, and no more than two leads should be from the same employer. The TSC confirms leads at a TSC meeting. More volunteers can join the leadership team the same way at any later meeting. The author of the Monorepo-First proposal is especially welcome to take a seat or join as a member.

## Members

Membership is open. Anyone in the community who is at all interested can join and take part, and their voice carries the same weight as a lead's.

## SIG liaisons

Each affected SIG can name one liaison, so the plan reflects how each SIG works and what it can review.

## Decisions

* Lazy consensus by default. If there's an objection, a majority of the people attending a WG meeting decides. Leads count the same as anyone else.
* WG decisions are recommendations: RFCs are accepted through o3de/rfcs, and governance questions go to the TSC.
* Meeting notes, drafts and decision records are public in this repo. Pull requests to the repo are the paper trail.

# Resources

* GitHub repository `o3de/wg-modularity` for notes, the canonical copies of the RFC drafts, the implementation plan and decision records.
* GitHub team `@o3de/wg-modularity`, maintained by the leadership team.
* The [#wg-modularity](https://discord.com/channels/805939474655346758/1579978841248636938) text channel and [wg-modularity](https://discord.com/channels/805939474655346758/1579980551375421450) voice channel on Discord.
* An entry on the O3DE community calendar.
* A `wg/modularity` label on o3de/o3de, o3de-extras and o3de/rfcs, to tag related issues and PRs.
* CI time for shadow validation of step PRs, coordinated with SIG-Build.
* A named reviewer from each affected SIG.

# After the WG

At closing, the WG hands each part of the implementation to the SIG that reviewed it, along with its tests and docs. It also recommends who owns the schema itself long term. This could be one SIG, or a schema maintainers team drawn from several SIGs. The WG doesn't expect to recommend a new SIG. If the work outgrows that, the closing report will say so.

# Note on process

This WG followed the same structure as WG-AI ([o3de/tsc#159](https://github.com/o3de/tsc/issues/159)), so the TSC could review both the same way: a written charter, a presentation at a TSC meeting, feedback, and ratification. The two WGs differ in one way: WG-AI plans and pilots, while WG-Modularity plans and **implements**.
