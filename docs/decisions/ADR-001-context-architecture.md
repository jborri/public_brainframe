# ADR-001: Adopt a Repository-Facing Context Architecture

**Status:** accepted for the release-staging skeleton  
**Date:** 2026-12-10  
**Record type:** adapted architectural rationale, not a complete historical transcription  
**Related files:** [AGENTS.md](../../AGENTS.md), [Connective Context Index](../context/CONNECTIVE_CONTEXT_INDEX.md), [Compact summary](../context/.SUMMARY.md), [Compact index](../context/.INDEX.md), [Living Scriptures module](../context/LIVING_SCRIPTURES_MODULE.md)  
**Supersedes:** none  
**Superseded by:** none

## Context

A flat collection of instructions and reference material becomes difficult to route as a project grows. Stable workspace rules, optional context, accepted project state, historical evidence and backup material serve different purposes. Their availability must not be confused with active authority.

A repository-facing structure makes task-relevant context easier to locate while allowing historical records and stored evidence to remain separate.

## Decision

Use distinct responsibility boundaries:

| Surface | Responsibility |
| --- | --- |
| AGENTS.md | Stable workspace rules |
| docs/context/ | Selective context routing and governing procedures |
| docs/living_scriptures/ | Opt-in continuity and project reference templates |
| docs/decisions/ | Architectural rationale and decision history |

Historical evidence and backups may be stored separately when a project needs them. The release skeleton does not contain real historical evidence, private backups or a prescribed storage implementation.

## Alternatives considered

The available historical record identifies the earlier flat-file arrangement and the adopted repository-facing structure. It does not establish an exhaustive comparison of alternatives.

## Rationale

Separate routing from payloads, active governance from continuity, and historical material from current authority. Start with compact context and load additional documents only when relevant.

## Consequences

Design implications of this adaptation:

- Clearer file responsibilities and more selective context loading.
- A need to maintain references and prevent duplicated rules.
- Risk of stale records or context bleed if responsibility boundaries are ignored.

## Boundaries

This record does not authorize implementation, repository restructuring, disclosure or additional context loading. Architectural rationale does not override the current request, approval boundaries, accepted state or live evidence.

## Review trigger

Proposed review conditions for this skeleton: persistent routing ambiguity, redundant context loading, authority conflicts, or changes to the document responsibility model.
