# Delivery Planning and Risk

## Decompose by outcome

Create coherent, independently verifiable work packages. Define outcome, dependencies, affected boundaries, acceptance criteria, and tests. Identify critical path, shared contracts, external dependencies, migration sequencing, and work that can safely run in parallel.

## Estimate responsibly

Separate known effort, uncertainty, external wait time, and risk. Use ranges or relative sizing only when evidence supports them. State assumptions. Do not give false precision when scope, capacity, or technical unknowns are material.

## Risk register

For each material risk record cause/scenario, likelihood, impact, affected users/data/services, prevention, detection, mitigation, fallback, and owner when known. Prioritize data loss, privilege escalation, privacy exposure, availability, financial correctness, and irreversible changes.

## Migration and release

For schema/API/dependency/infrastructure changes, assess backward/forward compatibility, coexistence, expand/migrate/contract sequencing, data validation and reconciliation, backup/restore assumptions, rollback feasibility, deployment order, feature flags, staged rollout, health checks, monitoring, and user communication where relevant.

Never claim rollback is safe until state and data implications are understood.

## Definition of ready and done

A plan is ready when scope, dependencies, decisions, risks, and verification are clear enough to begin. Each work package is done only when acceptance criteria and required checks pass, not merely when code is written.
