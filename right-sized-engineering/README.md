# Right-Sized Engineering

A reusable AI agent skill for choosing an implementation scope and level of complexity that fit the actual problem. It applies the useful engineering idea behind minimal-change workflows while adding explicit decision levels, impact analysis, quality boundaries, risk-based verification, and a deliberate no-change path.

## Purpose

Right-Sized Engineering helps an agent deliver the smallest **complete** solution—not simply the smallest patch. It prevents both over-engineering and under-engineering by requiring the agent to understand current behavior, assess consequences, justify complexity, preserve safeguards, and verify the result.

A correct outcome may be a one-line fix, a coordinated multi-file change, a carefully controlled migration, or no code change at all.

## What it does

- Establishes the user outcome, acceptance criteria, authority, and project constraints before implementation.
- Inspects relevant behavior, callers, interfaces, data flows, and tests instead of editing from a filename or guess.
- Classifies work into four consequence levels: no change, local, coordinated, and high consequence.
- Evaluates whether an abstraction, dependency, configuration option, or architectural change earns its maintenance cost.
- Defines explicit in-scope and out-of-scope work to prevent unrelated refactoring.
- Preserves security, privacy, validation, data integrity, accessibility, error handling, and compatibility.
- Scales tests and review to the impact and reversibility of the change.
- Audits the final diff and reports evidence, limitations, and residual risks.

## Files

~~~text
right-sized-engineering/
├── SKILL.md
├── README.md
├── references/
│   ├── decision-framework.md
│   └── quality-boundaries.md
└── templates/
    └── CHANGE-SCOPE.template.md
~~~

| File | Purpose |
|---|---|
| **SKILL.md** | Core operating contract, workflow, scope rules, and completion report. |
| **references/decision-framework.md** | Practical method for selecting the smallest sufficient solution and evaluating complexity. |
| **references/quality-boundaries.md** | Safeguards and risk-based verification that must not be optimized away. |
| **templates/CHANGE-SCOPE.template.md** | Optional record for scope, assumptions, risks, decisions, and verification. |

## Usage

Ask your coding agent to apply the skill:

~~~text
Use right-sized-engineering for this task.
Deliver the smallest complete solution that satisfies the acceptance criteria.
Do not add unrelated refactoring or speculative abstractions.
Preserve all required safeguards and verify the changed behavior.
Report checks performed and anything that remains unverified.
~~~

The skill may also be selected automatically by agents that support Agent Skills discovery, based on its name and description.

## Decision model

| Level | Meaning | Typical response |
|---|---|---|
| 0 — No change | Existing behavior already meets the outcome or a change has no justified value. | Explain the evidence and leave the code untouched. |
| 1 — Local | Clear, isolated, reversible behavior change. | Focused implementation and direct regression checks. |
| 2 — Coordinated | Multiple components, callers, contracts, or compatibility concerns. | Map impact, coordinate the change, and verify integration boundaries. |
| 3 — High consequence | Security, sensitive data, destructive operations, migrations, production systems, or hard-to-reverse effects. | Explicit risk and rollback planning, stronger verification, and required approvals. |

The levels determine rigor, not permission to expand the requested scope.

## Design principles

- **Complete, not merely small:** essential behavior and verification stay in scope.
- **Complexity earns its place:** new moving parts require a concrete present-day reason.
- **Evidence-led:** inspect actual behavior and dependencies before choosing an edit.
- **Intentional boundaries:** include necessary integration work and exclude unrelated cleanup.
- **Risk-proportionate:** rigor follows impact, uncertainty, and reversibility.
- **Safe by default:** user data, security controls, and existing work are protected.
- **Honest delivery:** report only checks that were actually performed.

## Relationship to other skills

- **solution-planning** frames requirements and evaluates system-level options.
- **right-sized-engineering** chooses the implementation scope and complexity.
- **efficient-agent-workflow** reduces avoidable AI context and tool overhead.
- **test-engineering**, **code-review**, and **security-audit** provide specialist verification.
- **workflow-continuity** preserves progress across sessions.

These skills complement one another; Right-Sized Engineering does not replace specialist testing, review, or security work.

## Limitations

The skill is a decision framework, not a guarantee that a change is defect-free or that a specific amount of code, time, or token usage will be saved. Results depend on repository quality, available evidence, test coverage, agent capabilities, and the consequences of the task. It does not authorize production changes, destructive actions, external communication, or commits/pushes without the required user instruction and permissions.
