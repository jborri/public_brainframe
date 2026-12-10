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
| Request for optimization or context compression | [Maintenance Rules](MAINTENANCE_RULES.md) and [Fidelity Checks](FIDELITY_CHECKS.md); establish baseline, scope and applicable regression evidence before action. |
| Live output contradicts expected behavior | [Fidelity Checks](FIDELITY_CHECKS.md); diagnose the live path, not intent or helper tests. |
| Multiple lenses or incompatible procedures | [Compatibility Matrix](COMPATIBILITY_MATRIX.md); resolve coexistence or exit. |
| Sensitive data, external actions, or public sharing | [Capability Matrix](CAPABILITY_MATRIX.md); require appropriate scope, consent, and [security review](SECURITY_PROTOCOL.md); for sharing consult [release profiles](BACKUP_AND_RELEASE_PROFILES.md). |
| Missing or stale source | Name the missing authority; obtain the authoritative material if necessary. |
| Explicit request for continuity, glossary or handoff | [Living Scriptures module](LIVING_SCRIPTURES_MODULE.md); documentation-only scope. |
| Verified milestone | [Collaboration Protocol](COLLABORATION_PROTOCOL.md); report observed closure and limits. |

Keep this matrix small. Procedures belong in their owning documents. Do not route to absent procedures as though they were available.
