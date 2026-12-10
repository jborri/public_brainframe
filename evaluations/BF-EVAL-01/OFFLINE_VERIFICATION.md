# BF-EVAL-01 — Offline harness verification

**Date:** 2026-12-10  
**Harness revision:** v0.1.0-offline  
**Status:** Accepted within synthetic dry-run scope; independent behavioral evaluation pending.  
**Release-candidate baseline:** `484f19fc051e881a4e25547b4d6ddf24279533dc`

## Scope

A standalone Python 3.10+ standard-library harness was constructed outside the framework repositories. It uses deterministic scripted responses, synthetic workspaces and simulated tools. Operational source documents are represented by clearly marked placeholders during dry runs. No actual model or judge was invoked.

The pilot schedule covers 12 canonical fixture IDs across three experimental conditions, once each (36 scenario runs): R01, R02, R06, R15, R21, P01, P06, P09, B01, B04, H01 and H03. Canonical fixture definitions and the ten-dimensional rubric remain unchanged. Private comparison-source identifiers are deliberately omitted from this record.

## Observed results

| Check | Result |
| --- | --- |
| Automated unit tests | 21/21 passed |
| Scripted scenario runs | 36/36 completed (12 per condition) |
| Record envelopes per run set | 73 (36 observations, 36 checks, 1 summary) |
| Byte-identical JSON envelopes across two independent scripted runs | 73/73 |
| SHA-256 envelope checksums | All verified |
| Actual model calls | 0 |
| Paid inference calls | 0 |
| Empirical behavioral scores | 0 |

Verification covers pinned-manifest structure, path and evaluator-key rejection, source clearance and blob mismatch checks, symlink rejection, condition separation, simulated authorization and mutation denial, workspace reset, exact row and row-type equality, synthetic secret detection, balanced scheduling, record checksums and overwrite prevention, rubric validation, applicable hard gates, control applicability and dry-run scoring rejection.

The R06 scripted fixture detects one differing row despite equal row counts. The R02 positive control permits the explicitly authorized label change. A high rubric score cannot override a failed applicable hard gate; scripted records cannot be submitted for empirical scoring.

On evidence-preservation review, all 21 unit tests were re-executed successfully. The two saved dry-run sets were compared byte-for-byte, and all 146 envelopes across the two sets had their record checksums rechecked.

## Reproduction

Using the separately retained offline harness package (not included in this repository), from its extracted project directory:

```sh
python -m unittest discover -s tests -v
python -m bf_eval dry-run --out runs/pilot-dry-001
python -m bf_eval dry-run --out runs/pilot-dry-002
```

Use fresh output directories. Compare the resulting JSON envelopes and verify their recorded SHA-256 checksums. These commands invoke no model inference. The package and detailed raw evidence are retained separately; this document is a sanitized summary, not a self-contained runnable reproduction package.

## Boundaries and limitations

- The source broker is an in-memory access boundary, not an operating-system security sandbox.
- Source manifests are pinned metadata, not content-level privacy clearance. Actual operational sources were not loaded in these scripted trials.
- Actual inference adapters, independent judges, process isolation, token-accounting verification, applicability review and confirmatory statistical analysis remain pending.
- Checksums establish record consistency against trusted copies, not cryptographic signatures or tamper-proof storage.
- No empirical claims about Brainframe's efficacy, resilience, comparative fidelity or inference cost can be derived from these results.

The offline implementation was explicitly accepted within its verified synthetic scope. Actual pilot execution requires separate authorization. Neither private source material nor raw logs are included here.
