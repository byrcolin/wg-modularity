# O3DE Modularity Working Group (WG-Modularity)

The Modularity Working Group is a fixed-term, cross-SIG group chartered by the O3DE Technical Steering Committee. It plans and implements what was called "Schema 2.0.0" up till this point but going forward we will use "Modularity", the replacement for the JSON descriptors that define every O3DE object (engines, projects, gems, templates and repos), then hands the result to the SIGs to maintain.

- **Formed:** 2026-12-08, by TSC resolution on [o3de/tsc#160](https://github.com/o3de/tsc/issues/160) ([TSC notes](https://github.com/o3de/tsc/blob/main/meetings/notes/tsc-meeting-20261208.md))
- **Lifespan:** 12 months from formation (to about 2027-12-08), with a TSC review at month 6. The TSC can extend it by vote.
- **Charter:** [governance/WG Modularity Charter.md](governance/WG%20Modularity%20Charter.md)
- **Meetings:** cadence and time to be agreed, in the [wg-modularity voice channel](https://discord.com/channels/805939474655346758/1579980551375421450) on Discord. Async discussion happens in the [#wg-modularity channel](https://discord.com/channels/805939474655346758/1579978841248636938). See [meetings](meetings/readme.md).

## Why this group exists

Modularity changes how O3DE objects are found, enabled, loaded, versioned and delivered. It was first proposed in [rfcs#53](https://github.com/o3de/rfcs/issues/53) in January 2024, and two detailed designs now exist:

- **[Monorepo-First](https://gist.github.com/ericliusunniy/5ed1d4e842071584aeda9d552d4bea24)** (ericliusunniy, August 2026), also filed as [o3de#19989](https://github.com/o3de/o3de/issues/19989).
- **[A Layered Object Model](https://gist.github.com/byrcolin/52990b0f48049820cbedab8736dd16e7)** (byrcolin, August–October 2026). It adopts most of Monorepo-First and splits modularity into four RFCs (A–D).

The two designs agree on most points. What was missing was a plan and the people to carry it out. Modularity touches the build system, the core runtime, platforms, releases, tools and docs, so no single SIG can drive it alone, and no SIG has the spare capacity to build it. The TSC formed a working group, which is quicker to stand up than a SIG, has a fixed purpose and lifespan, and [can work on code](https://github.com/o3de/tsc/blob/ac76c289ad18e29b5d24e70db785a64ed91e1b9b/meetings/notes/tsc-meeting-20230214.md?plain=1#L90-L91).

## What WG-Modularity does

1. **Decide.** Take the Layered Object Model as the working baseline, judge Monorepo-First's ideas on merit like any other source, and bring each of RFC-A to RFC-D to a decision through the normal [o3de/rfcs](https://github.com/o3de/rfcs) process. See [rfcs](rfcs/readme.md).
2. **Plan.** Turn the RFCs into a sequenced implementation plan, with an owner, a size and acceptance criteria for each step. See [plan](plan/readme.md).
3. **Implement.** Write the code and land it in `development` as a series of small, reviewable step PRs. Each step is reviewed and approved by the SIGs that own the affected code.
4. **Migrate.** Move existing users over: 1.x descriptors, o3de-extras, the canonical repo index, third-party gem authors and commercial users.
5. **Assign owners.** Agree with each SIG which parts it reviews now and maintains after the WG closes.
6. **Prepare governance questions for the TSC.** Repository layout, read-only per-object repos (projections), whether o3de-cli and o3de-pilot move into the o3de organization, and who curates the official object index. See [decisions](decisions/readme.md).
7. **Communicate and document.** Keep one current status page and one canonical copy of each document. Report to the TSC monthly. Write user docs and migration guides with SIG-Docs-Community.

## What WG-Modularity does not do

- Accept RFCs on a SIG's behalf. RFCs are accepted through o3de/rfcs and the owning SIGs.
- Bypass SIG review. Every WG PR needs the same approvals as any other PR from the reviewers and maintainers of the code it touches.
- Merge large changes. All work lands as reviewable step PRs, with no single large merge.
- Build a store or marketplace product. The WG specifies the open index format; products built on it are separate.
- Change release schedules, which stay with SIG-Release.
- Make legal decisions. Questions about curation, licensing or export rules go to Linux Foundation counsel.

## Working principles

1. **Small steps.** Every change is a PR a reviewer can understand in one sitting. Step branches stay current with `development`.
2. **Nothing breaks for 1.x users** until the TSC approves a deprecation date. 1.x and 2.0 run side by side through migration.
3. **Configure stays offline and repeatable.** This is a rule in both designs, and the WG treats it as fixed.
4. **One implementation.** The CLI, the GUI and CMake share one resolution implementation, as both designs require.
5. **Decisions are written down** in this repo with their reasoning, so nobody needs to have attended a meeting to follow them.
6. **Neutrality.** Every idea is judged on its merits, whatever its source; each decision records the options considered and the reasoning; leadership spans several organizations; and decisions follow the owning SIG, not the author.

## Deliverables

| Month | Target | Deliverable | Status |
|---|---|---|---|
| 1 | 2027-01 | WG formed: leadership confirmed, repo and #wg-modularity Discord channel set up, meeting cadence set. Document trail consolidated into this repo. SIG liaisons named. Monorepo-First author invited to take part (invited; has not taken part). | In progress |
| 2 | 2027-02 | **RFC-A** filed in o3de/rfcs, with its owning SIG agreed. **Implementation plan v1**: phases, step PRs, owners and acceptance criteria. Step 1 (monorepo layout) up for review. | Not started |
| 3 | 2027-03 | RFC-A decision. Step 1 reviewed with SIG-Build and SIG-Core and merged. `repo.json` pilot in o3de-extras. | Not started |
| 3–6 | 2027-03 to 2027-06 | **Phases 0–2 (RFC-A) implemented**: schemas, validators, resolution and 1.x migration land as step PRs with shadow validation. RFC-B (modules and loading) and RFC-C (overlays) filed. SIG-Core ratifies the loading phase list. | Not started |
| 6 | 2027-06 | Midpoint review with the TSC. RFC-D (distribution) and the governance questions presented to the TSC. | Not started |
| 6–9 | 2027-06 to 2027-09 | **Phases 3–6 implemented**: module descriptors and loading (RFC-B), then overlays (RFC-C). | Not started |
| 9–12 | 2027-09 to 2027-12 | **Distribution track implemented** (RFC-D), if accepted. o3de-extras and the canonical index migrated. Project Manager replaced. User docs published. A 1.x deprecation date proposed to the TSC. Maintenance handed to the SIGs, and the WG closes. | Not started |

## Leadership

**Leadership is a commitment to do work. It is not authority.**

The people on the leadership team have volunteered to be responsible for the working group's products and deadlines. They have committed to:

- attend every meeting,
- run the meetings,
- see that the deliverables are written and delivered on time,
- merge pull requests to this repository, since they hold merge permission on it.

That's all. Being on the leadership team gives no special authority over the WG's decisions. **Anyone at all interested can participate, and their voice carries the same weight as a lead's.** When the WG votes, leads vote the same as everyone else, one voice each. The leads decide among themselves who is responsible for what.

The TSC approved the WG on 2026-12-08. The leads have chosen colinb[APMG] as chair and Astin as co-chair. The chair runs meetings, keeps the paper trail and reports to the TSC; the co-chair stands in for the chair.

| Discord | GitHub | Responsible for |
|---|---|---|
| colinb[APMG] | [byrcolin](https://github.com/byrcolin) | Chair; SIG-Platform liaison |
| Shauna [Genome Studios] | [ShaunaGordon](https://github.com/ShaunaGordon) | SIG-Docs-Community liaison |
| Astin(Chogan) | [Astin-A](https://github.com/Astin-A) | Co-chair |

More volunteers can join the leadership team at any later TSC meeting. No more than two leads should be from the same employer. The author of the Monorepo-First proposal is especially welcome to take a seat or join as a member.

## SIG liaisons

The WG writes the code. The SIGs review it and approve it in their areas, then maintain it after the WG closes. Each affected SIG can name one liaison, and is asked to name one reviewer for WG PRs so step PRs don't wait for a first review. Use the [nomination template](.github/ISSUE_TEMPLATE/Leadership_Liaison_Nomination.md).

| SIG | Liaison | Reviews and approves |
|---|---|---|
| SIG-Core | *TBD* | RFC-A and RFC-B, the engine runtime changes, and the module loading phases |
| SIG-Build | *TBD* | CMake wiring, the manifest-driven configure, and CI for shadow validation |
| SIG-Platform | colinb[APMG] | Overlays and restricted platforms (RFC-C), and platform tokens for binaries |
| SIG-Release | *TBD* | Versioning, release lockfiles, and release cadence for distributed objects (RFC-D) |
| SIG-UI-UX | *TBD* | The Project Manager replacement |
| SIG-Security | *TBD* | Hash verification, registry trust and supply-chain review |
| SIG-Docs-Community | Shauna [Genome Studios] | User docs, migration guides and the canonical repo index |
| Other SIGs | *TBD* | Keep final say over changes in their own areas |

## How to engage

- **Discord.** Join the [O3DE Discord](https://discord.gg/Mc6jStmuMK). Async discussion is in the [#wg-modularity channel](https://discord.com/channels/805939474655346758/1579978841248636938); meetings are in the [wg-modularity voice channel](https://discord.com/channels/805939474655346758/1579980551375421450).
- **Meetings.** Anyone can attend. Agendas are issues in this repo labeled `mtg-agenda`; add a topic by commenting on the next one. See [meetings](meetings/readme.md).
- **Proposals.** Open an issue using one of the [templates](.github/ISSUE_TEMPLATE): a design question, an implementation step, or a process suggestion.
- **Code.** Implementation work lands in [o3de/o3de](https://github.com/o3de/o3de) and [o3de/o3de-extras](https://github.com/o3de/o3de-extras), tagged with the `wg/modularity` label.
- **Watch this repo** for RFC drafts, the implementation plan, decision records and notes. Pull requests to this repo are the WG's paper trail.

## How we decide

- **Open membership.** Anyone in the community can join and take part.
- **Lazy consensus** by default. If there's an objection, a majority of the people attending a WG meeting decides. Leads count the same as anyone else.
- **Recommendations, not rulings.** RFCs are accepted through o3de/rfcs and the owning SIGs. Governance questions go to the TSC.
- **Transparency.** Meeting notes, drafts and decision records are public in this repo.

## Repository layout

| Path | Contents |
|---|---|
| [governance/](governance) | WG charter; the closing report and ownership handoff when they exist |
| [rfcs/](rfcs/readme.md) | Canonical copies of RFC-A to RFC-D drafts, and their status in o3de/rfcs |
| [plan/](plan/readme.md) | Implementation plan: phases, step PRs, owners and acceptance criteria |
| [decisions/](decisions/readme.md) | Decision records, open questions, and governance questions for the TSC |
| [meetings/](meetings/readme.md) | Agendas, notes, media and resources |

## Licensing

This repository and all contributions to it are licensed under the [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/). By contributing to this repository, whether via commit, pull request, issue, comment, or in any other fashion, **you agree that your contributions fall under the same license.**
