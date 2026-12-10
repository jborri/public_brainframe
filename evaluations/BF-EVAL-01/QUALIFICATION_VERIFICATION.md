# BF-EVAL-01-ENV — Offline qualification and ARM64 record verification

**Date:** 2026-12-10  
**Harness revision:** v0.4.0  
**Status:** Accepted offline infrastructure and experimental qualification design (session-local BF-SP-EVAL-05); accepted ARM64 synthetic evidence review (session-local BF-SP-EVAL-06).  
**Release-candidate experimental baseline:** `484f19fc051e881a4e25547b4d6ddf24279533dc` (unchanged).  
**Prior evidence:** [Offline harness](OFFLINE_VERIFICATION.md), [isolation](ISOLATION_VERIFICATION.md), [integration](INTEGRATION_VERIFICATION.md).

## Offline qualification evidence

The private operator archive retains the predecessor harness, source manifests, fixtures, rubric and saved examples, and adds an isolation-record verifier, synthetic treatment initialization, capacity safeguards, telemetry and backend qualification design. The actual-inference gate rejects execution. All model-facing qualification rehearsals use synthetic stand-ins.

The retained verification report and test log record:

| Check | Recorded result |
| --- | --- |
| Dedicated x86_64 Linux test suite | 82/82 passed, no skips; 51 retained and 31 added; 6.860 s |
| Portable test suite | 81 passed, one intentional privileged-test skip |
| Legacy repeat comparison | 73/73 exact matching envelopes |
| v0.3 mock repeat comparison | 37/37 exact matching envelopes |
| v0.4 standard rehearsal | 36/36 completed, 87 exchanges; 37/37 exact matching envelopes |
| v0.4 constrained rehearsal | 11 completed, 25 capacity-blocked, 28 exchanges; 37/37 exact matching envelopes |
| Combined repeat comparisons | 184 matching pairs, 368 envelope checksums |
| Actual model calls / paid calls / empirical scores | 0 / 0 / 0 |

The standard and constrained rehearsals use canonical JSON UTF-8 byte-count proxies, not measured token counts. Capacity failures are infrastructure outcomes, not comparative model performance. The receiving-session review reopened the two uploaded archives and reconfirmed their recorded SHA-256 identities and ZIP integrity. The test suite and original privileged probes were not rerun during that review. Retained counts are historical execution evidence, not fresh tests.

## ARM64 operator-side verification

The operator ran the restricted verifier locally against existing ARM64 guest records, without rerunning the original isolation experiment. The verifier-only transport was mounted read-only; the ISO's filename case conversion was accommodated during manifest checking without changing its contents. The complete operator archive remained outside the guest.

| Surface | Observed result |
| --- | --- |
| Transport manifest identity | SHA-256 match |
| Transport file checksums | 25/25 OK |
| Original evidence envelopes | 18/18 verified |
| Case-specific predicates | 17/17 passed |
| Recorded OS probes denied | 18/18 |
| Recorded aggregate canary integrity | True |
| ARM64 versus retained x86_64 case-file bytes | 17/17 identical; zero differing case files |
| Independent screenshot before/after hash comparison | 7/18 identical; remaining 11 pre-verification hashes not visible |
| Model calls | 0 |
| Separate local review record | Reported created |

Evidence surface: operator-provided terminal screenshots of manifest checks, pre/post hashes and verifier output; verifier archive and retained development baseline inspected separately. The operator explicitly accepted the result with the partial preservation comparison and lack of independent authenticity attestation. The verifier compares case bytes directly and reports differences rather than normalizing them. The platform-specific summary is not part of the 17-case equality comparison.

## Boundaries and limitations

- Original evidence and the separate review record remain with the operator. Raw guest records and sensitive screenshots are not included here. Record authenticity is not independently attested; aggregate canary status is not independent raw canary-content comparison.
- Full 18/18 independent before/after preservation was not established. Do not rerun or overwrite the original experiment merely to improve the evidence report.
- Synthetic worker isolation and byte equality do not establish actual inference-backend containment, behavioral fidelity or general cross-platform equivalence.
- Actual model/backend/tokenizer/template/dependency pins, runtime enforcement, evaluator isolation, exact token accounting and measured memory/deadline remain pending.
- Source clearance and actual initialization remain pending. See [treatment design checkpoint](TREATMENT_DESIGN_CHECKPOINT.md).

This record documents accepted evidence and its limitations. It is not an active savepoint, runtime authorization, public-release approval or permission to run trials. Private comparison identifiers, evaluator-private material and raw records are excluded.
