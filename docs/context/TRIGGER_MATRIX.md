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
| Verified milestone | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); report observed closure and limits. |

Keep this matrix small. Procedures belong in their owning documents. Do not route to absent procedures as though they were available.
