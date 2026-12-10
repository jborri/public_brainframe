# Trigger Matrix

Routes signals to the appropriate check or procedure. A trigger is neither execution nor approval.

| Signal | Route / required response |
| --- | --- |
| Small, clear, low-risk request | Use the compact entry points; answer directly. |
| Ambiguous scope or conflicting context | [Connective Context Index](CONNECTIVE_CONTEXT_INDEX.md); identify scope or source conflict. |
| Request for an audit or diagnosis | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); assessment only unless separately approved. |
| Agreement or continuation language with unclear action | [Capability Matrix](CAPABILITY_MATRIX.md); clarify the proposed gated action. |
| Explicit request to edit or commit | [Capability Matrix](CAPABILITY_MATRIX.md); verify exact action and approved scope. |
| Consent or scope objection | Stop affected implementation; address the objection first. |
| Stateful, architectural, scoring, or behavior-changing request | Route and establish protected behavior and evidence before implementation. |
| Request for optimization or context compression | Establish baseline, scope, fidelity gate, and regression evidence before action. |
| Live output contradicts expected behavior | Diagnose the live path; do not claim acceptance from intent or helper tests. |
| Multiple lenses or incompatible procedures | [Compatibility Matrix](COMPATIBILITY_MATRIX.md); resolve coexistence or exit. |
| Sensitive data, external actions, or public sharing | [Capability Matrix](CAPABILITY_MATRIX.md); require appropriate scope, consent, and review. |
| Missing or stale source | Name the missing authority; obtain the authoritative material if necessary. |
| Verified milestone | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); report observed closure and limits. |

Keep this matrix small. Procedures belong in their owning documents. Do not route to absent procedures as though they were available.
