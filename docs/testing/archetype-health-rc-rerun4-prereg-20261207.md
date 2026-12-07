# One exact-SHA RC engine health run under raised limits: pre-registration v3, 2026-12-07

This supersedes the [rc-rerun3 pre-registration](archetype-health-rc-rerun3-prereg-20261207.md)
and registers **one** 72-cell health run, ID `archetype-health-20261116-v3-rc-rerun4`,
on the merged revision of this change. It is a **health** result for the current
engine at **2,400 CPU / 3,000 wall seconds per cell**, not a standard-limit result
and not AI-strength acceptance. Delegated supervisor decisions (2026-12-04, 12-07):
raised limits, and charging the run against the existing campaign budget.

## Failed attempts, recorded and not retried

| Run ID | Launched (UTC) | Result | Cause |
| --- | --- | --- | --- |
| `...v3-rc-rerun2` | 2026-12-04 15:28 on `4f01c679` | 0/72, `budget_refused`, 1.5 ws charged | Registry gave health runs the exhausted legacy 48 h (172,800 s) ceiling; the earlier pre-registration used the strength campaign balance by mistake |
| `...v3-rc-rerun3` | 2026-12-07 13:01 on `2887344e` | 0/72, `budget_refused`, 1.4 ws charged | The registry claim was fixed (ceiling 1,152,000), but `HealthBudget` in the controller still used the legacy 48 h ceiling, so admission still saw 0 remaining |

Both IDs are closed and consumed; neither produced game evidence. My dry run before
rc-rerun3 exercised only the registry claim, not the controller's admission path; this
change adds an end-to-end test of the real `run_health` path and the launch checklist
below dry-runs that path on a copy of the real registry.

## The fix

`HealthBudget` now takes the claimed record's campaign ceiling (`campaign_seconds`,
passed by `_admit_run` from the registry claim), so for `rc-rerun4` both the registry
and the controller use the shared 320 h (1,152,000 s) campaign ceiling. All other IDs,
including both refused IDs, keep their recorded legacy ceiling. The 30 h health-only
reservation still applies. No engine, AI, plan-content or default-path change. Test
`test_rc_rerun4_is_admitted_end_to_end_after_strength_charges_exhaust_the_legacy_ceiling`
fails without the controller change (0 of 72 cells run) and passes with it.

## Identity, controls, success

Identical to the rc-rerun3 pre-registration apart from the run ID: 2,400 CPU / 3,000 wall
seconds per cell; same nine decks, 36 pairs, both seats, seed `2026112101`, 72 cells;
same master AI, rules, two one-core slots, 2 GiB per worker, 10,000 actions, 100 turns,
128 MiB trace policy; every-action replay/serde checks and the selected direct-handler
/SQLite parity checks. **One attempt.** Success is 72/72 genuine completed outcomes under
the existing zero-tolerance gate with all verification and closure evidence; anything
else, including a budget refusal, is a failed health result. Aggregates only; raw outputs
stay private. A pass claims nothing about AI strength, play quality, the descoped matrix,
standard-limit behaviour or release readiness.

## Admission arithmetic (read 2026-12-07)

Campaign ceiling 1,152,000; charged about 821,717; room about 330,283. Health charged about
45,489 of 108,000; remaining about 62,511 (binding). Admission needs `2 x 3,000 + 60 = 6,060`.
Planning reference 22,997.5 worker-seconds, about 3.2 hours at two slots.

## Start gates

Merged SHA equals the plan revision; clean checkout without `backend/mtg_lab.db`;
hash-locked Python 3.12.3 venv with `pip check`; registry closed and run ID unused;
no archetype process; >=3 free CPUs, 5 GiB memory, 9 GiB disk; required CI green on the
merged tree; **and** a dry run of the real `run_health` admission path (not only the claim)
on a copy of the registry that is admitted and launches a cell. No plan was issued and no
cohort was launched in preparing this change.
