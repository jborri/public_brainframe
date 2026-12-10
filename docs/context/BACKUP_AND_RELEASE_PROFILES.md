# Backup and Release Profiles

Keeper line: stable does not mean public-safe.

| Profile | Purpose and boundary |
| --- | --- |
| P0 — Scratch / working copy | Incomplete work; not a release or trusted backup. |
| P1 — Private working backup | Personal continuity; private only. |
| P2 — Stable private backup | Accepted private preservation; check paths, state and sensitive material. |
| P3 — Agent-safe private handoff | Minimum task-relevant context for a trusted recipient; exclude secrets and unrelated private material. |
| P4 — Public framework template | Sanitized reusable skeleton, generic fixtures and empty continuity templates; review before sharing. |
| P5 — Restricted production operational package | Requires explicit approvals, tool boundaries, security controls, rollback, audit and monitoring; not a public template. |

## P4 release gate

Use a deliberate file allowlist and clean history. Exclude private projects, real savepoints, personal context, incident details, raw evidence, logs, screenshots, identifiers, secrets and unreleased mechanics. Perform reference checks, template and redaction passes, security/privacy review, and a version/status note. Review licensing and distribution permissions separately. A private staging repository targeting P4 is not an accepted public release.

Report the selected profile, what was included and excluded, validation, unresolved risks and release status. A profile does not grant approval to package, commit, publish or change access. See [Security Protocol](SECURITY_PROTOCOL.md) and [Capability Matrix](CAPABILITY_MATRIX.md).
