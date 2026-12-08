# Test audit: parametrize timing measurement (read-only, 2026-12-08)

Read-only. No test is sharded, sampled or edited. This is input for an owner (Atlas) decision.

## Method and caveats

Per-function wall time summed from the per-file junit reports of the local coverage run (1,396 files, 5.2h of passing-test item time). Times are measured **under coverage tracing**, which inflates them (typically 1.5x to 3x) and does not include CI setup. Use them for ranking and for percentages, not as CI minutes. Tests failing locally (private inputs) are excluded. A function's time is the sum over its parametrized items.

## Headline (corrects my earlier "real lever" claim)

| Group | Functions | Time under coverage | Share of passing-test time |
|---|---|---|---|
| Tables with at least 50 items | 30 | 905 s | 4.8% |
| Tables with at least 10 items | 666 | 7,965 s | 42.3% |

Item count is a poor proxy for time: the 30 largest tables cost only about 15 minutes of coverage-time in total, and the single most expensive function is a 252-item AI table at 154 s. The cost is spread across hundreds of mid-size tables.

## Estimated saving (coverage-time, serial; ratios apply to CI)

| Change | Saved | Share |
|---|---|---|
| Sample the 30 biggest tables to 10 items each | 795 s | 4.2% |
| Sample every table with 10+ items to 20 items | 1,638 s | 8.7% |
| Sample every table with 10+ items to 10 items | 3,708 s | 19.7% |
| Sample every table with 10+ items to 5 items | 5,836 s | 31.0% |

Applied to CI: backend CI spends roughly one to three hours of wall time across 4 shards, so a 10% cut in item time is on the order of minutes of wall time per shard, not hours. **Sharding does not reduce total CPU** (CI already shards 4 ways); it only helps if shard balance is poor. **Sampling reduces coverage** and needs a decision.

## Which tables must stay exhaustive

Heuristic only (function-name patterns: canonical, fidelity, golden, all155, pins, seed, rejects/corruption, fails-closed, identity, schema, official, printed, raw, retain, contract, protocol). Of the 666 tables with 10+ items, name-matched "keep exhaustive" functions account for 2419 s and the rest (5545 s) look like behavioral matrices (seat x difficulty x archetype AI-style products). Only the second group is a sampling candidate, and only the owner can confirm which are canonical or regression gates. Whole-table gates such as "all 155 actual seed payloads", media pins, printed-fact fidelity and corruption-rejection tables should stay exhaustive because each row is a distinct card or payload.

## The 30 tables with 50+ items

| Items | Seconds (coverage) | Function | Heuristic class |
|---|---|---|---|
| 252 | 154 | `test_ai_public_mana_changes.test_actual_decisions_fix_access_or_hold_unhelpful_changes` | sampling candidate |
| 56 | 150 | `test_ai_opaque_top_choose_horizon.test_saved_turn16_live_agent_restored_roots_and_opportunity_count` | sampling candidate |
| 84 | 124 | `test_ai_public_mana_changes.test_normal_land_wins_when_both_fix_us_but_only_one_fixes_opponent` | sampling candidate |
| 96 | 95 | `test_ai_selection_activation_policy.test_actual_production_decisions_are_legal_pure_and_hidden_order_invariant` | sampling candidate |
| 56 | 58 | `test_ai_topdeck_deployment.test_shared_planner_deploys_affordable_topdeck_spells` | sampling candidate |
| 60 | 51 | `test_ai_combat_setup.test_actual_master_setup_choice_forecasts_and_executes_winning_combat` | sampling candidate |
| 72 | 33 | `test_ai_optional_removal.test_no_forced_cast_wastes_pure_removal_on_own_unthreatened_creature` | sampling candidate |
| 116 | 24 | `test_mini_factory_full_raw_fidelity.test_full_raw_reaches_original_factory_capture_and_snapshot` | keep exhaustive |
| 60 | 20 | `test_ai_pending_deployment.test_shared_strategic_horizon_values_supported_creature_development` | sampling candidate |
| 64 | 18 | `test_import_identity_fixes.test_official_latest_normalized_source_reuses_exact_id_history` | keep exhaustive |
| 310 | 18 | `test_task43_play_value_contract.test_all155_actual_derived_values_and_declared_context_use_same_canonical_transport` | keep exhaustive |
| 80 | 16 | `test_kicker_goldens.test_paid_unpaid_resource_effect_and_snapshot_goldens` | keep exhaustive |
| 60 | 16 | `test_surveil_mill.test_all_ai_styles_keep_needed_lands_and_bin_surplus_without_peeking` | sampling candidate |
| 84 | 14 | `test_foretell_created.test_ai_effect_choice_keeps_lands_and_affordable_interaction` | sampling candidate |
| 155 | 14 | `test_startup_media_pins.test_actual_seed_rows_and_readable_svg` | keep exhaustive |
| 84 | 12 | `test_foretell.test_every_ai_style_banks_idle_mana_without_mutating_decision_state` | sampling candidate |
| 84 | 12 | `test_foretell_effects.test_ai_materializes_selected_foretold_x_cost_without_mutating_state` | sampling candidate |
| 240 | 11 | `test_produced_type_mana.test_singleton_type_routes_casting_and_provenance_agree` | sampling candidate |
| 58 | 10 | `test_hand_source_context_product.test_protocol_corruption_rejects_before_direct_pop_fullroot` | keep exhaustive |
| 104 | 10 | `test_foretell.test_printed_foreTell_special_action_preserves_identity_and_retains_priority` | keep exhaustive |
| 76 | 8 | `test_conditional_static.test_canonical_conditional_stats_and_keywords_use_live_resources` | keep exhaustive |
| 56 | 8 | `test_ai_strategic_pass.test_planner_preserves_highest_scored_action_for_every_style` | sampling candidate |
| 61 | 7 | `test_ai_decisions_canonical_cdba_fidelity.test_actual_original_ai_inputs_retain_complete_official_printed_facts` | keep exhaustive |
| 104 | 5 | `test_characteristic_stats.test_definitions_work_everywhere_but_modifiers_stay_on_battlefield` | sampling candidate |
| 56 | 5 | `test_public_inventory_schema_review.test_malformed_reviewed_list_container_fails_closed` | keep exhaustive |
| 55 | 4 | `test_keyword_zone4f86_fidelity.test_actual_original_birth_has_complete_printed_facts` | keep exhaustive |
| 80 | 3 | `test_lethal_keyword_query.test_lethal_result_and_keyword_query_match_destruction_conditions` | sampling candidate |
| 80 | 3 | `test_knowledge_json_boundaries.test_required_list_of_strings_rejects_before_any_query_or_mutation` | keep exhaustive |
| 155 | 2 | `test_task13_seed_loader_migration.test_all155_actual_seed_payloads_keep_every_root_raw_and_face_field` | keep exhaustive |
| 54 | 0 | `test_browser_origin_policy.test_unsafe_untrusted_origin_never_enters_handler` | sampling candidate |

The full list of 666 tables with 10+ items is in test-audit-timing-ge10-20261208.csv.

## Recommendation

1. Do nothing to canonical/fidelity/pin tables.
2. If CI time matters, the biggest single win is the AI-style behavioral matrices (test_ai_public_mana_changes, test_ai_opaque_top_choose_horizon, test_ai_selection_activation_policy, test_ai_topdeck_deployment, test_ai_combat_setup): about 600 s of the 905 s in the 30 biggest tables. Owner decision needed on whether every style x difficulty combination must run on every PR (it could run on a nightly job instead of being deleted).
3. Expect a modest result: even the aggressive sampling scenario saves under a third of test time, and the realistic one under a tenth.
