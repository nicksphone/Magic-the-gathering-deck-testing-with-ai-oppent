# One exact-SHA RC engine health run under raised limits: corrected pre-registration, 2026-12-07

This supersedes [the rc-rerun2 pre-registration](archetype-health-rc-rerun2-prereg-20261204.md),
whose admission arithmetic was wrong, and registers **one** 72-cell health run on
the merged revision of this change. It is a **health** result for the current
engine at **2,400 CPU / 3,000 wall seconds per cell**. It is not a standard-limit
(1,200 / 1,500) result and not AI-strength acceptance. The delegated MTG
supervisor chose raised limits (option b) on 2026-12-04 and, on 2026-12-07, the
registry fix below, both within the existing campaign budget.

## The rc-rerun2 attempt is recorded, not erased

`archetype-health-20261116-v3-rc-rerun2` was launched once on `4f01c679` at
2026-12-04 15:28 UTC and exited in 0.75 s with **0 of 72 cells accounted**,
`budget_refused: true`, `remaining_campaign_worker_seconds: 0.0`. It charged
1.5 worker-seconds and its ID is closed and consumed. It is a failed, incomplete
health attempt with no game evidence. Cause: the registry gives every non-strength
run the legacy 48-hour (172,800 s) campaign ceiling, which the strength reruns had
already exhausted (821,714 s charged). The earlier pre-registration used the
strength campaign's remaining balance (330,287 s) by mistake. This run neither
retries nor edits that record.

## The fix

`archetype_registry_v3._campaign_seconds` now gives health runs listed in
`HEALTH_SHARED_CAMPAIGN_IDS` (only `rc-rerun3`) the same 320-hour (1,152,000 s)
campaign ceiling the strength reruns use, so their charges count in the one
shared campaign total. Every other ID, including `rc-rerun2`, keeps its recorded
ceiling, so existing records still validate. The health-only 30-hour reservation
still applies. No engine, AI, plan-content or default-path change. Tests pin the
ceilings, the unchanged limits for other IDs, and the refusal/recovery sequence;
a dry-run claim against a copy of the real registry state succeeded.

## Identity and controls

| Control | Value |
| --- | --- |
| Run ID | `archetype-health-20261116-v3-rc-rerun3` (unused) |
| Limits | 2,400 CPU s and 3,000 wall s per cell |
| Roster and seed | Same nine admitted decks, all 36 unordered pairs, both seats, seed `2026112101`, 72 cells in the same order |
| Other controls | Same master AI, rules, two one-core slots, 2 GiB per worker, 10,000 actions, 100 turns, 128 MiB trace and checkpoint policy |
| Verification | Every-action replay and serde checks and the same selected direct-handler/SQLite parity checks |
| Attempts | **One.** No limit raise, replacement or retry under this decision |

## Success and failure

Unchanged from the rc-rerun2 pre-registration: 72/72 genuine completed outcomes
under the existing gate, every replay and selected parity check matching,
complete CPU and child-closure evidence and registry closure. Any timeout, other
limit, error, divergence, incomplete schedule or missing evidence, including a
budget refusal, is a failed health result, recorded as such. Aggregates only;
raw outputs stay private. A pass claims nothing about AI strength, play quality,
the descoped matrix, standard-limit behaviour or overall release readiness.

## Admission arithmetic (registry balances read 2026-12-07 / dry run)

Campaign ceiling 1,152,000; charged 821,714.9; **campaign room 330,285.1**.
Health charged 45,488.2 of the 108,000 reservation; **health remaining 62,511.8**
(binding). Admission needs `2 x 3,000 + 60 = 6,060`. Planning reference is
`rerun1`'s 22,997.5 worker-seconds, about 3.2 hours at two slots; the worst case
of 72 cells at the wall limit is 216,000 and is not expected. If admission stops
the schedule, record it as incomplete and failed; do not reset the registry.

## Start gates, execution

Same as the rc-rerun2 pre-registration (merged SHA equals the issued plan revision,
clean checkout without `backend/mtg_lab.db`, hash-locked Python 3.12.3 venv,
registry closed, ID unused, no archetype process, >=3 free CPUs, 5 GiB memory,
9 GiB disk, required CI green on the merged tree), with run ID
`archetype-health-20261116-v3-rc-rerun3` and private paths `health-rc-rerun3-*`.
Before launch, additionally confirm a dry-run claim on a copy of the registry
shows campaign room >= 6,060. No plan was issued and no cohort was launched in
preparing this change.
