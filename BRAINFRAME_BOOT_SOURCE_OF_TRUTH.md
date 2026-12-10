# Brainframe Boot Source of Truth

## Purpose

Establish which inspectable source defines Brainframe for a session. This is a platform-neutral boot/control document, not the live project corpus or an execution authorization.

## Source precedence

For protocol definitions and artifact claims, distinguish these surfaces:

1. Current inspectable authoritative repository version or user-designated current mirror.
2. Stored project-source snapshots, when relevant and verified for their stated version.
3. Persistent memory, for continuity and preferences.
4. Conversational paraphrase, for expected state and intent.

A current designated mirror takes precedence over stale stored snapshots. If current sources conflict, their version or scope is uncertain, or a mirror's currency is unverified, report the conflict and establish the authoritative source rather than silently guessing. A mirror proves its own contents, not the state of a different working tree. Terminal output proves only what it directly shows. Memory and prior summaries cannot prove current artifact contents or override source-defined terms.

Source precedence for evidence is distinct from the task/permission hierarchy in the [Connective Context Index](docs/context/CONNECTIVE_CONTEXT_INDEX.md). Neither a source nor a boot request expands approved scope.

## Initialization

1. Identify the intended source and version, available access and any limitations; inspect the source rather than trusting its name.
2. Read [the compact summary](docs/context/.SUMMARY.md) and [index](docs/context/.INDEX.md). Apply [stable rules](AGENTS.md).
3. Read the Connective Context Index only when routing, loading, authority or source precedence is unclear.
4. Load only task-relevant definitions and procedures. Defer optional context and inactive records.
5. Bind each operating term at point of use. Consult the [Collaboration Protocol](docs/context/COLLABORATION_PROTOCOL.md) and relevant registered role before using Illuminations. Withhold governed headers when required definitions are unavailable. Ordinary low-risk work needs no governed header.

For explicit boot validation, report files read, source/version and precedence, missing or conflicting context, whether Illuminations is source-bound or withheld, and the next relevant source. Boot validation is read-only: no drafting, patching, committing, memory/log updates or acceptance by implication.

The terms did not drift. The assistant drifted from the terms.
