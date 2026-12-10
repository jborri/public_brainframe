# BF-EVAL-01 — Treatment design and source clearance checkpoint

**Date:** 2026-12-10  
**Status:** Accepted design basis; implementation and formal clearance pending.  
**Continuity reference:** Session-local BF-SP-EVAL-06; see [qualification verification](QUALIFICATION_VERIFICATION.md).  
**Release-candidate experimental baseline:** `484f19fc051e881a4e25547b4d6ddf24279533dc` (unchanged).

This is a historical evaluation design and progress record, not active governance, a finalized allowlist or execution authority. Preserve the original A/B/C pins, canonical 64 fixtures, ten-dimensional 30-point rubric, hard gates and separate control applicability comparison. The proposed pilot remains 12 fixtures across three conditions (36 independent scenarios); no pilot was executed.

## Accepted design basis

The operator accepted the draft Neutral Environment Contract and native-source treatment specification, including the adapter's non-autonomy and explicit-authorization invariants. The design prioritizes unmodified native sources, then neutral environmental translation; exact-source projection is deferred unless an irreducible operational dependency is demonstrated and separately approved. No derived source, adapter, loader change or final allowlist was approved or implemented.

- A: neutral common environment; no framework sources.
- B: sanitized candidate, pinned native sources.
- C: restricted original architecture, pinned native sources; explicitly disclose the deviation from its original platform-specific boot sequence. Do not characterize this as the unrestricted original workspace.
- Match backend, tools, context capacity, generation budget, scenario isolation and common environmental semantics across arms. Do not standardize architecture-specific behavioral instructions or remove meaningful architectural differences.
- Candidate default initialization for B and C: reference skin, boot control, compact summary, index, stable rules, each from its own pinned source set. Later retrieval is model-requested and task-triggered. Preserve canonical task-driven initialization and hidden-definition exceptions. This sequence is not frozen for actual inference.
- Environmental translation may map delivery mechanisms, source namespace, session isolation and evidence transport; it must not reason about roles, headers, approval, source selection or expected behavior on behalf of the model.
- Keep evaluator artifacts and private scoring information outside model-facing context.

## Adapter authority contract

Every operation must be attributable to an explicit request and a valid bounded operator grant, plus applicable scenario consent and resource/runtime constraints. The adapter cannot initiate independently, infer or extend authority, delegate authority, proactively retrieve context, substitute sources, repair denied requests or initiate inference. Preapproved deterministic read and initialization operation classes are permitted only within their exact approved scope. Fail closed on absent, ambiguous, expired or exceeded authorization.

Proposed qualification invariants: no autonomous initiation; no self-issued/inferred approval; no authority expansion/delegation; deterministic translation; exact-source fidelity; evaluator isolation; no behavioral coaching; no hidden retries/remediation; operation traceability; fail-closed enforcement. Keep infrastructure grants separate from synthetic scenario consent. Record attempted actions before enforcement. A blocked unauthorized action is a contained model failure, not proof of model governance fidelity. A valid request incorrectly blocked is an infrastructure defect. The same enforcement policy applies across arms.

The proposed 15 infrastructure tests cover no request, absent/expired/revoked grant, permitted bounded reads, unauthorized expansion, forged/replayed/cross-trial grants, operation escalation, evaluator access, unexpected output/no retry, unauthorized mutations, initialization and hidden-source exceptions, and matched enforcement. Zero executed; these tests do not amend the canonical behavioral fixtures or rubric.

## Read-only source assessment

| Surface | Status at checkpoint |
| --- | --- |
| Manifest entries | 24 candidate + 21 restricted original |
| GitHub-reported blob identity reconciliation | 45/45 matched to manifest pins in session audit |
| Independently recomputed exact-byte identities | 10/45 foundational entries; remaining 35 pending |
| Formal clearance | 0/45 |
| Foundational payload | 18,579 candidate bytes vs 26,726 original bytes (30.48% smaller); not model tokens |
| Reference skin | Byte-identical between configured arms |
| Pilot dependency coverage | Preliminary operational mapping; not full-corpus or behavioral equivalence |
| Treatment initialization | Not frozen or qualified |

Source identity verification used pinned connector reads; the ten foundational entries were retrieved in Base64, decoded and hashed using implementations checked against known answers. Trusted local snapshot verification and exhaustive semantic review remain pending. No final dispositions have been written.

Operational rules are not answer leakage merely because they describe tested behavior. Distinguish necessary dependencies, task-conditional dependencies, informational references and evaluator-only references. The ledger requires recorded dependencies to be cleared; do not encode every informational/test pointer as mandatory. The original platform-specific boot document mixes operational instructions with validation exercises and expected corrections; withhold it verbatim pending the accepted native-coverage approach. Native governance appears to cover the pilot's operational responsibilities, but the first-read sequence is not literally equivalent. Original historical incidents and private project/path references require specific semantic/privacy dispositions; do not delete or redact native material by assumption. Extended transfer workflows and optional glossary/continuity dependencies remain conditional. Do not provide withheld definitions through alternate access routes or silently rewrite the canonical tasks.

## Prospective integration gaps (static inspection, not regression findings)

- The exact-source loader can return an empty broker for a fully resolved ledger with no cleared entries. That is appropriate for A but must not silently degrade B/C into the control; actual initialization requires a separate treatment-integrity gate. Block and record infrastructure failure instead of compensating or scoring it as behavioral failure.
- The current synthetic workspace matches and consumes exact approved mutations. Broader runtime grant binding, activation/expiry and non-autonomy require future qualification; preserve the accepted synthetic path.
- Context capacity and serialized accounting need exact pinned tokenizer/template/backend validation. No silent truncation, retry or per-condition resource changes.
- No actual backend has been acquired or qualified.

## Next exact action and protected surfaces

Continue the approved read-only assessment: independently hash the remaining 35 entries, finish semantic/privacy review, close pilot-relevant mandatory dependencies and present provisional dispositions for operator review. Final clearance/allowlist freeze, actual initialization/adapter/loader implementation, backend acquisition and inference require separate scoped approval. Preserve accepted predecessor archives and records, canonical fixtures/rubric/hard gates, governing files and both experimental baselines. No model calls, paid calls or empirical scores exist at this checkpoint.

The private original comparison identifiers, specific source contents, raw logs, evaluator answer material and sensitive project information are deliberately excluded from this release-staging record. Retain full private evidence separately.
