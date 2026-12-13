# Requirements and Architecture Guidance

## Discovery

Identify who experiences the problem, what outcome they need, what happens today, and how success will be observed. Capture actors, permissions, entry points, primary/alternate/failure flows, data ownership, and external dependencies.

Classify scope as in scope, explicitly out of scope, deferred, or unknown. Avoid scope creep.

## Requirement quality

A useful requirement is atomic, unambiguous, necessary, feasible, prioritized, and verifiable. Trace it to a business need or constraint. Consider functional rules, validation, roles, audit history, integrations, privacy, security, performance, reliability, accessibility, maintainability, and operations as applicable.

Acceptance criteria describe observable outcomes. Cover success, invalid input, permissions, boundaries, failures, retries, and recovery where risk justifies it. Avoid criteria that only prescribe internal implementation.

## Uncertainty

Classify unknowns as blocking, non-blocking, or deferred. Ask the fewest focused questions needed to resolve blocking uncertainties. Safe assumptions may be used provisionally if clearly labelled with a validation method. Never invent service levels, budgets, laws, or permissions.

## Architecture discovery

Inspect relevant project instructions, modules, dependency direction, data models, APIs/events, authorization boundaries, deployment, observability, and tests. Verify call paths where important. Do not infer architecture from names alone.

Describe component responsibilities, data ownership and consistency, interfaces and compatibility, trust boundaries, failure/retry/recovery behavior, and operational dependencies. Compare alternatives only when a meaningful choice exists. Evaluate functional fit, complexity, security, privacy, reliability, maintainability, operational burden, migration, and rollback.

## ADRs

Write an Architecture Decision Record for a consequential, difficult-to-reverse, or frequently revisited decision. Record context, drivers, options, decision, consequences, risks, verification, and revisit conditions. Use [../templates/ADR.template.md](../templates/ADR.template.md). Do not create ADRs for routine implementation details.
