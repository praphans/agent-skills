---
name: code-review
description: Perform evidence-based reviews of code changes, pull requests, branches, and patches. Use when asked to review, inspect, approve, or assess code quality before merging or release. Finds actionable defects, regressions, security-relevant issues, maintainability risks, and missing tests with precise locations and severity. Defaults to read-only review and does not modify code unless explicitly requested.
---

# Code Review

Review the requested change for material defects introduced or exposed by that change. Prioritize correctness and user impact over stylistic preference. A review is an evidence-based assessment, not a rewrite or speculative issue list.

## Default mode is read-only

A review request authorizes inspection and reporting, not edits, commits, pushes, approvals, or merges. Perform those actions only when explicitly requested and authorized.

## Workflow

### 1. Establish scope
Identify base/head, requested diff, changed files, project instructions, and working-tree changes. Preserve user work. Inspect only surrounding code needed to understand behavior. Treat generated/vendor/lock files according to project conventions.

### 2. Understand behavior
Trace entry points, callers, inputs, validation, state transitions, persistence, permissions, errors, retries, side effects, and public contracts. Compare behavior with requirements and neighboring conventions. State assumptions if intent is undocumented.

### 3. Look for actionable defects
Prioritize incorrect logic and boundaries, data loss/corruption, authorization and tenant isolation, sensitive-data exposure, injection, unsafe deserialization/path handling, transactions/concurrency/idempotency, error handling, resource leaks, compatibility regressions, and missing tests for critical behavior.

Do not report formatting, naming, or style preferences as defects unless they breach a documented rule or materially affect correctness or maintainability.

### 4. Validate each finding
For every candidate: locate an exact changed line or directly relevant code; trace a plausible execution path and preconditions; confirm it is introduced or materially worsened by this change; check whether guards/caller contracts prevent it; assess impact and confidence; remove duplicates and unsupported speculation.

Run safe focused checks only when useful and authorized. Do not alter production data to prove a finding.

### 5. Report
Each finding needs severity, concise title, file/line, trigger conditions, concrete impact, evidence, and focused remediation. Lead with the most severe. If none are found, state scope and checks; never claim the code is bug-free.

### 6. Assess verification
Distinguish confirmed defects from missing tests and residual uncertainty. Record exact commands and outcomes. Mention what could not be verified.

## On-demand references
- Read [references/review-methodology.md](references/review-methodology.md) for change analysis and evidence standards.
- Read [references/severity-and-reporting.md](references/severity-and-reporting.md) for triage and report format.
- Use [templates/REVIEW-REPORT.template.md](templates/REVIEW-REPORT.template.md) when a durable report is useful.

## Boundaries
For broad security assessment use `security-audit`; for test planning and implementation use `test-engineering`. Do not approve or merge unless explicitly authorized.
