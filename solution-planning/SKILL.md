---
name: solution-planning
description: Turn business needs, feature ideas, and technical problems into clear, feasible, testable solution plans. Use before non-trivial features, integrations, migrations, refactors, or architecture decisions, especially when requirements are ambiguous. Produces traceable requirements, acceptance criteria, architecture options, decisions, delivery steps, and risk analysis without prematurely implementing the solution.
---

# Solution Planning

Translate the user's goal into a proportionate plan grounded in the actual product, repository, constraints, and evidence. This skill plans; it does not silently implement the plan unless the user requests both.

## Use when

Use for new features, business workflows, integrations, data model changes, migrations, non-trivial refactors, architecture choices, or multi-team work. Keep planning lightweight for a trivial isolated fix.

## Principles

- Understand the problem before choosing technology.
- Separate confirmed facts, assumptions, constraints, and open questions.
- Trace user needs to requirements, acceptance criteria, and verification.
- Prefer the simplest design that meets functional and quality needs.
- Reuse existing architecture unless evidence shows it is unsuitable.
- Make trade-offs explicit; avoid speculative scale and premature abstraction.
- Do not invent deadlines, estimates, service levels, or compliance obligations.
- Preserve privacy; never place secrets in planning artifacts.

## Workflow

### 1. Frame the problem
Capture the user/business problem, actors, desired outcome, evidence of success, current behavior, scope, exclusions, constraints, stakeholders, and dependencies. Do not confuse a requested implementation with the underlying problem.

### 2. Discover relevant context
For repository work, read applicable project instructions and inspect only affected modules, interfaces, data models, tests, and configuration. Follow dependencies only as far as needed. Verify important behavior instead of inferring it from names or folder structure.

### 3. Define requirements
Include applicable functional behavior and business rules; actors, roles, permissions, and exceptional flows; data ownership, lifecycle, validation, retention, and audit needs; API/event contracts, retries, idempotency, and failure behavior; and non-functional needs such as security, privacy, reliability, performance, accessibility, usability, maintainability, and operability.

Requirements must be specific, feasible, consistent, prioritized, and testable. Use stable IDs only when traceability is useful.

### 4. Establish acceptance criteria
Define observable outcomes for success, validation failures, authorization, boundaries, and recovery where relevant. Given/When/Then is useful but not mandatory. Avoid vague criteria and unnecessary implementation prescriptions.

### 5. Evaluate solution options
Compare two or three viable options only when a real choice exists. Evaluate fit, complexity, compatibility, maintainability, operational cost, security, reliability, data integrity, migration risk, and delivery uncertainty. Recommend one option with rationale and trade-offs. Do not manufacture options for obvious tasks.

### 6. Describe the solution
Document component responsibilities, boundaries, data ownership, API/event contracts, state transitions, access control, error handling, observability, external dependencies, migration, rollout, and rollback at the level required. Use diagrams only when they clarify a non-trivial flow.

### 7. Plan delivery
Decompose into outcome-based work packages with dependencies, acceptance criteria, and verification. Identify critical path and safe parallel work. Use estimates only when evidence supports them; state uncertainty.

### 8. Check completeness
Confirm each must-have requirement has acceptance criteria; major security, data, failure, migration, and compatibility risks are considered; assumptions and open questions are visible; and each delivery step has an outcome and verification method.

## Deliverables

Choose the smallest useful set: solution brief, requirements/acceptance criteria, architecture overview, options/trade-offs, ADRs for consequential decisions, risk/migration/rollout plan, and delivery sequence.

## On-demand references

- Read [references/requirements-and-architecture.md](references/requirements-and-architecture.md) for discovery, requirements, architecture, and ADR guidance.
- Read [references/delivery-and-risk.md](references/delivery-and-risk.md) for sequencing, estimates, risks, migration, and rollout.
- Use [templates/SOLUTION-BRIEF.template.md](templates/SOLUTION-BRIEF.template.md) and [templates/ADR.template.md](templates/ADR.template.md) when useful.

Do not load every reference for every request.

## Boundaries and handoff

Do not implement code, run migrations, change infrastructure, or make external changes merely because the plan describes them. Obtain the user's instruction and required approvals. When implementation is requested, surface material decisions then execute within the agreed scope.

Use `workflow-continuity` for multi-session work and `efficient-agent-workflow` to avoid unnecessary exploration.
