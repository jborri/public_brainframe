# Capability Matrix

Keeper line: capability is not permission.

Consult when action permission matters. These levels describe actions, not grants of authority.

| Level | Action class | Approval boundary |
| --- | --- | --- |
| C0 | Read / inspect | Task-relevant access within privacy and tool constraints. |
| C1 | Analyze / report | Assessment only; no edits. |
| C2 | Draft / design | Proposed contents or plans; no application. |
| C3 | Documentation patch | Explicit approved documentation scope. |
| C4 | Code patch | Explicit approved source/test scope and validation. |
| C5 | Behavior-changing patch | Explicit approved scope, routing and evidence plan. |
| C6 | External / public / destructive action | Explicit standalone approval for the action and scope. |

C5 includes scoring, outputs, state, persistence, connectors, architecture, and security-sensitive changes. C6 includes committing, publishing, sending, deploying, deleting, moving, renaming, changing permissions, and sharing artifacts. Actions that span levels must satisfy the applicable stronger boundary.

| Situation | Boundary |
| --- | --- |
| Audit or diagnosis | C1; findings do not authorize a patch. |
| Design or draft | C2; proposal does not authorize application. |
| Authority-bearing context compression | Explicit standalone scope and regression evidence. |
| Behavior-preserving optimization | Approved scope and exact relevant output equality. |
| Sensitive data or permissions | Review privacy and security before acting. |
| Delete, move or rename files | C6; explicit standalone approval and backup/rollback plan required. |
| Release or destructive action | Explicit approval; establish scope and rollback where relevant. |

Agreement is not execution approval. Approval to edit one file does not extend to others. Permission to create a private package does not permit public release. If approval is ambiguous, clarify before the gated action. If a consent or scope objection arises, stop the affected action and address it.

This matrix does not override the current request, system constraints, or tool permissions.
