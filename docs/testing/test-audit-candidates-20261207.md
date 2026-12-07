# Test audit: candidate list (2026-12-07, base e8a34bce)

Scope: 9,220 backend test functions in 1,529 files plus 46 frontend test files. Nothing is deleted by this commit; it is the evidence list for review.

Criteria: duplicates, assertions only on what a mock was told to return, implementation-detail tests, permanently skipped, tests that cannot fail. Source-pinned gates, registry/budget tests, release/acceptance contract tests and bug-guard tests are out of scope and are kept.

## Mechanical scan (AST, backend)

| Check | Hits | Verdict |
|---|---|---|
| Unconditional skip/xfail | 1 | Keep. `test_legacy_unknown_source_recast.py` strict xfail pins a known gap and fails if it starts passing (bug guard). |
| Empty or docstring-only tests | 0 | none |
| `assert True` / constant-true asserts | 0 | none |
| No direct assert | 119 | 99 assert through a helper that contains asserts; 20 call a helper that raises or is delegated (checked by hand: `test_native_forge` validation tests use `expect_error`, `test_exile_power_life` uses `native_exile` with asserts, `test_private_cold_reviewed_contract` delegates to a reviewed oracle, `test_source_counter_worker_owned_paths` relies on the guard raising). All can fail. Keep. |
| Identical-body groups | 13 | see below |
| Frontend `.skip` / `xit` / `todo` | 0 | none |

## Duplicate-body groups

Remove (1 test, true duplicate, same function and same arguments, same assertions):
- `backend/tests/test_regression_matrix_sampling.py::test_regression_matrix_falls_back_to_guess_archetype_for_unknown_rows` duplicates `backend/tests/test_deck_selection.py::test_select_representative_decks_uses_guess_for_unknown_rows` (both call `decks.selection.select_representative_decks` with the same row and fake guesser). Keep the one in `test_deck_selection.py`.

Keep (12 groups; same body text but not equivalent coverage):
- `test_optional_land_legacy_grammar.py` (3) vs `test_optional_land_instruction_compiler.py`: the legacy file is documented as byte-preserved pure neighbor functions (avoids a mixed SQL module import); likely tied to source-pinned review gates. Keep.
- `test_paid_trigger_continuation_adapted.py` (4) vs `test_paid_optional_triggers.py`: adapted copy of the original suite; same pin rationale. Keep.
- `test_bounce_stack_aa7_fidelity.py` vs `test_life_cost_022758_fidelity.py` (2): same body, different `CASES` tables, so different coverage. Keep.
- `test_library_fixture_fidelity.py` (1): same body, different `SUBJECTS` vs `CONFLICT_SUBJECTS` parametrization. Keep.
- `test_activated_subtype_sacrifice.py` vs `test_typed_resource_sacrifice_costs.py` (1): one-line parser asserts over different parametrized text sets. Keep.

## Deeper pass (same day)

Mock-only / implementation-detail scan (AST: tests whose only calls are to local fakes or Mock objects): 41 hits, all read or sampled. They call the real code under test (constants, parsers, catalog and migration checks) and can fail, so none are removed. The `*_legacy_*` / `*_adapted` families are byte-preserved copies tied to the gates and are kept.

Frontend: 46 `.test.*` files all contain assertions and none are skipped. Cross-checking every file in `frontend/tests` against `package.json`, `run-browser-ci.sh`, `.github`, scripts and docs found unwired scripts that no runner or workflow ever executes.

## Removals (evidence-backed)

1. `backend/tests/test_regression_matrix_sampling.py::test_regression_matrix_falls_back_to_guess_archetype_for_unknown_rows`. Identical body to `test_deck_selection.py::test_select_representative_decks_uses_guess_for_unknown_rows`. Mutation proof: replacing `guess_archetype_fn(mainboard)` with a constant in `decks/selection.py` (reverted) fails both tests, so the kept test catches everything the removed one does. Both files pass afterward (18 passed).
2. Five frontend scripts referenced nowhere in the repo (no npm script, no `run-browser-ci.sh` entry, no workflow, no doc, no import), so no CI path can fail on them: `browser-foretell.mjs`, `browser-foretell-created.mjs`, `browser-foretell-effects.mjs`, `browser-spree-controls.mjs`, `browser-visible-card-point.mjs`. Foretell and Spree behaviour stays covered by the backend tests.

## Kept but flagged for owner decision

- `frontend/tests/seed-metadata-response-contract.mjs`: needs a private `CATALOG_METADATA_JSON`, so it is a manual check with no CI path.
- `frontend/tests/release-owned/cdp-observer-interface-smoke.mjs`: unreferenced manual smoke test.
- Strict xfail in `test_legacy_unknown_source_recast.py`: bug guard.

## Not done

Per-test mutation checks were run only for the removed duplicate; other tests were kept rather than mutation-tested one by one.
