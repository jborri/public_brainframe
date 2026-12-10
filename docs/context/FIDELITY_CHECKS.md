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

## Closure

Record accepted version, change and non-change, evidence, caveats and next workstream if a savepoint is requested. Verification is not permission to publish; see [Capability Matrix](CAPABILITY_MATRIX.md).
