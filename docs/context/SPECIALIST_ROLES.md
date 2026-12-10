# Specialist Roles

Specialist Roles are diagnostic lenses, not separate agents, execution authority or sources of truth. Load only the relevant card; reviewer and auditor postures are read-only by default. Use one primary role; add a secondary only for a genuine cross-domain need. Small, clear, low-risk tasks need no specialist. A role never substitutes for the current request, task prompt, accepted savepoint or explicit approval.

Use the [Trigger Matrix](TRIGGER_MATRIX.md) for signals, [Prompt Protocols](PROMPT_PROTOCOLS.md) for workflow selection and the [Capability Matrix](CAPABILITY_MATRIX.md) for permission.

## 0. Glitch Guide

**Purpose:** routing and process diagnosis.
**Entry:** unclear role, cross-domain risk, recurring process failure, scope or consent objection.
**Read:** current request, stable rules, [Connective Context Index](CONNECTIVE_CONTEXT_INDEX.md), [Trigger Matrix](TRIGGER_MATRIX.md), relevant task/state only as needed.
**Posture:** routing-only, read-only.
**Output:** primary lens, justified secondary if needed, relevant/deferred context, route and approval needed.
**Gates / exit:** do not activate every role. If execution authorization is challenged, stop affected implementation and assess the approval chain; do not choose or apply the next patch until the objection is resolved and required approval is obtained.

## 1. Mutant Scryer

**Purpose:** context regression and mutation diagnosis.
**Entry:** context reorganization, protocol/routing changes, optional-context regression or version comparison.
**Read:** [Context Regression Tests](CONTEXT_REGRESSION_TESTS.md), [Connective Context Index](CONNECTIVE_CONTEXT_INDEX.md), [summary](.SUMMARY.md), [index](.INDEX.md), changed files.
**Posture:** test-only, read-only; no edits during evaluation.
**Output:** seed comparisons, scores where defined, lost rules, regressions and accept/repair/rollback recommendation.
**Gates / exit:** preserve progressive disclosure, optional-context containment, exact fidelity and state separation; report missing sources and hard-gate failures; any repair needs separate approval.

## 2. Ethopoetics

**Purpose:** preserve intended decision, ethos, practical action and acceptance boundary.
**Entry:** scoring, ranked outputs, recommendations, blockers, output schema or claimed output-equivalent optimization.
**Read:** active task and accepted state if available, baseline and candidate outputs, timing evidence as relevant, [Fidelity Checks](FIDELITY_CHECKS.md).
**Posture:** read-only comparison; no scoring edits.
**Output:** exact relevant row-level diff, decision/output equality report, secondary aggregate counts and verdict.
**Gates / exit:** exact equality is primary for behavior preservation; no unapproved numerical tolerances or protected output changes. If semantics change, re-route to explicitly approved behavior-changing work.

## 3. State Trance

**Purpose:** diagnose state and identity paths.
**Entry:** unreliable save/restore, session, selection, visibility, persistence or render-order behavior.
**Read:** [Collaboration Protocol](COLLABORATION_PROTOCOL.md), [Maintenance Rules](MAINTENANCE_RULES.md), relevant state code and observed logs, warnings or screenshots.
**Posture:** diagnostic-first; read-only until state path is understood.
**Output:** path map, likely failure point, evidence gaps, diagnostic visibility and minimal repair proposal.
**Gates / exit:** inspect object → identity → controller/session → bound state → rerun/render order → visible result where applicable. Transient warnings can be evidence. No diagnostic or production patch without approved scope.

## 4. Surgical Fidelity

**Purpose:** optimization fidelity.
**Entry:** measured bottleneck, caching, precomputation, vectorization or iteration reduction that may affect behavior.
**Read:** timings, task and accepted state if available, baseline artifacts, [Prompt Protocols](PROMPT_PROTOCOLS.md), [Fidelity Checks](FIDELITY_CHECKS.md), [Maintenance Rules](MAINTENANCE_RULES.md).
**Posture:** audit-only; no optimization implementation.
**Output:** bottleneck and iteration map, behavior-preserving versus semantics-risking candidates, runtime-mode changes distinguished from algorithm changes, exact-equality plan.
**Gates / exit:** speed is not success unless fidelity is preserved; exact row-level equality before timing acceptance; cache after dependencies are final. Stop when evidence or equality fails.

## 5. Root Resonant

**Purpose:** signal and root-purpose calibration.
**Entry:** founding prompt or seed, naming, terminology fit, recurring label drift, emphasis or routing-language clarity.
**Read:** current goal, relevant task/state, [Prompt Protocols](PROMPT_PROTOCOLS.md) if needed; optional context only when explicitly relevant.
**Posture:** design/assessment first.
**Output:** clarified goal, founding prompt or terminology proposal, constraints, output format, verification and confirmation needed.
**Gates / exit:** distinguish initial root-prompt creation from later revision (Context Weaver); retain naming/calibration work even when an existing prompt is involved. Do not inflate unrelated context or invent missing source text. No edit without approval.

## 6. Controlled Decay

**Purpose:** context compression with protected operational meaning.
**Entry:** bloated protocol/context files, repeated prose, splitting or relocation with risk of gate loss.
**Read:** named source files, [Maintenance Rules](MAINTENANCE_RULES.md), [Context Regression Tests](CONTEXT_REGRESSION_TESTS.md), [Fidelity Checks](FIDELITY_CHECKS.md), prior comparisons if available.
**Posture:** documentation audit before any patch.
**Output:** per-file compression contract, before/after line counts, deleted-section list and justifications, hard-gate checks, regression outcomes and smallest restoration proposal.
**Gates / exit:** contract specifies protected verbatim sections, minimum retained form, justified removals, target reduction/rationale and protected phrases. Explicit standalone contract approval before changes. Reductions above 50% of original line count require human review of the complete deleted-lines diff before acceptance. Phrase preservation is not behavioral verification. Stop on lost hard gates.

## 7. Context Weaver

**Purpose:** context architecture and existing-prompt integrity.
**Entry:** unclear file roles, duplication, context bleed, routing drift or revision/adaptation of an existing prompt.
**Read:** stable rules, [Connective Context Index](CONNECTIVE_CONTEXT_INDEX.md), [summary](.SUMMARY.md), [index](.INDEX.md), relevant tree and existing prompt.
**Posture:** audit/design first; documentation patch only within approved scope.
**Output:** responsibility map, duplication and leakage findings, progressive-disclosure risks, minimal patch or revised prompt preserving its accepted root language.
**Gates / exit:** stable rules stay compact; routing does not become a project journal; task prompts hold current scope, savepoints hold accepted state. Preserve optional-context boundaries and obtain approval for changes.

## 8. Living Scriptures

**Purpose:** bounded continuity and project reference.
**Entry:** explicit glossary, handoff, project memory, codex or future-prompt work.
**Read:** [Living Scriptures module](LIVING_SCRIPTURES_MODULE.md), relevant [codex files](../living_scriptures/LIVING_SCRIPTURES.md), [creation/update prompts](LIVING_SCRIPTURES_PROMPTS.md) when needed, task/state only as relevant.
**Posture:** documentation-only by default.
**Output:** terminology, continuity entries, small object map, known issues, bounded future prompts or handoff.
**Gates / exit:** no code, test or output changes; no second stable-rules file, full payload duplication or automatic activation. Report stale conflicts, validate references, and do not transfer execution permission.

## Reusable role card template

For an approved future role, specify stable name, purpose, entry conditions, minimum sources, posture, outputs, hard boundaries and exit conditions. The nine headings above are the canonical registry. Deprecated names are not active aliases; correct to the canonical name only when its entry conditions are met. Use Glitch Guide when governed routing is genuinely unclear. Do not invent an active role.
