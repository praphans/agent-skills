# Test Engineering

A reusable AI agent skill for planning, writing, and improving deterministic software tests across unit, integration, contract, end-to-end, and relevant non-functional layers.

## Capabilities

- Discover existing test tools and conventions.
- Translate requirements and risks into test objectives.
- Select appropriate test layers.
- Design boundaries, negative cases, permissions, and state transitions.
- Implement regression and contract tests.
- Diagnose failures and flaky tests.
- Improve test execution and CI feedback.
- Report verified outcomes and gaps.

## Structure

```text
test-engineering/
├── SKILL.md
├── README.md
├── references/
│   ├── test-strategy-and-design.md
│   └── automation-and-ci.md
└── templates/
    └── TEST-PLAN.template.md
```

## Usage

```text
Use test-engineering to create a risk-based test plan for this feature.
Inspect the existing test framework, identify success/failure/boundary cases,
implement relevant tests, and run focused commands. Report exact results.
```

## Principles

Focus on behavior and risk; prefer deterministic, isolated tests; reuse established tooling; do not weaken assertions; treat coverage as a signal, not a guarantee.

[ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html) provides a product-quality vocabulary. [ISTQB](https://www.istqb.org/) provides foundational testing terminology. This skill does not claim certification.
