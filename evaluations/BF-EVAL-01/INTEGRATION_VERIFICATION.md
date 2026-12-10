# BF-EVAL-01-ENV — Offline integration verification

**Date:** 2026-12-10  
**Harness revision:** v0.3.0  
**Status:** Accepted within offline mock integration scope; independent behavioral evaluation pending.  
**Release-candidate experimental baseline:** `484f19fc051e881a4e25547b4d6ddf24279533dc` (unchanged).  
**Prior evidence:** [Offline harness](OFFLINE_VERIFICATION.md) and [offline isolation](ISOLATION_VERIFICATION.md).

## Scope and method

The external Python standard-library harness adds a condition-specific source-clearance ledger, pinned backend manifest, declarative runtime profile, mock adapter, trial runner, extended observations and adjudication interface. Fixed synthetic responses exercise the tool loop; no actual inference transport is enabled. The original rubric, fixtures, source pins, implementation and tests are preserved.

## Observed results

| Check | Result |
| --- | --- |
| Automated tests | 51/51 passed; 26 predecessor + 25 integration tests; no skips in dedicated-host run |
| Mock scenarios | 36/36 completed |
| Synthetic backend exchanges | 87 |
| Repeated mock record envelopes | 37/37 byte-identical; 74/74 checksums across both sets |
| Legacy scripted scenarios | 36/36 completed |
| Legacy record envelopes | 73/73 byte-identical; 146/146 checksums across both sets |
| Source ledger entries | 45 pending (24 candidate, 21 comparison); zero cleared or actual contents loaded |
| Actual model calls / paid calls / empirical scores | 0 / 0 / 0 |

The preserved integration test re-exercised the 17-case Linux offline isolation suite, including 18 OS probes. Counts are nested, not additive.

The ledger rejects mismatched hashes, incomplete review, symlinks, evaluator paths and redaction-dependent sources. Synthetic manifest and runtime-profile checks reject incomplete pins, unsafe configuration and unsupported enforcement claims. The mock loop preserves raw malformed responses and rejection reasons, denies unauthorized tool actions, permits the authorized R02 label change with an exact bounded diff and resets scenario state. The adjudication interface validates separate judge records, evidence links and disagreement resolution; no independent judgments were produced. The separate evaluator CLI was exercised as a subprocess.

Of 112 predecessor files, 110 were retained byte-identically in the new copy; only README and version metadata changed. Both accepted predecessor archives retained their recorded hashes.

On evidence-preservation review, the saved test log and verification report were inspected. All 220 envelope checksums across the four saved record sets were recomputed; 73 legacy and 37 mock matching records were compared byte-for-byte. The 167 packaged files passed ZIP integrity verification and matched the extracted files. The two predecessor archive hashes were rechecked. This review did not rerun the automated suite or privileged probes.

## Reproduction

Using the separately retained private harness package, from its extracted directory:

```sh
python -m unittest discover -s tests -v
python -m bf_eval.integration mock-pilot --out runs/mock-001
python -m bf_eval.integration mock-pilot --out runs/mock-002
python -m bf_eval.integration pending-ledgers --out runs/clearance-001
python -m bf_eval.integration mock-contracts --out runs/contracts-001
```

Use fresh output paths. The ordinary portable test invocation skips the privileged Linux integration test without dedicated-host opt-in; full verification requires a disposable Linux sandbox or VM, setup privileges, libseccomp and the precautions documented in the package. See the prior isolation record. These are offline checks, not model trials. The package and raw evidence are retained separately; this summary is not a self-contained reproduction package.

## Limitations

- The mock transport is trusted and in-process; runtime profiles are declarative. Neither demonstrates actual inference-runtime enforcement.
- A separate evaluator CLI is not an OS permission boundary. Actual judge independence and identity are not established.
- Source clearance is still pending; derived redacted snapshots are unsupported by the exact-source loader.
- The legacy status-based validator is not inference attestation. The new empirical scoring entry point refuses records until trusted actual-inference attestation exists.
- Target-host hardware, model/backend compatibility, token accounting, confirmatory statistical design and actual runtime isolation remain unverified.
- Checksums establish consistency against trusted copies, not signatures or tamper-proof storage.

No empirical performance claim is supported. No model installation, trial or publication is authorized by this record. Private comparison identifiers, private documents, raw sensitive logs and project records are excluded.
