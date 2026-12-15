# Decision Framework

Use this reference when the right implementation size is not obvious. The goal is to reason about value, uncertainty, complexity, and risk before committing to a design.

## 1. Start with the outcome

Write the outcome as an observable statement:

- Who or what is affected?
- What should be different after the work?
- What must remain unchanged?
- What evidence will demonstrate success?
- What constraints are explicit (platform, API, performance, compatibility, time, data, or design)?

Keep the requested mechanism separate from the underlying need. Respect explicit constraints; explain conflicts rather than silently ignoring them.

## 2. Establish a baseline

Before changing code, collect the smallest reliable set of evidence:

| Area | Questions |
|---|---|
| Current behavior | What happens today on success, invalid input, and relevant failures? |
| Callers | Who invokes this behavior? Are there other entry points or consumers? |
| Contracts | Which APIs, schemas, events, files, or user-visible behaviors must remain stable? |
| State and data | What is read, written, migrated, cached, or externally synchronized? |
| Safeguards | Which validation, permissions, transactions, retries, and error paths protect the behavior? |
| Tests | Which existing tests demonstrate intended behavior? What important case is missing? |
| Project conventions | Which established pattern is suitable, and which nearby patterns are unsafe or obsolete? |

Do not treat comments, names, or intended design as proof of runtime behavior. Confirm critical facts through source, tests, configuration, or safe execution.

## 3. Choose a consequence level

Use the highest applicable level. Reassess when new evidence changes the risk.

| Level | Indicators | Decision gate |
|---|---|---|
| **0 — No change** | Acceptance criteria already hold; a proposed cleanup has no user or maintenance benefit; requested mechanism is unnecessary. | Record evidence and explain why leaving the system unchanged is best. |
| **1 — Local** | One bounded behavior, stable contract, clear requirements, low impact, easy rollback. | Confirm the direct caller and relevant boundary cases; run focused checks. |
| **2 — Coordinated** | Shared component, multiple consumers, API/schema change, distributed behavior, or compatibility concern. | Map dependencies and affected contracts; verify integration and regression behavior. |
| **3 — High consequence** | Privileges, security, personal/financial data, destructive writes, migration, production infrastructure, external side effects, or difficult rollback. | Confirm authorization, document assumptions and rollback, obtain required approval, and use stronger validation before execution. |

A small code change can be Level 3. Complexity is not measured by line count.

## 4. Compare solution shapes

Only compare options when the choice is consequential or non-obvious. Typical options are:

1. **No change:** the requirement is already met or the risk of changing it exceeds a demonstrable benefit.
2. **Local correction:** fix the relevant logic without changing architecture or contracts.
3. **Targeted extension:** extend an existing component or supported capability.
4. **Structural change:** introduce a new abstraction, dependency, service, contract, or migration because the simpler options cannot satisfy the requirements.

Use this compact decision table:

| Criterion | Prefer a simpler option when… | A larger option may be justified when… |
|---|---|---|
| Correctness | The current component can safely express the behavior. | Existing boundaries cannot represent required behavior without fragile workarounds. |
| Reuse | Only one known caller needs the behavior. | Multiple real consumers share stable semantics and duplication is harmful. |
| Dependency | Platform or existing packages already solve the need. | A maintained dependency materially reduces risk or required effort. |
| Abstraction | The concept is used once and has no stable independent responsibility. | A real domain boundary, lifecycle, or invariant needs explicit ownership. |
| Configuration | One supported behavior is sufficient. | Operators or tenants have a verified need for distinct behavior. |
| Migration | Backward-compatible evolution is possible. | Data or contract changes are necessary and migration/rollback can be controlled. |
| Performance | There is no measured bottleneck or workload need. | Evidence demonstrates an unacceptable cost and the change addresses it. |

## 5. Apply the complexity test

For every added layer, package, helper, interface, configuration option, cache, retry, background job, or generalized extension point, answer:

1. Which current acceptance criterion or evidenced operational constraint requires it?
2. Why is an existing project or platform capability insufficient?
3. What new failure modes, security surface, maintenance burden, or operational work does it create?
4. How will it be tested, observed, configured, and eventually changed or removed?

If the reason is only “might be useful later,” defer it. If a component is necessary, keep it as small as possible without obscuring ownership or behavior.

Do not reject an abstraction solely because it adds lines. An explicit boundary can reduce complexity when it makes responsibilities, invariants, or lifecycle easier to understand.

## 6. Draw the scope boundary

A useful change boundary contains:

- Required behavior and its directly affected callers.
- Safeguards and failure handling needed for the modified path.
- Compatibility and data changes that are inseparable from the outcome.
- Tests that provide evidence for the new behavior.
- Documentation needed by users, operators, or maintainers.

Keep unrelated cleanup, broad reformatting, dependency upgrades, and speculative improvements outside the change. Record worthwhile adjacent work separately.

Expand scope only when evidence shows that the original boundary cannot produce a correct, safe, or supportable outcome. State the reason for expansion.

## 7. Choose a stopping point

Stop when all of these are true:

- The observable outcome and acceptance criteria are satisfied.
- Relevant callers and contracts remain correct.
- Required safeguards have not been weakened.
- Verification is sufficient for the consequence level.
- The final diff contains no accidental or unjustified changes.
- Remaining uncertainty and limitations are documented.

Do not continue refactoring simply because more code could be simplified. Do not stop early merely because the happy path works.

## 8. Useful decision record

For non-trivial work, use [../templates/CHANGE-SCOPE.template.md](../templates/CHANGE-SCOPE.template.md). Keep it concise; it is a decision aid, not mandatory paperwork for every local fix.
