# Release Acceptance Status

## 2026-12-04 evidence on main `edc00c60` (RC and exception remain OPEN)

Exact SHA: **`edc00c60224e0f36a6cf492b1f682da6a88dbba5`** (#118 merge). This entry
records outcomes only. It does not re-declare or withdraw the 2026-11-18 RC,
renews no exception and accepts no risk. No release, deploy, strength run or
health run was started in preparing it.

| Gate | Evidence for this exact SHA | Result |
| --- | --- | --- |
| Main CI | [run 47116641318](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/47116641318), push, finished 2026-12-03 15:32 UTC | All 8 jobs success (browser, frontend, backend-reference, backend-workers 0-3, backend) |
| Clean Checkout Acceptance | [run 47143659467](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/47143659467), workflow_dispatch, 2026-12-03 15:51:48-16:42:47 UTC | **PASS**: all 16 stages exit 0, `ACCEPTED.tsv` = `PASS` for this SHA. Hosted Chrome, workflow's explicit no-sandbox setting; not native Chrome/Brave/Firefox acceptance |
| Dependency Advisory Review | [run 47143664991](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/47143664991), workflow_dispatch, 2026-12-03 15:51:50 UTC | **Completed with findings** (job conclusion failure, the wrapper's expected nonzero exit): production npm **0**, pip-audit **0** over 28 packages, full-lock npm **1 critical** (`cross-spawn` 7.0.0-7.0.6, GHSA-ghv9-86vm-4v8m, dev-only via eslint) |

Advisory notes. The 2026-11-18 run reported 10 high findings, all via picomatch.
This run reports **no picomatch finding**, so the recorded picomatch exception is
not exercised by this lock; its review date (2026-12-01) has passed and **no new
disposition has been made here**. The exception stays open until a reviewed
decision retires it. A lock-only refresh of `cross-spawn` to 7.1.2 (full-lock
audit 0, no package.json change, no suppression) is proposed separately in
[PR #124](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/124);
until it merges and Dependency Advisory Review is re-run on the merged commit,
the critical dev-only finding is **open**.

Still not directly evidenced for `edc00c60`: the 72-game engine health result
(the passing `rerun1`, 72/72, predates 35 commits that changed backend runtime
code, including rules-engine and AI performance work), Firefox/Brave native
acceptance (not required for RC), separate-device LAN/manual CA trust
(user-deferred). **AI playing strength is not accepted** (rerun3 failed its
pre-registered claim); #122 and any strength campaign remain on hold.

## 2026-11-17 advisory follow-up (host validated; pinned CI pending)

Advisory lock follow-up: **`04088d21`** (base `ba847621`) refreshes only the
lint-tool dependency closure, with package.json unchanged and Vite still 6.4.6.
The manager reports Node **26.8.1** / npm **11.19** engine-strict install, lint,
build and tests all exit 0. Full audit falls **13 → 10 high / 0 moderate**,
all from picomatch; production audit remains **0**. **Minimatch's exception is
retired for this lock**. Picomatch's manager-owned exception remains, review by
**2026-12-01** or an earlier release/GHSA trigger. **Node 24.22.0 CI validation
is still pending**, not inferred from Node 26 host results. See the
[verified advisory results](dependency-advisory-review-20261115.md#verified-lock-refresh-and-host-results--04088d21).
This follow-up ran no install or tests locally and claims no new CI/browser pass.

## 2026-11-17 reconciliation through PR #99 (not RC acceptance)

Reviewed main: `7af7734e6ec1eb21248498533461795dfcb04b19`. Merge identities are
checked against local Git history. CI status below is manager-reported; this
docs-only edit launches no tests, workflow, game or browser and deploys nothing.

| PR | Merge SHA | Merged scope |
| --- | --- | --- |
| [#93](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/93) | `addea514` | Status-document reconciliation through PR #92. |
| [#94](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/94) | `ce61e70b` | Trace2 pilot result and separately scoped health-run design. |
| [#95](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/95) | `1a54be1f` | 72-game health entry and parent-detected mismatch stop fix. |
| [#96](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/96) | `1e8b4f32` | Operator guidance for interpreting health results. |
| [#97](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/97) | `e964503e` | 72-game health result: FAILED zero tolerance, 71/72 resolved. |
| [#98](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/98) | `d0082cf8` | Measured Python/native performance analysis; no optimization implemented. |
| [#99](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/99) | `7af7734e` | CI test-tiering plan and module lists; proposal only, no CI changes. |

Main CI is **green at `1e8b4f32`**, [run 44019341176](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/44019341176),
and **green at `e964503e`**, [run 44046659274](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/44046659274),
as reported by the project manager. **The head `7af7734e` run result is not yet
known in this reconciliation.** Earlier green runs do not certify that newer
head; no new counts are inferred from the merges or summed across runs.

### Trace2 and health results: complete accounting is not acceptance

The trace2 pilot `archetype-pilot-20261116-v3-trace2` at `495d8203` finished
**36/36 accounted: 35 resolved and one CPU-limit timeout**, `usable: false`.
All 35 resolved replays and selected handler/SQLite checks passed without a
reported divergence. This supersedes the earlier launch-only status; it does not
turn the timeout into a completed game. See the
[trace2 result](archetype-v3-pilot-evidence-template-20261116.md).

The separate health run `archetype-health-20261116-v3-trace1` at `1a54be1f`
finished **72/72 accounted, 71 resolved and one CPU-limit timeout**.
**Health FAILED by predeclared zero tolerance**: `complete: true`,
`health_passed: false`, `usable: false`. The 71 resolved replays and selected
handler/SQLite checks passed with **no replay divergence**; the timeout has no
completed replay, winner or score. This is health-only evidence, not statistical
matrix or AI-strength acceptance. See the
[health result](archetype-v3-pilot-evidence-template-20261116.md#72-game-health-result--2026-11-17)
and [timeout options](archetype-health-timeout-options-20261117.md).

The resolved-only trace2 mean implies **1,440 games ≈119.8 worker-hours**, above
the **48-worker-hour** campaign ceiling even before censored/extra work. This is
non-binding arithmetic, not a completed-matrix forecast. The original statistical
matrix is infeasible within that budget; the 72-game health run does not replace it.

PR #98 recommends measured Python representation/copying work before considering
a native kernel; it implements neither an optimization nor a Rust rewrite and
accepts no game/strength gate. It explicitly discards method-wrapper profiling
figures that could force a planner fallback; retained timings preserve method
identity. PR #99 remains an unadopted tiering proposal: current CI coverage and
required checks have not changed. See the
[performance report](python-native-performance-spike-20261117.md) and
[tiering plan](ci-test-tiering-plan-20261117.md).

### RC declaration — 2026-11-18

**Release candidate declared at main `1f98be11be0e8be0749d9ba82bf8ec01bf2e5a42`.** Main CI on that head passed (run 44283973385: browser, backend-reference, frontend, four backend shards, all green). Gate 1 #7 passed (Clean Checkout Acceptance run 44190103918). Gate 3 #4 is closed with the dev-only picomatch exception (Dependency Advisory Review run 44270263913: production npm 0, pip 0, 10 high findings all via the unpatched picomatch advisory; review by 2026-12-01). The three dispositions below were decided by the manager on the user's explicit delegation: "you do what you think is best" (2026-11-18), "if your happy to move on i am", "up to you", and "do what you think is best and get it to rc" (2026-11-18). They relax, rather than satisfy, the original gates, and RC is declared with them disclosed: the original 72-game health run was a **failed** zero-tolerance result (71/72, one CPU/wall timeout), **superseded on 2026-11-19 by the single pre-registered rerun, which passed 72/72 (Gate 2 satisfied; see the health rerun entry below)**; the c2 pilot produced no accepted result; the 1,440-game matrix is descoped; Firefox/Brave native acceptance is not required; hosted Chrome uses the no-sandbox setting. **AI playing strength is explicitly not accepted**, and no archetype-health or strength claim is made. Standing limitations are unchanged (LAN/manual CA trust user-deferred, two strict xfails kept).

### Current open decisions and evidence

- **Clean Checkout Acceptance — Gate 1 #7 PASSED (2026-11-17):** run **44190103918**, `head_sha` `ba847621bce6ad787c7f5c05cc0b9116ec840975` (main), workflow_dispatch, 22:26:39–23:03:56 UTC. All 16 stages exited 0 (platform, node-version, create-venv, backend-install, backend-pip-check, backend-runtime, frontend-install, cold-offline, api-contracts, runtime-dist, runtime-inventory, runtime-source, frontend-tests, frontend-lint, frontend-build, browser). Hosted Chrome with the workflow's explicit no-sandbox setting; this is not native-protected Chrome/Brave/Firefox acceptance. Earlier dispatches exposed two script bugs fixed in PR #101 (frontend-tests python path, run 44183536248 on `6a440e39`) and PR #102 (`TMPDIR=/tmp` for the frontend-tests stage, run 44189216630 on `9471e461`); both failed runs are history, not acceptance. See the [acceptance runbook](clean-checkout-acceptance-20261115.md).
- **Dependency Advisory Review — Gate 3 #4 CLOSED with a documented exception (2026-11-18):** post-refresh run **44270263913** (workflow_dispatch, `head_sha` `9adf8dc8cc31657e7c04e2fadc130038a6a445ae`, main) reported: production npm **0**, pip-audit **0** over 28 packages, full-lock npm **10 high / 0 moderate / 0 critical**, every one via picomatch GHSA-fc5q-39xc-vjpf (no patched release; registry latest 4.0.7) propagating to fdir/tinyglobby/vite and the typescript-eslint family. The wrapper exits nonzero on any finding, so the run shows "failure"; this is the expected complete-findings outcome, not a query failure. The earlier 13-finding runs (44183595243, 44189247614) are pre-refresh history; lock `04088d21` retired the minimatch exception. **Disposition:** the dev-only picomatch exception is approved by the manager on the user's explicit delegation (user, 2026-11-18: "you do what you think is best" and "do what you think is best and get it to rc"); production is unaffected, there is no fix to apply and the audit's suggested vite downgrade is rejected. Revisit by **2026-12-01** or on any picomatch release above 4.0.7 / GHSA update. See the [verified advisory results](dependency-advisory-review-20261115.md#verified-lock-refresh-and-host-results--04088d21).
- **AI strength experiment — FAILED its pre-registered claim (2026-11-21):** run `archetype-strength-20261122-v3-main1` ([pre-registration](archetype-strength-prereg-20261122.md), revision `590f24d8`, plan SHA256 `8476126efcf6813c92b5dedf8fbb36376b2d36dc1d1b503eb7bf4504b2f9b353`) accounted for 648/648 games (629 resolved, 19 timeouts), `strength_passed: false`, exit 1. Master vs random: score 0.897, 95% CI [0.809, 0.944], **passed**. Master vs strong: 0.588, CI [0.512, 0.654], **passed**. Master vs casual: 0.790, CI [0.728, 0.840], **failed** (point score under the 0.80 bar; lower bound above 0.65). Master-vs-master mirror control: 0.500, CI [0.463, 0.537], **failed** its check (6 of 162 control games unresolved, all Drain Deck timeouts; mirror pairs must be complete and verified). Per-deck spread is large (e.g. vs strong, Ramp 0.83 but Midrange 0.39). Cost 301,087 worker-seconds (83.6 h, above the 57.6 h estimate; 41.8 h elapsed); campaign charged 363,884 of 432,000 s, 68,116 s remaining. The failure is recorded as failed and is not reinterpreted. Evidence supports "the master AI clearly beats random play and beats the `strong` level on aggregate", but **AI playing strength is still not accepted** under that run's pre-registered claim. Raw outputs stay private.
- **AI strength rerun3 — FAILED its pre-registered claim (2026-11-25):**
  `archetype-strength-20261125-v3-rerun3` accounted for **648/648** games
  (642 resolved, six timeouts, all in Drain Deck). Random and strong
  passed their comparison gates. Casual failed the 0.80 lower-score-bound
  requirement (resolved-only score 0.769, lower score bound 0.759). The
  Master mirror interval included 0.50, and two unresolved games left
  the required verified symmetric pair set incomplete. The run charged
  **353,082.45 worker-seconds**, bringing the campaign to
  **821,713.27 of 1,152,000 worker-seconds** (330,286.73 remaining).
  `strength_passed: false`. AI playing strength remains unaccepted.
  See the [pre-registered results](archetype-strength-prereg-20261122.md#rerun3-result-2026-11-25).
- **Health rerun — PASSED (2026-11-19), Gate 2 satisfied:** the one pre-registered rerun (`archetype-health-20261116-v3-rerun1`, [pre-registration](archetype-health-rerun-prereg-20261119.md), PR #107, revision `29da2e2b80274f6651ec4b1cf2429ca4ef5d4fdf`, plan SHA256 `9bdbcae2c557c401f38d0b00053e019d3038dbfc74745425d3e1dbc151c36419`, raised per-game limits 2400 CPU s / 3000 wall s) finished with exit 0: `complete: true`, `health_passed: true`, **72/72 accounted, 72 resolved**, zero timeouts, crashes, replay or parity divergences. Report SHA256 `d54b40263effe79fa30b285a71938c300df661278f642c8fcc53b5542fde03d3`; charged 22,997.5 worker-seconds (health total 45,486.7; campaign 62,796.9 of 172,800). The original `trace1` 71/72 failure below stands as history and is superseded for Gate 2 by this rerun. This is a harness-health result only: **AI playing strength is still not accepted** and no archetype-matrix claim is made. Raw outputs stay private.
- **Health run (original `trace1`) — manager disposition on 2026-11-18, now superseded by the passing rerun above:** run `archetype-health-20261116-v3-trace1` remains a FAILED zero-tolerance result under its original pre-registration (71/72 resolved; one CPU/wall timeout, Drain Deck seat 1 vs Ramp seat 2, turn 26). It is not reinterpreted as a pass and no new limit is introduced. The 71 resolved games' replays and parity matched over 36,404 actions plus 470 selected checks. The user left the call to the manager ("if your happy to move on i am"); the manager moves on with this limitation disclosed. RC does not claim archetype playing health or strength.
- **Firefox/Brave native acceptance — not required for RC (2026-11-18):** the user states Firefox was a Codex choice, not a requirement, and the UI is expected to render equivalently across browsers. Hosted Chrome evidence (Clean Checkout run 44190103918, browser stage) stands as the browser acceptance; it uses the workflow's explicit no-sandbox setting. No native Firefox/Brave result is claimed.
- **Original 1,440-game matrix — descoped by the manager (2026-11-18):** infeasible at the resolved-only **119.8-worker-hour** arithmetic against the **48-worker-hour** ceiling. The user left scope to the manager. RC ships with the bounded evidence actually produced (v3 trace2, the 72-game health run with its disclosed limitation, and the CI/clean-checkout gates) and makes no statistical archetype-matrix claim; Burn and Mono Red remain excluded.
- **CI tiering-plan adoption:** PR #99 is proposal only. Membership, gate
  inventory, full-union pre-merge safety, CI/self-test layers and protection
  drills need separate review/implementation. No tests have been demoted.
- **AI strength:** not accepted, with no supported win-rate or before/after
  strength claim from the pilots, health run, profiling or CI results.

The 2026-11-17 reconciliation above supersedes pending-result wording in the dated
historical entries. Standing limitations remain: separate-device LAN/manual CA
trust is **user-deferred for RC, not passed**; the legacy source-movement seam
retains two strict xfails under the manager's keep-for-RC decision. No broader
release/deployment or arbitrary-card-support acceptance is implied.

## 2026-11-16 integration through PR #92 (not RC acceptance)

Reviewed main: `495d820325179a625b5a63b2d62847718d5d5706`. The following
merges are verified against local Git history. No CI run, full-suite total or
deployment result is inferred from a merge. PR #85/#86's isolated browser work
was composed in #88; those numbers are not additional main merges in this list.

| PR | Merge SHA | Merged scope |
| --- | --- | --- |
| [#80](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/80) | `7b1b707a` | Direct-combat browser waits for committed revision; deterministic stale-read contract. |
| [#81](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/81) | `5188a269` | Bounded knowledge/data evidence and its limits. |
| [#82](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/82) | `ec26f6f5` | Both-seat unaffordable-Pact browser episodes. |
| [#83](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/83) | `eb7cbb4e` | c2 pilot diagnosis and bounded profiling; no accepted matrix result. |
| [#84](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/84) | `54c50a91` | v3 digest-chain/checkpoint adapter, pilot and campaign accounting. |
| [#87](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/87) | `eaba2945` | Pending-Pact ASGI/SQLite cold-process reconstruction and test-order isolation. |
| [#88](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/88) | `fdab4c4e` | Composed simultaneous-debt and Battle-routing browser cohort. |
| [#89](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/89) | `2de3a167` | Legacy stack cleanup decision memo; no rules change. |
| [#90](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/90) | `0dd99fc0` | Consistent install/build/loopback launcher/restore/operator documentation. |
| [#91](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/91) | `45ba938e` | Pilot evidence-scope template, not a result. |
| [#92](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/92) | `495d8203` | Authenticated card-order fidelity fix and 128-MiB trace ceiling. |

### Pilot evidence: failed predecessors remain failed

- **c2**, `archetype-pilot-20261116-v2-c2`, source `93bd5971`: all **36/36**
  cells ended at the 90-CPU-second limit; no completed game/replay result.
  Streaming diagnosis counted **12,228 accepted actions**, turns **9–16** and
  **7,985,144,851 trace bytes**. Games progressed in the observed prefixes;
  no stationary priority loop was demonstrated. Bounded cell-000 profiling
  implicated snapshot construction and AI simulations, rather than disk writes
  alone. Scheduling completion is not pilot usability, a completed-game timing
  forecast or matrix acceptance. See the [c2 diagnosis](archetype-pilot-c2-diagnosis-20261116.md).
- **v3 trace1**, `archetype-pilot-20261116-v3-trace1`, source `54c50a91`:
  **12/36** accounted, with **9 resolved, 1 replay divergence, 1 trace-limit
  timeout and 1 canceled peer labeled error**; `complete: false`, `usable: false`.
  Cell 010's first divergence was zero-based action **647**: canonical adapter
  capture/restore lost `state.cards` insertion order, changing simultaneous-SBA
  log order. It triggered fail-fast cancellation; 24 cells never started.
  Cell 001 refused the next whole trace record after **1,151 actions** and
  **65,890,540 bytes**, at **985.111 CPU seconds**: a trace quota, not CPU/wall
  exhaustion. Cell 011 was peer SIGTERM cancellation, not a recorded independent
  engine exception. The nine verified games total **5,689 actions**, turns
  **16–29**, with five seat-1 and four seat-2 wins, **accounting only**. No
  strength estimate or completed-game forecast follows from this incomplete
  prefix. See the [trace1 diagnosis](archetype-v3-trace1-diagnosis-20261116.md).

PR #92 preserves explicit card-map order at capture/replay and selected handler/
SQLite boundaries while retaining canonical state digests; it does not sort or
ignore logs or change rules/AI. Its declared real-combat/SBA regression failed
before and passed after; v2 digest equivalence is retained. The local explicit
17-module check recorded **396 passed, 0 failed/errors/skips** (128 v3, 75 v2,
193 pin checks), using the existing local environment, not a fresh locked install
or full backend run. The new **128-MiB** quota keeps 64-action and decision-boundary
checkpoints and the 1,200-CPU/1,500-wall-second cell limits. It is not a guarantee
against another quota failure. The [quota arithmetic](archetype-trace2-quota-proposal-20261116.md)
retains prior campaign charges; no stopped run is resumed or reclassified.

### Trace2 launch record (historical; result superseded above)

Claude reports issuing and launching **`archetype-pilot-20261116-v3-trace2`**
on a clean clone of **`495d8203`**, with the same hash-locked environment and
plan file SHA-256
`79beba36d65d6745a363f2e9a4063ee8c5fb25f553b1e6bea77746cdcc26389d`.
This was the operator-supplied launch-only record at the PR #92 checkpoint.
It is preserved as history; the completed trace2 and 72-game health results are
now reconciled in the 2026-11-17 section above. Neither result accepts the
original statistical matrix or AI strength.

### Open acceptance work

The final-source clean-checkout and dependency-advisory workflow evidence still
needs the user actions below; no new dispatch result is supplied here. Local
HTTPS/authentication and native Linux Chrome, Brave and Firefox acceptance,
remaining rules/data/knowledge scope, long-session/accessibility/operator checks
and release sign-off remain distinct. Separate-device LAN/manual CA trust stays
**user-deferred for RC, not passed**. The legacy source-movement seam remains a
documented limitation with two strict xfails; the manager chose no rules change
for RC. AI strength and full statistical matrix acceptance remain unaccepted.
See the [current open-item reconciliation](current-release-status-20261116.md#what-remains-open).

## 2026-11-16 user actions for final acceptance evidence

Documentation follow-up reviewed main
`984acd1a89216e9277ddd9d563bac8f37abd406c`. No new test, workflow dispatch or
deployment is performed by this edit. Earlier results retain their named source
and scope; the actions below require the intended final main composition.

Two status corrections are explicit:

- Separate-device LAN routing and manual CA-trust checks remain **user-deferred
  for RC, not passed**. This preserves the recorded user decision, rather than
  reinstating an external-device RC blocker. Local HTTPS/authentication and
  Linux Chrome, Brave and Firefox acceptance remain in scope. Wider deployment
  still needs the deferred checks and operator authorization.
- OpenTelemetry API **1.45.2 is already applied** by PR #66, with the lock's
  wheel hash and coordinated runtime inventory. It is not a pending version
  bump. Final composed scans and maintainer dispositions remain required; see
  [the advisory review](dependency-advisory-review-20261115.md#applied-patch-status--2026-11-16).

**Status 2026-11-18: both workflows have been dispatched by the user and their results are recorded in the open-decisions list above (Gate 1 #7 passed in run 44190103918; Gate 3 #4 closed with the picomatch exception after run 44270263913). The text below is the original procedure.**

A repository user with workflow-dispatch rights must perform these actions
after intended fixes/dependencies are merged. Claude's token received 403 for
dispatch; committing a workflow file is not execution evidence.

1. **Gate 1 #7 — Clean Checkout Acceptance:** open **Actions → Clean Checkout
   Acceptance → Run workflow**, select **main**, then run it. CLI equivalent:

   ```sh
   gh workflow run clean-checkout-acceptance.yml --ref main --repo nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent
   ```

   Record the actual run ID and full `head_sha`; require it to be the intended
   final revision. The workflow calls `scripts/accept-clean-checkout.sh` with
   `GITHUB_SHA`. Require every configured stage to succeed and retain revision,
   `results.tsv`, `ACCEPTED.tsv`, runtime metadata, JUnit and per-program browser
   logs from its artifact. Report exact exits/case/episode counts. Provisioning
   failure, an absent completion record or an unfinished run leaves #7 open.
   Hosted Chrome uses the workflow's explicit no-sandbox setting; this is not
   native-protected Chrome/Brave/Firefox acceptance. See the
   [clean-checkout runbook](clean-checkout-acceptance-20261115.md).
2. **Gate 3 #4 — Dependency Advisory Review:** open **Actions → Dependency
   Advisory Review → Run workflow**, select **main**, then run it. CLI equivalent:

   ```sh
   gh workflow run dependency-advisory-review.yml --ref main --repo nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent
   ```

   Record run ID, full `head_sha`, lock/input hashes and scanner versions. Review
   the uploaded full-lock and production-only npm JSON, all **28** application
   pip rows, exits and query-error reports. An advisory finding can make the
   wrapper nonzero; distinguish complete findings from failed/partial queries.
   Claude must confirm remediation or the documented temporary dev-only
   minimatch exception and its owner/revisit trigger. Do not demand an invented
   zero-advisory result or dismiss developer tooling because production npm is
   clear. Missing packages, DNS failure or an undispatched/incomplete run leave
   #4 open. See the [advisory procedure and decisions](dependency-advisory-review-20261115.md).

Neither action alone accepts the release. Local HTTPS/authentication, the three
native Linux browsers, rules/knowledge/AI evaluation and remaining operational
requirements retain their own gates. A workflow result cannot be transferred to
a later source or lock composition without appropriate revalidation.

## October 23 Trace Query And Evaluation Status

[PR 30](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/30)
is merged as `aa4029228a319d4ccabb9ccf792ddb476777d67f` with the exact tested
full tree `6637b63d79cc2e11af7b38c980044b64e45e1c5c`.
[Run 39945609483](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39945609483)
passes all eight hosted jobs. Independent artifact and per-node verification
contains 1,184 whole backend modules, 33,639 collected nodes, 33,569 ordinary
passes, 70 unchanged existing skips and 160 passed subtests. All predecessor
ordered nodes and outcomes are preserved. These are one run's counts, not a
sum of components. The subsequent actual-main run remains separate.

The predeclared 110-series native evaluation is closed and rejected: all 110
series started, 98 resolved and 12 hit resource limits (11 deadline, one game
log). The producer exited 1 and the unchanged strict verifier refused
`summary.complete`. Partial-prefix quality remains unavailable, not zero or
recomputed complete-game evidence. No AI-strength acceptance follows. Raw
synthetic traces remain private; no archived trace is published as a fixture.

The small trace-query correction computes each battlefield card's existing
power/toughness pair once instead of twice. Four new native regressions ran
against unchanged code first: one pass and three redundant-query failures,
with no errors. The same four then pass with the correction. They compare
unsorted production-format JSON bytes, fresh counter/modifier values and
unchanged state using complete pinned card inputs. The reviewed bounded runner
passed 18 denial controls; native runs had no unexpected I/O and all scoped
process, descriptor and thread checks closed. All other production function
bodies and the exact inverse module bytes are preserved.

This proves the tested query-count reduction, not a measured speedup, a cure
for the 12 stopped series, natural-game improvement or RC readiness. All 14
resource ceilings, the shared BO3 deadline, trace fields, metrics and policy
remain unchanged. Complete hosted regression and measured AI acceptance are
still required. The separate-device LAN/manual CA check remains user-deferred,
not passed; local HTTPS/authentication and the three Linux browsers remain
in scope. Default heuristic and experimental opt-in learned-policy scope are
unchanged.

## October 23 Canonical Fixture Verification

[PR 28](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/28)
is merged as `dffa9728fc2e21b3ec92dbf053bb5008c0b217b3`. Its candidate,
tested synthetic merge, fresh current-main merge and actual merged commit have
the same full tree, `37b6448ff3bde9a57f0c7123f5656af695571caa`.
[Run 39931773454](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39931773454)
passes all eight jobs. Independently checked artifact digests and per-node phase
records contain 1,179 whole backend modules, 33,624 unique nodes, 33,554 ordinary
passes, 70 unchanged existing setup skips and 160 passing subtests. All original
1,173-module/33,597-node ordered outcomes are preserved. These are one run's
counts, not a sum of overlapping components; skips are not passes.

This includes the earlier reviewed fixture work merged by
[PR 27](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/27),
plus the control/basic-land and split-card support corrections. Complete pinned
printing facts reach genuine native normalization and construction before
capture. Original gameplay assertions and strict historical source guards are
preserved; finite reviewed inverses restore exact historical source text rather
than weakening the guards. The older failed CI records remain historical.

The actual-main push run is separate from that tested-tree qualification. No
operator installation is upgraded by merging a PR. Task 1.3's remaining fixture
sites and deliberate synthetic/protocol boundaries are not certified by these
finite repairs. Phase 1, measured AI acceptance and final RC reconciliation
remain open. The predeclared native BO3 evaluation has no accepted final result
at this checkpoint; elapsed time or a producer's eventual success status alone
cannot establish that every series resolved.

The separate-device HTTPS/LAN/manual CA-trust check is user-deferred for RC,
not passed. Local HTTPS/authentication and Linux Chrome, Brave and Firefox
remain in scope. Private synthetic traces remain protected CI inputs, never
public fixtures; the default policy remains heuristic, with learned policy
experimental and opt-in.

## October 23 Published Main Verification

[PR 24](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/24)
is merged as `f585d4f64814a60bdc010ed5c11b2a3de07d516e`. Its published,
candidate and tested synthetic-merge trees are identical. The subsequent
[actual-main eight-job regression](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39872885342)
passes on that merged commit: 1,172 whole backend modules, 33,593 unique nodes,
33,523 ordinary passes, 70 unchanged setup skips and 160 passing subtests.
Authenticated artifact digests, original ordered nodes and per-node phase
outcomes are independently reconciled. Skips are not passes, and this count
does not include separately executed components.

That run's hosted metadata/selftest component separately passes all 406 original
ordered unittest cases with no failures, errors or skips, in 104.661 seconds.
It includes the genuine clean-userspace publication probe and both disk-SQLite
checks; it does not turn an older local runtime mismatch or local safety skip
into a pass.

The [actual-main native Chrome/Brave job](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39872885386)
also passes both declared components. Source, vendor package ownership,
sandbox configuration, process identity and final cgroup closure are checked.
This is not renderer attestation, another full50 browser execution, Firefox
qualification, a LAN check or an RC declaration. Earlier independently scoped
Firefox and application-browser evidence remains identified below.

The separate-device LAN/manual CA-trust check remains user-deferred, not
passed. Measured AI acceptance, the remaining real-card fixture inventory and
final release reconciliation remain open. Default policy stays heuristic;
learned policy and private trace publication permissions are unchanged. None
of these CI results upgrades an operator's running installation.

## October 22 Published Measurement And HTTP Acceptance

[PR 22](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/22)
is merged as `95cf63d4cf583c8ba4c2b849346422b893b8a61f`. The published tree is
identical to the tested candidate and synthetic merge. Its completed
[eight-job regression](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39781210807)
contains 33,593 backend nodes in 1,172 whole modules: 33,523 ordinary passes,
70 unchanged setup skips and 160 passing subtests. Original ordered nodes and
phase outcomes, the 22 new passes, artifact digests and job identities are
independently reconciled. Skips remain skips. This is publication and test
evidence, not an upgrade of the operator's running installation.

The subsequent [published-main regression](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39794990028)
also passes all eight jobs on actual `95cf63d4`, with authenticated artifacts,
the same complete ordered declaration, original phase outcomes and counts
independently verified. This is a separate completed run, not a repeat inferred
from tree equality.

The merged measurement fix separates full private measurement artifacts from the
unchanged 1 MiB API/result/snapshot limits. All fourteen numeric caps, complete
logs, real receipt/hash joins, policy and metric definitions remain unchanged.
Twelve whole affected modules pass 350 ordinary tests and 31 subtests; a
separate parent invocation passes all sixteen new regressions. These are
protocol checks, not natural-game or AI-improvement evidence. The older
sixteen-game declaration has eight attempts, eight unrun games and zero eligible
comparisons, all stopped by `result_json`; unavailable metrics and winners are
not inferred. See [private artifact budgets](private-measurement-artifact-budget.md).

The two previously unlinked HTTP acceptance seams now have actual evidence:
four concurrent manual/autoplay cases and two canonical triggered repeat-cleanup
cases. All six and eighteen phases pass under owned file-SQLite/ASGI isolation,
with actor/manager exit zero and independent physical closure. An earlier new
fixture argument error is preserved separately. Runtime code for these routes,
rules, persistence and fixtures is byte-identical in this change; only the
offline measurement scripts change. See [the six-case scope](rc-manual-autoplay-and-repeat-cleanup.md).

## Current AI Evidence And Remaining Acceptance

The fresh predeclared matched comparison completes all sixteen attempted games
with zero unrun games and no resource-limit errors or policy denials. Six of
eight two-game arm packages are eligible. The remaining reference and active
packages have the same two unavailable decision-quality metrics; they are not
imputed as zero. The whole comparison therefore does not pass its original
eligibility contract. All deltas are zero at the three comparable matchup/seed
coordinates: no measured natural-game improvement is established. The older
incomplete experiment and this completed-but-partly-ineligible result remain
separate records.

A supplementary counter-sensitivity calibration executes the same three whole
modules in each policy arm: 124 cases total. The reference has 50 passes and
12 assertion failures; the active policy has 62 passes. Eight actual pass-to-
block changes improve checked survival or damage outcomes while the available
legacy decision counters remain unchanged. Four other reference cases stop at
an earlier search-admission assertion, before an action is observed. These
controlled boards demonstrate a counter-coverage limitation and narrow tactical
improvement, not natural-game strength, a held-out result or an RC waiver.

A subsequent predeclared parameter-transfer evaluation uses eight deterministically
selected life/blocker-count pairs not used in that calibration, both seats
and four frozen own/opponent profile contexts. Sixteen initial snapshots are
prepared once before AI choice; each policy receives independent restorations
of the same snapshot/RNG/card identities for all 64 evaluations per arm. All
128 checked endpoints are available. The active policy avoids eight reference
losses and takes three less damage in sixteen other paired cases; forty pairs
have equal surviving life. Every active endpoint matches the independently
checked safe-block alternative, with no paired loss, life or per-card material
regression. Dead-reference life differences remain null, not zero.

These are trusted initial boards/counters and scripted ordinary opponent passes,
with actual unchanged AI choices and checked combat continuation. The four
contexts are profile labels, not four physical decks; Llanowar Elves count
changes offered blockers as well as mana-source availability. Parameters are
held out, but the canonical combat mechanism is already exposed. The result
supports narrow tactical parameter transfer, not independent natural games,
population-level playing strength or a waiver of natural-game acceptance.

Default policy remains heuristic; learned policy remains experimental opt-in.
Private synthetic traces remain protected inputs, not public fixtures. Measured
AI-quality acceptance and final release reconciliation/signoff remain open.
The separate-device LAN routing/manual client CA-trust check is user-deferred,
not passed; local HTTPS/authentication and Linux Chrome, Brave and Firefox
remain in scope. Broader arbitrary-card/expert-AI objectives are not declared
complete by the supported-corpus component results.

The official OSV lookup refreshed at `2026-10-22T15:35:41Z` returns HTTP 200 and
242 complete results for the unchanged locks: 28 application PyPI and 214 unique
frontend npm package/version pairs, including optional/platform entries. No
advisory matches or pagination tokens are returned. This is dated database
evidence for those exact versions, not installation/reachability proof or an
application-security certificate. Only public package names and versions are
sent; no project data, traces or credentials are included.

## October 22 Verified Release Progress

The separate-device LAN routing and manual client CA-trust check is deferred
by the user for RC. It is not recorded as passed. Local HTTPS/authentication
and Linux Chrome, Brave and Firefox remain in scope.

[PR 20](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/20)
is merged as `251298a821a0596010f20c93a1743758a5d3e828`. Its tested merge,
public candidate and actual merged trees are identical. The completed
[eight-job regression run](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39718908830)
preserves all 33,571 original backend nodes in 1,169 whole modules: 33,501
ordinary passes, 70 setup skips and 160 passing subtests. Artifact digests,
membership and ordered phase outcomes are independently verified. The skips
remain skips; separately executed components are not added to that count.
The subsequent [main run 39727721881](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39727721881)
also passes all eight jobs on the actual published merge, with the same original
ordered nodes, phases, setup skips and passing subtests independently verified.

The rebuilt card-table application completes all six native Firefox narrow-
viewport cells and its 120-second health/reload smoke. Actual native viewport
acknowledgements, keyboard/focus interaction, unchanged saved snapshot, eight
health requests, two reloads and zero mutation requests are retained. No
unnamed controls remain in the declared home/deck/table cells. Its original
manager exit remains one: a separate receipt reader incorrectly required
content scroll width to be at least viewport width. Correcting only that
lower bound accepts the unchanged raw receipts; physical closure is verified
independently. This is not a repeated browser run, screen-reader certification,
or a long-session result.

The original `ab6e` full50 declaration separately supplies active long-browser
session evidence: its one Firefox process/profile remains alive for 1,816.814
seconds through paid actions, recovery, origin checks and natural BO3, then
closes cleanly. All 49 managed App contexts close; no single context is claimed
to have lasted 30 minutes. Backend, launcher, browser driver, dependency lock
and admitted runtime inputs are unchanged by the later accessible-name-only
application delta. This supports scoped reuse of the original session, not a
new execution on `6bbb`, an idle-page soak or a memory-leak certificate.

[PR 21](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/21)
candidate `8f0b75305dcc572a014f511b488118baf273167e` separately passes the
[hosted clean-userspace component](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39731560602).
All five Python provisioning stages and five frontend stages exit zero.
The unchanged HTTPS/authentication/restart client passes all 479 observed
instances across its 70 original distinct labels. Source/runtime equality,
exact original tool pins, database/service closure and final container/cgroup
closure are verified. This uses one fresh Ubuntu userspace on a hosted VM,
not a physical-device or LAN-client certificate. Earlier failed provisioning,
diagnostic and runtime-permission attempts remain separate historical results.
Its [complete regression run](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39731396851)
also passes all eight jobs, preserving the original 33,571 backend nodes and
their ordered phase outcomes. PR 21 is merged as
`6fab0e52d6bd1e871262876a98cc5e6c2f81bc63`; the merged tree is identical to
the tested synthetic merge and public candidate. This is a normal verified
merge, not a claim that an operator's running installation has been upgraded.

The official OSV lookup at 2026-10-21 16:47 UTC covers 242 exact locked
package/version pairs: 28 application PyPI packages and 214 unique frontend npm
versions, including optional/platform lock entries. It returned HTTP 200, no
advisory matches and no pending pagination. Both lockfiles remain byte-identical
on `8f0`; this is dated database evidence, not a new query or security
certificate. The application lock already uses certifi 2026.10.19. Its reviewed
trust-store transition removes one root and adds none; current fresh install,
consistency and HTTPS acceptance are separate evidence. Optional trainer and OS/
browser dependencies remain distinct scopes.

Measured AI decision improvement remains open. A predeclared, mirrored
before/after comparison must retain actual completion eligibility and its
resource limits; successful scenario tests do not establish playing strength.
The default remains heuristic and learned policy remains experimental opt-in.
The checkpoints below are historical, not statements that every older pending
item is still unresolved. This document does not yet declare the project RC.

## October 22 Card Table Names

[PR 20](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/20)
candidate `6bbb41befd565e7686a9e4974f3bee1edaa50557` adds nine explicit
accessible names to existing card-table choices. The rest of the Battlefield
component is byte-identical after removing those attributes: values, defaults,
bounds, callbacks and target selection do not change. Nineteen new compiled
component regressions reproduce the missing names before the fix and pass
afterward. The two existing naming tests also pass. These are UI contracts,
not rules-engine, assistive-technology or native-browser certification.

Its hosted frontend job passes fresh dependency installation, build, lint and
the full configured test command. A separate local current-source rebuild
passes all four original commands, including the full configured tests and
production build, without installing dependencies. Source/runtime checks and
independent physical process/lease closure are verified. The branch's complete
[CI run 39718908830](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39718908830)
is still running; the candidate is not yet merged or signed off as an RC.

The preceding native assessment on `50b4` now reaches four complete home/deck
cells, then rejects three unnamed card-table controls. It never reaches the
120-second smoke. That failure remains unchanged; the new app must separately
pass the unchanged native assessment after rebuilding. The new names are an
application correction, not an exception to the checker.

The separately completed main run on `a95e2cd` passes all eight jobs and retains
all 33,571 original ordered backend nodes in 1,169 modules: 33,501 ordinary
passes, 70 setup skips and 160 passing subtests. Authenticated artifact digests,
exact membership and ordered phase outcomes are independently reconciled.
Those skips are not promoted to passes or added to separately qualified local
counts. Remaining clean-userspace, long-session and matched AI-quality work
is still distinct from these results. Only the separate-device LAN check is
user-deferred for RC.

## October 22 Accessibility Candidate

Application candidate `50b4ea9abb4b9da489fd4d57082d8349fe584be0`
adds seven explicit simulator/diagnostic form names, two compiled-component
regressions and their entry in the existing frontend test command. No backend,
dependency lock, AI default, form value, bound or callback changes. The two new
tests reproduce missing names before the fix and pass afterward; they are not
assistive-technology or native-browser acceptance.

[PR 18](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/18)
is merged as `6b0ea8890efe709cfa6936ddd99e092ffd37faa8`.
Its [completed eight-job CI run](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39697188242)
records 33,501 ordinary backend passes, 70 setup skips and 160 passing subtests.
All 33,571 collected nodes and 1,169 whole modules retain their previous ordered
declaration. The tested and merged trees are identical. This was a documentation
merge, not a deployment or an application change.

On the accessibility application candidate:

- [PR 19](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/19)
  is merged as `a95e2cd70684ecfdb555a3daa9f2713916b5c6d7` after its
  [complete eight-job CI run](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39698679946)
  passes. It independently preserves all 33,571 backend nodes and 1,169 whole
  modules: 33,501 ordinary passes, 70 setup skips and 160 passing subtests, with
  no failures, errors, expected failures or deselections. The actual merge adds
  only PR 18's previously qualified release-status document to the tested
  application tree; every other path, mode and blob is identical. This is
  explicit composition evidence, not a claim that a later push workflow has
  already completed or that the running operator app was deployed.
- The complete hosted frontend job passes fresh `npm ci`, typecheck, lint,
  production build and the configured test command. The separate local
  four-command rebuild also passes typecheck, lint, the complete configured
  frontend tests and production build, reusing verified dependencies. That
  local rebuild did not install dependencies or reinstall Python. Its first
  attempt failed because the passive-CDP harness requires a physical `/tmp`
  owner; the separate corrected run changes the owned root, not that check.
- [Secure vendor run 39702892051](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39702892051)
  passes Linux Chrome and Brave. Allowlisted artifact digests, actual vendor
  executable/package identities and current driver/preflight source hashes
  are verified, with sandbox disabling false and successful cgroup closeout.
  Expected renderer sandbox metadata is not actual renderer attestation.
- The actual current built HTTPS component passes all 563 observed check
  instances across the same 70 original distinct labels: TLS/hostname and
  HTTP/2, authentication, origins, request-body atomicity, built assets/media,
  and saved-match recovery after a real same-database server restart. Dynamic
  repetitions explain the check-instance count; the older 617-instance run
  is not relabeled as this execution. Actor and typed manager exit zero,
  unchanged finite inputs and independent physical closure are verified.
  This does not serve a restored backup or certify a browser trust store.

The private horizon module's separately managed execution now passes all 158
ordinary cases and 474 phases in 138.69 seconds, with actor/controller/typed
manager exit zero, unchanged finite inputs and independent physical closure.
The 56 protected-input cases still reuse two archived positions. They are not
56 or 158 new complete games, and hosted setup skips remain skips. A separate
heuristic BlueControl/Ramp game completes 629 accepted moves in 214.56 seconds;
the learned pilot's incomplete result remains incomplete. Neither establishes
learned-policy improvement or expert play; the default remains heuristic.

The new narrow-viewport, keyboard/reduced-motion assessment remains separate
from completed CI. Five native attempts are retained as failures, not retries
silently converted into a pass. Their primary stops respectively concern the
private input wrapper, legitimate health preflights, sampling disabled controls,
the keyboard starting position, and the supervisor's transient `/proc` read.
The fourth attempt completes only home/320 before stopping at the next cell;
none completes all six cells or the 120-second smoke. The fifth stops before
any cell, with physical closure independently verified afterward. No application
keyboard defect is inferred from a supervisor failure before assessment.

The corrected private assessment passes 124 Node protocol tests. A distinct
supervisor component passes twelve source-extracted protocol cases after
reproducing both uncaught disappearance-read sites and the secondary absent
result read. It catches only file/process disappearance, preserving permission,
birth, parent and process-group checks. These synthetic boundaries are not
actual Firefox, screen-reader or whole-accessibility proof. A separately
admitted native assessment is still required. A 120-second health/reload smoke
also would not by itself satisfy the long-session requirement.

The clean-Ubuntu provisioning proposal remains separate from the actual fresh
dependency installations and rebuilt app already qualified above. Matched
AI-quality acceptance remains open: neither successful scenario tests nor the
incomplete learned pilot establishes measured improvement. Learned policy is
opt-in experimental, not the default. This is not yet RC sign-off; original
project goals remain distinct from these component results.

Separate-device LAN routing and manual client certificate trust remain deferred
by the user for RC, not passed. Local HTTPS/authentication and Linux Chrome,
Brave and Firefox remain in scope. Historical checkpoints below keep their
original source and execution qualifications.

## Current RC Checkpoint: October 22

The application revision qualified here is
`ab6e388b60c40086f220fac4f881b4a27e14948e`.
[PR 17](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/pull/17)
is merged. Its tested merge tree and published main tree are identical.
[Complete CI run 39653674883](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39653674883)
passes all eight jobs. The authenticated backend inventory has 33,571 cases in
1,169 complete modules: 33,501 ordinary passes and 70 setup skips, with no
failures, errors, expected failures or deselections. The skips remain skips:
56 require the protected private input, four require the opt-in cost HTTP
declaration and ten require the opt-in Suspend HTTP declaration. Separate local
executions must not be added to the hosted total or relabeled as hosted passes.

Additional separately executed components on this application:

- A fresh frontend `npm ci`, typecheck, lint, complete configured `npm test` and
  production build all exit zero. Node is 24.22.0. The Python application
  runtime is a reused, verified environment, not a fresh Python installation.
- The actual built local HTTPS component passes all 617 observed check
  instances across 70 distinct labels. It exercises verified TLS/hostname and
  HTTP/2, unknown-CA and wrong-hostname rejection, authentication, origins,
  request-body atomicity, built assets/media and same-database saved-match
  restoration after a real server restart. These are check instances, not
  617 independent tests or remote-client acceptance.
- All 11 unchanged storage-operations cases pass, including four real CLI
  invocations, consistent SQLite backup/restore, persisted controller/seed/
  revision metadata, and negative corruption/collision/write cases. Databases
  execute locally only; private evidence is archived after closure. This does
  not claim that a restored backup was served by a running application.
- The two unchanged opt-in HTTP modules pass all 14 cases: four cost-overlap
  cases and ten Suspend cases. All 42 setup/call/teardown phases pass. Three
  real server lifecycles retain typed successful ASGI-shutdown evidence before
  Uvicorn's unchanged SIGTERM replay; independent process/group/cgroup closure
  also passes. Earlier missing-observer attempts are not retroactively passed.
- [Secure vendor run 39685416759](https://github.com/nicksphone/Magic-the-gathering-deck-testing-with-ai-oppent/actions/runs/39685416759)
  passes both Linux Chrome and Brave jobs on this exact revision. Retained
  allowlisted preflight/lifecycle metadata binds the actual vendor executable,
  source and successful cgroup closeout, with sandboxing enabled. The reported
  expected renderer sandbox status is not actual renderer attestation. This
  workflow does not enumerate or replace the original local 50-case declaration.
- The unchanged original local 50-case declaration passes on this revision
  using Linux Firefox 158.0.1 and Node 24.22.0: 40 paid cases, three recovery
  cases, four origin cases and three natural UI BO3 series. Actual elapsed time
  is 1,840.08 seconds within the original 2,250/2,400/2,460-second work/inner/
  outer bounds. All finite source/runtime inputs remain unchanged, with actual
  manager exit zero and independent PID/group/cgroup/file closure. This does
  not include the separately declared variable-Suspend companion or imply
  exhaustive action, arbitrary-card or AI playing-strength coverage.
- The separately executed variable-Suspend browser declaration passes all four
  controlled-mana cases: Aeon Chronicler and Detritivore, both seats. Blank,
  zero, unaffordable and fractional values stay disabled without an action
  request or persisted-state change. Explicit X=2 sends exactly one action,
  pays the actual generic/colored cost, moves the card from hand to exile with
  two time counters, increments the revision once and preserves priority.
  Actual elapsed time is 30.36 seconds; manager exit zero, unchanged finite
  inputs and independent process/file closure are verified. This is a separate
  four-case component, not an executed aggregate 54-case suite, natural mana
  production, upkeep/free-cast, or arbitrary-card certification.
- The private-input horizon regression module records 158 ordinary passes
  locally with the same gameplay implementation. Its 56 private-input cases
  reuse two archived natural-game positions across profiles, not a new matrix
  of complete games, and do not change the hosted skip count. The original
  wrapper OS wait was not captured independently; a managed rerun is being
  prepared. The default AI remains heuristic; learned-policy loading
  and post-restart routing have separate component evidence, not a measured
  decision-quality or expert-play certificate.
- The next learned-policy pilot game delivers a valid incomplete result at
  the unchanged productive 600-second deadline after 520 accepted moves.
  The surrounding observer does not time out, and input/resource/physical
  closure checks pass; the role exits nonzero because game completion is
  required. This is neither a win, loss nor draw. The earlier heuristic game
  completion and learned-policy timeouts do not establish improvement or
  justify promoting the opt-in policy to the default.

Earlier browser passes below retain their original source pins.
The remaining release work also includes final acceptance reconciliation,
accessibility/long-session evidence and broader seed/seat-balanced AI quality
measurement. Successful storage, training or build components alone do not
establish RC readiness or completion of the larger arbitrary-card/rules goal.

The user has deferred separate-device LAN routing and certificate-trust checks
from RC scope. They are **not passed**, but no longer block this local RC.
Local HTTPS/authentication and Linux Chrome, Brave and Firefox acceptance remain
in scope. The chronology below preserves older attempts and does not override
this checkpoint.

## October 21 Checkpoint

Main `7fa3af7f906926d2042e8e5dc8ab5db77822ec41` completed hosted CI run
`39566540577` successfully. The later learned-policy branch is a development
candidate, not an RC or a replacement for that exact qualification.

The later exact head `9b82651ab9e97a87924447ced572b3ea5d7ff212` passes the
ordinary browser-and-recovery job `119216180830` with observed Chrome
`156.0.8078.47`. Secure run `39598330472` also passes both Chrome and Brave
jobs. This qualifies those exact workflow scopes, not the original local
50-case declaration or a version-only causal explanation for the prior failure.
Whole CI `39598342744` still fails at the reference job's single synthetic
pipeline self-test; its backend workers did not run. The same 335 self-tests
pass locally, but that first local run changed package bytecode-cache metadata,
so it is not a read-only-runtime qualification. The original runtime has since
been verified and restored. The later private CI declaration passes all 345
cases, preserving the original 335 ordered cases and adding ten controls.
Its independent new child-launch/failure-projection declaration passes all
three cases, with source/runtime/resource equality and physical closure.
Those exact four CI-test postimages are integrated locally; this does not
transfer the private declaration to a different public combined tree.
Finite Main-source and startup-media guard repairs separately pass all 254 cases
in five whole source/file modules, plus all seven new controls on the integrated
tree. Existing historical recipes, rejection assertions and rendered media are
preserved. These pure checks are not actual HTTP or a whole-backend CI pass;
complete public-source CI qualification remains required.

The subsequent public head `2d50b00fd3f3ad37da1091a0223cfe5c6bac4bfc`
completes run `39617643320` with successful reference, frontend, browser and
backend worker 2/3 jobs. Workers 0/1 fail fourteen call bodies in three lifecycle
fixture modules; the aggregate backend job fails. Its authenticated collection
plan contains 33,569 nodes across 1,168 modules. Collection and individual job
successes are not a whole-backend pass. Its pull-request merge tree is identical
to that branch tree, not an inferred transfer from an older source.

Sanitized metadata and local failing-before/passing-after declarations identify
obsolete test doubles: extracted startup functions receive `None` or a fake app
without state, and their namespaces omit the current match-load lock. The
production app/state/lock contract is retained. The Officer module changes from
26 passes/seven failures to all 33 passes. The other two whole modules change
from 17 passes/seven failures to all 24 passes. All original assertions remain;
new checks also require the policy to freeze before admission. The three tested
fixture postimages are integrated locally with production Main unchanged.
These separate local declarations do not convert the failed hosted run into a
pass; complete CI on the combined published candidate remains required.

The `a66e53915e99012d5881af276ceeb93eda01d028` secure native workflow
`39587759314` completed both Chrome and Brave jobs successfully with sandboxing
enabled and closed child groups. Its retained JSON does not enumerate the
original local 50-case suite, so this is not a 50-case acceptance claim. Ordinary
CI on that older commit fails the UI recovery case. Its four completed backend
workers have 179 failures, classified from sanitized artifacts into finite
Main-source inverse and startup-media binding failures. The later current-vendor
workflow passes recovery as recorded above; this does not isolate browser version
as the sole cause or retroactively qualify the older run.

Separately executed component declarations pass 122 attack-producer cases,
69 controller-lifecycle cases and 51 trusted-operator startup cases. The learned
adapter remains explicit opt-in and the default agent remains heuristic.
Four real terminal games and their fixed 880/1,330 train/heldout partition pass
the corpus readiness checks. Both separately declared fits complete all 880
optimizer steps but produce no qualified checkpoint; the longer run records
its exact cooperative validation deadline. The separately tested trainer now
removes a duplicate final-weight pass, preserving all parity comparisons; all
41 default and seven CPU-Torch checks pass. Fitted weights, heldout playing
quality, genuine trained-model HTTP/SQLite restoration and broader
release/clean-machine checks remain open. See
`learned-qv-offline.md` for scope and fixture limitations. These separate
declarations are not a summed release suite or a project-completion percentage.

The original native 50-case declaration now passes on exact `2d50b00f`, using
Firefox 158.0.1 and the frozen application runtime. All 40 paid cases, three
recovery cases, four origin cases and three natural BO3 series complete in
2,201.59 seconds with unchanged inputs and verified process/file/profile closure.
See `current-2d50-native-browser50.md`. This is not learned-policy quality,
all-card/all-action coverage, remote-client LAN trust or a complete RC.

## Local Sharded CI Candidate

On October18 the full20-whole-module CI selftest declaration passes259 ordinary
methods in82.873 seconds, including all251 inherited methods and eight new
capacity checks. The unchanged new module on the old source exposes the exact
job-admission and workflow-ordering regression. Reference and each worker now
admit capacity before application installation, without broadening SDK deletion
authority or falsifying the job identity.

A separate whole public-toy module passes one real E2E method in20.276 seconds:
reference collection, four genuine worker sessions, exact five-node coverage and
rejection of a deliberately failed worker. Source/runtime/system preservation
and physical closure pass independently for both declarations. The13 reviewed
CI postimages are integrated locally, preserving the complete original metadata
test module, private-input boundaries and frontend/browser workflow suffix.

This is not an executed aggregate260, hosted artifact/private bootstrap,
whole-backend, Phase1 or release pass. A hosted run on the published combined
candidate remains required. See `backend-sharded-ci.md`.

## Retained-Parent Fixture Qualification

The October18 Jace fixture component passes23 ordinary cases in two whole
modules, in17.28 seconds, after the same V3 baseline records17 passes and six
new full-input/alias fidelity failures. All12 original cases pass both sources;
their bodies, actions and28 assertion ASTs remain. Constructor inputs now retain
complete printed-front facts before native capture and detach mutable RAW data.
All15 source/runtime/system/native/resource checks pass, with physical release
at `2026-10-18T16:19:28.154473Z`. Three tested paths are integrated; all2400
selected backend files equal the executed candidate.

Earlier new-test cleanup and expected stock-coverage errors remain separate
ledgers. Genuine unregistered scene events still invalidate capture coverage;
no stock recapture, serializer or production-rule change was made. Full Jace
ability, back-face art, live browsers, whole-backend and Phase1 acceptance remain
open. See `transformed-jace-birth-prep.md`.

## Mini-Factory Full-Input Qualification

On October18 six whole modules pass all747 ordinary cases in741.25 seconds,
with all2241 phases passed and no errors or skips. The same baseline records
631 passes and116 new full-input failures, while all587 originals and44 new
independent controls pass both sources. Three fixture tables now retain58 full
official rows covering53 printings before the unchanged Factory helpers. No
production rules code changed and no116-Oracle-defect claim is made.

The candidate uses116 owned SQLite connections and52 self-pipe socket
constructors, with no connection repairs, unexpected IO or current-link attempts.
Full source/runtime/system and physical-closure checks pass; release is
`2026-10-18T14:53:53.401610Z`. Five tested paths are integrated and all2399
selected backend files equal the executed source. This is a bounded fixture
qualification, not original-stock expansion, live-browser, whole-backend,
Phase1 or release acceptance. See `canonical-mini-factory58-static-prep.md`.

The October18 [mass-exile operand repair](canonical-mass-exile-operand-prep.md)
passes20 cases in two whole modules after the same baseline records3 passes
and17 factual-fidelity failures. Both original cases and all five assertion
ASTs remain; the candidate passes in13.70 seconds with complete Final Judgment
facts and genuine native121-object stock. All2398 selected backend files match
the executed source after integration, and native/source/runtime/resource
checks pass. This is a bounded parser-fixture repair, not paid casting,
Farewell modal support, whole-backend, Phase1 or release acceptance.

## Shared Basic-Input Repair

The three shared helper births now supply full canonical Swamp/Plains before
the original Factory calls. Four whole modules pass64 cases in104.93 seconds,
after the same baseline records60PASS/4 full-input fidelity FAIL with all50
old cases passing. All192 candidate phases pass with14 owned SQL connections,
6 self-pipe socket constructors, no repairs or unexpected IO, and clean source,
runtime and resource closure. Physical release is12:29:46.872480Z on October18.
The five tested paths are integrated locally; no production rules change,
named-addition certification, whole56-group claim or Phase1 sign-off follows.
See `browser-basicbirth3-canonical-prep.md`.

## Completed Mixed Fixture Declaration

The separate seven-whole-module100-case declaration passes in114.82 seconds
on October18:73 event/release/sacrifice cases and27 player/planeswalker cases,
with all300 setup/call/teardown phases passed. It exercises56 owned SQLite
connections and28 self-pipe socket constructors, not pairs, without runner
connection repairs. Full source/runtime/system checks and resource closure pass;
physical release is `2026-10-18T12:11:32.782365Z`.

The current pytest helper's exact optional current-link attempt remains denied
and takes its genuine fallback. Separate accounting records that one bound
expected denial; no link permission or game/test assertion is relaxed. The25
native denial controls separately pass before the100-case execution. Fake-frame
protocol controls are labeled separately and are not native or game acceptance.

This qualifies the already-integrated event/player fixture changes, not the
whole backend, live browsers or Phase1. Shared basic births are separately
qualified above; named-card reductions and parser-fixture corrections remain.

## Completed Held Regression Declaration

The original20-whole-module declaration now passes all549 ordinary cases in
1584.39 seconds, on the same frozen current backend used for the separate183
fixture qualification. Original ordered identities and the2400-second bound
remain unchanged. All16 corrected Bolt owner cases, original60 cast/payment
cases, mana, creature-entry/copy and combat/sacrifice regressions pass. Source,
runtime and system hashes, native/private guards and owned-resource checks
remain clean; physical release is `2026-10-18T11:48:53.329485Z`.

This is one completed549 declaration, not an aggregate with separate runs or
whole-backend/Phase1 acceptance. The separately qualified mixed event/player100,
remaining positive fixtures, native browsers, measured AI work and release gates
remain required. See `cast-publication-alias-controls549.md`.

## Latest Local Canonical Fixture Qualification

On October 18 nine whole browser-fixture modules pass all183 ordinary cases
in122.93 seconds on the frozen current backend and qualified runtime. This
includes all57 new full-RAW controls, the whole30 stock module and all eight
unchanged source-authority cases in the inherited96. Original gameplay,
restore and privacy assertions remain. The first166PASS/17FAIL run is preserved;
its new test helper read the wrong native printed-name representation, now
corrected without a production rules change. Source/runtime equality, native
and private boundaries, ordered case identity and physical closure all pass.

This is fixture/serializer qualification, not live-browser, HTTP, full-backend
or Phase1 sign-off. Event/player100 and the original549 regression declaration
are separately qualified above. The delegated56 browser groups
and all other unproved release requirements remain open. See
`browser-inline26-canonical-prep.md` and `phase1-acceptance-current.md`.

## Latest Local CI Closeout Correction

The October 18 runner correction saves pytest's actual exit status before waiting
for diagnostic processes. It bounds shutdown of its owned pressure watcher,
output sink, progress reporter and logger, verifies process ownership before
signaling, and fails CI on forced or incomplete closeout without rewriting the
test result. A naturally failed progress reporter cannot be masked by a later
successful logger exit. Gameplay arguments, private-input handling and the
existing disk sampler remain unchanged.

Four whole stdlib CI-control modules pass all 66 checks on the isolated candidate
in 73.036 seconds, then independently on the local integration in 72.980 seconds.
Both declarations have zero failures, errors or skips, unchanged CI source and
equal owned-resource inventories. These are separate synthetic runner controls,
not backend game cases or a passing hosted CI run. The earlier six-hour
cancellation's cause remains unproven. On October 18 the user approved a new,
separately named native-test coordination lock. The old protected path remains
absent and untouched, all prior execution grants are void, and new reviewed
runs are serialized by exact lock identity. Pending fixture migrations remain
unverified until their actual whole-module runs complete. Phase 1 and release
acceptance remain open.

## Latest Local Casting Integration

The [two-line alias and entry correction](cast-publication-alias-controls549.md)
is integrated with its canonical RAW and verified regressions. Separate actual
runs pass eight new controls, 60 unchanged cast/payment cases, 16 corrected
native-plan owner regressions and 135 unchanged cases in seven whole neighbor
modules, including both HTTP bestow cases. The 135-case run has 405 passed phases,
16 owned SQL connections, clean native/private boundaries and actual physical
release at `2026-10-17T19:36:36.736261Z`. No aggregate pass, current hosted/backend,
remaining-payment-owner, native-browser, Phase 1 or release completion is inferred.

## Latest Published Browser And Fixture Checks

On October 17, exact published `83a0f359` completes its native Linux Chrome
job (`117379661177`) successfully, while its separate Brave job
(`117379661363`) fails. Both belong to run `39026925999`; neither outcome
qualifies the later uncommitted backend composition or native Firefox. The
Brave trace records an OPTIONS response-error callback followed by a second
`Fetch.continueResponse` returning `InvalidInterceptionId`. That observation
does not establish the underlying cancellation cause or a browser fix.
Allowlisted metadata records an empty enclosing control group for both jobs.

Verified public metadata and the completed Brave log are archived under
`diagnostics/ci/native83-CHROME-PASS-BRAVE-FAIL-ACTUAL-20261017-114447/`
in the project NFS archive. No protected backend trace is published as part of
this browser evidence.

The later [passive Fetch-order diagnostics](browser-fetch-causal-order-protocol.md)
pass all 287 mock protocol checks, including eight new controls and all 279
unchanged checks. The tested five-path change is integrated locally after exact
postimage comparison. It records bounded event/command/session ordering and a
post-failure delta without changing requests, continuations, assertions or
deadlines. The cooperative mock I/O fence is not native OS isolation. No new
Chrome, Brave or Firefox execution has occurred, and the underlying browser
failure cause remains unknown; this is diagnostic readiness, not a browser fix.

The separate ordinary CI run `39022655672` finishes unsuccessfully on the same
published source. Its frontend job succeeds, its browser job fails, and its
backend job is cancelled at 15:50:59 UTC after exceeding the execution-time
limit. Only the allowlisted metadata artifact was retrieved, not raw backend
logs or the protected trace. The nonfinal artifact retains 91,784 completed
phase reports: 30,521 passed calls, 19 failed calls and 82 skipped setups. It has
no terminal pytest exit or complete collection audit, so none of these counts
is a whole-backend pass. The failed calls map to browser frame, counter-fixture
birth and modal cost-view contracts. The later
[96-case fixture correction](canonical-browser-fixture96-current.md) passes the
retained original identities plus complete factual/source-admission controls,
closing the reproduced stale binding and fixture defects on that local source.
It is not a completed rerun of the hosted backend. Safe metadata is archived at
`diagnostics/ci/backend83-CANCELLED-SAFE-METADATA-20261017-mqy01hc1/`.

Separately, the [current canonical layer/copy/manual-mana component](canonical-layer-copy-manual191-current.md)
passes 191 cases in six whole modules on a frozen integration over `83a0f359`.
The [corrected cast-payment component](canonical-autocast-payment-current.md)
passes all 60 original checked-cast/manual-choice regressions, including the
four formerly failing automatic-cast cases, and separately all 249 and 35
original neighbor cases. The paid-prefix typing defect found by independent
review now has four failing-before/passing-after regressions and a complete
43-case owner/codec/reference pass. The corrected code is integrated locally;
its current 345-case combined attempt times out at 900 seconds with no final
passing count. The separate current-source declaration then actually passes
all 60 original cases in 182.61 seconds, retaining the original 300-second bound,
native/private guards, source/runtime/system preservation and resource closure.
Source/runtime preservation and owned-resource closure also pass for the
timed-out attempt; no gameplay or performance cause is inferred from it.
Remaining automatic-payment
owners and whole-backend verification stay open. These are distinct
source-specific results, not Phase 1 or release sign-off.
Final independent review additionally identifies two continuation-validation
defects: repeated reusable paid sources and same-color captured tap bonuses.
Six genuine both-seat regressions fail in the native validator before the
minimal correction and pass afterward in 38.26 seconds, with no fixture errors
in either final declaration. The reviewed correction and exact five test/data/
production postimages are integrated locally. The separate post-correction
60-case gate passes all 60 cases in 181.76 seconds under its original
300-second bound, with exact source/runtime checks and owned-resource closure.
The complete 549-case combined declaration finishes with 533 passes and 16
failures in 1,374.43 seconds, with no errors or skips and verified source/runtime
preservation and physical closure. All failures are in the new independent Bolt
setup before casting: the seeded card is already in hand, not in the library.
A test-only correction retains its native hand object and all 16 cases' later
payment/target/restore/privacy/replay assertions. That whole module then runs
and retains 16 failures in 96.04 seconds at the later expected red-pool amount,
after reaching a genuine pause. Native-plan observations must distinguish a
different selected plan from a payment defect; no production fix or weakened
oracle is inferred. A later eight-case publication declaration records four
genuine Bolt restoration-cache failures after payment and four NEW Prototype
setup failures caused by paid Salves legitimately changing public observation
facts. The latter do not qualify a Prototype publication defect. No production
alias fix or passing larger union is claimed. Both earlier failed declarations
are preserved, not relabeled as combined acceptance.

The [combat/sacrifice fixture migration](canonical-combat-sacrifice-current.md)
also passes its complete 80-case component after nine meaningful fidelity
failures on the unchanged baseline. It is integrated locally without changing
original assertions or production code; a larger combined result is not inferred.

The [canonical mana-system migration](canonical-mana-system-current.md) then
passes all 118 cases across its two whole modules, retaining all 37 original
tests and 175 assertion ASTs. All nine test/data postimages are integrated
locally. This closes another bounded positive-fixture batch, not the other
fixture migrations, literal Phase 1 scope or a combined current-backend result.

The later published [`022758e6` browser job](current-022-browser-ci.md) and
frontend job both succeed. Its backend job remains a separate running attempt
at the recorded observation. This is the configured hosted compatibility lane,
not native vendor qualification or proof that the older aborted-read cause was
fixed. Remaining Phase 1 work and release acceptance remain open.

Exact [`79e215fb` backend CI](current-79-hosted-backend.md) subsequently succeeds:
29,420 passed calls and 82 setup skips among 29,502 unique identities, plus 111
separately counted passing subtest reports. Its unchanged Phase 1 source paths
are byte-identical to `5763e072`; its whole-source result is not transferred to
later rules, fixture or browser changes. Literal Phase 1 scope remains open.

Exact `0c4129f5` completes frontend and the configured generic browser CI:
all 45 ordered stages and 501 PASS banners are independently reconciled, with
all 919 original assertion-call sites preserved. Its backend job remains a
separate acceptance run; the existing no-sandbox CI mode is not native vendor
qualification. See [the source-specific result](current-0c-browser-ci.md).

The later exact `b7201869` generic browser job also independently completes
45 ordered stages and 501 PASS banners, with the same 919 assertion sites.
Its backend remains a separate running acceptance attempt at that checkpoint;
the result is not transferred to subsequent code changes. See
[the later terminal evidence](current-0c-browser-ci.md#subsequent-b720-checkpoint).

The subsequent canonical damage/life composition passes 1,224 ordinary cases
in 62 whole modules on the fresh locked release runtime, including all 759
earlier retained identities. It closes the scoped qualified-prevention and
fixture gaps, not the remaining Phase 1 requirement or full release. See
[the combined verification](task13-damage-life-coupled1224-current.md).

The following library selector correction passes one 66-whole-module cohort of
1,254 cases, including every preceding 1,224 identity. Complete printed `*`
power is derived from its real library-owner context; unresolved power remains
ineligible. This is not a new HTTP or hosted-backend certificate. See
[the exact selector evidence and retained intake failure](library-reveal-dynamic-power.md).

The subsequent test-only counter-target composition passes 1,303 ordinary
cases across 71 whole modules, including every preceding 1,254 identity.
Canonical Counterspell, Stifle and Negate inputs retain the original tests'
actions and assertions; production code and the shared counter helper remain
unchanged. This advances Phase 1 fixture cleanup, not full release acceptance.
See [the complete declaration and limits](canonical-stack-target-fixtures.md).

The next [canonical stack-copy composition](task13-stack-copy-main-binding-protocol-fe026.md)
passes all 1,399 cases in 74 whole modules, retaining the previous 1,303
identities and every original stack-copy action/assertion. The earlier 15
intentional-symlink fixture denials are preserved as a failed harness ledger;
the reviewed finite correction reruns every case successfully. Other fixture
families and complete Phase 1 acceptance remain open.

Later `8d715442` browser CI fails its unchanged held-response assertion amid
an aborted POST and script-initiated reloads; the initial cause is unproven.
Published `5763e072` serves prebuilt development assets, retains StrictMode and
passes its genuine browser replay prerequisite: two renders, two effect mounts
and one cleanup. Complete local frontend tests, production build, lint and both
shell-wrapper controls pass. Its hosted browser job nevertheless fails the
same held-response assertion: the POST aborts after 37.652 milliseconds, with
no observed WebSocket or post-action navigation events. HMR is therefore not
necessary for that failure; the actual cancellation cause remains unknown.
The Officer runtime proof is not reached. See
[the exact change and limits](development-browser-runtime.md).

## Current e4 Offline Check

Exact `e4f797e6` passes a fresh cold-start probe for all 155 shipped canonical
identities with no network, followed by all 73 original warm cases in eight
whole modules on the same database/cache. Source and the exact restored locked
runtime remain unchanged; all lifespans and owned resources close. See
[the current-source execution and limits](current-e4-offline-assets-cold-warm.md).
Its generic browser CI also independently matches 45 ordered stages and 501
PASS banners. These are distinct checks; the latest full hosted backend,
remaining Phase 1 fixture scope and complete release are not declared complete.

## Canonical Fixture Composition

A later rules/event fixture batch over `e4f797e6` passes all 168 cases in nine
whole modules, retaining all 112 original identities and 48 strict factual
comparisons. One isolated Fire // Ice test correction asserts real split faces
instead of invented modal behavior; the other 363 assertions remain exact.
This uses the older recorded test environment and does not sign off Phase 1.
See [the sources, adaptation and limits](task13-rules-events-e4-current.md).

The subsequent fresh locked-runtime composition retains both the earlier
591-case roster and this 168-case batch: all 759 ordinary cases in 39 whole
modules pass in 65.60 seconds. Exact reference identities and JUnit agree;
source/runtime and native denial/closure checks pass. This is not merely a sum
of older reports, nor the entire hosted backend or Phase 1 acceptance.

The separate Firefox request-collector fix passes its four-module, 142-case
mocked-protocol declaration after a reviewed cleanup-ownership correction.
Its normal CI script now includes the new module and independently passes all
141 cases in that three-module command. Native Firefox remains unqualified.
See [the exact protocol scope](firefox-fetch-collector-private-preparation.md).

One fresh source-only composition over `672ae625` passes 591 ordinary cases in
30 whole modules, including the preceding 370 regressions, Sheoldred16, AI166
and cast-choice39. All original AI/cast assertion ASTs remain; two invalid
lethal-test setups now use funded main-phase engine offers, with actual checked
payment and damage controls. Production and frontend behavior are unchanged.
This is a qualified fixture cohort on the recorded older test environment,
not whole hosted CI, current hash-locked dependencies, Phase 1 or RC. See
[the exact source, corrections and limits](task13-ai-cast-coupled591-current.md).

## October 16 Sandboxed Vendor Checkpoint

Exact `cdba5196` subsequently completes both native Linux Chrome and Brave
jobs. Each independently matches 45 ordered stages and 501 PASS banners with
the sandbox enabled, actual source/runtime preflight and an empty enclosing
control group after exit zero. Parent reconciliation verifies both bounded
metadata artifacts and their source hashes. The same-source generic browser
success below remains a distinct no-sandbox result. Backend CI is still
pending; Firefox, LAN/trust, AI strength and full release remain open. See
[the exact vendor evidence and limits](current-cdba-browser-ci.md#separate-sandboxed-chrome-and-brave-result).

## October 16 Generic Browser Checkpoint

Exact `cdba5196` completes frontend and the configured generic browser job.
Independent log/source reconciliation verifies all 45 ordered stages, 501
PASS banners and preservation of 919 original scenario assertion call sites.
These are different counts, not interchangeable test totals. The backend job
remains a separate running acceptance attempt at this review. The generic
job's existing no-sandbox mode and zero configured native Firefox input flows
do not qualify the sandboxed vendor matrix or all browsers. Historical failure
causes remain unknown. See [the exact evidence](current-cdba-browser-ci.md).

## Published Backend And Latest Browser

Exact `b443db8a` completes the whole CI workflow. Independently reconciled
backend metadata accounts for 29,068 passed calls and 82 setup skips across
29,150 unique nodes, plus 111 separately counted passing subtests. The retained
899 Phase 1 component cases and all five corrected historical guards pass.
Newer `7d2d77bd` separately completes frontend and the configured generic browser
job, with all 45 ordered stages and 501 PASS banners; its backend remains a
separate acceptance run. Neither result certifies native Firefox, deployment,
measured AI strength or the complete release. See
[the source-specific checkpoint](current-b443-complete-ci.md).

## Focused Native Firefox Checkpoint

The sealed `8c44f0f7` packet passes actual Firefox 158 trusted input, native PNGs
and registered owned-stop closure, with unchanged source/runtime pins and no
new sandbox flags. This is a focused native milestone, not the full 45-stage,
68-program browser suite or release acceptance. See
[the actual execution and remaining boundaries](firefox-native-ui-input.md).

## Firefox Native Gesture Component

The explicit Firefox keyboard/pointer interface passes the two-module,
121-case protocol/driver declaration, including corrected timeout cleanup.
Chromium command paths and existing UI assertions are retained. This does not
certify the actual Firefox build or the full application suite. See
[the gesture and two-phase cleanup boundaries](firefox-native-ui-input.md).

Exact published `bca3ebd4` also completes generic browser job `116388037467`
in run `38724848722`: independently reconciled 45 ordered stage headers and
501 PASS banners from the unchanged 68-program launcher. Its full banner
stream matches the preceding verified reference. No backend log or protected
trace was fetched. The generic job retains its existing no-sandbox mode; this
is not new native Chrome/Brave/Firefox or whole-backend qualification.

The latest exact `2d106588` backend metadata matches all 899 retained Phase 1
component cases to passed setup/call/teardown records, with all 1,986 archived
backend source files independently byte-matched. Its whole run still has five
historical repository source-guard failures. Their finite test-only correction
passes all 108 cases in seven whole affected modules, including real cold HTTP
restarts and mutation rejection. Production and original JSON contracts are
unchanged; new whole hosted acceptance and the literal Phase 1 specification
decision remain open. See [the updated checklist](phase1-acceptance-current.md).

## Firefox Protocol Component

The screenshot/bodyless-204 extension passes its full two-module, 94-case
Firefox declaration and the complete frontend test/build/lint chain. This is a
reviewed protocol component, not native Firefox or whole-application browser
acceptance. The keyboard, pointer, capability and external ancestry holds
remain open. See [the exact component boundary](firefox-screenshot-bodyless-204.md).

## Verified 2d106588 Browser Checkpoint

Exact `2d106588` completes the full configured generic browser job and both
native Linux Chrome and Brave suites. All three independently match 45 ordered
stages and 501 PASS banners from the 68-program launcher. Both native vendors
retain enabled sandboxes and verified closure. The current hosted backend job
is separate and is not certified by these results. See
[the exact source and acceptance boundaries](current-2d-browser-acceptance.md).
The earlier response-loss causes remain unproved; Firefox/LAN/AI/full release
requirements remain open. The separate
[95aa backend checkpoint](current-95aa-complete-ci.md) qualifies the earlier
cache-recovery source, not the later model/repository corrections.

## Current Native And Generic Browser Boundary

Published `4297ed8059f56bc8e8a95379e46ca992bf19853e` completes both secure native
Chrome and Brave whole browser suites: 45 ordered stages and 501 PASS banners
per vendor, with enabled sandboxes and verified closure. Its separate generic
browser CI job fails in response-loss recovery; the old empty response trace
does not establish the runtime cause. The following bounded diagnostic change
preserves deadlines and native actions while observing request/ACK, UI,
canonical-revision and actual-browser-identity boundaries. See
[the exact outcomes and limits](browser-4297-response-boundary.md).

Phase 1 also has a reproduced Unicode name-identity defect and a reviewed
repository correction, rather than only UI work. See
[knowledge identity](knowledge-unicode-name-identity.md) and
[the unsigned Phase 1 checklist](phase1-acceptance-current.md).
Neither these components nor the native passes certify the full release.

## Native Browser Checkpoint: 2026-10-15

Published `014263f8` completes the secure native Chrome whole browser suite:
45 ordered stage headers and 501 observed PASS banners, with the sandbox
enabled and the enclosing control group empty. Brave now passes its actual
native startup/identity/sandbox checks, but fails later in match-creation
recovery with `Invalid InterceptionId`. The standard browser and frontend jobs
pass; backend CI is still active at this checkpoint. See
[the exact source and unresolved boundary](native-browser-014263-progress.md).
Firefox transport integration is a separate tested-code component, not native
Firefox or RC acceptance. All unproved release requirements remain open.

## Published CI Checkpoint: 2026-10-15

Published `92a59e11` completes backend, frontend and the configured CI browser
job successfully. Exact backend accounting is 28,357 passed calls and 82
recorded setup skips across 28,439 collected nodes; 81 passed subtest reports
are separate. No failures, errors or missing records occur. See
[the exact terminal evidence](current-92a-complete-ci.md).
Newer local changes still need CI; named native browsers, deployment, measured
AI quality and the full original release requirements remain open.

## Latest Reviewed Composition: 2026-10-13

The final reviewed backend composition now passes 2,998 ordinary cases in 82
whole modules, with zero failures/errors/skips and unchanged source/protected
input. Current-source HTTP separately passes 18 cases with six cold restores;
the complete frontend test/lint/build chain passes. The unchanged zero-argument
configured browser gate completes in 2,263 seconds, including all original
BO3/recovery/Officer/Cathar programs; its earlier failed fixture and aggregate
timeout runs remain separate. This does not qualify built HTTPS/LAN deployment
or arbitrary-card mechanics. Published c259's hosted backend lacks test metadata after platform disk
exhaustion. The native matrix ends incomplete: 100 resolved series and ten
resource-limited series, exit 3. No qualified learned data or RC1 claim follows.
See [the latest exact boundaries](current-c259-reviewed-composition.md).

The isolated reviewed composition over `c2590095` passes 2,553 ordinary cases
in 70 whole modules, with no failures, errors or skips. A separate natural BO3
run completes six games in both seat orientations and nine actual different-card
sideboard swap units. This closes the bounded natural-sideboarding smoke gap,
not measured AI strength or all original release gates. The whole human-action
browser program exposes a synthetic hybrid-payment stock mismatch after its
Saga segment passes; the fixture-only correction requires integrated browser
acceptance. Current-source HTTP, final hosted CI, genuine terminal matrix data,
matched quality comparisons and the remaining original gates stay open. See
[the exact acceptance boundaries](current-c259-reviewed-composition.md).

## Current Checkpoint: 2026-10-14

Release priority is Linux first, with Chrome, Brave and Firefox all required.
Windows and macOS remain subsequent targets, not removed requirements.

The next fixture-binding component passes all 354 tests in nine whole modules,
with no failures/errors/skips and unchanged source/runtime. All 128 serializer
children close; independent external checks verify 75 existing database,
backup and lock files quiet. The original nine SQL-policy failures remain in
their failed ledger. See [the full scope](current-fixture-binding-transitions.md).

Same-host assigned private-interface HTTPS now passes 537 observed native checks
on its exact `3f512cd0` source, preserving all 71 check callsites. This does not
qualify remote LAN clients, Chrome/Brave/Firefox trust or a clean-machine install.
Four isolated native Firefox controls separately pass: normal and opaque
first-script interception, the original ready/go path, and refusal after
genuine intercept removal. The native child exits zero; the external supervisor
retains HOLD for unobserved process ancestry. All observed identities and owned
profile handles close. These synthetic controls are not the full application
browser gate or current-source Firefox acceptance.
The full110 `2b9f3a60` matrix is terminal with 104 resolved and six resource-limited
series; the original 520-case A/B run completes 442 cases with 78 unavailable.
Both retain their full denominators and remain incomplete, source-specific data,
not whole-current-source or AI-strength certificates.

The Linux operator's optional private-IPv4 configuration now passes real native
adaptation/validation, and its default loopback completes the original full
HTTPS/restart program with 541 observed checks and unchanged assertions.
This is not an assigned-LAN, browser-trust or clean-machine certificate.
The selected-mana, keeper and selection/Suspend fixture repairs have separate
55, 125 and 177-check component evidence; the last includes one private witness,
not an additional public test. Their combined current-source acceptance remains
a distinct run, not a sum of these counts: the fresh nine-whole-module declaration
passes all 356 public cases plus nine subtests in 460.28 seconds, with unchanged
source/runtime and all 184 serializer children closed. The separate public
operator copy passes its 49 configuration cases and 12 inventory controls. See
[the composed fixture scope](current-composed-fixture-acceptance.md),
[the operator scope](linux-private-lan-bind-prep.md) and
[keeper fixture scope](keeper-fixture-birth.md).

The latest counter-fixture/cold-restore component passes all 153 cases in four
whole modules, preserving every original assertion and completing both real
cold HTTP workers. Its exact `50f9e58b` plus test-only source, native resource
closure and private evidence boundaries are recorded in
[counter acceptance](current-counter-fixture-cold-acceptance.md). The private
reference bank separately completes 104 checked outcomes on `a9431b12`; the
original 520-case A/B comparison remains incompletely executed and unscored. These are
source-specific components, not a current whole-backend or RC1 certificate.

Published `837bf513` completes frontend and browser CI, but its protected backend
actually fails: all 26,969 collected nodes are accounted for, with 26,748 passed
bodies, 139 failed bodies and 82 setup skips. No missing or duplicate phases or
metadata errors are reported. The next reviewed isolated composition passes
2,147 ordinary cases across 54 whole modules, including all reproduced repair
families; final hosted qualification remains required. See
[the exact current composition](current-837-ci-repair-composition.md).

Final-source sideboarding HTTP/cold acceptance, naturally played deliberate BO3
swaps, genuine terminal matchup data, measured quality comparisons and the
remaining original Gates 1--3 are still open. This is not RC1 completion.

## October 12 Source-Specific Checkpoint

Published `3a7db1e2` passes the complete configured frontend, browser and
protected backend CI workflow. Sanitized metadata accounts for all26,173 nodes:
26,091 passed bodies, 82 setup skips, and 15 separately passed subreports, with
zero failed bodies or incomplete/duplicate phases. See
[the exact CI checkpoint](current-3a7-complete-ci.md). The earlier pending and
failed entries below remain historical evidence for their own source pins.

This does not complete the original project or Gates1--3. Current-source manual
full-game/LAN/accessibility/soak acceptance, broader rules coverage and measured
AI strength remain open. The terminal-draw/allocation increment has independent
NEW36 and separate unchanged HTTP/combat86 qualification, not hosted qualification
yet; see [its scope](ai-terminal-draw-and-allocation.md). Additional cold HTTP
episodes and the unscored decision-quality benchmark remain separate work.

The five phases in `docs/plans/2026-09-09-ai-knowledge-base.md` describe an AI/data
subproject, not the entire application. Neither commit counts nor passing test
counts provide a calibrated total-project completion percentage.

## Earlier Source-Specific Checkpoints

Published `25ef55ea` passes frontend and the whole browser job in run38175740307.
Its protected backend job remains active at this checkpoint; no backend pass
or failure count is inferred. The preceding `6df6811b` also passes frontend and
browser in its own run38171288236. The earlier `a3694abc` backend fails with a runner
disk-exhaustion annotation and no uploaded result artifact. The one-option
scratch-retention correction passes the complete128-check CI-script suite.
See `ci-backend-scratch-current.md` for its bounded retention limitations.

The next reviewed two-target blink/copy/entry-counter/AI composition passes all
363 cases in 14 whole modules, 81.29 seconds, exit 0. It includes true paid API
actions, both-seat public AI materialization, partial/all-illegal target resolution,
copy identity, private entry choices, incoming land-type effects and post-batch
Saga collection. See `ghostly-flicker-batch-current.md`.
Separate test-only HTTP runtime archiving passes 21 independent parent pure
checks. Its real worker whole78 retains eight preexisting strict legacy restart
failures; unchanged original16 independently reproduces those same eight.
The separate reviewed restart follow-up preserves raw comparisons and explicitly
proves owner-epoch rotation. Its final current-source parent cohort passes all
20 cases in both whole HTTP modules; all 113 pure contract/cleanup controls pass
separately. The old failed ledgers remain immutable. See
`legacy-restart-epoch-current.md` and `terminal-http-fixture-lifecycle-current.md`.
These component counts are not
a summed backend result. Hosted qualification, expert-AI quality and all original
release gates remain open; protected input and assertion policy are unchanged.

Current infrastructure follow-up: published `1f08a6ca` passes hosted capacity
admission, metadata-reporter checks and frontend CI in run `38128147774`.
Full backend and browser jobs were still running at that checkpoint. The prior `ed3bf11f` admission
stop occurs before any backend tests and is not a gameplay-failure result.
See `ci-backend-sdk-timeout-current.md`. Full release is not complete.

The next test-only combat fixture correction preserves every original assertion
and strict runtime restore guard. Its whole 152-case component cohort passes;
the parent's fresh current-source whole 152-case cohort also passes.
Separate qualification verifies all 92 unchanged discard-history cases pass
with the existing AI consumer patch; there is no new production branch.
The current trigger compilation/self-trigger family passes all 119 unchanged
cases, with two new focused paid-entry forwarding regressions qualified separately.
See `ci-training-combat-fixture-current.md`. These counts are not a summed
backend or measured expert-AI result.

A separate Fable fixture follow-up explicitly injects a forged continuation
instead of indexing a deliberately private field absent from public views.
All original assertions and production privacy guards remain unchanged. The
known-deck/Fable/linked-discard whole group plus four new controls passes all
152 cases. This is a different cohort from the combat checks, not an aggregate
backend result; full hosted qualification remains required.

Current follow-up: published `b0880389` passes remote frontend and whole browser
CI. Its run `38125893436` is still executing the protected backend job;
no backend pass is inferred. The next reviewed batch preserves accounting and
stack guards while repairing five accounting fixtures and three declared-stack
fixtures, with separate 217-pass and 57-pass component gates. One private AI
continuation consumer fix passes 107 checks with its original 82 tests unchanged.
See `ci-accounting-stack-contracts-current.md`; these are not a summed backend
or expert-AI result. All original release requirements remain unchanged.

Current CI update: 2026-10-11. Published `1a8e0869` passes the original whole
remote frontend and browser jobs. Its protected backend job `114341798370`
in run `38095963507` completed with failure at `2026-10-11T03:06:33Z`.
Its sanitized artifact accounts for all 25,682 collected nodes: 24,733 passed
test bodies, 327 failed test bodies, 540 setup failures and 82 setup skips.
There are no missing or duplicate phases or metadata-export errors. These are
phase outcomes, not independent bug counts. Runner-capacity admission and
metadata-reporter checks pass; backend qualification remains incomplete.
See `ci-1a8-backend-terminal-current.md` for observed failures and scoped repairs.
The follow-up combines reviewed legacy-retention/compiler/stack/land fixture
repairs, two unknown-stack guards, the existing land-rejection ordering and
privacy-safe public failure locations. Separate component gates pass 119, 201,
304, 142 and 289 cases; the final observer/exporter suite passes 124 checks.
These are not a summed full-backend result. The final protected CI and all
unproved original release requirements remain required.
The preceding `dfdd121e` backend run failed with platform disk-exhaustion and
runner-failure annotations and no sanitized result artifact. This does not
establish a gameplay failure count or a backend pass. Capacity remediation is
not whole-suite qualification. All unproved original requirements remain open;
`ci-dfdd-current-status.md` records the earlier source-specific history.

Current native Suspend update: 2026-10-10. The original whole opt-in HTTP module
passes all ten cases in 52.25s, including both seats and two real cold restarts.
Its scoped source is published `58ab2881` plus the two-line test-fixture reload
correction; original assertions and clocks remain unchanged. Source/dependency
equality and actual production-first closure are verified. Seven new pure helper
regressions pass separately. This closes that bounded native cohort, not full
backend CI, strategic AI or release Gates 1--3. See
`suspend-native-http-current-acceptance.md`.

Current verified browser update: 2026-10-10. Published `58ab2881` passes its
original whole zero-argument remote browser job and frontend CI. All 45 ordered
stage banners and 67 invocations complete, with 497 passed checkpoints, not
497 pytest tests. Both-seat cost payments, recovery/restart, three natural BO3
modes and the original later interactive/Officer/Cathar programs pass. The
local run interrupted by the host reboot has no terminal certificate and is
not relabeled as this remote result. Tamiyo P/G is player-one-only; human BO3
uses 60-Island opponents; interactive APIs are substituted. Protected backend
CI, other unproved native acceptance, unscored AI quality and original release
Gates 1--3 remain separate. See `browser-58ab-current-acceptance.md`.

Current browser-harness follow-up: 2026-10-10, over `9ce7e1fc`. Its actual remote
browser job stops before seat two's Bone Shards cast with a stale seat-one view.
The independently reviewed correction reuses existing v2 fixture identity,
revision and idle checks, without changing any original action, assertion or
clock. Eleven actual-script regressions reproduce eight failures, then all pass;
the parent complete 46-entrypoint frontend chain, lint and build exit zero on
an owned existing dependency copy. Exact remote callback ordering remains
unobserved. Full current browser and protected backend CI are not inferred from
these checks. See `browser-cost-handoff-current.md`; all original release gates
and unscored AI-quality requirements remain open.

Current caller follow-up: 2026-10-10, over published `b7067d70`. Its actual
whole-browser run stops before Tamiyo's cast offer because three callers pass
legacy supertype labels to the strict card-type query. The minimal caller
projection preserves that strict API and passes all 254 focused cases, including
34 new regressions and the original 102 Jailer cases. The independent native
34-module union completes 805 passes and ten unchanged opt-in skips, retaining
the entire original 781-case ordered prefix. Source/dependency equality and
actual native closure are verified. Whole-browser, protected-CI and those opt-in
HTTP cases are not inferred from these components.
Later browser programs are unreached in the failed run. See
`spell-type-caller-current.md`. Original Gates 1--3 and AI-quality requirements
remain unchanged.

Current candidate update: 2026-10-10, over `c1057647`. Reviewed typed graveyard
queries and Reanimate continuation, two explicit historical fixture corrections,
call-scoped audit canaries and the Cathar launcher-origin correction are applied.
The complete frontend chain, lint/build and bounded canonical component checks
pass. The same 33-module native union now passes 771 cases with ten unchanged
declared opt-in HTTP skips under a backup-call-only diagnostic observer. Exact
781 nodes, source/dependency equality and native closure are independently
verified. The earlier 770-pass/one-backup-error attempt remains historical and
its cause is unknown. Final whole-browser/protected-CI and opt-in child HTTP
qualification remain pending. See
`jailer-reanimate-and-cathar-current.md`. No quality labels or benchmark quotas
were reset, and every original release requirement remains open where unproved.

Current update: 2026-10-10. Published `38e43cd5` passes the remote frontend job.
Its browser run passes recovery, copied Helix/Drain controls and natural AI,
human-vs-AI and human-vs-human BO3, then times out waiting for
`window.interactiveFixture` in the separate interactive-preflight program.
Its existing fixture module is tracked, but its HTML entrypoint is absent;
Vite falls back to the normal app. No checkpoint in that program passes.
The corrected cleanup exposes this primary error rather than masking it.
The old `eb8d8805` cleanup failure remains a separate historical ledger.
The entrypoint repair now passes independent parent execution of the complete
44-entrypoint frontend chain, lint and build, with its original fixture and
browser clocks unchanged. Actual native preflight, complete browser and
protected backend CI are not yet qualified. See
`interactive-preflight-entry-current.md`.

The reviewed preflight cleanup patch passes eleven actual-driver VM regressions
and the parent's complete 43-entrypoint frontend chain, lint and build, retaining
the entire original gameplay body and 42-entrypoint prefix. No browser deadline
or assertion changes. Actual native preflight remains pending; see
`interactive-preflight-cleanup-current.md` for the correction and preserved
failed/setup ledgers.

The current isolated H1/strict-H2 operator gate passes all 547 observed check
instances with verified CA/hostname rejection, authentication/media routing,
real restart and production-first disposal followed by external native closure.
These are repeated check instances, not 547 independent tests. Its complete
captured public source matches `eb8d8805`; the retained built assets and cached
dependencies are separately pinned, not a new clean-install/build certificate.
See `caddy-operator-current-acceptance.md` for source, evidence and limits.

The 13-style benchmark's quality evaluation remains incomplete. Its first
mechanical attempt accepts 134 of
135 executed rows before a root cap; the second accepts 233 of 234 executed
rows before the cumulative global quota, leaving 26 rows unexecuted. The full
2,048 native entries and 369 chooser events preserve prior prefixes. Neither
partial run establishes independently measured AI strength. The separately
authorized third whole-matrix attempt now accepts all 260 original ordered
rows, with twenty rows per style and 130 per seat. It preserves the original
ledger and charges 824 native entries, taking the cumulative total to 2,872
with 629 chooser events. All quality labels remain unscored; the two hidden
variants currently use degenerate inputs rather than meaningful identity swaps.
See `decision-quality13-legality-current.md`. The original three release gates,
expert-AI and LAN/deployment/manual acceptance remain open.

Earlier `71099923` passes 2,029 checks in 51 whole backend component modules,
preserving the original 1,995-case ordered prefix. The BO3 driver repair retains
every gameplay assertion and clock, and its four actual-script regressions and
configured frontend test/lint/build chain pass. See
`human-bo3-readiness-current.md` and `devotion-entry-precedence-current.md`.

Earlier checkpoint: 2026-10-09. Published `bf6731c` established
complete printed-body admission and loyalty execution, with 823 passing checks
across 22 whole modules and a separate 179-pass resolution/entry cohort.
Its 400 original corpus/consumer cases pass unchanged; ten historical malformed
loyalty fixtures were explicitly strengthened to verify the earlier cast
rejection as well as activation atomicity. See
`complete-body-rules-composition.md` for the exact source and historical ledgers.

The current locked dependency advisory refresh returns no affected packages
among 242 queried versions. This is a dated database result, not installation,
deployment or application-security certification. The subsequent current-source
loyalty entry/public-emblem composition passes 1,003 gameplay checks plus complete
frontend test/lint/build in published `9d519b5`; its generated-media wrapper diagnostic is retained
explicitly. See `loyalty-entry-emblems-current.md`. The original 50-episode built
browser cohort now passes on `d65791a`, including three natural BO3 series;
see `current-d657-native-browser50.md`. Every supported browser action,
arbitrary-card semantics and expert AI remain open. Earlier component source
pins remain individually recorded below; their passes do not automatically
transfer to the latest combined source. Overall release remains unfinished.
The requirements in `plan.md` are unchanged; component passes below are not a
substitute for qualification of the final combined source.

## Verified Components

The separate current cold-restart fixture increment passes all 704 cases in
seven whole modules, 702.88s, with native and read-only child closure verified.
All 700 original node identities and 131 assertions remain, all fourteen
integrated postimages match the executed source, and no production ownership
code changes. Actual bootstrap is constrained to the native owner-epoch change
in this job-free cohort, rather than pretending the persisted raw bytes stay
unchanged across startup. Historical setup failures remain visible. See
`ci-cold-native-restart-current.md`. This is not a summed union with the
1,061-case gate or a protected-trace/full-release certificate.

The current copy/loyalty and public replay-parity increment over `44b07b45`
passes all 1,061 cases in 39 whole modules, with no failures, errors or skips.
It preserves all 43 original Oracle tests, 172 assertions and 53 explicit
Oracle inputs, and all 75 assertions in the four public parity modules.
The corrected native lowering retains extended programs for non-native numeric
spellings. Source hashes and native closure are verified. Historical setup
failures remain archived; the protected private trace is not locally read or
publicly committed. This bounded gate does not close full backend/browser or
Daretti support. See `ci-copy-public-parity-current.md`.

The subsequent test-only diagnostics/admission increment over `9f7c7c13` passes
163 checks in nine whole modules. Its separate seven-module pure cohort passes
147 checks with parent/child SQL and sockets denied; native ambient-state
composition passes sixteen cases with an existing unopened source sentinel.
All 291 original assertions and decorators remain intact. Native ownership and
production guards are unchanged, and failed teardown retains fenced bindings
until quiescence rather than redirecting work to ambient state. This is bounded
fixture qualification, not complete backend or release acceptance. See
`ci-pure-native-admission-current.md`.

The bounded loyalty/HTTP/search composition over `d4d6b475` executes all 1,069
cases in 28 whole modules: 1,063 pass and the same six pre-existing Oracle
copy/loyalty cases remain strict failures, with no setup errors or skips.
The forty new Jace and eighty HTTP cases pass, as do full frontend test/lint/build.
The browser search assertion now preserves redacted match-state options and
checks the actor's existing legal-move view instead. Actual-script mock-CDP
regression evidence is not a mounted Chromium pass. Native resources close and
source hashes remain unchanged; current full CI and release qualification are
still open. See `ci-loyalty-http-search-current.md` for the exact scope,
owned-file limitation and preserved histories.

The current public inventory guard explicitly reviews the added emblem,
loyalty-permission and retained-control fields instead of only refreshing schema
hashes. Empty defaults and legacy omissions are covered; nonempty or unknown
context stays fail-closed. Three whole modules pass 332 checks in 124.03s on
`512630af` plus the exact inventory patch, with all source hashes unchanged and
no SQL/socket attempts. Both original modules and their assertions are unchanged.
This is bounded pure inventory/combat qualification, not full CI, browser,
arbitrary-context coverage or expert-player strength.

The `230c435c` workflow passes frontend and reaches the multiple-block browser
episode after passing devotion. Its seat-2 browser failure exposed test
readiness, not a demonstrated rejected block: `App.mutateMatch` clears legal
controls before the HTTP commit. Five combat scripts now poll the existing
API revision and wait for idle while retaining all 38 original assertions.
The actual automation regression fails with empty blocks before the correction
and passes afterward; full frontend tests, lint and build pass on the candidate.
This is orchestration evidence only. Remote Chromium and the complete backend
suite remain release requirements; the preceding component passes do not close
the full-release checklist.

The subsequent `f64ba88b` configured frontend job passes. Its browser copy
continuation failure is traced to manual fixtures missing native stack-kind
metadata, not permissive engine admission. Five fixture producers and their
explicit helper hash pin are corrected; a fresh 23-whole-module pure union
passes 447 checks in 171.09s with unchanged source and no gameplay I/O.
Six fixture-contract checks fail before correction and pass afterward. The
full corrected remote workflow remains pending; see
`browser-native-frame-fixtures.md`.

The `c0528c8e` frontend job passes; its earlier table-v2 browser flow retains a
legitimate second scry choice after the old readiness predicate reports success.
The corrected test completes that choice and gates fixture switching on idle,
committed, exact rendered identity. Current helper/navigation checks, native
scry continuation, typecheck and full configured source lint pass. Full remote
browser/backend acceptance remains pending; see `browser-fixture-handoff-ci.md`.

| Component | Observed evidence | Qualification boundary |
| --- | --- | --- |
| Granted-target, attachment AI and loyalty announcement composition | Surgical composition over `8b56b3a`: fourteen whole backend modules / 265 passes in 154.86s with native closure, including the shared opaque-conditional simulation frontier and unchanged productive-equip assertions; actual loyalty handler20/backend replay20 and full configured npm test pass; unchanged frontend lint, types and build pass | Controlled pure/component evidence, not mounted browser, natural-match, generic full-card or expert-AI certification. Original Tibalt4 and historical resource/setup/AI-counterexample ledgers remain strict and visible. See `granted-target-ai-loyalty-current.md` |
| Original built browser full50 | Immutable `d65791a`: all 50 original ordered episodes complete in 1,149.532s with wrapper zero, raw success/closure and independent owned-resource closure. Paid40, recovery3, origin4 and three natural BO3 series include both human seats versus AI | Declared component only, not every supported action, expert AI, fresh install, later engine changes or deployment. The original assertion count is not a separately logged node count; old failures remain immutable. See `current-d657-native-browser50.md` |
| Native browser empty human windows | Two acceptance helpers corrected over `0483ef0`; lasting actual-source 50 checks reproduce eight baseline mismatches and pass after correction. Separate built-App boundary4 passes both-seat empty/actionable cases in 16.675s with actual HTTP/revision evidence and physical closure | Automation correction only; the later original full50 supplies actual natural actor-loop evidence. The earlier full50 seat2 failure remains historical. App/backend/driver unchanged. See `native-browser-empty-human-windows.md` |
| Actual AI copy choices | Exact `a53e76a` plus one NEW test: three whole repository modules / 52 passes in 28.50s, wrapper zero, unchanged paid24/boundary16 and complete native closure | Controlled public choices, counterfactuals and hidden-identity swaps only; no policy change, natural-game strength, all-copy or release claim. First disk-floor wrapper failure remains archived. See `ai-force-copy-choices-current.md` |
| Ordered noncreature copy choices | Composition over `1a73e6b`: same 35 whole modules / 1,129 passes, 247.46s; original 400 nodes and 981-case modules retained; six owned-SQL HTTP fixtures; full frontend test/lint/build | Actual paid Force/Twincast and blink identity, not all copy families or alternative pitch costs. NEW browser harness is syntax-only until its own current gate. Width 2/16/17 AI controls are trusted seams, not expert strategy. See `ordered-copy-current.md` |
| Bounded spells, target drafts and Aura-entry strategy | Current composition over `9b86ca2`: 30 whole modules / 981 passes in 177.82s, original 400 nodes/bytes unchanged; full frontend test/lint/build; eight UI-submitted actions resolve on the real engine | Pure/component, not browser or whole-card/expert-AI proof. Ten paid fail-open regressions and original mutable test-record/count-observer errors are preserved. Same-boundary AI seam is explicitly constructed. See `bounded-spells-and-entry-strategy.md` |
| Actual-AI loyalty menus and replay artifact safety | Composition over `9d519b5`: same 13 whole modules / 392 passes in 62.19s, exact source and SQLite closure; original 32 agent assertions plus 16 new alias/roundtrip checks | Offered-order legality, not optimal policy or 13-archetype strength. Prior 366-pass / 26 denied SQL setups and corrected 15-red baseline preserved. See `ai-loyalty-replay-artifact-safety.md` |
| Loyalty entry and public emblem UI | Current composition over `8b2078c`: 31 whole backend modules / 1,003 passes in 183.20s; full frontend test/lint/build exit zero; actual paid both-seat Ugin/Elspeth views drive reachable zero/subset/attachment controls and public emblem text | Pytest zero, outer wrapper one from four recorded generated SVG appends; all 1,978 original inventoried paths unchanged. Pure/component scope, not HTTP/browser or arbitrary entry rules. See `loyalty-entry-emblems-current.md` |
| Complete printed-body rules composition | Published `bf6731c`: 22 whole modules / 823 passes in 153.98s; all original 400 corpus/consumer nodes pass. Separate seven whole resolution/entry modules / 179 passes in 34.93s; source hashes and native forbidden-I/O ledgers verified | Pure composed component, not HTTP/browser or complete-card certification. The ten explicit fixture strengthenings and unchanged historical ledgers are recorded separately; counts overlap. See `complete-body-rules-composition.md` |
| Current locked dependency advisory refresh | Exact `1a8e086` locks: actual OSV HTTP 200 on 2026-10-11 at 02:07:07 UTC; all 28 PyPI and 214 npm unique locked versions queried, no affected package returned; complete inventory, 242 response records, unchanged input hashes and absent pagination independently checked | Dated advisory result only, including optional npm platform packages; no private trace sent and no installation or pip-check performed in this refresh. Not undisclosed-vulnerability, application-security or release certification. See `current-locked-dependency-advisories.md` |
| Effective battlefield decision-quality evidence | Canonical Song changes a printed creature into a land; corrected NEW baseline has 18 failures / 6 passes, candidate eight whole modules / 168 passes with exact source before/after hashes and empty native forbidden-I/O ledger | Measurement correction only, not AI policy improvement or completion of the 13-archetype matrix. See `effective-decision-quality.md` |
| Mechanic drafts across match/game switches | Actual Controls regression fails on identical offered IDs before fix and passes afterward; same-game drafts remain, new-game drafts reset without submission; complete npm test/lint/build exit 0 | Deterministic compiled hook transitions only, not mounted browser or HTTP acceptance. See `mechanic-match-reset.md` |
| Human legend keeper and exchange-energy choices | NEW actual-Controls baseline records six blocked views; both-seat paid legend and Stormdrake continuations, restored choices, invalid-root purity, existing public contracts and exact callbacks pass; complete npm test/lint/build exit 0 | Source-isolated component/backend episodes, not mounted DOM, HTTP, full-card or natural-game certification. Unknown choices still warn. See `keeper-energy-human-controls.md` |
| Large simultaneous-trigger order UI | NEW actual-Controls baseline fails; both-seat paid seven-trigger episode accepts a reverse non-enumerated order through strict validation/snapshot/resolution; compiled picker callbacks, reset keys, complete npm test/lint/build pass | Component/backend protocol evidence, not mounted React, HTTP or browser acceptance; existing small-group shortcuts and backend rules unchanged. See `large-trigger-order-ui.md` |
| Hash-locked Python pure runtime | Original immutable `9f50190`: thirteen whole modules / 655 passes in 234.16s on H2; original checker, ordered nodes, source/runtime equality and native closure pass; failed 64 MiB attempt retained | Original backend pure component only, not current whole release or deployment. See `hashlocked-runtime655-qualified.md` |
| Current composed frontend on hash-locked Python | Immutable `7945a0b`: complete unchanged configured npm test, lint and build exit 0; ten guarded Python fixture processes, source and locked Python runtime equality checked | Source-isolated build/contract checks only, not actual browser timers, new npm installation or release. Extra shared Vite cache files are explicitly recorded. See `current7945-full-frontend-locked-runtime.md` |
| Platform-specific transitive Python hash lock | Nine direct pins unchanged; one actual offline application installation selects all 28 recorded wheel hashes, `pip check` and installed raw metadata verifier pass; parent independently verifies 33 active dependency edges | CPython 3.12.3/Linux x86_64/glibc 2.39 install only, not runtime, online acquisition, advisories or clean-machine deployment. See `python-hash-lock-qualified.md` |
| Human response-window controller role | One-line fix over `78a720d`; the same actual-App 36-check regression fails before correction and passes afterward, including both seats and restored public controller maps. Full candidate frontend test/lint/build exit 0; integrated source regression also passes | Prerequisite checks only, not live countdown, DOM, HTTP or final browser qualification. See `human-response-controller-role.md` |
| Fresh dependency installation and pure runtime | Immutable `9f50190`: genuine new Python/npm installation, all 16 pipeline stages exit 0; unchanged thirteen whole backend modules / 655 passes in 234.43s, exact source/runtime/node identities and native closure verified | Pure runtime only; fresh SQL/ASGI/HTTPS/browser and final release remain open. No transitive hash-lock or general environment-portability claim. See `current9f-fresh-dependency-runtime.md` |
| Natural White/Tempo four-row diagnostic | Immutable `349a5d2`: all four predeclared natural games completed, 2,832 checked decisions and 8,496 lossless checkpoints verified; independent artifact-only checker rerun passes | One correlated seed, not expert strength, improvement or final-source browser acceptance. The raw bad-block count remains; four checked alternatives establish no strict domination. See `current349-white-tempo-natural-four.md` and `current349-block302-causal-review.md` |
| Fresh runtime built HTTPS/restart | Immutable `1c3fbbd` and tested built assets: actual client/outer exit 0, 205 passing instances (111 stable plus 94 identity polls); 27 auth and 26 atomic Origin rejections, real restart and independent source/runtime/resource closure | Owned-CA loopback/single-user component only, not LAN, full browser, OS sandbox or current whole release. Extra identity polling is not added test coverage. See `current1c-fresh-https-qualified.md` |
| Current AI/entry union | Exact `349a5d2`: thirteen whole modules / 655 passes in 235.23s, including all 427 AI cases and 228 entry cases; independent JUnit, source/runtime, native-denial, RNG and resource checks pass | Pure combined component, not natural-game strength, complete corpus semantics or a release gate. See `current349-ai-entry-combined.md` |
| Corrected current operator HTTPS/restart | `349a5d2` plus the exact operator inventory fix: 181 checks pass, including TLS hostname verification, 27 auth cases, 26 atomic origin rejections, API/media, lock and actual restart; independent closure verified. The fix and 12-case file-only regression are integrated | Owned-CA localhost/single-user topology, not trusted LAN deployment, full browser, arbitrary child sandbox or fresh dependency installation. See `operator-current349-https.md` |
| Current shipped corpus inventory | Exact `9f50190`: eight unchanged tests pass in 6.16s; all 155 names, 171 surfaces and every printed line retained. Hydrated preflight reports six warning cards; raw canonical inventory reports twelve | Warning counts and bounded recognition are not demonstrated effect failures or whole-card certification. Native I/O denied, placeholder media routed to owned evidence. See `current9f-corpus-inventory.md` |
| Spree/Crypt composed runtime and paid HTTP | Nine whole modules / 299 passes, 88 warnings, 154.58s; exact original node order, all 897 phase reports, 36 lifespans and 40 original restart children completed; source/dependency/native closure verified | Pinned composed component, not full release. NEW witness corrections use actual offered options and authoritative payload targets; historical failed runs remain archived. See `spree-current-qualified.md` |
| Current Storm/backend composition | Published `7455a9d`: seven whole backend modules / 203 passes, 108.58s, forty original restart children and four actual HTTP lifespans; separate nine whole Storm modules / 168 passes, 25.68s, exact node order and source/native closure verified | Two separate executed cohorts, not a merged 371-test gate. Opposite-callback actor controls are internal protocol evidence, not a lawful opposite-copied-trigger certificate; Spree remains unsupported; see `final518-storm-backend-qualification.md` |
| Current frontend test/build composition | Immutable published `7455a9d`: complete original npm test script, lint and TypeScript/Vite production build exit zero; matching backend/audit/qualification fixtures and original source hashes verified | Existing dependency cache; Python consumer native SQL/socket/process denial. Not a clean installation, actual browser, proxy/HTTPS or deployment certificate. Evidence: `diagnostics/current745-frontend-test-lint-build-20261008/` |
| Current storage capacity and lifecycle | Isolated current `da03c6bb` plus reviewed increment: 21 whole modules / 257 passes, 1,219.33s; 771 passing phase reports, 12 lifespans, four real CLI runs, source/runtime equality and native closure verified | Current component only; physical quota/exhaustion, crash/soak, operator/live activation and final browser union remain open; see `current-storage-capacity-qualification.md` |
| Current job crash/restart recovery | Runtime production bytes equal published `7455a9d`: completed real A/B/C scenario exits zero, owned SIGKILL of an unfinished durable job, genuine pre-reconciliation backup, restart failure/escrow repair, idempotent replays, atomic conflict and completed control, then stable second restart | Declared isolated single-owner component only; independent closure and NFS bytes verified. Physical exhaustion, soak, browser and deployment remain open; see `current-job-crash-recovery.md` |
| Historical natural AI orientations | Immutable `7455a9d`: two separately executed Burn/Blue Control orientations at seed 299881142, both natural Blue Control wins, 1,277 exact outer-decision/checked-action pairs; original source/runtime and declared generic-SVG append verified | Historical runtime, not current Spree/Crypt gameplay qualification. One paired seed, not independent samples or a single successful paired run. Original incomplete pair remains failed; six bounded anomaly counters do not prove expert strength or complete semantics. See `current-ai-natural-745.md` |
| First-main hidden-information observations | Frozen source with shared backend Python bytes equal `b0373b6`: eight actual root AI calls, 29 genuine checked setup actions, legal invariant land choices for both actors; root/RNG/memory/public-information purity and source/runtime/native closure verified | Land-choice observations only, not completed games, midgame/expert quality, HTTP/browser privacy or all-path final-source acceptance. See `ai-first-main-hidden-observations.md` |
| Either human seat in setup | Published `af75a81`: actual React controls and controller-payload regression pass; full configured frontend tests, lint, TypeScript and production Vite build exit zero | Player vs AI now offers either seat and restores the actual controller map. Full built-app/API/SQLite and natural both-seat BO3 remain separate; see `human-seat-setup-current.md` |
| Master+ request admission | Published `eb53a01`: whole NEW model/policy module / 19 ordinary passes, 1.83s, with native SQLite and socket denial; original models reproduced three admission failures | Two request literals now admit the existing distinct policy; unknown difficulties still reject. Not actual HTTP match/diagnostics completion or expert gameplay quality; see `master-plus-admission-current.md` |
| Late-game AI combat safety | Immutable `602e9c8` plus the minimal agent repair: five whole pure modules / 182 ordinary passes, 32.72s; canonical both-seat losing-attack and profitable-attack controls, source equality and native I/O denial verified | Deletes the turn-clock fallback that bypassed the combat evaluator; one explicit legacy expectation/actual-state fixture adaptation. Not expert strength, post-repair full-game or final mixed/browser acceptance; see `late-progress-ai-safety-current.md` |
| Current mixed HTTP composition | Immutable `13973bd` rules, equal published `7b2b98f` backend/audit bytes: ten whole modules / 545 ordinary passes, 345.88s; exact ordered nodes, 117 completed original lifespans, 12 native controls and raw closure verified | Declared current mixed cohort only; no full built-app, storage candidate, arbitrary semantics or final release claim; see `current-http545-and-natural-games.md` |
| Current natural AI endings | Immutable `7b2b98f`: Ramp/Blue Control reversed seats, two natural endings, 1,609 checked actions, 410.57s; full journal and native I/O denial evidence archived | Two games with Ramp starting both, not balanced samples, root-purity/counterfactual checks, expert strength or universal card semantics; see `current-http545-and-natural-games.md` |
| Additional current AI archetypes | Immutable `72aabcc`: four natural Mono Red/Midrange and Tokens/Drain endings, 2,192 checked actions, 458.59s; full stage journal, source/runtime equality and native I/O denial evidence verified | Separate paired-seat cohort, not play/draw-balanced, repeated determinism, complete semantics, all archetypes or expert strength; see `current-http545-and-natural-games.md` |
| Remaining built-in AI families | Immutable `602e9c8`: five natural endings from the declared six-game schedule; sixth externally timed out at 2,700 seconds, exit 124; source/runtime and full archive bytes verified | Incomplete OLD-policy cohort, not a pass or post-repair qualification; internal finally receipt absent, external process/directory checks recorded; see `current-http545-and-natural-games.md` |
| Offline backend | Current immutable `a42e0f6`: fresh cold 155 hydrated/served, then original eight whole modules / 73 passes, 26.31s, 23 paired lifespans; exact source, four stub checks and closure verified | Current offline backend component only; not browser, proxy or full release |
| Native browser BO3 | Pinned `2331bb2`: HH three natural games, 2-1, 787 writes; human/Master two natural games, 2-0, 818 writes including 399 AI beats; cold restore and closure passed | Encountered UI branches only; reused declared dependency cache; not AI strength |
| Browser-origin boundary | Exact five applied product/test/doc postimages: nine whole modules / 235 passes; parent pure policy 101 passes | Origin rejection, not authentication, LAN trust or whole-current browser qualification |
| Frontend dependencies | Current `2af9200`: fresh offline locked install, typecheck, lint, full configured test chain and build passed; full/production registry advisory scans reported zero | Current frontend component; cached package intake, not clean-machine/browser end-to-end acceptance |
| Python installer maintenance | Qualified EnC3vJ runtime pip 24.0 -> 26.2.1; pip check passed; all non-pip file hashes and package versions equal | Installer-only change; no application gate inferred from pip check |
| Pending-stack privacy | Current `db16186` composition: 22 whole pure modules / 950 passes; parent applied tested bytes | Mixed HTTP/SQL and complete private hand-to-library response remain separate |
| HAND source and entry damage | Exact ten-file production union: 21 whole modules / 673 passes, 255.17s; original assertions and 36 serializer children verified | Pure component only; final coverage union, mixed HTTP/SQL and browser remain separate |
| Current HAND/Domain/admission union | Immutable `8cfcb4f`: 30 whole modules / 905 passes, 276.96s; exact ordered cases, 36 serializer receipts/kernel PIDs and bounded-output closure pass | Closes the pending pure union only; seven admission gaps, mixed HTTP/SQL, browser and universal semantics remain open |
| Domain continuations | Fresh immutable `607a70b` plus the surgical compiler delta: two whole modules / 36 passes, 10.60s; paid Herd Migration search-then-life and Leyline Binding linked exile | Coverage warnings unchanged; no final-union, SQL or whole-card certificate |
| Domain admission | Exact coverage `eaf84aa` -> `cd57f9b`: 102 passes plus eight independent complete-spell/Flash checks; 155 ready records, known-gap cards 12 -> 10 | Only complete sourced Herd Migration and Leyline Binding bodies; unrelated warnings retained; no universal semantics certificate |
| Three complete-body admissions | Exact coverage `cd57f9b` -> `2b1217d`: same 133-case cohort passes; canonical linked Landfall damage, paid mass exile/Incubator and paid Flying/observer/transform checks; actual 155-card gaps 10 -> 7 | Only the qualified complete sourced bodies; all unrelated diagnostics retained; final HAND/Domain/admission union remains separate |
| Standalone storage recovery | Pinned `29e86e4`: three unchanged whole modules / 43 passes, 6.79s; retention rollback/protection, WAL backup and actual controller restore | Not online cache/tombstone coordination, quotas/cancellation, clean-machine or soak acceptance |
| Native job shutdown | Tested main `2109f88`: 44 passes, genuine midgame cancellation, actual worker join and database-pool closure before external cleanup; real next-lifespan restart | Single-process background-worker component; synchronous drain, byte limits, load/crash and final-source operations remain open |
| Simulation byte measurement | Immutable `8cfcb4f`: two real bounded batch cases pass, 305.27s; each 500-tick game retains 929,767 bytes of log text while result JSON is 8,683/15,939 bytes | Measurement, not enforced resource bounds, exclusive memory/performance attribution, completed games or AI strength |
| Forward simulation resource limits | Exact `ce97fe1` plus finalized Stage1/HTTP413: unchanged 26 whole modules / 591 passes, 504.66s; source, native denial/self-pipe, imports and complete closure verified | Individual construction/write limits and cooperative deadline; actual SQLite durability, aggregate escrow, sync drain, peak RAM and full release remain separate |
| Stage1 native simulation durability | Frozen Stage1: 12 whole modules / 103 passes, 913.49s; eight completed lifespans, actual persisted worker outcomes/cold replay, 25 disposed engines and independently verified 22-file closure | Pinned durability component; completed batch contained a game timeout, not a natural winner or expert-AI result; aggregate escrow, ownership, soak and final current union remain open |
| Stage2 native resource-contract component | Frozen Stage2 candidate: two unchanged whole native modules / 13 ordinary passes, 7.17s; four original lifespans, exact ordered nodes, unchanged source/interpreter and final native handle closure | Candidate component only, not parent integration, full 257-case composition, default 1-GiB corpus, physical resource bounds or release acceptance; see `stage2-native13-component.md` |
| March targeting partial repair | Exact generic Oracle delta: donor 64 target controls pass; fresh parent two-whole-module targeting/inventory gate 72 passes, 9.91s | Payment remains unsupported: unchanged desired module retains 30 cost failures; warning stays; not paid March or full semantics |
| March paid costs in the current composition | Parent `49a6362` plus nine-file cost delta: 19 whole modules / 504 ordinary passes and two unchanged original escape xfails, 57.64s; separately current `352f3b8` HTTP40 ordinary passes, 60.14s, 40 paired lifespans and native closure | Separate cohorts, not summed; warning review, browser, final union and the two escape defects remain open; see `march-paid-current.md` |
| Explicit entry-mode UI | Both-seat real React regression plus actual Chromium DOM checks on four captured paid views; exact offered-mode callbacks, no default submission and unknown warning pass; component/Chromium/wrapper exit zero | Browser component only, not full built-app/API/SQLite or end-to-end Suncleanser acceptance; see `entry-mode-controls.md` |
| Suncleanser and attached characteristics | Exact `af33d5d` reconstruction: paid28, causal28, gold49 and Changeling4 phases pass; current19 remains 504 passes/two original escape xfails; original32 retains four known strict failures | Separate measured phases; Safekeeper correction and lawful Growth Spiral choice adaptation tracked independently, native/browser/final corpus acceptance remains open; see `suncleanser-attached-current.md` |
| Escape/Safekeeper combined repair | Exact `8e8655a` plus surgical patches and zero-cost correction: the repeated four whole-module phases pass 567/32/40/4; separate protocol/resource module passes 69; XML, applied imports and raw closure independently verified | Scoped pure integration only; native HTTP, inventory, final built-app and release-wide acceptance remain open; see `escape-safekeeper-current.md` |
| Current Suncleanser HTTP | Immutable `13973bd`: whole new module / 12 ordinary passes, 47.51s; eight paid both-seat/mode episodes, four atomic/privacy controls, 12 original lifespans and raw native closure verified | Same-process SQLite reload, not OS restart, attached-Aura HTTP, final mixed union or full built-app browser; see `suncleanser-attached-current.md` |
| Published 155-card inventory | Backend/audit bytes equal published `13973bd`: unchanged whole inventory module / eight ordinary passes, 8.33s; full report equal the prior measurement, 155 hydrated metadata-ready cards and six diagnostic-gap cards | Raw-canonical view separately retains 12 diagnostic-gap cards; every complete-card semantics field remains unverified; see `inventory-current352f.md` |
| Veil complete turn protection | Current parent: eight whole pure modules / 232 ordinary passes, 25.93s; real color-conditioned draw, counter/target protection, copies, cleanup and replacement continuations; source/database unchanged | Native HTTP/SQLite, browser acceptance, inventory-warning review and arbitrary effect-layer completeness remain open |
| Entry-turn loyalty and new incarnations | Current Veil/Emperor union: 12 whole pure modules / 276 ordinary passes, 35.67s; paid timing/effects/blink, same-incarnation rejection and shallow-query copy-on-write purity | Overlaps the Veil cohort; native HTTP/SQLite, inventory-warning review, broader layers and browser acceptance remain open |
| Optional hand-exile human controls | Captured canonical both-seat public cost views: deliberate zero/reverse selection, stale/duplicate protection and strict metadata checks pass; full configured frontend tests, typecheck, lint and build pass | Frontend component only; the separately owned backend payment candidate still needs mixed qualification and integration; not browser or inventory admission |
| Paired kicker and current targeting union | Exact seven-file paired-kicker patch plus parent March Oracle: 16 whole pure modules / 475 passes, 69.75s; real payments, independent triggers, copies, LKI and strict snapshot metadata | Pure component only; mixed HTTP/SQL, admission warning review and AI policy remain separate |
| Paired kicker mixed application | Frozen `2d64af3` plus NEW API regression: six whole modules / 429 passes, 105.74s; 43 completed app lifespans, real public payment/choices, SQLite restoration and verified resource closure | Pinned application component only; current final union, browser and admission-warning review remain separate |
| Complete draw/hand-to-library continuation | Exact `2d64af3` plus five additive modules: 20 whole pure modules / 530 passes, 71.99s; unchanged canonical Brainstorm24, explicit topmost-first selection, Channel/Regrowth chain, dredge/draw replacement and public intent | Same-interpreter restoration and legal AI selection only; mixed HTTP/SQLite, current browser ordering and expert policy remain separate |
| Brainstorm public choice projection | Frozen Stage1 baseline plus exact four-line public projection: corrected whole mixed module / 20 passes, 51.75s, 20 completed lifespans and verified closure; tested production and two new modules integrated unchanged | Pinned mixed component, not final current-source union or styled browser; internal continuation state is retained, not publicly exported |
| Human hand-to-library ordering | Published `ce97fe1` backend plus narrow frontend control: both-seat paid canonical view/click-order regression and native Chromium component DOM checks pass; full configured frontend test chain, typecheck, lint and build pass | Component callback/DOM and checked pure backend ordering; full built-app/API/SQLite acceptance remains separate |
| Private HTTPS operator | Pinned `0e57baf` plus exact four new Caddy files: TLS/auth, 26 atomic Origin rejections, incomplete-upload 403, lock and real restart/recovery passed | Native loopback single-user component only; not current combined engine, browser, LAN/public or clean-machine acceptance |

Immutable evidence under `/mnt/rchfiles/codex-storage/mtg-deck-testing-lab/`:

- `parent-integration/complete-body-composition-20261008/`
- `parent-integration/loyalty-entry-public-ui-20261008/`
- `parent-integration/ai-loyalty-replay-safety-20261009/`
- `diagnostics/dependency-audit/current-bf6731c-20261008/`
- `release-gate-1-7-current-qualified/a42e0f6-1kapIf/`
- `parent-integration/native-browser-r9-qualified-20261007/`
- `diagnostics/api-security/retained2331-origin-20261007-ExTz1I/`
- `diagnostics/dependency-audit/retained2331-fresh-20261007-v8A4Tj/`
- `parent-integration/frontend-current-2af920-20261007-BDMUj3/`
- `parent-integration/pip-only-maintenance-20261007/`
- `parent-integration/pending-source-privacy-current-db161-20261007/`
- `parent-integration/hand-domain-applied-current-6e0b420-20261007/`
- `parent-integration/domain-compilers-current-607a70-20261007/`
- `gate2-domain-admission/mtg-gate2-domain-coverage-packet-Rnc4a7-parent-eaf84/`
- `gate2-three-admission/mtg-gate2-three-packet-2af920-YGLnwn-2af920/`
- `parent-integration/storage-acceptance-current-29e86-20261007/`
- `diagnostics/job-resource-contract/becc866-engine44-qualified-20261007-L6DFnr/`
- `parent-integration/combined905-and-simulation-bytes-current-8cf-20261007/`
- `parent-integration/march-target-current-d40-20261007/`
- `parent-integration/march-veil-emperor-current506-20261008/`
- `parent-integration/inventory-current352f-eight-20261008/`
- `parent-integration/archangel-march-current475-1ee-20261007/`
- `brainstorm-complete-instruction/baseline-2d64-x8Ly2A/`
- `brainstorm-complete-instruction/product-2d64-skAwCE/`
- `diagnostics/operator-packaging/caddy-0e57-full-duplex-qualified-20261007-wVfKHc/`

Read each report's source pin, failure history, isolation limits and raw evidence
before transferring a result. Closed SQLite evidence must be copied locally for
inspection; never execute a database on NFS.

## Required Before Completion

1. Complete pending-source privacy mixed HTTP/SQL and final release-source acceptance.
   The published `7455a9d` Storm/backend union now passes the complete original
   203-case backend cohort and separate original 168-case Storm cohort, with
   unchanged assertions and independently verified source/closure evidence.
   This closes those two declarations, not every final-release requirement.
   The current declared ten-module mixed cohort now passes 545 ordinary cases
   with 117 completed lifespans; see `current-http545-and-natural-games.md`.
   This does not close every privacy continuation or the final built-app gate.
   The current pure qualification and exact parent integration are documented
   in `pending-stack-privacy-current.md` and `hand-domain-admission-current.md`;
   they do not cover those other gates.
2. Remeasure the complete 155-card inventory and deck readiness on the final
   source with genuine canonical cost/target/execution tests. All 400 original
   corpus/consumer cases pass on `bf6731c`, but absence of a preflight warning is
   not full-card semantics certification. Current paid loyalty entry, public
   emblems and compiled UI choices have scoped follow-up qualification, not
   arbitrary-permanent or final-browser certification.
   Older `13973bd` inventory counts are historical, not current-source counts.
3. Requalify current built UI, browser-served offline assets, BO3 and recovery with the exact
   origin configuration and fresh locked dependencies. Test supported actions
   not encountered in the successful browser episodes.
   Current `7455a9d` frontend tests, lint and build pass on the existing cache;
   the final real-browser/HTTPS and clean-install requirements remain open.
4. Requalify the integrated private HTTPS/auth proxy with the final combined
   source and browser. Its pinned native TLS/auth/API/media/atomicity/restart
   component passed; wider user-approved hostname/trust/topology configuration
   remains separate. See `caddy-operator-current-acceptance.md`.
5. Complete the declared job/cancellation/retention/backup/restore, clean-machine,
   soak, accessibility and supported-topology operator acceptance requirements.
   The first Stage2 257-case gate's historical 252 passes and five harness
   failures remain archived. Corrected current-source qualification subsequently
   passed all 257 cases in 1,219.33s, including 12 genuine lifespans and four CLI
   runs, and was integrated in `2f7a555`. See
   `current-storage-capacity-qualification.md` for exact scope and evidence.
   The current declared A/B/C job crash/restart scenario now passes separately;
   see `current-job-crash-recovery.md`. Physical exhaustion, soak, operator
   activation and final browser union
   remain open; scoped logical-capacity acceptance is not overall storage release.
6. Measure legal hidden-information decision quality and completed, seed/seat-
   balanced games across all declared archetypes. Short probes and a browser
   opponent result do not establish seasoned-player strength.
7. Audit every original Gate 1/2/3 requirement against the final frozen source,
   retain unresolved broader all-rules/arbitrary-card objectives, and perform
   approved publication/deployment only after the relevant gates pass.

No live server, user database, global trust store or service configuration was
changed by these qualifications. A Git push is not a live deployment.

## Source-Linked Exile Component (2026-10-09)

Current production/test postimages match the isolated source-linked exile and AI
composition: 398 ordinary passes across 21 whole modules, plus a separate
repository-native seven-module /133-pass packaging gate with unchanged assertion
ASTs and canonical input bytes. The AI correction prevents executing opaque
library acquisition before permission creation. These are overlapping component
gates, not a full-suite total or expert-strength result.

The original HTTP-neighbor cohort executed 506 passes and three setup failures
from pytest-owned convenience-symlink handling. Its four actual HTTP cases pass,
but it does not certify current permission HTTP/restart episodes or a green
509-case cohort. Control/type dependency diagnostics and mounted-browser work
remain open. See `source-linked-exile-current.md`; no overall release gate or
live deployment is closed by this milestone.

## Clean CI Fixture Repair (2026-10-09)

The workflow on `22971a2e` failed at shared audit-phase import, NFS-only frontend
fixture input and browser-test origin configuration. The audit import failure
and real ASGI origin denial were independently reproduced. Scoped fixture and
harness repairs preserve every existing gameplay assertion and default security
policy. Eight whole pure modules pass 231 checks in 33.11 seconds; full backend
collection succeeds for 23,431 tests. Full configured frontend tests/lint/build
pass on the immutable fixture repair. Collection and component gates do not
establish a full-suite or browser pass. The remote workflow must qualify the
published composition. See `clean-ci-fixtures-current.md`.

## Self-Entry Control Trigger (2026-10-09)

The exact current-parent composition passes 365 ordinary checks across nineteen
whole pure modules in 165.10s. Complete self-entry gain-control instructions,
deliberate targets, real copied-trigger controllers and retained target identity
are covered; existing trigger routing is preserved. Native gameplay I/O attempts
are empty. See `self-entry-control-current.md`. Static Aura/timestamp layers,
Agent's end-step draw, HTTP/browser and full-release acceptance remain open.

The observed workflow on `00b8c8d4` passed frontend and reached seven browser
checkpoints before a strict legal-moves contract failure. These observations
supersede the old origin/import fixture failures, not the green-workflow requirement.

## Modal Cost View Contract (2026-10-09)

The modal/adventure/split branch now uses the existing public cost serializer
instead of raw dataclass fields. Selected-face resource/kicker/X-hint readers
receive the face, while physical spell exclusion and default callers retain
their original behavior. No frontend parser exception or payment change is added.

One actual combined 22-whole-module cohort passes all 441 checks in 169.59s,
with source before/after equal and no gameplay SQL/socket/subprocess attempts.
The actual Node parser separately accepts the full canonical packet and all
seven casts. See `modal-cost-view-current.md`. The owner's lint/build passed;
its initial npm-test run stopped on a guard-denied unused Vite WebSocket
listener. Full configured frontend, browser and backend CI qualification on
the published composition remains required, as do the broader release gates.

## Browser BO3 Readiness Expectation (2026-10-09)

The new workflow on `3b99b96d` passed frontend and logged 76 successful browser
checkpoints, including the previously failing modal view. It then stopped on
an old game-over assertion requiring next-game controls before human sideboard
confirmation. The test now enforces the implemented disabled-before/available-
after contract; product rules/UI are unchanged. Eight actual Controls readiness
renders and syntax checking pass. Full corrected browser CI remains required.
See `browser-bo3-readiness-ci.md`; the full backend workflow is still outstanding.

## Browser Copy Choice Contract (2026-10-09)

The later `bf9f268e` frontend job passes. Its browser run passes the scry repair,
then fails because old copy tests search for checkboxes while current Controls
offers direct buttons. The corrected tests retain selected IDs, exact submitted
choices and all original/copy resolution assertions. Both-seat compiled
Controls and actual-helper callback checks pass, as do current typechecking,
source lint and existing handoff/navigation checks. No product code changes;
the full remote workflow remains required. See `browser-copy-choice-ci.md`.

## Static Aura Control Layer (2026-10-09)

The final integrated control layer passes 127 cases across seven whole modules
in 276.35s. It fixes actual-change dependency admission, reevaluation after each
effect, and timestamp ordering within loops with external prerequisites.
Source before/after is equal and native gameplay I/O attempts are empty.
The historical 73- and 619-case ledgers are preserved; both include an old
three-Aura expectation later shown to mistake a no-op edge for a dependency.
The corrected authored test retains all query-purity assertions. These ledgers
are overlapping, not a summed full-suite run or proof of the old expectation.
See `static-aura-control-layer-handoff.md` for the exact source and limits.

Old temporary-control snapshots lacking the retained duration ledger are
explicitly rejected rather than guessed from owner/controller. Deployment
compatibility and user-data migration therefore remain separate acceptance
work; no live data is changed. Pure cyclic Aura-query goldens do not certify
paid cyclic attachments, mixed HTTP/SQLite, browser or natural-AI behavior.

The workflow on `58c34d09` passes frontend and the actual ordinary, divided
and modal copy browser episodes. It then stops because the complete canonical
Tamiyo loyalty body is unsupported. That is a separate rules-support gap,
not a reason to shorten the fixture or bypass complete-body admission. Its
backend subsequently terminated with `OSError 28` writing pytest cache/nodeids.
Earlier anonymous failure markers are unclassified, not presumed resource-only.
Current full CI and
all original release requirements remain open.

The separately pinned permission HTTP component now passes all 16 cases in
93.77s after correcting its empty-attacker phase helper. All original assertions
remain; native finite windows, database closure and process release are verified.
This is not a current Aura composition or cold-process HTTP certificate. The
older backend CI terminated with disk exhaustion while writing pytest cache;
earlier failure markers remain unresolved, not silently counted as passes.

## Complete Loyalty And CI Composition (2026-10-09)

Complete canonical Tamiyo support now composes with the corrected Aura layer.
One actual 38-whole-module union passes all 1,001 cases in 501.55s, including
four paid cross-family copied-Aura/underlying-controller episodes. Source hashes
are equal and bounded native gameplay I/O attempts are empty. The earlier worker
870 and separate cross4 gates overlap this union; they are not extra passes.
See `tamiyo-aura-current-composition.md` for immutable input and source limits.

The CI runner now retains named phases, collection coverage and storage samples
without filtering the full suite. Generic observer parity and failure-path
controls pass. Three whole input/private-damage modules separately pass 86 cases
in 28.06s. Authentic deck-only inputs, strict hosted ownership, tracked cold
restore and protected private trace delivery remove known local-path assumptions.
The trace remains private by explicit user choice; no raw fixture is published.
See `backend-ci-inputs-and-diagnostics.md`. The new full remote workflow must
still qualify this exact composition; reporter/component passes do not close it.

Current mixed-I/O/browser, duration-ledger migration, expert AI, clean-machine,
proxy/operator, soak and every original release requirement remain open.

The `7b9549ae` remote frontend passes and its browser advances beyond all
canonical Tamiyo episodes before an untyped Stifle fixture stops it. The narrow
fixture correction passes ten whole pure modules / 154 cases in 17.84s without
changing production targeting or original assertions; remote browser acceptance
is still required. See `backend-ci-inputs-and-diagnostics.md`.

## Officer Fixture Admission (2026-10-10)

The `daa644c7` browser now passes three natural BO3 component checks and all 12
original interactive-preflight checks, then fails Officer's first action with
503 because that fixture disables the native owner/admission lifespan. Its
scoped repair enables the real lifespan and exact owned database configuration,
without changing production guards, original actions, assertions or deadlines.

Worker and independent-parent whole pure checks both pass all 42 cases. They
use synthetic SQL/server/FD boundaries, so actual native startup, gameplay,
cold process restoration, drain/disposal and full browser acceptance are still
open. The separate old shutdown test-helper binding repair retains every
original assertion. See `officer-fixture-lifecycle-current.md`.

## Officer Browser Origin And Passive Diagnostics (2026-10-10)

The `d89e18a3` remote browser passes all eight Officer HTTP/privacy checks,
then the mounted App reports failed fetches. The dedicated launcher now trusts
only its actual frontend origin; the backend's default policy is unchanged.
Three whole pure policy modules pass 108 cases after four new red regressions.
The subsequent unchanged native Officer cohort passes eight HTTP/privacy and
four mounted-browser scenarios, including actual backend restart. Source1988
hashes match, SQL stays owned and scoped resource closure is verified. This is
native Officer acceptance, not whole-browser or release acceptance.

The reviewed opt-in private CDP observer independently passes all 31 synthetic
protocol cases and the two original navigation checks. Redirect correlation,
lost-transport incompleteness and private projection are covered; default
driver bytes, actions, package/cohort and deadlines remain unchanged. Native
coverage is measured separately: one of four native closures is complete and
three remain explicitly incomplete. Current whole-browser/backend CI still
requires execution.
See `officer-origin-and-passive-browser-current.md`; broader release gates,
measured expert AI, arbitrary-deck support and deployment remain open.

## 2026-11-15 integration status (code integration complete; not release acceptance)

Integrated to `main` by merge commit, each after a fully green CI run:

| PR | Merge commit | CI evidence |
| --- | --- | --- |
| #54 integration branch | `0ef31940` | branch run 43672690660 (all jobs); `main` run 43730760816 success |
| #52 paid-copy boundary | `ddd890ec` | branch CI green; local related-slice failure set identical to `main` |
| #55 Battles, deferred upkeep payments | `e51ddb82` | branch run 43751390849 (head `4dc553c3`), all jobs success |

Notes: the full backend suite is sharded over four workers plus reference,
frontend and browser jobs. PR #55 changed `test_optional_archive_availability.py`
so an unreadable optional archive fails loudly, matching
`test_optional_archive_collection.py` on `main`.

Still open and not claimed: AI playing strength (no accepted percentage),
Chrome/Brave/Firefox acceptance, single-launcher packaging, and the original
release/data gates (see `plan.md` Gates 1-3). `main` CI at `e51ddb82` is run 43759790245: every job passed (frontend, browser,
backend-reference, four backend workers, backend qualification). Worker totals:
37722 collected, 37625 passed calls, 97 skips, 0 failures. Independent read-only
reviews of the review-gate deltas and the `legacy_unknown` stack compatibility
change found no issues; one edge (an untyped historical ability whose source is
later bounced and recast to the stack still takes spell cleanup) is queued as a
regression-test/policy task. Next work: `docs/testing/RC-HANDOFF-FOR-CODEX.md`.
