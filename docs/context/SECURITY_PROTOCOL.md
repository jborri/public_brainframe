# Security Protocol

Task-triggered guardrails for secrets, private data, connectors, permissions, deployment, commits and sharing. Do not load for unrelated low-risk work.

## Minimum disclosure

Read only the data necessary for the task. Prefer synthetic examples. Treat credentials, access tokens, passwords, private keys, cookies, connection strings and private configuration as sensitive. Do not reproduce them in reports, logs, commits or public artifacts. Redact sensitive values in evidence while retaining enough context to diagnose. Treat screenshots and terminal output as potentially sensitive.

## Permission boundary

Separate reading from writing, drafting from sending, diagnostic review from sharing, and test data from production data. Obtain explicit approval before changing authentication, access, connector scopes, deployment, secret management, or production configuration. Stop and route when a change might expose data or weaken controls. Use the [Capability Matrix](CAPABILITY_MATRIX.md).

## Release preparation

Use an explicit allowlist for a sanitized template. Inspect candidate files and applicable history for secrets, internal paths, identifiers, private data, logs, screenshots, archives and unrelated material. Check references and preserve private source isolation. Do not assume a private repository is safe to publish. Apply the [release profiles](BACKUP_AND_RELEASE_PROFILES.md) and obtain separate authorization before publication or visibility changes.

## Evidence and reporting

For sensitive work, report sensitive surfaces, proposed action, do-not-expose list, approval basis, redactions applied and remaining risks. Keep actual secrets out of reports. A targeted content scan is not proof of comprehensive security, privacy or legal compliance.
