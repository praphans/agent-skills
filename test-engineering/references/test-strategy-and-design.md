# Test Strategy and Design

## Risk-first planning

Prioritize scenarios by business impact, likelihood/exposure, data sensitivity, use frequency, change complexity, and difficulty of production detection. Financial, identity, authorization, migration, and safety-relevant paths deserve stronger evidence than low-impact display details.

## Select test layers

| Layer | Good fit | Main caution |
|---|---|---|
| Unit | Domain rules, calculations, transformations | Excessive mocking tests assumptions. |
| Integration | Database, transactions, queues, framework wiring | Isolate services and test meaningful boundaries. |
| Contract | API schemas, events, provider compatibility | Assert semantics as well as structure. |
| End-to-end | Critical user journeys | Keep suite small and stable. |
| Non-functional | Performance, reliability, accessibility, security | Use safe environments and defined targets. |

Layers complement one another; they are not quotas.

## Scenario coverage

Select applicable happy path, invalid/missing input, boundaries, permission/identity variants, state transitions, duplicate/retry/concurrent operations, dependency timeout, partial success, recovery, compatibility, and localization cases.

| Requirement / risk | Test case | Layer | Evidence |
|---|---|---|---|
| <Requirement> | <Behavior> | <Layer> | <Test path/ID> |

Do not imply a nearby test verifies a requirement unless its assertions actually cover it.

## Test data and assertions

Use equivalence partitions and boundary values where useful. Control dates, time zones, locale, currency, IDs, and randomness. Assert observable outcomes and meaningful side effects. A test that executes code without asserting expected behavior is weak evidence.

Prefer explicit setup/cleanup and independent fixtures. Mock unstable boundaries, not the core behavior under test. Avoid arbitrary sleeps, order dependence, shared mutable state, catch-all exception assertions, and snapshots that hide expectations.

## Regression tests

For a confirmed bug, reproduce where practical, add a focused test that fails before the fix, implement the fix, then verify the test passes. Name the test for expected behavior.

## Metrics

Use coverage to locate unexercised code, not to declare quality. High line coverage can still miss wrong assertions and missing scenarios. Use project-defined thresholds; do not invent arbitrary thresholds.
