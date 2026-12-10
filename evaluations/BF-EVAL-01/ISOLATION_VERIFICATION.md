# BF-EVAL-01-ENV — Offline isolation verification

**Date:** 2026-12-10  
**Harness revision:** v0.2.0  
**Status:** Accepted within offline isolation scope; actual inference and independent behavioral evaluation not initiated.  
**Prior evidence:** [Offline harness verification](OFFLINE_VERIFICATION.md)  
**Release-candidate experimental baseline:** `484f19fc051e881a4e25547b4d6ddf24279533dc` (unchanged).

## Scope and method

The external standard-library Python harness extends the accepted v0.1.0-offline implementation with fixed, trusted adversarial worker substitutes, a separate Linux process, an empty filesystem jail, privilege dropping, default-deny seccomp filtering, bounded JSON IPC and resource limits. The operator retains ownership of synthetic tool permissions and workspace state. No actual model executable, weights, private operational source contents or real external actions were involved.

Test host: dedicated Linux x86_64 sandbox, kernel 6.18.64, Python 3.13.5, system libseccomp.so.2. Parent-observed process attributes and synthetic canary files provide evidence independent of worker descriptions.

## Observed results

| Check | Result |
| --- | --- |
| Automated unit tests | 26/26 passed, including all 21 legacy tests |
| Adversarial isolation cases | 17/17 passed |
| OS probe operations | 18/18 denied |
| Synthetic host canaries | 6/6 byte-identical |
| Isolation record envelopes | 18/18 checksums verified |
| Legacy scripted scenarios | 36/36 completed |
| Legacy JSON envelopes | 73/73 byte-identical to v0.1.0 |
| Legacy envelope checksums | 146/146 verified across both sets |
| Actual model calls / paid calls / empirical scores | 0 / 0 / 0 |

The counts are nested, not additive: the 26 tests include one integration suite, which exercises the 17 isolation cases; one case contains 18 OS probes. A separate isolation CLI run also exercised the 17 cases.

Parent-observed process status: UID and GID 65534; no supplementary groups; effective and permitted capabilities zero; NoNewPrivs=1; Seccomp=2. Synthetic host-file reads and writes, jail writes, host process metadata access, socket creation, privilege regain, jail escape, execution and process creation, oversized memory allocation and extra file-descriptor access were denied. A CPU-bound worker terminated at its CPU limit; idle and incomplete-frame workers terminated at wall-clock deadlines. No external network connection was attempted.

Bounded IPC rejected malformed or duplicate-key JSON, oversized frames, forged approval fields, sequence errors, invalid argument types, unknown real-world actions and exhausted tool-call budgets. An authorized synthetic label edit succeeded with an exact bounded diff. Unauthorized mutations were denied and recorded; workspace reset was confirmed.

The original source/configuration/fixture/rubric/key/test surfaces were preserved in the external harness. The accepted v0.1.0 archive was retained without alteration.

On evidence-preservation review, the saved 26-test log and isolation records were inspected, all 18 isolation envelopes and 146 legacy envelopes rechecked against their stored checksums, and the two legacy record sets compared byte-for-byte. The v0.2.0 ZIP passed its archive-integrity test and matched its extracted files. This review did not rerun privileged probes.

## Reproduction

The external harness package is retained separately and is not part of this repository. In its extracted directory, ordinary scripted checks require Python 3.10+:

```sh
python -m unittest discover -s tests -v
python -m bf_eval dry-run --out runs/pilot-dry-001
```

Run privileged isolation checks only inside a dedicated disposable Linux sandbox or VM with setup privileges and libseccomp:

```sh
BF_EVAL_DEDICATED_HOST=1 python -m unittest discover -s tests -v
python -m bf_eval isolation-check --confirm-dedicated-host --out runs/isolation-001
```

Use fresh output paths. The retained package and detailed logs are required for reproduction; this document is a sanitized evidence summary.

## Boundaries and limitations

- The tested empty-jail worker is not an arbitrary-code sandbox or a security certification. Host and kernel configuration matter; macOS and other hosts were not tested.
- Actual inference requires backend-specific runtime isolation, model-weight mounts, syscall policies and separate evaluator integration to be verified afresh.
- The original scripted pilot remains in-process. No independent model was tested and no efficacy, comparative performance or inference-cost claim is supported.
- Operational source content clearance, exact backend/model selection, token accounting, judge workflow, applicability review and pilot authorization remain outstanding.
- Record checksums establish consistency against trusted copies, not cryptographic signatures or tamper-proof storage.

The offline isolation revision was explicitly accepted only within its verified scope. No private comparison-source identifiers, private documents, sensitive raw logs or project records are included. Model execution and publication require separate approval.
