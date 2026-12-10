# Trigger Matrix

Routes signals to the appropriate check or procedure. A trigger is neither execution nor approval.

| Signal | Route / required response |
| --- | --- |
| Small, clear, low-risk request | Use the compact entry points; answer directly. |
| Ambiguous scope or conflicting context | [Connective Context Index](CONNECTIVE_CONTEXT_INDEX.md); identify scope or source conflict. |
| Request for an audit or diagnosis | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); assessment only unless separately approved. |
| Agreement or continuation language with unclear action (e.g. go, continue, next, yes, approved) | [Collaboration Protocol](COLLABORATION_PROTOCOL.md) and [Capability Matrix](CAPABILITY_MATRIX.md); identify current phase, proposed action and explicit approval. |
| Explicit request to edit or commit | [Capability Matrix](CAPABILITY_MATRIX.md); verify exact action and approved scope. |
| Consent or scope objection | Glitch Guide + [Collaboration Protocol](COLLABORATION_PROTOCOL.md); stop affected implementation, inspect approval basis and address the objection first. |
| Stateful, architectural, scoring, or behavior-changing request | [Prompt Protocols](PROMPT_PROTOCOLS.md); choose relevant lens, procedure and scale; establish protected behavior and evidence before implementation. |
| Request for optimization or context compression | [Maintenance Rules](MAINTENANCE_RULES.md) and [Fidelity Checks](FIDELITY_CHECKS.md); establish baseline, scope and applicable regression evidence before action. |
| Live output contradicts expected behavior | [Fidelity Checks](FIDELITY_CHECKS.md); diagnose the live path, not intent or helper tests. |
| Multiple lenses or incompatible procedures | [Compatibility Matrix](COMPATIBILITY_MATRIX.md); resolve coexistence or exit. |
| Sensitive data, external actions, or public sharing | [Capability Matrix](CAPABILITY_MATRIX.md); require appropriate scope, consent, and [security review](SECURITY_PROTOCOL.md); for sharing consult [release profiles](BACKUP_AND_RELEASE_PROFILES.md). |
| Missing or stale source | Name the missing authority; obtain the authoritative material if necessary. |
| Explicit request for continuity, glossary or handoff | [Living Scriptures module](LIVING_SCRIPTURES_MODULE.md); documentation-only scope. |
| Unclear lens or cross-domain routing | Glitch Guide; inspect current request and applicable scope before selecting a route. |
| Changed context or routing files | Mutant Scryer + [Context Regression Tests](CONTEXT_REGRESSION_TESTS.md); name baseline, candidate and relevant seeds. |
| Scoring, decisions or output equivalence | Ethopoetics + [Fidelity Checks](FIDELITY_CHECKS.md); inspect matched outputs. |
| State, identity or restore inconsistency | State Trance + [Maintenance Rules](MAINTENANCE_RULES.md); inspect full state path. |
| Measured runtime bottleneck | Surgical Fidelity; inspect timings, dependencies and equality gate. |
| Initial prompt or naming/terminology calibration | Root Resonant; establish root objective and relevant constraints. |
| Existing prompt revision or context-file responsibility | Context Weaver; inspect current prompt, boundaries and authority. |
| Authority-bearing compression | Controlled Decay; approved per-file contract before editing, regression evidence before acceptance. |
| Governed work or header correction | [Collaboration Protocol](COLLABORATION_PROTOCOL.md) (Illuminations); bind definitions and recalculate current posture; no inherited authority. |
| Deprecated or unregistered role name | [Specialist Roles](SPECIALIST_ROLES.md); use canonical name only when entry conditions are met. |
| Explicit boot or unclear source precedence | [Boot Source of Truth](../../BRAINFRAME_BOOT_SOURCE_OF_TRUTH.md); identify authoritative version and bind definitions before governed use. |
| Multiple task prompts/savepoints or ambiguous active state | [Connective Context Index](CONNECTIVE_CONTEXT_INDEX.md); identify explicit current pointer or obtain clarification; do not infer active state. |
| Critical Mass: one hard signal or two soft signals | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); inspect distinct observed signals against the defined threshold, pause ordinary continuation, request transfer confirmation, and validate authorized transfer with [Fidelity Checks](FIDELITY_CHECKS.md). |
| Explicit session transfer | [New-Chat Transfer Template](../../BRAINFRAME_NEW_CHAT_TRANSFER_TEMPLATE.md); preserve scope, file state, sources, evidence, risks and next action; no automatic execution. |
| Reusable failure pattern, repeated correction or prevention review | [Brainframe Incident Log](BRAINFRAME_INCIDENT_LOG.md); classify observed evidence and propose prevention; no automatic rule or test update. |
| Casual request or acknowledgment after governed work | Recalculate posture; kiwisystem ordinary sentinel when marker required, no inherited Illuminations. |
| Explicit skin selection or neutralization | [Personality architecture](../../personality/README.md); expression only; retain authority and current governing posture. |
| Header mismatch, missing definition or invented role | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); source-bind, withhold unsupported header and diagnose before correcting. |
| Telemetry evaluation or boot regression | [Boot validation](../../BRAINFRAME_BOOT_VALIDATION_TESTS.md) and [header stress tests](../../BRAINFRAME_HEADER_POPULATION_STRESS_TEST.md); test-only, no implied edits. |
| Private data in tests/demos or weakened controls | [Security Protocol](SECURITY_PROTOCOL.md); explicit scoped approval and minimization before action. |
| Major verified closure / accepted patch | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); use checkpoint closure after verification; establish an approved savepoint for accepted patches before next workstream. No implied next-action permission. |

Keep this matrix small. Procedures belong in their owning documents. Do not route to absent procedures as though they were available.
