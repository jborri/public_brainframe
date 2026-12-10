# ADR-002: Add a Release Governance Layer

**Status:** accepted for the release-staging skeleton  
**Date:** 2026-12-10  
**Record type:** adapted architectural rationale, not a complete historical transcription  
**Related files:** [Backup and Release Profiles](../context/BACKUP_AND_RELEASE_PROFILES.md), [Capability Matrix](../context/CAPABILITY_MATRIX.md), [Security Protocol](../context/SECURITY_PROTOCOL.md), [Framework Diagnostic](../context/CONTEXT_FRAMEWORK_DIAGNOSTIC.md), [ADR-001](ADR-001-context-architecture.md)  
**Supersedes:** none  
**Superseded by:** none

## Context

A stable private working package can contain material that is unsuitable for public sharing. Context routing alone cannot determine package audience, what may be disclosed, required review, or whether a particular action is approved.

The architecture therefore needs distinct release classification and action permission boundaries.

## Decision

Maintain a release governance layer consisting of explicit package profiles, capability and approval levels, and architectural decision records. Apply security and privacy review to relevant release activity. Keep stable private material, restricted operational packages and sanitized public templates distinct.

A private staging repository targeting a public framework template is not an approved public release.

## Alternatives considered

The available historical record identifies the earlier architecture without explicit release governance and the decision to add that layer. It does not establish an exhaustive alternatives analysis.

## Rationale

Stability does not establish disclosure safety. Capability is not permission. Separate classification, verification, approval and publication so that none can silently substitute for another.

## Consequences

Design implications of this adaptation:

- Review requirements can be matched to the package and intended audience.
- Explicit approval and review add work before consequential external actions.
- Misclassification or incomplete review can still expose private material; the document layer is not a substitute for technical access controls.

## Boundaries

This record does not authorize copying private material, committing changes, changing permissions, publishing, or licensing. Use the applicable approval gates and security review. ADRs are architectural rationale, not active routing authority.

## Review trigger

Proposed review conditions for this skeleton: changes in sharing audience, package contents, tool access, release criteria or disclosure risk.
