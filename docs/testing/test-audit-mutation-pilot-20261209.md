# Test audit, phase 3: targeted-mutation pilot (2026-12-09, base dea3ab6)

Result: **0 of 10 pilot pairs confirmed as duplicates. No tests removed.** Docs only. Following the supervisor decision, the review stops at this 10-pair pilot and is not scaled to the other 392 leads in `test-audit-coverage-leads-20261208.csv`.

## Why a pilot

Phase 2 (`test-audit-coverage-20261208.md`) found 402 same-file coverage-subset "leads" but concluded its mechanical rule was too weak: crude mutations on shared fixture lines are caught by every test that runs them. This pilot tried a stronger, targeted check on 10 pairs to see whether any lead is a real duplicate.

## Method

For each pair (lead test A, covering sibling B):

1. Run A's test file once under branch coverage with one coverage context per test function (throwaway venv, `coverage==7.10.7`).
2. Take the source lines A executes (excluding test files) and rank them by how few tests cover them, so shared fixture and setup lines rank last.
3. Apply up to 12 single mutations one at a time (negate an `if`/`while` condition, `return` value to `None`, flip a comparison, swap `and`/`or`) on the rarest lines. After each, rerun the whole test file and record which tests fail. Each source file was restored byte-for-byte after every mutation, and a hash of every backend `.py` file was compared before and after each pair (all 10 pairs: restored exactly).
4. Verdict: **A-distinct** if some mutation is killed by A but not by B; **mutation-subsumed** if A kills at least one mutation and B kills every one A kills; **inconclusive** if A kills none of the mutations that could be generated.

Pairs were chosen as the 10 lowest-arc leads from distinct files, excluding names containing `http` or `audit`, so they are the cheapest, least setup-dependent leads, not a random sample.

Runs used isolated, `.git`-free source copies with a `.private` marker file and sibling temp directories, as the repository README prescribes. The locked project venv was not modified (`pip freeze` equals `requirements-py312-linux.lock`, 28 packages).

## Results

| # | File | Verdict | Mutations (A kills / A-only) |
|---|------|---------|------------------------------|
| 0 | `test_token_images.py` | subsumed (tool) | 6 (3 / 0) |
| 1 | `test_training_engine_cache_fingerprint.py` | distinct | 3 (2 / 2) |
| 2 | `test_copy_dict_preflight.py` | subsumed (tool) | 8 (4 / 0) |
| 3 | `test_capacity_uncertainty_identity.py` | subsumed (tool) | 12 (12 / 0) |
| 4 | `test_forge_checkpoint_routes.py` | subsumed (tool) | 7 (7 / 0) |
| 5 | `test_nested_card_copy.py` | distinct | 9 (7 / 1) |
| 6 | `test_closed_matrixquota_training_export.py` | inconclusive | 12 (0 / 0) |
| 7 | `test_corpus_index_apply.py` | inconclusive | 12 (0 / 0) |
| 8 | `test_effect_cost_scope_revocation.py` | inconclusive | 6 (0 / 0) |
| 9 | `test_knowledge_json_boundaries.py` | inconclusive | 10 (0 / 0) |

### The 4 tool-subsumed pairs are false positives

In each, both tests execute the same shared route or fixture code, so the same mutations kill both, but they assert different behaviours:

- **#3 capacity identity** (read in full): A only checks that `registered_file_owner.require()` passes for a registered regular file. B checks that an uncertain owner denies a nested activity with `CapacityIntegrityError`. Different assertions.
- **#4 forge checkpoint routes** (read in full): A checks that blocking manager calls run on a different thread from the async event loop. B checks that `action_id` length boundaries (1 and 100 characters) are forwarded to the manager. Different assertions.
- **#0 token images** and **#2 copy dict preflight**: judged from the test names only (generic-token-art fallback versus never fetching the network; memo replacements including keys, values and falsey roots versus not entering helper-local generator frames). Names indicate different behaviours; the bodies were not reviewed line by line. Treat these two as less strongly supported than #3 and #4.

### Inconclusive pairs

For #6 to #9, A caught none of the mutations that could be generated on its rarest-covered lines. That means the mutation operators did not reach what A asserts (for example exact-capsule or byte-preservation checks), not that A is redundant. No conclusion is drawn.

## Consequence

The mutation-subsumption signal over-reports redundancy: all four tool-flagged pairs turned out to be distinct on reading. This is consistent with the phase-2 conclusion that coverage and mutation overlap do not show two tests assert the same thing. Removing any of the 402 leads needs a per-pair review of what each test asserts, and the pilot found none worth removing.

## Evidence and archiving

Raw evidence is kept locally in the session scratchpad, not in the repository: the full backend run log and JUnit XML (`run1.*`), the corrected isolated reruns (`rerunC*.xml`) and the per-pair pilot JSON (`pilot*.json`). **Archiving to `/mnt/rchfiles/codex-storage/mtg-deck-testing-lab/` is pending:** that path returns "No such device" (the NFS mount is unreachable), and nothing was archived elsewhere.

## Full-suite run context (same session, for reference)

About 42,500 test items pass in isolated copies. No genuine failures were found. The remainder cannot run in this environment: about 700 tests need private evidence inputs (`MTG_*_EVIDENCE`, `MTG_HEAT_WITNESS`), 25 in `test_paid_optional_view_consumer_audit.py` only run under GitHub Actions, and 3 in `test_release_token_media_packaging.py` read the unreachable `/mnt/rchfiles` path. No test was permanently skipped; the only xfail is the strict bug guard in `test_legacy_unknown_source_recast.py`.
