# Code Review

An evidence-based, read-only AI agent skill for reviewing code changes, pull requests, branches, and patches before merge or release.

## Capabilities

- Review diffs and relevant surrounding code.
- Trace control flow, data flow, state transitions, and contracts.
- Identify logic defects, regressions, data integrity, and compatibility risks.
- Inspect authorization, sensitive data, error paths, concurrency, and resource use.
- Assess test adequacy for changed behavior.
- Report precise locations, impact, severity, and remediation.

## Structure

```text
code-review/
├── SKILL.md
├── README.md
├── references/
│   ├── review-methodology.md
│   └── severity-and-reporting.md
└── templates/
    └── REVIEW-REPORT.template.md
```

## Usage

```text
Use code-review to review this branch against main.
Prioritize actionable defects and regressions. Provide severity,
exact locations, impact, reproduction conditions, and recommended fixes.
Do not edit files or merge changes.
```

## Principles

Read-only by default; review the requested diff; report evidence-backed issues; distinguish defects from suggestions; never claim a clean review proves software is bug-free.

For broader security assessments use `security-audit`. For test design use `test-engineering`.
