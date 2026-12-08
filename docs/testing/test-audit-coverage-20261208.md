# Test audit, phase 2: coverage and mutation evidence (2026-12-08, base ff5edfe3)

Result: **no further tests removed.** The evidence supports leads, not deletions. This PR records the findings and the lead list so the work is not repeated.

## Method

1. Ran 1,396 of 1,397 backend test files (all except `regression_agent_wave2`, which needs a disposable git-archive source copy, and `test_fixed_measurement_resource_reason.py`, which timed out under coverage) with branch coverage and one coverage context per test function. 7,967 passing test functions (31,977 collected items) have per-test arc coverage; 136 files had local failures (private inputs or CI-only setup) and are excluded.
2. Flagged same-file tests whose arc set is contained in a sibling's: 955 candidates, plus 70 groups of identical coverage across files.
3. Mutation-checked 802 candidates in 363 files (files whose names suggest gates, registry/budget, contract, legacy/adapted, regression, release or acceptance tests were skipped). Per file, up to 6 value mutations (`return` to `None`, `if` negation, comparison flips) were applied one at a time to lines the candidates cover, the file was re-run, and the mutation was reverted. A candidate passed the mechanical rule if it failed under at least 2 mutations and a non-candidate test failed under each of the same mutations. 402 passed.

## Why nothing was removed

The mechanical rule is too weak to justify deleting a test. Sampling the 402 and the 68 identical-coverage ones shows tests with clearly different named behaviours (for example "rejects typed corruption" vs "real factory captures full parent before the consumer"). They run the same large fixtures, so their coverage is dominated by shared setup, and a crude mutation on a shared line is caught by every test that executes it. Coverage equality plus crude-mutation overlap does not show that two tests assert the same thing. Removing them would lose distinct behavioural checks. They are kept; the list is in `test-audit-coverage-leads-20261208.csv` for owner review.

## Findings that are actionable

- **Parametrize multiplication:** 9,220 test functions collect as 38,128 items (about 4.1x). Among passing functions, 635 with at least 10 items account for 43% of all items, and 29 functions with at least 50 items account for 9%. The largest are `test_task43_play_value_contract...all155...` (310 items), `test_ai_public_mana_changes...` (252), `test_produced_type_mana...singleton_type...` (240), `test_task13_seed_loader_migration...all155...` (155) and `test_mini_factory_full_raw_fidelity...` (116). These dominate CI time and are the best place to cut cost if CI duration is the goal, by sharding or sampling the parameter tables rather than deleting tests.
- A removal needs a stronger test than this: for each pair, a mutation targeted at what the candidate asserts (not shared setup) that the sibling also catches. That is a per-pair review, not something to automate blindly.

## Files

- `test-audit-coverage-leads-20261208.csv`: 402 mechanical-rule passes (test, file, covering sibling, arc counts, mutations caught by both). Leads only.
