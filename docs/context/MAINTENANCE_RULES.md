# Maintenance Rules

Prefer constraints over vague aspirations. Load for maintenance, architectural changes, state integrity, optimization, or authority-bearing context changes.

## Scope and seams

Define do-not-change boundaries, acceptance evidence and rollback point before consequential edits. Refactor by responsibility and stable seams, not line count. Keep data, logic, state, presentation and verification separable when the project warrants it. Extract testable helpers before broad restructuring. Do not over-engineer a small prototype.

Keep non-blocking findings on a maintenance roadmap; do not bundle unrelated fixes into the active patch. Do not combine caching, structural extraction or changes to behavior unless the combined scope is explicitly approved.

## State and performance

Use stable identity consistently across state, display, persistence and restoration. Do not infer identity solely from a label or render order. Verify the actual state path when helper tests and live output disagree.

Measure bottlenecks before optimization. Cache only after the fields on which a cached result depends are finalized; document dependencies, build phase, consumers and invalidation risks. Apply the [Fidelity Checks](FIDELITY_CHECKS.md) before claiming a behavior-preserving improvement.

## Context maintenance

Before compressing authority-bearing files, draft a per-file contract specifying protected sections, minimum retained form, justified removals, target reduction and protected gates. Obtain explicit standalone approval before applying it. Run the [regression suite](CONTEXT_REGRESSION_TESTS.md) against baseline and candidate. Restore the smallest necessary rule if a gate regresses; do not equate phrase preservation with acceptance.

## Stop and re-route

Stop affected work if scope unexpectedly expands, protected outputs change, state or security assumptions fail, live output contradicts intent, or an optimization requires relaxed equality. Report the observed evidence and request approval for a revised scope. An audit finding is not authorization to patch.

## Reconciliation

Displayed summary totals must reconcile to current filtered/visible results or explain exclusions, including non-action categories. Do not claim correctness from aggregate counts alone.

## State integrity and helper tests

Where applicable use one stable identity helper across display, button keys, save/hide/prune/restore, session state and filtering. Do not infer identity from labels, partial titles, source groups, paths alone, visual position or render order. Isolate identity, query, pagination, visibility and state-helper defects into focused tests where feasible. Do not use helper tests to justify unrelated broad view extraction or substitute for live-path verification.

## Cache phase / dependency contract

Classify raw-input features (original fields only), enrichment-derived features (after enrichment finalizes), and decision/recommendation-derived features (after decisions, scores, blockers or next steps finalize). For each cached feature document source fields, mutation dependencies, build phase, consumers, invalidation/stale-cache risk and equality tests. Do not build a cache before dependencies are final. Separate measured bottlenecks, runtime modes and algorithm changes; require exact relevant equality before claiming behavior preservation.

## Compression and rollback evidence

For approved authority-bearing compression, preserve the per-file contract, deleted-section justifications, protected phrases/gates, before/after line counts and regression evidence. Reductions above 50% of original line count require human review of the complete deleted-lines diff before acceptance. Preserve a rollback artifact or target for consequential changes; do not mask drift by editing tests to fit new behavior.
