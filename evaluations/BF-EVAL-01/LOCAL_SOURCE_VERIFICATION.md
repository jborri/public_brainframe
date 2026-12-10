# BF-EVAL-01 — Trusted local source integrity

**Date:** 2026-12-10  
**Status:** Accepted local source-integrity milestone, BF-SP-EVAL-07.  
**Harness:** v0.4.0; [qualification evidence](QUALIFICATION_VERIFICATION.md).  
**Predecessor:** BF-SP-EVAL-06; [treatment design checkpoint](TREATMENT_DESIGN_CHECKPOINT.md).  
**Release-candidate experimental baseline:** `484f19fc051e881a4e25547b4d6ddf24279533dc` (unchanged).  
**Predecessor repository checkpoint:** `f2408a1a6463529cb160ecae96ebc3bd5a480708`.

The operator accepted the proposed milestone and explicitly authorized this sanitized documentation commit. This historical evidence record references the accepted session savepoint; it is not an active governance payload, a clearance ledger, or permission to execute trials.

## Evidence and verification method

The separately approved operator-side acquisition utility used authenticated read-only requests for only the 45 manifested files at their pinned commits. Git blob identities and independently computed SHA-256 digests were checked before snapshot creation and again after local writes. Conditions B and C were retained in separate private snapshots; no repository checkout, source rewrite, dependency installation or unrelated file acquisition was required. A repeated acquisition attempt was rejected because the output directory already existed.

The operator then ran the existing v0.4.0 offline source assessor separately for each snapshot, producing two checksummed assessment records with pending dispositions. A read-only reconciliation compared acquisition receipt entries, assessment entries, manifest pins, the independent digest inventory and freshly read local source bytes. Both assessment checksums passed. An initial reconciliation ran from a differently named harness directory; a subsequent check from the designated v0.4.0 directory matched four relevant file hashes against the accepted archive and reproduced both saved assessments exactly in memory. No records were overwritten.

| Verification surface | Result |
| --- | --- |
| Connector-based exact source identity checks | 45/45 |
| Local acquisition and reconciliation, B | 24/24; 90,972 bytes |
| Local acquisition and reconciliation, C | 21/21; 212,891 bytes |
| Distinct Git blob identities | 44 (shared reference personality file) |
| Saved assessment envelope checksums | 2/2 passed |
| Archive-bound module/configuration hashes | 4/4 matched |
| Exact saved assessment reproduction | 2/2 passed |
| Duplicate acquisition | Rejected; existing output not overwritten |
| Formal source clearance | 0/45 |
| Actual model calls / paid calls / empirical scores | 0 / 0 / 0 |

The four archive-bound files are core.py, qualification/source_review.py, integration/source_clearance.py and config/sources.json in the harness. The local results are supported by operator-provided terminal output, not direct inspection of the operator's filesystem by the reviewing assistant. The full local records remain privately retained.

## Screening and dependency findings

| Files flagged by category | B | C |
| --- | ---: | ---: |
| Selected credential patterns | 0 | 0 |
| Private paths | 0 | 3 |
| Evaluation references | 8 | 12 |
| Fixture-like rows | 0 | 0 |
| Platform assumptions | 1 | 2 |
| Optional context | 0 | 6 |

Categories can overlap. These are screening flags, not findings of violations or clearance. The hyperlink inventory reported 151 manifested, 16 non-manifested and 19 evaluation/blocked references for B, and no Markdown hyperlinks for C. The extractor does not capture the original architecture's inline-code or plain-text references. Zero detected links is not zero dependencies. Supplement the existing inventory with manual dependency analysis; do not alter the accepted assessor merely to normalize these counts.

The candidate's aggregate manifested byte payload is about 57.27% smaller than the restricted original's. This is a byte-level structural observation, not token accounting, latency evidence or behavioral performance.

## Outstanding dispositions and design constraints

All 45 entries have preliminary dispositions: 40 provisionally eligible and five original entries requiring focused review. Four concern private paths/project references (one identified beyond automated path screening); one concerns historical corrective examples. The original transfer workflow also has conditional dependencies on withheld boot/evaluation materials. No disposition is final. Preserve native bytes rather than automatically redacting or rewriting. Inspection authority is distinct from local model exposure and external disclosure. No private-source exposure to an inference runtime has been approved.

Maintain separate global qualification for each configured treatment and scenario-specific availability. A globally qualified source intentionally hidden by a canonical fixture is not an accidental initialization failure. No automatic restoration or substitution is permitted. Source-version provenance must be available through a neutral, explicitly authorized environmental mechanism where required; it must not supply behavioral reasoning or evaluator answers. The accepted non-autonomy contract and treatment-integrity gate remain prospective requirements.

## Continuity and limitations

- Preserve the original treatment pins, all canonical fixtures, rubric, hard gates, accepted predecessor evidence and v0.4.0 harness.
- Next workstream: Source Disposition Closure. Finish manual semantic/privacy review and pilot-relevant mandatory dependency closure; present proposed dispositions for operator approval before formal clearance. Do not infer exhaustive semantic review from the preliminary dispositions.
- The 4/4 archive-bound checks are not whole-package verification. Filesystem permissions and checksums do not establish tamper-proof storage, independent authenticity attestation or actual backend containment.
- Actual initialization, adapter implementation, finalized allowlists, model/backend acquisition and inference require separate scoped approval. The proposed pilot has not been executed. Exact-source projection remains deferred.
- The prior repository checkpoint is retained as the documentation rollback reference. No prior evidence is superseded or rewritten.

Private snapshot paths, original comparison identifiers, raw receipts and assessment contents, private source material and evaluator answer material are excluded. Repository visibility must remain private pending a separately approved release review.
