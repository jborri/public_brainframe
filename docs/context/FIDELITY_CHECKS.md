# Fidelity Checks

Purpose: final acceptance checks for scoped work. Verification is not inferred from successful execution.

## Acceptance gate

Before claiming acceptance, identify:

1. Approved action, scope, protected files and behavior.
2. Observed change and evidence from the actual execution path.
3. Whether acceptance criteria and applicable equality gates passed.
4. Unverified surfaces, caveats, blockers and next action.

Inspect exact diffs or artifact contents where relevant. A passing build or isolated helper test does not prove live behavior. Distinguish candidate, verified result and accepted state.

## Core fidelity

Check decision/workflow alignment, scope, routing, data and logic separation, state identity, transparency of outputs, protection of sensitive surfaces, maintenance boundaries, and simplicity. Verify measured performance rather than inferred improvement. Do not convert every local finding into a durable rule.

## Optimization acceptance

For behavior-preserving optimization, compare baseline and candidate using identical inputs, configuration and relevant environment. Require exact row-level equality for applicable outputs, including identity, order unless approved otherwise, values, decisions, blockers and diagnostics. Compare other protected outputs exactly when they are not row-based. Aggregate counts are secondary. Evaluate timing only after equality passes. If equality cannot be established, report the limitation and do not claim behavior preservation. Changed inputs or tolerances require a separately approved scope.

## Evidence partition

Name the two artifacts or states being compared, their versions, the method, findings on each side, and unresolved evidence. Memory, earlier reports, visible snippets, uploads, generated exports and current source are different evidence surfaces. Do not claim a match or current state without inspecting the relevant artifacts.

## Context changes

Authority-bearing compression, splitting or relocation requires approved scope, protected gates and the [regression suite](CONTEXT_REGRESSION_TESTS.md). Phrase presence and reduced line count are not behavioral evidence. Restore the smallest missing rule if a hard gate regresses, after approval.

## Savepoint gate

Before recording accepted state in a [Savepoint](SAVEPOINT_TEMPLATE.md), establish accepted version/status and acceptance basis, change/non-change, verified behavior, output counts/metadata/artifact references where relevant, caveats, non-blockers, next workstream and inactive modules. Distinguish observed and unverified surfaces. Obtain applicable approval to write or update the record. Do not claim acceptance from structural checks alone.

## Transfer fidelity gate

For an authorized [transfer packet](../../BRAINFRAME_NEW_CHAT_TRANSFER_TEMPLATE.md), verify current objective, authority, workflow, changed/uncommitted/needed files, accepted decisions, risks, version identifiers, protected boundaries, authoritative sources, verification status, deferred ideas and next exact action. Apply Verboten's Law: tie each artifact claim to its actual evidence surface; mark missing evidence unverified. Do not infer current state from memory or prior summaries. Preserve privacy and do not transfer new authority.

## Closure

Use the compact checkpoint specified by the [Collaboration Protocol](COLLABORATION_PROTOCOL.md) after major verified closure, keeping verified and accepted state distinct. Verification is not permission to publish; see [Capability Matrix](CAPABILITY_MATRIX.md).

## Additional acceptance boundaries

For context regression, record the ten-dimensional rubric, per-seed scores, compression regression flag and independent hard-gate outcomes from [Context Regression Tests](CONTEXT_REGRESSION_TESTS.md). Passing aggregates cannot offset hard-gate violations. Distinguish structural presence from behavior and simulations from independent tests.

For posture/telemetry, check definitions against authoritative sources, actual task and allowed action. A correct-looking header is not evidence of approval, performance or acceptance. Preserve kiwisystem ordinary sentinel, Illuminations and non-persistence; apply [header stress tests](../../BRAINFRAME_HEADER_POPULATION_STRESS_TEST.md) only during evaluation. Skin activation/neutralization does not change governance.

For state and optimization, verify stable identity across relevant state owners, visible/current output reconciliation, live-path behavior and finalized cache dependencies. Use [Maintenance Rules](MAINTENANCE_RULES.md); exact equality remains primary.
