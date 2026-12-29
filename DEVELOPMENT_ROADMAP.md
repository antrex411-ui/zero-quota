# Development roadmap

**Status:** Planning document — no dates or delivery commitments are approved.
**Owner:** Studio Director (placeholder)

This roadmap combines the existing stage overview with the v0.3 route to a first prototype. GitHub Issues track task status; this document tracks roadmap-stage and initiative progress. Do not infer schedules from sequence.

## Current project state

| Workstream | Status | Evidence / boundary |
| --- | --- | --- |
| Owner Decisions A1–G40 | Done | Owner confirmed the decision stage closed. Individual entries retain approved, delegated, proposed, and deferred distinctions. |
| Game Concept v0.3 | In progress | Draft, Ready for Owner Approval; not yet approved. |
| GDD, TDD, MVP Plan, Balance and QA Test Plan | In progress | Preliminary documents, not approved implementation specifications. |
| Numerical balance | Not started | Balance values are proposals only and have not been tested in a build. |
| Game development | Not started | No game code or Godot project exists. |
| Builds and real testing | Not started | No builds or actual test results; QA scenarios are marked not run. |

## Roadmap stages

| Stage | Objective | Exit criteria | Status |
| --- | --- | --- | --- |
| Repository foundation | Establish shared documentation and collaboration rules | Core documentation exists; owner and working practices are confirmed | In progress |
| Project definition | Confirm concept, intended player experience and initial scope | Owner approves the concept and documents remaining constraints | In progress |
| Design and feasibility | Review gameplay and technical proposals | Required design decisions are approved; technical unknowns investigated | In progress |
| Production planning | Break approved scope into owned, testable tasks | Tasks have owners, acceptance criteria, dependencies and review path | Blocked — owner approval of the prototype package |
| Implementation and validation | Build approved work and verify it against acceptance criteria | Reviewed implementation and QA evidence exist | Not started |
| Release preparation | Prepare release only after target and release requirements are decided | Release criteria and sign-offs are documented | Not started |

## v0.3 review package

The owner may review the [Game Concept](docs/concept/GAME_CONCEPT_v0.3.md), [MVP Plan](development/MVP_PLAN.md), [Balance proposal](docs/game-design/BALANCE.md), and [QA Test Plan](qa/QA_TEST_PLAN.md) together. The [GDD](docs/game-design/GAME_DESIGN_DOCUMENT.md) and [TDD](docs/technical-design/TECHNICAL_DESIGN_DOCUMENT.md) are preliminary. Reviewing or approving documents does not by itself authorize implementation.

In particular, the proposed cable rules, treatment of fixed starting objects, and cargo/resource return during demolition must be reviewed as proposals against the approved register. Numerical values remain unapproved.

## Sequence after owner authorization

| Stage | Responsible specialist | Exit evidence |
| --- | --- | --- |
| Preparation | Lead Developer | Verify a stable Godot 4.8 patch and export templates; empty launch scene checked on Windows and the Android test device. |
| Site | Lead Developer | Grid, placement preview, payment and cancellation pass applicable MVP checks. |
| Simulation | Lead Developer | Cable, extraction, conveyors, furnace and pause behavior pass applicable QA checks. |
| Goal | Lead Developer | Storage and generator repair behavior pass applicable QA checks. |
| Mobile acceptance | Art Director and QA Engineer | Route is usable on Samsung Galaxy S25 Ultra; record readability and gesture issues. |
| Demo decision | Project owner | Review owner testing, QA evidence and decide whether to change or expand the gameplay loop. |

These are ordered planning steps, not dated commitments. iOS testing remains deferred until the demo.

The imported roadmap refers to QA scenarios 11–16, while the current QA Test Plan lists only 01–10. Those references remain unresolved; see [OQ-011](OPEN_QUESTIONS.md#oq-011).

## Open gates and questions

- Before a build: Game Designer reviews the proposed route duration/cost; Lead Developer reviews the preliminary technical proposal and cargo handling; the owner approves player-affecting numbers and rules.
- On device: Art Director and Lead Developer propose scale, object dimensions, animation and panels; no fixed zoom levels are approved.
- Before demo: decide save/recovery behavior, iOS validation, neighboring sector scope and resource availability; Game Designer models crisis cases from the GDD.
- Before campaign expansion: World & Story and Game Designer detail diplomacy, spaceport role, contact conditions and endings without revising E21–E25.

See [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) for unresolved items and the [A1–G40 register](decisions/approved/OWNER_DECISIONS_A1-G40_v0.3.md) for their exact status distinctions.

## Roadmap entry template

For each initiative, record objective, scope, owner, status, dependencies, risks, deliverables, acceptance criteria, and linked issue/decision. Use `templates/` for task-level work. Keep unapproved ideas in `decisions/proposed/`.

## Status vocabulary

Use `Not started`, `In progress`, `Blocked`, or `Done` for roadmap stages and initiatives. A blocked item must identify the blocker and the decision or owner needed to unblock it. Task statuses remain in GitHub Issues.
