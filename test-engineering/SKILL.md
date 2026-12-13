---
name: test-engineering
description: Design, implement, and improve software tests for features, bug fixes, refactors, APIs, and critical workflows. Use when asked for a test plan, test cases, automated tests, regression coverage, test debugging, or test strategy. Selects risk-based test layers, reuses the project's test stack, and produces deterministic, maintainable tests without chasing meaningless coverage metrics.
---

# Test Engineering

Build confidence in observable software behavior with a proportionate, risk-based test strategy. Tests should detect meaningful failures, be repeatable, and provide actionable diagnostics.

## Use when
Use for test strategy, test plans, writing/updating tests, regression coverage, flaky-test investigation, and CI test design. Do not add unrelated tests merely to increase test counts.

## Principles

- Test observable behavior and contracts, not private implementation details unless necessary.
- Prioritize risk and user impact over test volume.
- Reuse existing frameworks, fixtures, naming, and commands.
- Make tests deterministic, isolated, readable, and maintainable.
- Cover success, failure, boundaries, permissions, and state transitions where relevant.
- Avoid brittle timing, shared mutable state, external dependencies, and order dependence.
- Treat coverage as a diagnostic signal, not proof of correctness.
- Never claim tests passed unless run against current relevant code.

## Workflow

### 1. Discover
Read project instructions. Identify test frameworks, scripts, fixtures, mocks, containers, CI, and supported environment. Inspect nearby tests and production interfaces. Do not add a framework without a clear reason.

### 2. Define objectives
Translate requirements and risks into observable behaviors. Identify critical journeys, business rules, state transitions, API/data contracts, permissions/tenant boundaries, failure/recovery behavior, and regression risks.

### 3. Select layers
Choose by architecture and risk: unit for isolated domain logic; integration for database/framework/queue interactions; contract for API/event/service boundaries; end-to-end for a small number of critical user journeys; non-functional for performance, reliability, accessibility, or security when in scope. Use the fastest layer that reliably detects the target failure; do not follow a rigid pyramid.

### 4. Design cases
State preconditions, input, action, expected observable result, and side effects. Include negative/boundary conditions and authorization where relevant. Ensure the test would fail for the defect it is intended to prevent.

### 5. Implement
Follow project conventions. Prefer real domain behavior and lightweight fakes at boundaries. Mock unstable external systems, not the behavior under test. Keep tests isolated; avoid arbitrary sleeps and broad snapshots. Add regression tests for confirmed bugs where practical.

### 6. Execute and diagnose
Run focused tests first, then broader relevant suites. On failure, distinguish product defect, test defect, environment issue, and flaky behavior. Reproduce before changing code. Never weaken assertions or skip tests just to obtain a green run.

### 7. Report
Record scope, exact commands, pass/fail/blocked status, environment, limitations, and material coverage gaps. Coverage percentage alone does not demonstrate correctness.

## On-demand references
- Read [references/test-strategy-and-design.md](references/test-strategy-and-design.md) for risk, layer selection, cases, and fixtures.
- Read [references/automation-and-ci.md](references/automation-and-ci.md) for reliability and pipeline guidance.
- Use [templates/TEST-PLAN.template.md](templates/TEST-PLAN.template.md) when a durable plan is useful.

## Boundaries
Do not change production behavior merely to satisfy a test without authorization. Do not remove/skip failing tests without understanding and reporting why. Do not run destructive, load, or production-facing tests without a safe target and permission.
