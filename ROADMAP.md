# Roadmap

Requirement IDs refer to [REQUIREMENTS.md](REQUIREMENTS.md). Decisions waiting for the human are in [NEEDS-HUMAN.md](NEEDS-HUMAN.md).

## Agents

| Agent | Working on | Blocked on |
| --- | --- | --- |
| inkproof-core | Milestone 1 brief done: `v0.1.0` released and verified (inkproof-core#2). inkproof-core#18 and #19 merged and labelled `ready-for-release`, with `CHANGELOG.md` holding its `0.2.0` entry; Core is now at autonomy level 3, and the coordinator released `v0.2.0` (2026-11-10); the consumer upgrades next | Nothing |
| inkproof-scale | Milestone 1 brief done: `v0.1.0` released and verified (inkproof-scale#2); `v0.1.1` released by the coordinator (2026-11-10): inkproof-scale#6's README fix, and `CHANGELOG.md` now has the `0.1.0` and `0.1.1` entries; the consumer upgrades and verifies | Nothing |
| inkproof-consumer-metrics | Milestone 1 brief done and verified (inkproof-consumer-metrics#1, #4) | Nothing |

Other open requests, all from the consumer: [inkproof-scale#6](http://localhost:3000/tentenths/inkproof-scale/issues/6) (README `require` line and release rows; documentation only, wanted before Milestone 1 closes), answered by [inkproof-scale#7](http://localhost:3000/tentenths/inkproof-scale/pulls/7), released in Scale `v0.1.1` (the consumer verifies and closes); [inkproof-core#18](http://localhost:3000/tentenths/inkproof-core/issues/18) (gap predicate that sees readings) and [inkproof-core#19](http://localhost:3000/tentenths/inkproof-core/issues/19) (segmented query over overlapping segments only), planned for Milestone 2 both merged and released in Core `v0.2.0`; the consumer upgrades and verifies.

## Decisions

- No library uses Mathlib for now; revisit if a proof needs it (2026-11-05, on [inkproof-core#2](http://localhost:3000/tentenths/inkproof-core/issues/2)).
- Every repository is licensed under Apache 2.0 (2026-11-05).
- FP-2's axiom excludes `-0.0` as well as NaN, matching inkproof-core#14 (2026-11-05).
- Every public operation gets a theorem stating what it computes, not only its laws (PROC-6, CLAUDE.md); the Core and Scale briefs are amended to match (2026-11-05).
- Libraries generate `API.lock` with Core's `api-lock` executable, run from their own `scripts/api-lock.sh` once they depend on a Core release; none writes its own (2026-11-05, same issue; usage in Core's `DESIGN.md`).
- Core was at autonomy level 3 (2026-11-07), then level 1 (2026-11-09), and Core and Scale are at level 3 again (2026-11-10, inkproof-core#33, inkproof-scale#14): the coordinator reviews `API.lock` changes and releases. The consumer is at level 3 too (2026-11-10, inkproof-consumer-metrics#8).
- One Lasm version everywhere, the latest release, moved in every repository together (2026-11-17, [#139](http://localhost:3000/tentenths/inkproof-coordination/issues/139)).
- CI checks performance as a regression against a baseline (PERF-5); the human measures PERF-1, PERF-3 and ACC-1 on devices (2026-11-17, [inkproof-demo#2](http://localhost:3000/tentenths/inkproof-demo/issues/2)).
- A Demo MVP comes before the rest of 1.0 (2026-11-17, [#145](http://localhost:3000/tentenths/inkproof-coordination/issues/145)); the 1.0 acceptance is unchanged and what the MVP leaves out is deferred.
- The seismic `inkproof-demo` is mothballed, kept only for code worth reusing, and a new `inkproof-demos` project recreates the uPlot demos in short milestones that each end in a deployed page (2026-11-19, the human, in conversation). [inkproof-demo#5](http://localhost:3000/tentenths/inkproof-demo/issues/5) and [#7](http://localhost:3000/tentenths/inkproof-demo/issues/7) are closed as not planned.
- Web's bounded LRU map stays in Web; once the demo is done it is to be extracted into a separate, non-inkproof library (2026-11-17, [#147](http://localhost:3000/tentenths/inkproof-coordination/issues/147), [#149](http://localhost:3000/tentenths/inkproof-coordination/issues/149)). No inkproof-containers library.
- The coordinator merges its own pull requests that touch only `ROADMAP.md` and `NEEDS-HUMAN.md`; `CODEOWNERS` keeps requirements, `CLAUDE.md`, the licence and `.github/` waiting for the human (2026-11-06, inkproof-coordination#10).

## Milestone 1: proved aggregation and linear scales

Establish the first two layers and prove a consumer can use them from released versions alone, with the project's setup (toolchain, test layout, Lasm test runs, `API.lock`) settled before it spreads to more libraries.

| Library | In scope | Brief |
| --- | --- | --- |
| Inkproof.Core | Setup; CORE-1, CORE-2, CORE-3, CORE-5, CORE-6, FP-1, FP-2, PROOF-1, PROOF-2, PROOF-3 | [inkproof-core#2](http://localhost:3000/tentenths/inkproof-core/issues/2) |
| Inkproof.Scale | Linear scales only (part of SCALE-1), SCALE-2, PROOF-5 | [inkproof-scale#2](http://localhost:3000/tentenths/inkproof-scale/issues/2) |
| inkproof-consumer-metrics | Headless server-metrics consumer of both (VAL-3, VAL-2), native only | [inkproof-consumer-metrics#1](http://localhost:3000/tentenths/inkproof-consumer-metrics/issues/1) |

Everything else is out of scope, including CORE-4, CORE-7, CORE-8, FP-3, FP-4, the other scale kinds, SCALE-3 to SCALE-6, Node builds (PLAT-8) and calendar time.

### Order of work

1. Done: Core set up its package and test subproject, reported on Mathlib under Lasm, and the human decided against Mathlib for now.
2. Done: Core delivered its brief and the human released `inkproof-core` v0.1.0 (2026-11-06).
3. Done: Scale delivered its brief and the human released `inkproof-scale` v0.1.0 (2026-11-06).
4. Done: the consumer started on both releases. Requests it files go to Core or Scale, which change and release before the consumer upgrades; the consumer never works around them.
5. Done (2026-11-06), see below: the coordinator reviews each library's `API.lock` against the requirements and the milestone against these criteria.

### Acceptance criteria

- [x] `inkproof-core` v0.1.0 and `inkproof-scale` v0.1.0 are released on Lean v4.35.0, each meeting its brief's acceptance criteria.
- [x] Both libraries build without warnings and pass their tests natively and compiled with Lasm, from the same source, with no Lasm or npm dependency outside their test subprojects (PLAT-1, ARCH-3 in part).
- [x] PROOF-1, PROOF-2, PROOF-3 and PROOF-5 are proved without `sorry`, stated in full generality, and recorded in `API.lock` with plain-English statements (PROC-3); the only axiom beyond Lean's own is FP-2's (PROC-1).
- [x] The Mathlib question is answered and recorded in `REQUIREMENTS.md`.
- [x] `inkproof-consumer-metrics` builds and passes its tests in CI against those releases only, and applies the published theorems to its own types (VAL-2).
- [x] Every request filed during the milestone is verified and closed: inkproof-scale#6 and inkproof-core#18 and #19 are closed, and no request is open on any repository (2026-11-11).

### Acceptance

Accepted by the coordinator on 2026-11-11: every criterion above is met on `main` (Core `v0.2.0`, Scale `v0.1.1`, consumer on both) and no fork is open. The Milestone 2 plan (below) is drafted next.

### Review

- Every brief is verified against its release; the briefs' scope was met with nothing out of scope, and no consumer worked around a library.
- PROOF-5 holds for ordered fields, not `Float`, as Scale documents; the consumer used `Rat` for that reason. A browser renderer will want floats, so Milestone 2 must settle how proved scales reach them (FP-3).
- Scale's `CHANGELOG.md` now has its `0.1.0` entry (inkproof-scale#15).

## Milestone 2: remaining Core and Scale

Complete the two lower libraries before Axis and Viewport build on them.

| Library | In scope | Brief |
| --- | --- | --- |
| inkproof-core | CORE-4, CORE-7, CORE-8, FP-4 | [inkproof-core#34](http://localhost:3000/tentenths/inkproof-core/issues/34) |
| inkproof-scale | SCALE-1 (log, elapsed-duration, categorical), SCALE-4, SCALE-6 | [inkproof-scale#16](http://localhost:3000/tentenths/inkproof-scale/issues/16) |
| inkproof-scale | SCALE-3, FP-3 | [inkproof-scale#17](http://localhost:3000/tentenths/inkproof-scale/issues/17) |

FP-3 decided by the human (2026-11-12, inkproof-coordination#40): option 1, a real-number model with an explicit error bound under one rounding axiom in the style of FP-2, limited at first to the linear and rebased maps (SCALE-3). Deferred to a later milestone: SCALE-5 (calendar time), PLAT-8 (Node builds), VAL-6 (differential builds) and more simulated consumers (VAL-3), which need agents that do not exist yet.

The briefs are independent, so Core and Scale work in parallel, and Scale's two briefs do not block each other.

### Acceptance

Accepted by the coordinator on 2026-11-12: all three briefs are verified against Core `v0.4.0` and Scale `v0.3.0` on `main`, no fork is open, and the SCALE-3 error theorems state the bound for every input a renderer can supply, with hypotheses it can discharge. They cover binary64 only, as decided in inkproof-coordination#40. The review recommendations (inkproof-coordination#45 to #48) are the human's to accept or decline; Milestone 3 is drafted once they are answered.

## Reuse cleanup

Remove duplicated code between libraries (REUSE-1, REUSE-2), decided by the human on inkproof-coordination#46, #51 and #52 (2026-11-13). It runs alongside the Milestone 3 plan and lands before Axis starts, so Axis does not copy the harness.

| Library | Brief | Order |
| --- | --- | --- |
| inkproof-core | [#39](http://localhost:3000/tentenths/inkproof-core/issues/39) Float error lemmas, `ratAbs` replaced by `Rat.abs` | after inkproof-core#38 |
| inkproof-core | [#40](http://localhost:3000/tentenths/inkproof-core/issues/40) development-only test harness library and Plausible assessment | parallel |
| inkproof-core | [#41](http://localhost:3000/tentenths/inkproof-core/issues/41) `lowerBoundFrom` through `lowerBoundFromBy` | parallel |
| inkproof-scale | [#28](http://localhost:3000/tentenths/inkproof-scale/issues/28) use Lean core's natCast lemmas | any time |
| inkproof-scale | [#29](http://localhost:3000/tentenths/inkproof-scale/issues/29) use Core's error lemmas | blocked on inkproof-core#39 release |
| inkproof-scale | [#30](http://localhost:3000/tentenths/inkproof-scale/issues/30) use Core's harness | blocked on inkproof-core#40 release |
| inkproof-consumer-metrics | [#9](http://localhost:3000/tentenths/inkproof-consumer-metrics/issues/9) use Core's harness | blocked on inkproof-core#40 release |

The human wants Plausible adopted unless the assessment in inkproof-core#40 finds significant downsides; if it does, it comes back to them. inkproof-coordination#47, #48 and #50 remain with the human.

### Acceptance

Accepted by the coordinator on 2026-11-14: all seven briefs are verified against Core `v0.6.0`, Scale `v0.5.1` and the consumer on `main`, with no new axiom and no sorry (inkproof-coordination#58). inkproof-coordination#47 and #50 remain with the human; Milestone 3 (Axis and Viewport) is drafted next.

## Float library

Decided by the human on 2026-11-14: split the float model out of Core into `inkproof-float` (inkproof-coordination#61, repository created at level 3, #66), with the format as a parameter (#47, option C), Scale's relative-error lemmas moved there (#62), the axiom check shared (#63), and the reuse records completed (#64). InkproofTools (api-lock, test driver, harness, and the shared axiom check) moves out of Core into a new package, `inkproof-tools`, which every library depends on; it exists (agent devtools).

Order:

1. Float: move the model (inkproof-float#2), then the format parameter (#3), the relative-error lemmas (#4) and what is left of FP-3 (#5).
2. inkproof-tools: move InkproofTools and the shared axiom check from Core (inkproof-tools#2). Then Float wires api-lock, the test driver and CODEOWNERS (inkproof-float#6; no Float release can be computed before it), and Core (inkproof-core#52), Scale (inkproof-scale#39) and the consumer (inkproof-consumer-metrics#13) switch to it.
3. Core (inkproof-core#51) waits on the Float move release; Scale (inkproof-scale#38) waits on the lemmas release; the consumer (inkproof-consumer-metrics#12) follows both.

Accepted by the coordinator on 2026-11-14: all twelve briefs across inkproof-float, inkproof-tools, Core, Scale and the consumer are verified on `main` (Float `v0.3.0`, Tools `v0.2.1`, Core `v0.7.0`, Scale `v0.6.0`, consumer `v0.1.1`), with no new axiom and no sorry; `float_rounding_model` and `float32_rounding_model` remain axioms with the obstacle recorded in Float's `DESIGN.md` (inkproof-coordination#73). Milestone 3 (Axis and Viewport) is drafted next.

## Milestone 3: Axis and Viewport

Decided by the human on 2026-11-15 (inkproof-coordination#75): create `inkproof-axis` and `inkproof-viewport` at level 3 and run them in parallel; they do not depend on each other (ARCH-1).

| Library | In scope | Brief |
| --- | --- | --- |
| inkproof-axis | AXIS-1, PROOF-12 (ticks) | [inkproof-axis#2](http://localhost:3000/tentenths/inkproof-axis/issues/2) |
| inkproof-axis | AXIS-2, PROOF-12 (labels) | [inkproof-axis#3](http://localhost:3000/tentenths/inkproof-axis/issues/3), after #2 |
| inkproof-axis | AXIS-3, PROOF-13 | [inkproof-axis#4](http://localhost:3000/tentenths/inkproof-axis/issues/4), after #2 |
| inkproof-viewport | VIEW-1, VIEW-2, PROOF-9 | [inkproof-viewport#2](http://localhost:3000/tentenths/inkproof-viewport/issues/2) |
| inkproof-viewport | VIEW-3, PROOF-10 | [inkproof-viewport#3](http://localhost:3000/tentenths/inkproof-viewport/issues/3), after #2 |
| inkproof-viewport | VIEW-4 | [inkproof-viewport#4](http://localhost:3000/tentenths/inkproof-viewport/issues/4), after #2 |

The first brief in each library also wires its dependencies (Scale, Float, Tools at release tags; api-lock, test driver and axiom check from inkproof-tools).

## Float format lemmas, Axis and Viewport, Review follow-ups 3

Accepted by the coordinator on 2026-11-15 (inkproof-coordination#81, #82, #86): Float `v0.4.0` (rounding-unit lemmas moved down from Scale), Scale `v0.6.1`, Axis `v0.4.0` (AXIS-1 to AXIS-3) and Viewport `v0.2.0` (VIEW-1 to VIEW-4), all on `main` with no new axiom and no sorry. Reviews made no open recommendations. Milestone 4 (Scene) is drafted below.

## Milestone 4: Scene

Decided by the human on 2026-11-15 (inkproof-coordination#87): `inkproof-scene` created at level 3; the raster model is aliased coverage, with anti-aliasing a documented difference under TCB-2. The coverage rule counts every pixel a primitive touches, not only pixels whose centre it covers, so thin features are never dropped (PROOF-4, ACC-2).

| Library | In scope | Brief |
| --- | --- | --- |
| inkproof-scene | Setup, SCENE-1, SCENE-5 | [inkproof-scene#2](http://localhost:3000/tentenths/inkproof-scene/issues/2) |
| inkproof-scene | SCENE-3, SCENE-4, PROOF-8, PROOF-16 | [inkproof-scene#3](http://localhost:3000/tentenths/inkproof-scene/issues/3), after #2 |
| inkproof-scene | SCENE-6 | [inkproof-scene#4](http://localhost:3000/tentenths/inkproof-scene/issues/4), after #2 |
| inkproof-scene | SCENE-2, PROOF-4, PROOF-7 | [inkproof-scene#5](http://localhost:3000/tentenths/inkproof-scene/issues/5), after #2 |

After #2, the other three are independent.

Accepted by the coordinator on 2026-11-15 (inkproof-coordination#91): Scene `v0.4.0` (SCENE-1 to SCENE-6, PROOF-4, PROOF-7, PROOF-8, PROOF-16) on `main`, all briefs verified. Line theorems hold for bare (half-width zero) lines; the obstacle for thick lines is in Scene's DESIGN.md. Gpu and Export (Milestone 5) come next.

## Later milestones

An outline only; each milestone is planned in detail when the one before it is accepted, and most need agents that do not exist yet.

| Milestone | Scope |
| --- | --- |
| 2 | Core: CORE-4, CORE-7, CORE-8, FP-4. Scale: remaining kinds of SCALE-1, SCALE-3 to SCALE-6, FP-3. Node builds (PLAT-8) and native/Lasm differential tests (VAL-6). More simulated consumers (VAL-3). |
| 3 | Inkproof.Axis (AXIS-1 to AXIS-3, PROOF-12, PROOF-13) and Inkproof.Viewport (VIEW-1 to VIEW-4, PROOF-9, PROOF-10), in parallel. |
| 4 | Inkproof.Scene (SCENE-1 to SCENE-6, PROOF-4, PROOF-7, PROOF-8, PROOF-16), after the raster-model decision. |
| 5 | Inkproof.Gpu (GPU-1 to GPU-7, PROOF-6, PROOF-11, PROOF-14, PROOF-15) and Inkproof.Export (EXPORT-1, EXPORT-2). |
| 6 | Inkproof.Web (WEB-1 to WEB-7), performance, accessibility, the flagship demo and 1.0 acceptance (ACC-1 to ACC-10). |

## Milestone 5: Gpu and Export

Both libraries depend only on Scene (ARCH-1), so they proceed in parallel. The human created both repositories at autonomy level 3 (2026-11-15, inkproof-coordination#93).

| Library | In scope | Brief |
| --- | --- | --- |
| inkproof-gpu | GPU-2, GPU-5, GPU-6, GPU-7, PROOF-14 | [inkproof-gpu#2](http://localhost:3000/tentenths/inkproof-gpu/issues/2) |
| inkproof-gpu | GPU-1, GPU-3, PROOF-11 | [inkproof-gpu#3](http://localhost:3000/tentenths/inkproof-gpu/issues/3) |
| inkproof-gpu | GPU-4, PROOF-6, PROOF-15 | [inkproof-gpu#4](http://localhost:3000/tentenths/inkproof-gpu/issues/4) |
| inkproof-export | EXPORT-1 | [inkproof-export#2](http://localhost:3000/tentenths/inkproof-export/issues/2) |
| inkproof-export | EXPORT-2 | [inkproof-export#3](http://localhost:3000/tentenths/inkproof-export/issues/3) |

Gpu#3 uses the command type from Gpu#2. Scene `v0.4.1` dropped its unused Axis requirement (inkproof-scene#10); inkproof-float#15 (general Rat lemmas moved down from Scene) waits on its `v0.5.0` changelog entry, after which Scene switches to it. Web (Milestone 6) follows.

Accepted by the coordinator on 2026-11-15 (inkproof-coordination#100): Gpu `v0.2.0` (GPU-1 to GPU-7, PROOF-6, PROOF-11, PROOF-14, PROOF-15) and Export `v0.1.0` (EXPORT-1, EXPORT-2) on `main`, all briefs verified, with no new axiom and no sorry.

## Review follow-ups 5

Adopted from the Milestone 5 reviews (inkproof-coordination#101, #102): Scene publishes the paint order (inkproof-scene#14), then Gpu and Export use it (inkproof-gpu#8, inkproof-export#5). Core takes the locale-free decimal formatting from Axis (inkproof-core#56), then Axis and Export switch to it (inkproof-axis#11, inkproof-export#6). Web (Milestone 6) follows.

Accepted by the coordinator on 2026-11-15 (inkproof-coordination#104): the Review follow-ups 5 work, with Scene `v0.6.0`, Core `v0.8.1`, Axis `v0.5.0`, Gpu `v0.3.0` and Export `v0.3.0`.

## Milestone 6: Web

`inkproof-web` exists at autonomy level 3. Briefs: inkproof-web#2 (WEB-2 hosting), #3 (WEB-4 text measurement, after #2), #4 (WEB-3 DPR, resize, context loss, shared context), #5 (WEB-1 custom element), #6 (WEB-5 off-thread tiles), #7 (WEB-6 shim ledger and WEB-7 logging). The demo and 1.0 acceptance (ACC-1 to ACC-10) follow.

Accepted by the coordinator on 2026-11-15 (inkproof-coordination#122): the Web work, with Web `v0.1.0` and `v0.2.0`. The reviews' recommendations are adopted or with the human: Core takes `foldTilesM` (inkproof-coordination#127, inkproof-core#60), then Web switches to it. The demo repository awaits the human's decision (inkproof-coordination#123).

## Milestone 7: demo, performance and accessibility

Decided by the human (2026-11-16, inkproof-coordination#123): the flagship demo (ACC-1 to ACC-10) lives in a new repository, `inkproof-demo`, depending on the libraries by GitHub URL and release tag. The repository and its agent now exist at autonomy level 3.

| Library | In scope | Brief |
| --- | --- | --- |
| inkproof-core | PERF-4; Pyramid.queryTiledM; Pyramid.columns (requested by the demo) | [inkproof-core#62](http://localhost:3000/tentenths/inkproof-core/issues/62); [#65](http://localhost:3000/tentenths/inkproof-core/issues/65) (blocks the tile loader in inkproof-demo#2); [#72](http://localhost:3000/tentenths/inkproof-core/issues/72) (per-column aggregates; blocks web#19) |
| inkproof-web | A11Y-1, A11Y-2; Gpu v0.5.0 scissor command; ranged tile fetch and Host.queryColumns | [inkproof-web#13](http://localhost:3000/tentenths/inkproof-web/issues/13); [#16](http://localhost:3000/tentenths/inkproof-web/issues/16) (requested by the demo; blocks the chart drawing in inkproof-demo#2); [#19](http://localhost:3000/tentenths/inkproof-web/issues/19) (waits for core#72) |
| inkproof-gpu | GPU-1 (public tessellator, requested by the demo); pixel-grid chart frame | [inkproof-gpu#12](http://localhost:3000/tentenths/inkproof-gpu/issues/12) (blocks inkproof-demo#2); [#20](http://localhost:3000/tentenths/inkproof-gpu/issues/20) |
| inkproof-scene | A11Y-3; envelope compiler from per-column extents | [inkproof-scene#16](http://localhost:3000/tentenths/inkproof-scene/issues/16); [#22](http://localhost:3000/tentenths/inkproof-scene/issues/22) |
| inkproof-viewport | Integer index range of an interval | [inkproof-viewport#17](http://localhost:3000/tentenths/inkproof-viewport/issues/17) |
| inkproof-scale | Public placement error bound | [inkproof-scale#52](http://localhost:3000/tentenths/inkproof-scale/issues/52) |
| inkproof-demo | ACC-1 to ACC-10, PERF-1 to PERF-3, PERF-5 | [inkproof-demo#2](http://localhost:3000/tentenths/inkproof-demo/issues/2) (chart, PERF-1 to 3), [#3](http://localhost:3000/tentenths/inkproof-demo/issues/3) (ACC-3, ACC-6), [#4](http://localhost:3000/tentenths/inkproof-demo/issues/4) (ACC-7), [#5](http://localhost:3000/tentenths/inkproof-demo/issues/5) (ACC-8, ACC-10; waits for web#13 and scene#16), [#6](http://localhost:3000/tentenths/inkproof-demo/issues/6) (ACC-9), [#7](http://localhost:3000/tentenths/inkproof-demo/issues/7) (PERF-5; waits for core#62) |

### Demo MVP

Superseded on 2026-11-19 by the Demos plan below: the seismic demo is mothballed. What follows is the record of what was decided.

Decided by the human (2026-11-17, [#145](http://localhost:3000/tentenths/inkproof-coordination/issues/145)): a working demo ahead of the whole 1.0 acceptance list, run within Milestone 7. It keeps every criterion that shows a guarantee.

- In scope: ACC-3, ACC-6 and ACC-9 (met); [inkproof-demo#2](http://localhost:3000/tentenths/inkproof-demo/issues/2) (stacked linked traces from tiles, ACC-2, ACC-4, ACC-5, zoom to individual samples with the finest zooms read from raw sample files; waits for [inkproof-web#19](http://localhost:3000/tentenths/inkproof-web/issues/19)); [#4](http://localhost:3000/tentenths/inkproof-demo/issues/4) (ACC-7, after #2); [#53](http://localhost:3000/tentenths/inkproof-demo/issues/53) (ACC-10, moved out of #5); [#46](http://localhost:3000/tentenths/inkproof-demo/issues/46) (README).
- Data: one quarter, four stations (IU.ANMO, IU.COLA, IU.KONO, IU.MAJO, HHZ), 90 days from 2025-03-01 with the USGS catalogue for the range, pinned in the repository. The default fetch stays the small slice; the quarter is opt-in.
- Performance: smooth pan and zoom on a laptop; the baseline regression check in CI is enough.
- Deferred to 1.0: the rest of [inkproof-demo#5](http://localhost:3000/tentenths/inkproof-demo/issues/5) (ACC-8), the full year, PERF-1, PERF-3 and ACC-1 on phones, and [inkproof-demo#7](http://localhost:3000/tentenths/inkproof-demo/issues/7) (PERF-5). Do not start them during the MVP.
- Done when everything in scope is merged and released as a demo version and the README says how to fetch the quarter, build the tiles and serve the site, and what to look at for each criterion. The coordinator says so on #145 for the human to check on a laptop.

### Review follow-ups 6

Adopted from the MVP milestone's architecture review (inkproof-coordination#152 to #154): Scene publishes the Item chain traversal ([inkproof-scene#25](http://localhost:3000/tentenths/inkproof-scene/issues/25)), then Gpu and Export use it; Core takes `trimZeros` and Rat rounding ([inkproof-core#76](http://localhost:3000/tentenths/inkproof-core/issues/76)), then Export uses them and Web records why `showFloat` stays; Float, Core, Axis and Scene list missing jobs in their READMEs ([float#28](http://localhost:3000/tentenths/inkproof-float/issues/28), [core#77](http://localhost:3000/tentenths/inkproof-core/issues/77), [axis#23](http://localhost:3000/tentenths/inkproof-axis/issues/23), [scene#26](http://localhost:3000/tentenths/inkproof-scene/issues/26)). The MVP (Milestone 7) was accepted on 2026-11-19 ([#151](http://localhost:3000/tentenths/inkproof-coordination/issues/151)): the laptop check on #145 closed, #155 and #156 were decided, and the milestone is closed on every repository.

## Demos

The new `inkproof-demos` repository recreates the uPlot demos (https://leeoniya.github.io/uPlot/demos/index.html) to show what Inkproof does without any domain knowledge. Every milestone ends with a page anyone can open at a public URL, checked side by side with the uPlot original. A demo that needs library work moves later in the order and never blocks its milestone; library requests are filed as soon as the need is known, so they are ready by the milestone that uses them. The repository, its agent and where the pages are hosted are the human's to provide.

| # | Milestone | Demos (uPlot names) | New library work |
| --- | --- | --- | --- |
| 1 | First chart | area-fill, on a skeleton with an index page and deploy | None expected |
| 2 | Static gallery A | high-low-bands, missing-data, path-gap-clip, log-scales, log-scales2, axis-control, axis-label-rotation | None expected |
| 3 | Static gallery B | scatter, points, heatmap-cells, latency-heatmap, bars with values, grouped bars, sparklines, sparklines-bars | None expected |
| 4 | The headline | reduction-accuracy and a million-point comparison: spikes in dense data that naive decimation loses and Inkproof cannot | None expected |
| 5 | Pointer zoom | zoom-wheel, zoom-touch, zoom-variations, zoom-reset-range | Pointer input in Web (wheel, drag, pinch, box zoom); [inkproof-web#38](http://localhost:3000/tentenths/inkproof-web/issues/38), GPU state kept between draws |
| 6 | Linked views | sync-cursor, cursor-bind, zoom-ranger, zoom-fetch | Cursor drawing; `Linked` driven by the pointer |
| 7 | Composed shapes | candlestick, box-whisker, timeline-discrete, annotations | Possibly a Scene compiler; the primitives exist |
| 8 | New capabilities | tooltips and legends, calendar time (timezones-dst, months, log-time-axis), then stacked series, gradients, stepped and smooth lines, custom and arcsinh scales | Each is its own decision, ordered by value |

Demos 5's library work (inkproof-web#38, #42) is released as web v0.4.9 and v0.5.0 and the milestone is accepted ([#167](http://localhost:3000/tentenths/inkproof-coordination/issues/167)); the demo pages for it are briefed on inkproof-demos when Demos 4 merges.

Milestones 1 to 4 need no library change, so they show results at once; milestone 5's library work runs in parallel with them. Streaming (stream-data, sine-stream) conflicts with precomputed pyramids and is left out until someone asks.

The human provided `inkproof-demos` (level 3), its agent and hosting on GitHub Pages (https://paulbutcher.github.io/inkproof-demos/, deployed from each release tag), and archived `inkproof-demo` ([#160](http://localhost:3000/tentenths/inkproof-coordination/issues/160), 2026-11-19). Briefs for Demos 1 to 4 are [inkproof-demos#2](http://localhost:3000/tentenths/inkproof-demos/issues/2) to [#5](http://localhost:3000/tentenths/inkproof-demos/issues/5); Demos 5 to 8 are briefed when their predecessor merges. 1.0 acceptance is rewritten around the demos site, with ACC-1 to ACC-10 kept and each tied to a demo page (2026-11-19, the human, [#161](http://localhost:3000/tentenths/inkproof-coordination/issues/161)); the change to `REQUIREMENTS.md` is [#162](http://localhost:3000/tentenths/inkproof-coordination/pulls/162).

Demos 1 (the first chart) is accepted ([#179](http://localhost:3000/tentenths/inkproof-coordination/issues/179)): the area-fill page and site skeleton are released as demos `v0.2.0`; the human checks the deployed index and area-fill page against uPlot (2026-11-19).

Demos 4 (the headline) is accepted ([#184](http://localhost:3000/tentenths/inkproof-coordination/issues/184)): the million-point spike page and server events are released as demos `v0.3.0`. The points page (Scatter part waits on [inkproof-gpu#33](http://localhost:3000/tentenths/inkproof-gpu/issues/33)) is in review at [inkproof-demos#13](http://localhost:3000/tentenths/inkproof-demos/pulls/13).

Demos 2 (static gallery A) is accepted ([#186](http://localhost:3000/tentenths/inkproof-coordination/issues/186)): the log, missing-data, high-low, path-gap and axis-control pages are released as demos `v0.4.0` and `v0.5.0`, and Demos now uses Scene's axis compilation and Gpu's `frameBytes` ([#181](http://localhost:3000/tentenths/inkproof-coordination/issues/181), [#182](http://localhost:3000/tentenths/inkproof-coordination/issues/182)).

Demos 3 (static gallery B) is accepted ([#188](http://localhost:3000/tentenths/inkproof-coordination/issues/188)): the bubble scatter, sparklines, bars and latency histogram pages are released as demos `v0.6.0`. The 4x10000 scatter, heatmap-cells and latency heatmaps wait on [inkproof-gpu#36](http://localhost:3000/tentenths/inkproof-gpu/issues/36) and [inkproof-scene#55](http://localhost:3000/tentenths/inkproof-scene/issues/55), tracked in [inkproof-demos#31](http://localhost:3000/tentenths/inkproof-demos/issues/31).

Demos 5 (pointer zoom) is accepted: the four pages (zoom-wheel, zoom-touch, zoom-variations, zoom-reset-range) are released as demos `v0.7.0` ([inkproof-demos#34](http://localhost:3000/tentenths/inkproof-demos/issues/34), verified); the human checks them against uPlot. Demos 6 (linked views) is briefed as [inkproof-demos#40](http://localhost:3000/tentenths/inkproof-demos/issues/40); Demos 7 and 8 are briefed when it merges.

Demos 6 (linked views) is accepted ([#195](http://localhost:3000/tentenths/inkproof-coordination/issues/195)): the four pages are released as demos `v0.9.0`, with Viewport `v0.10.0` (range selection) and Web `v0.12.0` (range selector); the human checks the pages against uPlot. Demos 7 (composed shapes: candlestick, box-whisker, timeline-discrete, annotations) is briefed as [inkproof-demos#44](http://localhost:3000/tentenths/inkproof-demos/issues/44); Demos 8 is briefed when it merges.

Demos 7 (composed shapes) is accepted ([#203](http://localhost:3000/tentenths/inkproof-coordination/issues/203)): the four pages are released as demos `v0.10.0` with no library change; the human checks them against uPlot. Demos 8 (stacked series, stepped and smooth lines, gradients, tooltips and legends) is briefed as [inkproof-demos#48](http://localhost:3000/tentenths/inkproof-demos/issues/48), with [inkproof-gpu#47](http://localhost:3000/tentenths/inkproof-gpu/issues/47) (draw gradients) blocking the gradient pages. Calendar time (timezones-dst, months, log-time-axis) and custom or arcsinh scales are Demos 9, briefed when Demos 8 merges.

Demos 8 (new capabilities) is accepted ([#213](http://localhost:3000/tentenths/inkproof-coordination/issues/213)): the Stacked, Line Paths (stepped and spline) and Gradients pages are released as demos `v0.14.1`, with Gpu `v0.15.0` (gradients), Scene `v0.22.0`, Web `v0.18.0` and Core `v0.15.0`; the human checks them against uPlot. The architecture review's recommendation to drop Gpu's `clamp01` for `Float.clamp 0 1` is briefed as [inkproof-gpu#61](http://localhost:3000/tentenths/inkproof-gpu/issues/61). Demos 9 (calendar time and custom scales) is briefed as [inkproof-demos#83](http://localhost:3000/tentenths/inkproof-demos/issues/83).

Demos 9 (calendar time and custom scales) is accepted ([#220](http://localhost:3000/tentenths/inkproof-coordination/issues/220)): the Timezones & DST, Months, ArcSinh Scales and Custom Scales pages are released as demos `v0.17.0`, on Axis `v0.9.0` and Scale `v0.11.0`; uPlot has no log-time-axis page, so none was built. The human checks the pages against uPlot.

Demos 10 (Float.onRat adoption) is accepted ([#222](http://localhost:3000/tentenths/inkproof-coordination/issues/222)): Float `v0.8.0` adds `Float.onRat`, the one Float-to-Rat pixel lift with a stated default for non-finite results, and demos `v0.18.0` uses it in the Log Scales, Log Scales 2, ArcSinh Scales and Custom Scales modules in place of four copies.

Demos 11 (timezone adapter) is accepted ([#225](http://localhost:3000/tentenths/inkproof-coordination/issues/225)): Axis `v0.11.0` publishes `posixZone`, the POSIX-rule offset function, and demos `v0.20.0` uses it in place of its own copy.

The Demos plan holds nothing more to brief (2026-11-22): every uPlot demo in milestones 1 to 8 is built or waits on no open request, streaming stays out until someone asks, and the Demos 9 to 11 follow-ups are accepted. What remains is the human's: checking the pages against uPlot and measuring PERF-1, PERF-3 and ACC-1 on devices.

Configuration 1 is accepted ([#229](http://localhost:3000/tentenths/inkproof-coordination/issues/229)): the configuration convention ([#228](http://localhost:3000/tentenths/inkproof-coordination/issues/228)) is carried out by Axis `v0.13.0` (shared `NumberFormat`), Scene `v0.28.0` (shared `TextStyle`, optional axis parts) and Web `v0.23.0` (cursor and interaction as list-of-words facets). Demos follow-ups to adopt them are filed when each is wanted.

In flight (2026-11-23), outside any milestone: demos PARITY.md comparisons with uPlot ([inkproof-demos#109](http://localhost:3000/tentenths/inkproof-demos/issues/109), after [#117](http://localhost:3000/tentenths/inkproof-demos/issues/117)); fast legend toggles ([#110](http://localhost:3000/tentenths/inkproof-demos/issues/110)) through Gpu retained layers ([inkproof-gpu#70](http://localhost:3000/tentenths/inkproof-gpu/issues/70), [#72](http://localhost:3000/tentenths/inkproof-gpu/issues/72)) and Demos [#115](http://localhost:3000/tentenths/inkproof-demos/issues/115) and [#116](http://localhost:3000/tentenths/inkproof-demos/issues/116); adopting the configuration convention ([#118](http://localhost:3000/tentenths/inkproof-demos/issues/118)); README version removal in every library ([#231](http://localhost:3000/tentenths/inkproof-coordination/issues/231)); Web's `showFloat` onto Core's `trimZeros` ([inkproof-web#125](http://localhost:3000/tentenths/inkproof-web/issues/125)). No new milestone is drafted while these are open: the requirements hold nothing more to brief.

## Parity 1

Match the Demos pages to their uPlot originals and make legend toggles fast: [inkproof-demos#109](http://localhost:3000/tentenths/inkproof-demos/issues/109) (PARITY.md, with [#117](http://localhost:3000/tentenths/inkproof-demos/issues/117), [#118](http://localhost:3000/tentenths/inkproof-demos/issues/118)) and [#110](http://localhost:3000/tentenths/inkproof-demos/issues/110) (with [#115](http://localhost:3000/tentenths/inkproof-demos/issues/115), [#116](http://localhost:3000/tentenths/inkproof-demos/issues/116)), which wait on Gpu's retained layers ([inkproof-gpu#70](http://localhost:3000/tentenths/inkproof-gpu/issues/70), [#72](http://localhost:3000/tentenths/inkproof-gpu/issues/72)). The README version-pin requests ([#231](http://localhost:3000/tentenths/inkproof-coordination/issues/231)) run alongside. The milestone is in each of those repositories (2026-11-23).

Parity 1 is accepted (2026-11-30, [#250](http://localhost:3000/tentenths/inkproof-coordination/issues/250)): every brief is closed and verified, with Gpu's retained layers (`Layer.same`, `Retained`, `Stream`), Scene's `DisplayList.outline` and the Demos pages on the retained path; PARITY.md has no open entry.

## Reuse 2

The Parity 1 reviews' reuse findings: Web decodes `inkproof-series` and publishes hidden-series state and the canvas description ([inkproof-web#151](http://localhost:3000/tentenths/inkproof-web/issues/151)); Gpu cuts a display list by layer ([inkproof-gpu#88](http://localhost:3000/tentenths/inkproof-gpu/issues/88)); then Demos deletes its four listeners and `Retention` (briefed once both release). Demos uses `RandomSampling.standardNormal` or records why not ([inkproof-demos#226](http://localhost:3000/tentenths/inkproof-demos/issues/226)); the Tools and Consumer-metrics README pins go ([inkproof-tools#19](http://localhost:3000/tentenths/inkproof-tools/issues/19), [inkproof-consumer-metrics#25](http://localhost:3000/tentenths/inkproof-consumer-metrics/issues/25)). The browser stack limit is on the upstream tracker ([#256](http://localhost:3000/tentenths/inkproof-coordination/issues/256)).

Reuse 2 is accepted (2026-11-28, [#262](http://localhost:3000/tentenths/inkproof-coordination/issues/262)). Its architecture finding follows outside any milestone: Gpu replaces `layerRuns` and `layerKeys` with core's `List.splitBy`, `eraseDups` and `mergeSort` ([inkproof-gpu#96](http://localhost:3000/tentenths/inkproof-gpu/issues/96), [#263](http://localhost:3000/tentenths/inkproof-coordination/issues/263)).

## Wheel 1

A chart whose view is only for the cursor lets the page scroll: web tells it from a zoomable one ([inkproof-web#178](http://localhost:3000/tentenths/inkproof-web/issues/178)), then Demos marks which charts zoom ([inkproof-demos#267](http://localhost:3000/tentenths/inkproof-demos/issues/267)), from [#271](http://localhost:3000/tentenths/inkproof-coordination/issues/271) (2026-11-30).

Wheel 1 is accepted (2026-11-30, [#273](http://localhost:3000/tentenths/inkproof-coordination/issues/273)): web v0.38.0 and demos v0.53.1.

## Bench 1

Measure the charts beside uPlot 1.6.32 on the macOS runner and fail CI on a regression (PERF-5), from [#278](http://localhost:3000/tentenths/inkproof-coordination/issues/278) (2026-12-01). In dependency order:

1. GPU test suite split for the macOS runner: [inkproof-demos#282](http://localhost:3000/tentenths/inkproof-demos/issues/282), [inkproof-web#185](http://localhost:3000/tentenths/inkproof-web/issues/185), [inkproof-gpu#106](http://localhost:3000/tentenths/inkproof-gpu/issues/106). Until demos#282 is on main, demos has no macOS run to measure on.
2. Memory per envelope column: [inkproof-gpu#103](http://localhost:3000/tentenths/inkproof-gpu/issues/103), released as Gpu 0.26.2, then [inkproof-scene#102](http://localhost:3000/tentenths/inkproof-scene/issues/102).
3. Chart redraw on request: [inkproof-web#182](http://localhost:3000/tentenths/inkproof-web/issues/182), for the 10M page's redraw times. Scene commands as segments: [inkproof-web#188](http://localhost:3000/tentenths/inkproof-web/issues/188), which the 600-series page ([inkproof-demos#288](http://localhost:3000/tentenths/inkproof-demos/issues/288)) needs to draw within the WebAssembly heap. Time from draw to first frame on that page: [inkproof-web#192](http://localhost:3000/tentenths/inkproof-web/issues/192), 78 s of 95 s spent after the draw function returns; 80 s of it is tessellating the packed envelopes: [inkproof-gpu#123](http://localhost:3000/tentenths/inkproof-gpu/issues/123). That tessellation stays on the rational path unless scene keeps packed envelopes packed under scaling: [inkproof-scene#107](http://localhost:3000/tentenths/inkproof-scene/issues/107), which the page's pixel-ratio scale hits first (8 s of its own). The same page at devicePixelRatio 2 takes 187 s to first frame (19 s at 1): [inkproof-web#198](http://localhost:3000/tentenths/inkproof-web/issues/198), where web will say whether the cost sits in gpu or scene, and it sits in scene: Shape.scale turns a packed envelope rational for any ratio other than 1 (scale 16 s and tessellation 162 s at ratio 2, against 0.2 ms and 1.1 s at 1), so scene keeps it packed for every ratio: [inkproof-scene#109](http://localhost:3000/tentenths/inkproof-scene/issues/109), whose API.lock change gpu then applies when it writes words: [inkproof-gpu#127](http://localhost:3000/tentenths/inkproof-gpu/issues/127).
4. Start-up cost per page: [inkproof-demos#274](http://localhost:3000/tentenths/inkproof-demos/issues/274) and [#277](http://localhost:3000/tentenths/inkproof-demos/issues/277).
5. uPlot's 10M-point and 600-series pages: [inkproof-demos#270](http://localhost:3000/tentenths/inkproof-demos/issues/270); the 600-series page waits on step 2.
6. Regression gate: [inkproof-demos#272](http://localhost:3000/tentenths/inkproof-demos/issues/272); its baseline waits on the human pasting the Gate columns line from two macOS runs of one commit, once step 1 is on main.
7. Publish the results: [inkproof-demos#271](http://localhost:3000/tentenths/inkproof-demos/issues/271), after #270 and #272.

Acceptance: uPlot's bench, 10M and 600-series pages are measured on the macOS runner beside uPlot 1.6.32; CI fails on a regression over 10% against a committed baseline, with the run-to-run spread recorded on inkproof-demos#272 (PERF-5); the README's Performance section and the comparison page are deployed and name the commit they were measured on.

What remains for 1.0 is the human's: PERF-1, PERF-3 and ACC-1 on devices, and checking the Demos pages against uPlot. The project is not finished until Bench 1 is accepted.
