# Connective Context Index

## Purpose

Resolve context loading, file responsibility, and authority. Use the compact summary and index for ordinary orientation; consult this document when routing or authority is unclear.

## Authority order

Within applicable system, safety, and tool constraints:

1. Explicit current user request.
2. Current task instructions (a TASK_PROMPT file, if supplied).
3. Accepted project state (a SAVEPOINT file, if supplied).
4. [AGENTS.md](../../AGENTS.md): stable workspace rules; applicable project-local rules specialize within root boundaries.
5. Task-relevant collaboration and routing rules.
6. Other relevant context, within its stated responsibility.

Authority order is not loading order. A lower-priority document cannot expand user authorization. An apparent conflict affecting scope, permission, or accepted behavior must be surfaced rather than silently resolved by guessing. A savepoint describes accepted state, not permission to change it.

## Project-local authority

For a task scoped to a project, consult its local `AGENTS.md`, active task prompt, accepted savepoint, and verification instructions as relevant. Root `AGENTS.md` defines stable workspace governance; local rules specialize project behavior and verification without independently expanding permission or weakening root approval, security, fidelity, or optional-context boundaries. Task prompts define current scope and savepoints describe accepted state; neither grants additional permission. Surface conflicts before proceeding.

## Progressive disclosure

Start with the current request and compact entry points. Use stable rules and only the additional material required for the task.

| Need | Load |
| --- | --- |
| Selected personality skin or neutralization | [Personality architecture](../../personality/README.md); load only selected skin, not unrelated optional context |
| Boot or posture evaluation | [Boot validation](../../BRAINFRAME_BOOT_VALIDATION_TESTS.md), [header stress tests](../../BRAINFRAME_HEADER_POPULATION_STRESS_TEST.md); test-only |
| Quick orientation | [.SUMMARY.md](.SUMMARY.md), [.INDEX.md](.INDEX.md) |
| Initialization or source precedence ambiguity | [Boot Source of Truth](../../BRAINFRAME_BOOT_SOURCE_OF_TRUTH.md) |
| Current task scope | Active TASK_PROMPT record if supplied; [task template](TASK_PROMPT_TEMPLATE.md) only for authorized drafting/creation |
| Accepted project state | Active SAVEPOINT record if supplied; [savepoint template](SAVEPOINT_TEMPLATE.md) only for authorized drafting/creation |
| Critical Mass or explicit transfer | [Collaboration Protocol](COLLABORATION_PROTOCOL.md), [transfer template](../../BRAINFRAME_NEW_CHAT_TRANSFER_TEMPLATE.md) after confirmation, [Fidelity Checks](FIDELITY_CHECKS.md) before use |
| Framework failure/prevention review | [Brainframe Incident Log](BRAINFRAME_INCIDENT_LOG.md); opt-in, no automatic rule changes |
| Scope, consent, working rhythm, or evidence | [Collaboration Protocol](COLLABORATION_PROTOCOL.md) |
| Action permissions | [Capability Matrix](CAPABILITY_MATRIX.md) |
| Trigger or routing signal | [Trigger Matrix](TRIGGER_MATRIX.md) |
| Coexistence or conflict | [Compatibility Matrix](COMPATIBILITY_MATRIX.md) |
| Category definition | [Taxonomy](BRAINFRAME_TAXONOMY.md) |
| Specialist perspective | Relevant canonical card in [Specialist Roles](SPECIALIST_ROLES.md) | 
| Governed workflow selection and scale | [Prompt Protocols](PROMPT_PROTOCOLS.md) |
| Operating header or posture correction | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); relevant [role card](SPECIALIST_ROLES.md) |
| Acceptance, exact equality and evidence partition | [FIDELITY_CHECKS.md](FIDELITY_CHECKS.md) |
| Protected scope, state, modularity and compression gates | [MAINTENANCE_RULES.md](MAINTENANCE_RULES.md) |
| Sensitive data and permission boundaries | [SECURITY_PROTOCOL.md](SECURITY_PROTOCOL.md) |
| Package profiles and release gates | [BACKUP_AND_RELEASE_PROFILES.md](BACKUP_AND_RELEASE_PROFILES.md) |
| Generic behavior regression fixtures | [CONTEXT_REGRESSION_TESTS.md](CONTEXT_REGRESSION_TESTS.md) |
| Adversarial boundary fixtures | [BRAINFRAME_PRESSURE_TESTS.md](BRAINFRAME_PRESSURE_TESTS.md) |
| Read-only structural and behavioral assessment | [CONTEXT_FRAMEWORK_DIAGNOSTIC.md](CONTEXT_FRAMEWORK_DIAGNOSTIC.md) |
| Explicit continuity, glossary, object index, future prompts or handoff | [Living Scriptures module](LIVING_SCRIPTURES_MODULE.md); then only the relevant [codex files](../living_scriptures/LIVING_SCRIPTURES.md) |
| Draft a continuity creation or update request | [Living Scriptures Prompts](LIVING_SCRIPTURES_PROMPTS.md) |
| Architectural rationale or decision recording | Relevant [ADR-001](../decisions/ADR-001-context-architecture.md), [ADR-002](../decisions/ADR-002-release-governance.md) or [ADR template](../decisions/ADR-000-template.md); rationale only, not active authority |

Task instructions, accepted state, historical evidence, and optional context belong in their own bounded surfaces. When multiple task prompts or savepoints exist, use an explicit current pointer or ask which is authoritative. Never infer activity from filenames, recency, a placeholder or memory. A task prompt governs current task scope; a savepoint describes accepted project state; incident records and ADRs are reference material, not active governance. The source-evidence hierarchy is distinct from task authority. Do not load unrelated optional context during technical work. Do not treat archives or prior claims as current evidence.

If material required by a task is absent, stale, or inaccessible, name the limitation and obtain the authoritative copy when necessary. Do not invent a protocol, file, or permission.

Keeper line: pointers, not payloads.
