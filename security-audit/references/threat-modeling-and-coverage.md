# Threat Modeling and Application Security Coverage

## Establish context and assets

Identify system purpose, assets (identity, credentials, personal data, financial records, business secrets, availability, integrity), actors and privileges, deployment, trust boundaries, sensitive data flows, and explicit scope/exclusions.

Map clients, entry points, APIs, workers, databases, queues, file stores, external services, administrative interfaces, authentication/authorization points, build/release paths, and monitoring. Verify the model against source/configuration where possible.

## Threat and abuse-case discovery

Ask whether an actor can spoof identity/tenant/object ownership, bypass authorization, manipulate untrusted input, alter state/order/retries, access data through logs/exports/backups/caches, compromise dependency/build/update paths, or exhaust shared resources. STRIDE may be used as a brainstorming aid, not a mandatory form.

Prioritize by exposure, required privilege, user interaction, data sensitivity, likelihood, impact, blast radius, and existing controls. For each material threat record the required security property, preventive/detective controls, owner, verification method, and residual risk.

## Application security coverage

### Identity and access
Review authentication, reset/recovery, MFA, session rotation/expiry/revocation, server-side authorization, object/function/property-level access, tenant isolation, privilege separation, account enumeration/brute-force controls, and service identities.

### Input, output, and execution
Review validation/canonicalization, context-aware output encoding, injection classes relevant to the stack, unsafe deserialization, SSRF, redirects, path traversal, file upload/download, archive handling, and browser trust boundaries.

### Data protection
Review data minimization/classification, encryption/key management, secret storage and rotation, sensitive data in logs/traces/exports/errors, retention/deletion, backup/restore access.

### APIs and business logic
Review authentication, object-level authorization, mass assignment, excessive data exposure, schema/content-type validation, rate limits/quotas, pagination, idempotency/replay, transaction integrity, workflow/state enforcement, and manipulation of business rules.

### Configuration and operations
Review secure defaults, debug/error disclosure, administrative exposure, TLS/headers/CORS/cookies/cache policy, least privilege, audit logging/alerting, environment separation, backup access, and recovery.

### Dependencies and supply chain
Review lockfiles, known advisories, affected versions/reachability, package sources/integrity, CI permissions/untrusted inputs, secret exposure, artifact integrity, build scripts, release/update paths, and base-image risks. A scanner alert is not automatically a confirmed vulnerability.

## Finding and remediation quality

Classify each result as confirmed vulnerability, needs validation, configuration question, hardening recommendation, or refuted/not applicable. Capture exact asset/location, preconditions, failed control, impact, evidence, confidence, and remediation. Redact secrets and personal data.

Use the organization's risk method where defined. Otherwise assess confidentiality, integrity, availability, privileges, reachability, likelihood, and blast radius. Use CVSS only when evidence supports a defensible vector; never invent a score.

Recommend root-cause controls such as server-side authorization, context-aware encoding, parameterized APIs, least privilege, safe defaults, secret lifecycle controls, dependency integrity, and regression tests.

Validate closure by confirming root cause is fixed, positive and negative paths are tested, equivalent paths are considered where warranted, and residual risk is recorded. Distinguish fixed in source, deployed, and verified in the target environment.

## Framework mapping

Use OWASP Top 10:2025 for broad awareness, ASVS 5.0.0 for testable requirements, WSTG 4.2 stable content for web testing ideas, and NIST SSDF for secure development practices. Record versions and evidence. Do not claim full mapping or compliance unless applicable requirements were evaluated.
