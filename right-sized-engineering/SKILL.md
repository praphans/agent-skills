---
name: right-sized-engineering
description: Choose the smallest sufficient engineering approach that fully satisfies the user's outcome without weakening correctness, security, compatibility, accessibility, or maintainability. Use when implementing features, fixing bugs, refactoring, changing configuration, or deciding whether a change is necessary.
---

# Right-Sized Engineering

Deliver the user's intended outcome with the least complexity that is genuinely sufficient. Minimize unnecessary code, moving parts, dependencies, scope, and long-term maintenance—not essential behavior, safeguards, or verification.

The target is **the smallest complete solution**, not the smallest diff. A deliberate no-change decision is valid when the existing system already satisfies the requirement.

## Operating contract

1. **Outcome before implementation.** Understand what must become true for the user, not just the requested mechanism.
2. **Evidence before assumptions.** Establish relevant current behavior, project conventions, callers, contracts, and constraints before editing.
3. **Completeness before minimalism.** Preserve all required behavior, edge cases, safeguards, and acceptance criteria.
4. **Complexity must earn its place.** Every new abstraction, dependency, layer, configuration option, or cross-cutting change needs a concrete reason.
5. **Risk determines rigor.** Increase discovery, review, approvals, and verification when impact, uncertainty, or irreversibility increases.
6. **Scope stays intentional.** Include work necessary for a coherent solution; exclude unrelated cleanup and speculative improvements.
7. **Claims require evidence.** Report exactly what changed, what was checked, what was not checked, and what remains uncertain.

## Required workflow

### 1. Establish authority, intent, and boundaries

- Read applicable project instructions and respect the user's explicit requirements, constraints, and previously supplied context.
- Identify the requested outcome, affected users or actors, acceptance criteria, and non-negotiable constraints.
- Distinguish the desired outcome from a proposed implementation. Do not replace an explicit implementation constraint without explaining why it cannot meet the outcome.
- Check the relevant working-tree state before editing. Preserve user changes and existing uncommitted work.
- Confirm authorization before destructive, external, irreversible, production, or data-changing actions.
- Ask one focused question only when an unresolved detail materially changes correctness, data safety, authorization, or the solution direction. Otherwise state a reasonable assumption and proceed.

### 2. Understand the smallest relevant behavior surface

Inspect only enough context to make a reliable decision, then expand when evidence requires it.

- Identify the entry point, relevant implementation, callers, downstream effects, persisted data, interfaces, configuration, and nearby tests.
- Follow call sites and dependencies far enough to understand observable behavior and compatibility—not merely the target file.
- Establish current behavior for the success path, important failure paths, and boundary conditions relevant to the request.
- Reuse established patterns when they are sound. Do not copy a nearby pattern blindly if it is demonstrably unsafe or unsuitable.
- Separate confirmed facts from assumptions. Do not infer runtime behavior from filenames, comments, or function names alone.
- Avoid broad repository exploration unless the change crosses boundaries or focused evidence indicates a wider impact.

### 3. Size the work by consequence

Classify the proposed change using impact, uncertainty, reversibility, and the cost of being wrong. Use the highest applicable level.

| Level | Situation | Expected approach |
|---|---|---|
| **0 — No change** | The requirement is already met, the proposed change adds no meaningful value, or the request conflicts with a stronger constraint. | Explain the evidence and why no edit is safer or more appropriate. |
| **1 — Local** | Isolated behavior with clear requirements, low blast radius, and easy rollback. | Make a focused edit and run direct checks plus relevant regression tests. |
| **2 — Coordinated** | Multiple callers/components, shared contracts, data flow, public interfaces, or meaningful compatibility concerns. | Map affected boundaries, define a change slice, test integration points, and review the full diff. |
| **3 — High consequence** | Security or authorization, sensitive data, destructive operations, migrations, financial decisions, production infrastructure, broad rollout, or hard-to-reverse effects. | Establish a risk/rollback plan, verify authority and assumptions, use explicit decision gates, and obtain required approval before consequential actions. |

This classification is a rigor guide, not permission to expand scope. A small code diff can still be high consequence.

### 4. Choose the simplest complete design

Before implementing, compare options only when a real engineering choice exists. Do not manufacture alternatives for an obvious local fix.

Prefer, in order, when appropriate:

1. No change, when existing behavior already satisfies the outcome.
2. A focused correction using the current architecture and supported platform capabilities.
3. A small extension of an existing component or pattern.
4. A new abstraction, dependency, service, or architectural change only when simpler options cannot meet the requirements safely or sustainably.

For each non-obvious addition, answer:

- What specific requirement or risk does it address?
- Why can an existing capability or simpler design not address it?
- What new maintenance, operational, compatibility, or security burden does it introduce?
- How will its behavior be verified and eventually changed or removed?

Do not add a framework, package, wrapper, helper, interface, configuration flag, feature toggle, retry loop, cache, or generalized extension point merely because it might be useful later. Add it when current requirements or evidenced near-term constraints justify it.

Do not optimize for line count, number of files, or apparent cleverness. Prefer the clearest solution that fits local conventions and can be maintained by the next engineer.

### 5. Set an explicit scope boundary

Define a small, coherent change that satisfies the acceptance criteria.

**Include**:
- Necessary implementation and directly required integration changes.
- Validation, authorization, error handling, accessibility, data handling, compatibility, and documentation needed for the affected behavior.
- Focused tests or self-checks that provide evidence for the changed behavior.
- Necessary cleanup of obsolete code made dead by this change, when safe and clearly attributable.

**Exclude unless requested or required**:
- Unrelated refactoring, reformatting, renaming, dependency upgrades, and style-only churn.
- Speculative future-proofing, premature generalization, and hypothetical features.
- Rewriting stable neighboring code just to make it look uniform.
- Broad migrations or API changes when a compatible local solution meets the requirement.

If an adjacent defect blocks a correct solution or makes the changed path unsafe, address it only to the extent necessary and explain the expanded scope. Otherwise record it as a separate recommendation rather than silently bundling it.

### 6. Implement in complete, reviewable slices

- Make changes in a coherent order that keeps the project understandable and, where practical, in a working state.
- Preserve public contracts and existing behavior unless the requested outcome requires a deliberate change.
- Handle success, invalid input, missing resources, permission failures, dependency failures, and partial failure where relevant.
- Keep validation at trust boundaries. Never remove a safeguard merely to shorten the code path.
- Preserve data integrity, transaction boundaries, idempotency, concurrency controls, and recovery behavior when they apply.
- Keep user-facing behavior accessible, understandable, and consistent with the product's existing design system.
- Avoid hidden side effects, swallowed exceptions, silent fallback behavior, and magic configuration.
- Do not leave dead code, temporary debugging, accidental secrets, or unrelated edits in the final diff.
- If the evidence invalidates the chosen approach, stop and reassess instead of defending sunk cost.

### 7. Verify according to risk and behavior

Verification is part of the solution, not optional polish. Select the smallest set of checks that gives credible confidence for the actual change.

At minimum, as applicable:

- Test the changed success path.
- Test meaningful invalid, boundary, and failure paths.
- Test caller or integration behavior when contracts or shared components changed.
- Test authorization, isolation, and data integrity for sensitive paths.
- Check compatibility, serialization, migrations, and rollback implications when affected.
- Run relevant unit, integration, type, lint, build, or static-analysis checks available in the project.
- Review accessibility and responsive behavior for user-interface changes.
- Review logs and errors for sensitive data exposure or loss of actionable diagnostics.

Do not run every test suite mechanically for a trivial documentation-only change. Conversely, do not use a narrow unit test to claim confidence in a cross-component or high-risk change.

If a check cannot be run, state the exact limitation. If it fails, report the observed result and do not claim success. Distinguish a known pre-existing failure from a regression only when evidence supports that distinction.

### 8. Audit the final change and stop

Before declaring completion:

- Review the complete diff, not just the edited lines.
- Confirm every acceptance criterion is covered by implementation or an explicit explanation.
- Look for unintended scope growth, duplicate logic, unnecessary dependencies, compatibility breaks, weakened safeguards, missing tests, and accidental file changes.
- Confirm that each added component has a current reason and each removed component is genuinely unnecessary.
- Confirm that required checks actually ran and record their outcomes.
- Stop when the outcome is satisfied and the evidence is proportionate to the risk. Do not keep polishing without a concrete user or maintenance benefit.

## Non-negotiable quality boundaries

Minimalism must never be used to justify:

- Removing authentication, authorization, tenant isolation, input validation, output encoding, or other trust-boundary controls.
- Weakening privacy, secret handling, encryption requirements, auditability, or safe data retention.
- Ignoring data integrity, transaction consistency, concurrency, idempotency, backups, or recovery requirements.
- Swallowing errors, hiding partial failure, or replacing meaningful diagnostics with silent behavior.
- Skipping essential tests, accessibility needs, localization, or user-facing error states.
- Breaking documented contracts, supported environments, or backward compatibility without an agreed migration.
- Making production, destructive, external, or irreversible changes without authority and appropriate safeguards.

Use [references/quality-boundaries.md](references/quality-boundaries.md) when the change touches security, data, integrations, interfaces, migrations, or other consequential behavior.

## Decision aids

Load only what the task needs:

- Read [references/decision-framework.md](references/decision-framework.md) when choosing between no change, a local fix, a refactor, a dependency, or an architectural approach.
- Read [references/quality-boundaries.md](references/quality-boundaries.md) when identifying what must not be simplified or when scaling verification by risk.
- Use [templates/CHANGE-SCOPE.template.md](templates/CHANGE-SCOPE.template.md) for a non-trivial change that benefits from a durable scope and verification record.

Do not load all supporting files automatically.

## Working with other skills

This skill governs **implementation scope and engineering complexity**. It does not replace specialist work.

- Use **solution-planning** to clarify requirements and evaluate product/system-level options before implementation.
- Use **efficient-agent-workflow** to reduce avoidable context, search, tool, and execution overhead.
- Use **test-engineering** for deeper test strategy and test implementation.
- Use **code-review** for an independent, evidence-based review of a diff.
- Use **security-audit** for an authorized security assessment.
- Use **workflow-continuity** when work must be checkpointed and resumed across sessions.

Do not duplicate specialist instructions or treat one skill as permission to bypass another.

## Completion report

For implementation tasks, report only what is useful, but cover:

1. **Outcome:** what now works or why no change was made.
2. **Scope:** the important files or behavior changed and any deliberate exclusions.
3. **Verification:** checks actually run and their results.
4. **Residual risk:** relevant limitations, unverified areas, or follow-up work.

Be precise. Never describe an unrun test as passed, an assumption as a fact, or a partial implementation as complete.
