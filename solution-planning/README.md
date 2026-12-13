# Solution Planning

A reusable AI agent skill for turning business needs and technical requests into feasible, testable, and risk-aware solution plans.

## Capabilities

- Discover actors, workflows, business rules, goals, and constraints.
- Define functional and non-functional requirements.
- Convert requirements into observable acceptance criteria.
- Identify assumptions, dependencies, risks, and open decisions.
- Compare solution options and explain trade-offs.
- Outline components, data, APIs, integrations, and trust boundaries.
- Plan delivery, migration, rollout, rollback, and verification.
- Record consequential choices as Architecture Decision Records (ADRs).

## Structure

```text
solution-planning/
├── SKILL.md
├── README.md
├── references/
│   ├── requirements-and-architecture.md
│   └── delivery-and-risk.md
└── templates/
    ├── SOLUTION-BRIEF.template.md
    └── ADR.template.md
```

## Usage

```text
Use solution-planning to analyze this feature before implementation.
Inspect the existing project, identify requirements and constraints,
recommend an approach, and provide acceptance criteria and a delivery plan.
Do not modify code yet.
```

## Principles

Problem-first; evidence-based; traceable; proportionate; explicit about trade-offs, uncertainty, and residual risk.

## Reference

[ISO/IEC 25010:2023 — Product quality model](https://www.iso.org/standard/78176.html). This skill provides practical guidance and does not claim formal compliance.
