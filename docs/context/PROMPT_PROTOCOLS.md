# Prompt Protocols

Reusable workflow structures, not automatic execution permissions. Use the smallest relevant procedure and scale. Consult the [Capability Matrix](CAPABILITY_MATRIX.md) for action approval and the [Collaboration Protocol](COLLABORATION_PROTOCOL.md) for scope, consent and reporting. The named application-specific module catalog is not included in this skeleton.

## Module template

```text
Seed:
Objective:
Lifecycle stage:
Scale: Light / Standard / Deep
Candidate procedure or module:
Relevant Specialist Role (if needed):
What it would do / why it fits:
Risk / overbuild:
Status: Primary / Secondary / Optional / Deferred
Recommended path:
Do-not-change:
Verification:
Approval required:
```

Select only relevant procedures. The user may choose, combine, rank, reject or defer candidates. Selection is not permission to execute a gated action.

## Module scale

- **Light:** small copy changes, bounded low-risk fixes, simple verification.
- **Standard:** ordinary audits, version plans, scoped interface, state or performance work and verification.
- **Deep:** broken systems, architecture, persistent state, repeated failures or changes that risk protected decisions, outputs, connectors or behavior.

Use the lightest scale that preserves fidelity. Scale describes depth, not authority.

## Prompt Type Ladder

| Prompt type | Purpose | Boundary |
| --- | --- | --- |
| Assessment | Evaluate material | Verdict and risks; no edits |
| Audit | Inspect system or plan | Findings and candidates; no implementation |
| Diagnostic Refresh | Revisit with new evidence | Compare prior and current; no edits |
| Design | Develop a plan | No implementation |
| Textual Patch | Edit approved documentation | No app, test, output or baseline changes |
| Replay Test | Add or adjust approved tests or replay scripts | No production behavior changes |
| Implementation | Apply approved scope | No adjacent features |
| Verification | Assess observed results | Pass/partial/fail, blockers and next recommendation |
| Rollback | Restore or isolate failed change | Approved scope; preserve evidence |
| Freezepoint | Preserve accepted state and artifacts | No new feature work |

Non-mutating replay scripts that execute production code for comparison are test-only artifacts. Do not confuse this classification with permission to access sensitive data or modify production state.

## Reusable invocation structures

### Assessment

State the subject, relevant sources, strengths, risks, blockers versus non-blockers and recommended next step. No edits.

### Audit

Define inspection scope, baseline and evidence; identify causes, gaps and candidate repairs; separate blockers from roadmap observations. Propose verification and ask for implementation approval if needed. Do not implement.

### Diagnostic Refresh

Identify the earlier diagnosis and new evidence; compare named versions or observations, identify what changed and what remains uncertain, revise findings and recommend the next bounded action. No edits.

### Design

Specify objective, likely files and functions, data/state boundaries, acceptance tests, rollback target and do-not-change list. Identify approval required. Do not implement.

### Textual Patch

After explicit approval, modify only named documentation. Preserve application code, tests, outputs and baselines. Report changed sections, protected files, structural checks, remaining limitations and recommendations. Authority-bearing compression retains its separate contract gate.

### Replay Test

After applicable approval, add or adjust only named test artifacts. Use matched inputs; preserve production behavior and baselines. Report tests, commands, observed results and the behavior protected. No test edits that mask drift.

### Implementation

Apply only approved scope. Report approval basis, exact changes, protected surfaces, behavior changed and preserved, validation, outputs, unresolved limitations and next recommendation.

### Verification

Use [Fidelity Checks](FIDELITY_CHECKS.md) to compare observed evidence against criteria. Exact row-level equality is required for applicable behavior-preserving optimization. Apply Verboten's Law: name evidence surfaces, versions and method; mark unverified claims. Recommend acceptance, repair, rollback or further audit without granting approval.

### Rollback

Identify failed change, target state, protected evidence, files or actions to revert, rollback risks and post-rollback checks. Obtain applicable approval before mutation; do not erase unrelated changes.

### Freezepoint

Preserve accepted state, version, outputs, metadata, timing where relevant, artifact references, evidence, caveats, protected boundaries, next workstream and inactive procedures. Obtain applicable approval before creating or committing artifacts. Do not add features or mark unverified results accepted.

## Exit boundary

Stop and re-route if the task, authority, evidence or protected behavior changes. Do not treat a prompt, role, scale, successful operation or verification result as permission for the next action.
