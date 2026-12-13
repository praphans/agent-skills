# Efficient Agent Workflow

A reusable AI agent skill for reducing unnecessary token usage, context consumption, tool calls, and execution overhead while maintaining correctness, safety, and delivery quality.

## Purpose

The skill helps an agent select the smallest adequate workflow for each task. It encourages targeted inspection, focused changes, deliberate tool usage, proportionate verification, and concise communication.

## Capabilities

- Classify tasks by complexity and risk.
- Inspect only relevant files, symbols, and project context.
- Avoid repeated searches, redundant tool calls, and unnecessary output.
- Reuse existing project conventions, tooling, and dependencies.
- Keep changes focused on the requested outcome.
- Scale verification to risk without skipping essential checks.
- Report results and limitations accurately.

## Structure

```text
efficient-agent-workflow/
├── SKILL.md
├── README.md
└── references/
    ├── efficiency-policy.md
    └── quality-gates.md
```

| File | Purpose |
|---|---|
| `SKILL.md` | Main instructions, workflow, and boundaries. |
| `references/efficiency-policy.md` | Context, search, tool-call, planning, and stopping guidance. |
| `references/quality-gates.md` | Proportionate verification and quality checks. |

## Usage

Ask your coding agent to apply the skill:

```text
Use efficient-agent-workflow for this task.
Minimize unnecessary context, repeated searches, and tool calls.
Keep changes focused, but complete all verification required by the task.
```

The skill may also be selected automatically by agents that support skill discovery, based on the task and its description.

## Design principles

- **Efficiency without quality loss:** remove avoidable work, not necessary verification.
- **Evidence first:** inspect actual project behavior and conventions.
- **Focused execution:** make the minimum complete change.
- **Risk-based verification:** use checks proportionate to impact.
- **Honest reporting:** never claim a check passed unless it ran and passed.

## Limitations

This skill can reduce avoidable work, but it cannot guarantee a fixed percentage of token or credit savings. Actual usage depends on the agent, model, provider, context handling, and tool implementation.

## Related skills

- `workflow-continuity` — preserve progress across sessions and handoffs.
- `solution-planning` — plan complex work before implementation.
- `code-review` — review changes for actionable defects.
- `test-engineering` — design and execute tests.
- `security-audit` — conduct a scoped security assessment.
