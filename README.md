# Brainframe

*A contextual architecture for collaborative intellect.*

**Intellect needs context. Context needs governance.**

Brainframe is a modular, document-based framework for human–AI intellectual collaboration. It organizes how context is selected, how authority is interpreted, how work is scoped, and how outcomes are verified.

Rather than accumulating instructions, Brainframe governs their relevance.

> Preserve fluency without context bleed.

## Why Brainframe?

As a collaboration grows, instructions, project history, temporary decisions, and optional context can compete for attention. Access to tools can be mistaken for permission to act, and a successful operation can be mistaken for a verified outcome.

Brainframe separates these responsibilities so that each task can begin with the smallest relevant context and proceed within an explicit scope.

## Foundational principles

| Principle | Purpose |
| --- | --- |
| Start compact, route only as needed. | Progressive disclosure |
| Pointers, not payloads. | Context organization |
| Capability is not permission. | Bounded authority |
| Agreement is not execution approval. | Consent |
| Audit-first is not patch-now. | Separation of diagnosis and action |
| Live output wins. | Evidence-based verification |
| Speed is not success unless fidelity is preserved. | Behavior-preserving optimization |
| Stable does not mean public-safe. | Release governance |

## Conceptual architecture

```text
Current request
      |
Compact context: summary and index
      |
Task-relevant context and authority
      |
Scope and approval boundary
      |
Scoped work
      |
Verification and fidelity
      |
Continuity when needed
```

The diagram describes a collaboration workflow, not an autonomous runtime. Context, diagnostic perspectives, procedures, and action permissions have separate responsibilities. A diagnostic perspective does not confer implementation authority.

## Foundation

```text
.
├── README.md
├── AGENTS.md
└── docs/
    └── context/
        ├── .SUMMARY.md
        └── .INDEX.md
```

- [AGENTS.md](AGENTS.md) — stable workspace rules.
- [Summary](docs/context/.SUMMARY.md) — compact orientation.
- [Index](docs/context/.INDEX.md) — context pointers.

To begin, state the current task and make the foundation available to your assistant. Load relevant context only when the task requires it. Keep task-specific information separate from stable workspace rules.

## Getting started

Brainframe is a portable, document-based collaboration framework. No executable installation is required.

### Setup

1. Obtain a copy of the Brainframe repository from an authorized source.
2. Make its files accessible to your preferred AI assistant or development environment.
3. Identify the repository and version or commit as your authoritative Brainframe source.
4. Initialize using the boot prompt below.
5. Begin with a specific task.

### Boot prompt

> Initialize Brainframe using the designated repository as the authoritative source. Read `AGENTS.md`, `BRAINFRAME_BOOT_SOURCE_OF_TRUTH.md`, `docs/context/.SUMMARY.md` and `docs/context/.INDEX.md`.
>
> Use progressive disclosure. Load additional procedures only when relevant to the current task. Identify missing sources rather than reconstructing their definitions from memory.
>
> Confirm initialization and await instructions.

See [Boot Source of Truth](BRAINFRAME_BOOT_SOURCE_OF_TRUTH.md) for the canonical initialization procedure.

### Optional personality

To use the reference [kiwisystem](personality/kiwisystem.md) personality, make its source available and request the Cozy Local Companion skin.

Personality affects expression, not governance, permission or verification.

### Working with projects

Keep project-local instructions, active task prompts and accepted savepoints separate from Brainframe's foundational context.

Brainframe guides collaboration through inspectable documentation. Its effectiveness depends on the assistant's capabilities, access to sources and adherence to the framework. It is not an autonomous enforcement or security runtime.

## Governance

- [CONNECTIVE_CONTEXT_INDEX.md](docs/context/CONNECTIVE_CONTEXT_INDEX.md) — Loading order, authority and file responsibility.
- [BRAINFRAME_TAXONOMY.md](docs/context/BRAINFRAME_TAXONOMY.md) — Category definitions and boundaries.
- [COLLABORATION_PROTOCOL.md](docs/context/COLLABORATION_PROTOCOL.md) — Collaboration, consent and evidence.
- [CAPABILITY_MATRIX.md](docs/context/CAPABILITY_MATRIX.md) — Action classes and approval requirements.
- [TRIGGER_MATRIX.md](docs/context/TRIGGER_MATRIX.md) — Signal-based routing.
- [COMPATIBILITY_MATRIX.md](docs/context/COMPATIBILITY_MATRIX.md) — Coexistence and conflict resolution.
- [SPECIALIST_ROLES.md](docs/context/SPECIALIST_ROLES.md) — Nine canonical diagnostic lenses and reusable role card template.
- [PROMPT_PROTOCOLS.md](docs/context/PROMPT_PROTOCOLS.md) — Ten prompt types, generic workflow structures and module scale.

Illuminations, defined in the Collaboration Protocol, makes governed posture visible through five fields: Specialist Role, Marginalia, Protocol, Affordance and Charm. It records the active lens, workflow and permission boundary without granting authority. Ordinary low-risk work does not need a governed header.

Use these documents selectively; the presence of a protocol does not make it active.

## Fidelity

- [FIDELITY_CHECKS.md](docs/context/FIDELITY_CHECKS.md) — Acceptance, exact equality and evidence partition.
- [MAINTENANCE_RULES.md](docs/context/MAINTENANCE_RULES.md) — Protected scope, state, modularity and compression gates.
- [SECURITY_PROTOCOL.md](docs/context/SECURITY_PROTOCOL.md) — Sensitive data and permission boundaries.
- [BACKUP_AND_RELEASE_PROFILES.md](docs/context/BACKUP_AND_RELEASE_PROFILES.md) — Package profiles and release gates.
- [CONTEXT_REGRESSION_TESTS.md](docs/context/CONTEXT_REGRESSION_TESTS.md) — Generic behavior regression fixtures.
- [BRAINFRAME_PRESSURE_TESTS.md](docs/context/BRAINFRAME_PRESSURE_TESTS.md) — Adversarial boundary fixtures.
- [CONTEXT_FRAMEWORK_DIAGNOSTIC.md](docs/context/CONTEXT_FRAMEWORK_DIAGNOSTIC.md) — Read-only structural and behavioral assessment.

The fixtures are test specifications, not reported empirical results. Verification requires observed evidence; a passing structural check is not a behavioral regression pass.

## Continuity

- [Living Scriptures module](docs/context/LIVING_SCRIPTURES_MODULE.md) — bounded project-memory workflow.
- [Living Scriptures prompts](docs/context/LIVING_SCRIPTURES_PROMPTS.md) — reusable documentation requests.
- [Living Scriptures templates](docs/living_scriptures/LIVING_SCRIPTURES.md) — unpopulated codex, glossary, continuity log, code object index, future prompts and handoff.

Continuity preserves project knowledge without turning historical records into operational authority. Load these templates only for task-relevant continuity work.

## State and adaptive governance

- [Boot Source of Truth](BRAINFRAME_BOOT_SOURCE_OF_TRUTH.md) — platform-neutral initialization and source binding.
- [Task Prompt Template](docs/context/TASK_PROMPT_TEMPLATE.md) — current task and approved scope.
- [Savepoint Template](docs/context/SAVEPOINT_TEMPLATE.md) — accepted state and evidence.
- [New-Chat Transfer Template](BRAINFRAME_NEW_CHAT_TRANSFER_TEMPLATE.md) — bounded continuity transfer.
- [Brainframe Incident Log](docs/context/BRAINFRAME_INCIDENT_LOG.md) — reusable failure triage and prevention, not automatic rule changes.

Critical Mass pauses ordinary continuation at one hard signal or two soft signals; the Collaboration Protocol governs confirmation, transfer and checkpoint closure. Task, savepoint and incident templates contain no active or historical project records. Source precedence, task authority and action permission remain distinct.

## Optional interpretive references

[Reference index](docs/references/README.md) — task-relevant mathematical and philosophical comparisons. These are not governing context, experimental evidence, or runtime requirements; they are excluded from default boot.

## Architectural decision records (ADRs)

- [ADR-000 — Template](docs/decisions/ADR-000-template.md): reusable decision record structure.
- [ADR-001 — Context architecture](docs/decisions/ADR-001-context-architecture.md): why the framework separates document responsibilities.
- [ADR-002 — Release governance](docs/decisions/ADR-002-release-governance.md): why package classification and action approval are distinct.

ADRs preserve architectural rationale, not active routing authority. Consult only when decision history or architectural rationale is relevant.

## Personality and telemetry

[Kiwi's yearbook portrait and original interview](personality/YEARBOOK.md) — an archival creative reference.

[kiwisystem v0.1](personality/kiwisystem.md) is the reference skin. [Personality architecture](personality/README.md) and the [skin template](personality/template.md) separate configurable expression from governing posture. kiwisystem is also the ordinary no-governance sentinel, distinct from the Illuminations header for governed work. Recalculate posture each turn; a skin is never authority.

## Evaluation

[Evaluation evidence](evaluations/README.md) records observed verification results separately from test specifications and active governance. Offline harness verification is not evidence of model performance.

Use [boot validation](BRAINFRAME_BOOT_VALIDATION_TESTS.md), [header stress tests](BRAINFRAME_HEADER_POPULATION_STRESS_TEST.md), generic regression and pressure fixtures. The regression suite restores ten dimensions scored 0–3 per seed; hard-gate failures remain independently disqualifying. Test specifications are not empirical results.

Future evaluation should compare observable outcomes under matched tasks, models, tools, and inputs. Candidate measures include context consumption, scope fidelity, consent integrity, evidence integrity, continuity, and regression resistance.

No comparative performance claim is made by this foundation.

## Licensing

Brainframe's reusable framework documentation is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE) (CC BY-SA 4.0), to the extent jborri holds rights that can be licensed. Credit: jborri. See [NOTICE.md](NOTICE.md) for licensing scope, attribution and the separate archival creative-asset exclusions.

## Status

**v0.1.0-rc.1 — private release-staging candidate.** The version identifies the documentation candidate, not a published release or Git tag. The intended first public version is v0.1.0, subject to evaluation, release review and separate publication authorization.

This documentation-only framework includes foundation, governance, fidelity and continuity layers, with architectural decision records. It is not a production agent runtime. Independent behavioral evaluation, final privacy/security review and distribution authorization remain pending. No comparative performance claim or public release is made.
