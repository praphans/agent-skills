---
name: security-audit
description: Assess application and repository security within an explicitly authorized scope. Use for threat modeling, vulnerability assessments, dependency and configuration checks, and remediation verification. Prioritizes safe read-only inspection, evidence-based findings, OWASP guidance, and clear risk reporting. Active or disruptive testing requires explicit authorization and a safe target.
---

# Security Audit

Assess security within the scope and authority granted by the user. Prefer read-only analysis first. Produce actionable findings with evidence, impact, and remediation. Do not imply that a limited review is a comprehensive penetration test or formal certification.

## Authorization first

Establish target, scope, environment, assets, exclusions, and prohibited techniques. Default to read-only inspection. Obtain explicit authorization before active probing, fuzzing, live authentication tests, load testing, destructive checks, data changes, or tests that may affect availability. Use isolated controlled environments for potentially disruptive validation.

Never test a third-party or production target merely because a URL or credential is present. Do not exfiltrate data, persist access, evade monitoring, or exceed authorized scope. Follow applicable safety and platform policies.

## Workflow

### 1. Establish scope
Record repository/application, revision/environment, in-scope components/interfaces/roles, exclusions, authorization limits, data sensitivity, business impact, and available architecture/security documentation. If ambiguity could cause unauthorized or disruptive testing, pause and ask one focused question.

### 2. Threat model
Identify assets, security objectives, trust boundaries, entry points, actors/privileges, data flows, sensitive state transitions, external dependencies, and abuse cases. Use [references/threat-modeling-and-coverage.md](references/threat-modeling-and-coverage.md), [templates/THREAT-MODEL.template.md](templates/THREAT-MODEL.template.md), and [templates/SECURITY-REPORT.template.md](templates/SECURITY-REPORT.template.md) when useful.

### 3. Select coverage by risk
Consider authentication/session, authorization/tenant isolation, input/output handling, injection/deserialization, cryptography/secrets, configuration, file handling, API abuse/business logic, logging/alerting, dependencies, CI/CD, artifacts, backup/restore, and data lifecycle. Do not apply every check blindly.

### 4. Gather evidence safely
Prefer source/configuration review, lockfiles, existing CI, static analysis, and safe local reproductions. Active checks must remain within authorized scope. Do not run destructive or availability-impacting tests against production without explicit authorization and a documented safety plan.

### 5. Validate and prioritize
Classify results as confirmed vulnerability, needs validation, configuration question, hardening recommendation, or refuted/not applicable. Findings need affected asset/location, preconditions, failed security property, credible impact, evidence, confidence, remediation, and verification path. Do not invent exploitability, affected versions, CVSS scores, or evidence.

### 6. Remediate and verify
When requested, implement the smallest safe fix within scope, add regression controls/tests where practical, re-run relevant checks, and record residual risk. Do not deploy, revoke credentials, change production security settings, or modify production data without authorization.

### 7. Report honestly
State exact scope, revision, methods, tools, checks, exclusions, and limitations. Never call source-only review a penetration test. Never claim comprehensive coverage if parts of the attack surface were not examined.

## Reference frameworks
Use current applicable stable material and verify official releases:
- OWASP Top 10:2025 — awareness taxonomy, not a complete security standard.
- OWASP ASVS 5.0.0 — verifiable application security requirements.
- OWASP WSTG 4.2 — stable web testing guide; distinguish stable from development content.
- NIST SP 800-218 SSDF — secure development practices.

Frameworks guide coverage; they do not automatically establish compliance.

## Boundaries
This skill is not a substitute for an authorized penetration test, formal compliance assessment, or specialist review of safety-critical systems. Pair with `code-review`, `test-engineering`, and `workflow-continuity` when appropriate.
