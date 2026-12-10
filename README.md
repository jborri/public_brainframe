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

## Evaluation

Future evaluation should compare observable outcomes under matched tasks, models, tools, and inputs. Candidate measures include context consumption, scope fidelity, consent integrity, evidence integrity, continuity, and regression resistance.

No comparative performance claim is made by this foundation.

## Status

Private release-staging draft. This is a documentation-only foundation, not a complete framework distribution or a production agent runtime. Additional governance, verification, and continuity templates require separate review. No public release or licensing decision has been made.
