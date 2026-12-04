# One exact-SHA RC engine health run under raised limits: pre-registration, 2026-12-04

This registers one 72-cell health run on the merged revision of this change.
It is a **health** result for the current engine at **2,400 CPU / 3,000 wall
seconds per cell**. It is not a standard-limit (1,200 / 1,500) result and not
AI-strength acceptance. The passing `archetype-health-20261116-v3-rerun1`
(72/72) predates 35+ commits that changed backend runtime code, so it is not
evidence for the current SHA. Option (b) was chosen by the delegated MTG
supervisor (2026-12-04) over a standard-limit rerun, because Drain Deck seat 1
versus Ramp seat 2 reached the 1,200-CPU-second limit in the first health run
and its true need is only known to lie between 1,200 and 2,400 seconds.

## Identity and controls

| Control | Value |
| --- | --- |
| Run ID | `archetype-health-20261116-v3-rc-rerun2` (fits the existing `archetype-health-20261116-v3-*` grammar; unused) |
| Limits | 2,400 CPU s and 3,000 wall s per cell, selected only by this exact ID and by `rerun1` |
| Code change | `HEALTH_RC_RERUN_ID` and `HEALTH_RAISED_LIMIT_IDS` in `backend/scripts/archetype_plan_v3.py`; harness-only, no engine, AI, or default-path change |
| Roster and seed | Same nine admitted decks, all 36 unordered pairs, both seats, seed `2026112101`, 72 cells in the same order |
| Other controls | Same master AI, rules, two one-core slots, 2 GiB per worker, 10,000 actions, 100 turns, 128 MiB trace and checkpoint policy |
| Verification | Every-action replay and serde checks and the same selected direct-handler/SQLite parity checks |
| Attempts | **One.** No limit raise, replacement or retry under this decision |

Pilot plans, strength plans and every other health ID keep the standard limits;
the focused test `test_only_the_registered_health_ids_get_raised_limits` pins
that, and an unregistered ID such as `rc-rerun3` stays at 1,200 / 1,500.

## Success and failure

Success requires 72/72 genuine completed outcomes under the existing gate
(including a genuine engine draw if one occurs), every replay and selected
parity check matching, complete CPU and child-closure evidence, and registry
closure. Zero tolerance for resource limits stays in force: any timeout, other
limit, error, divergence, incomplete schedule or missing evidence is a failed
health result, recorded as such. The old `trace1` and `rerun1` results stand.
Publish aggregates only; raw outputs stay private. A pass establishes
completion and verification for this exact cohort, revision and limits. It
claims nothing about AI strength, quality of play, the descoped archetype
matrix, standard-limit behaviour, or overall release readiness.

## Admission arithmetic and gates (balances read 2026-12-04 from the registry)

Closed registry state: last record `archetype-strength-20261125-v3-rerun3`,
`state: closed`, `child_handles_reaped: true`. Health charged 45,486.66,
health remaining **62,513.34** of the 108,000 health reservation; campaign
remaining **330,286.58** of 1,152,000.

- Admission needs `2 x 3,000 + 60 = 6,060` worker-seconds. Cleared by 56,453.
- The controller rechecks on every refill. Planning reference is `rerun1`'s
  22,997.5 worker-seconds (about 3.2 hours at two slots); the worst case of
  72 cells at the wall limit is 216,000 and is not expected.
- If admission stops the schedule, record it as incomplete and failed with all
  charges carried forward. Do not borrow campaign balance or reset the registry.

Start gates, all checked and recorded immediately before launch: the merged
SHA equals the issued plan revision; a clean disposable checkout with no
source-local `backend/mtg_lab.db`; fresh venv from
`requirements-py312-linux.lock` with `--require-hashes` on Linux CPython 3.12.3;
registry state closed and the run ID unused; no archetype process running;
at least three free CPUs, 5 GiB memory headroom and 9 GiB disk; plan and
output under a private existing parent, both paths unused; required CI green on
the merged SHA with no override.

## Execution (operator commands, run once each)

```sh
cd /absolute/clean-checkout/backend
/absolute/fresh-venv/bin/python -B -m scripts.archetype_pilot_v3 plan \
  archetype-health-20261116-v3-rc-rerun2 /absolute/private/health-rc-rerun2-plan.json --kind health
sha256sum /absolute/private/health-rc-rerun2-plan.json
/absolute/fresh-venv/bin/python -B -m scripts.archetype_health_v3 run \
  /absolute/private/health-rc-rerun2-plan.json /absolute/private/health-rc-rerun2-out --execute-health
```

Record the plan SHA256, revision, runtime identity, terminal report SHA256, exit
and registry closure with charge. Use the
[operator result checklist](archetype-v3-pilot-evidence-template-20261116.md#reading-a-future-health-result--operator-checklist-2026-11-17).
No plan was issued and no cohort was launched in preparing this change.
