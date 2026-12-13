---
name: efficient-agent-workflow
description: Reduce unnecessary token, context, tool-call, and execution overhead while maintaining correctness and delivery quality. Use for software development, repository analysis, debugging, refactoring, testing, documentation, and other multi-step tasks performed by an AI agent. Do not use it to justify skipping essential verification or safety checks.
---

# Efficient Agent Workflow

Work with the smallest sufficient amount of context, tool use, and change scope that can reliably satisfy the user's request. Optimize avoidable effort; never optimize away correctness, safety, or required verification.

## Operating rules

1. **Understand before acting.** Extract the requested outcome, constraints, and acceptance criteria from the current request and conversation. Reuse information already provided; do not ask for it again.
2. **Choose the smallest adequate workflow.** Handle a simple, bounded task directly. Use a short plan only when the task has multiple dependent steps, broad scope, significant uncertainty, or high impact.
3. **Inspect selectively.** Identify the relevant files, symbols, tests, and configuration. Read only the smallest useful portions. Do not scan or load the entire repository without a concrete reason.
4. **Use evidence, not assumptions.** Confirm project conventions and existing behavior before changing code. Prefer the repository's existing tools, patterns, and dependencies.
5. **Make the minimum complete change.** Keep edits focused on the requested outcome. Avoid unrelated refactors, formatting churn, new dependencies, duplicated abstractions, and speculative improvements.
6. **Use tools deliberately.** Batch independent read-only operations when supported. Do not parallelize dependent or conflicting operations. Avoid repeating a call unless new evidence or a changed hypothesis justifies it.
7. **Verify proportionately.** Run the most relevant checks for the change and its risk. Review the final diff. Never claim a check passed unless it was actually run and passed.
8. **Communicate efficiently.** Provide progress updates only when useful. Keep the final report concise but include the result, important files changed, checks performed, and any known limitations.

## Workflow

### 1. Classify the task

- **Simple:** A direct answer, small isolated edit, or clearly bounded request. Do not create a formal plan or inspect unrelated project areas.
- **Standard:** A focused code, configuration, or documentation change. Inspect the target area and its immediate dependencies.
- **Complex or high-risk:** Multiple components, architectural changes, migrations, authentication, authorization, sensitive data, security, deployment, or possible data loss. Establish a brief plan, identify risks, and verify more thoroughly.

If uncertain between two levels, choose the lower level unless the consequences of an error are significant.

### 2. Establish relevant context

- For repository work, inspect the working tree and relevant project instructions before editing. Preserve pre-existing user changes.
- Locate relevant files with targeted search. Follow imports, call sites, tests, or configuration only as far as needed to understand the change.
- Prefer focused searches and line ranges over dumping large files or directory trees.
- Use existing conversation context and already retrieved evidence. Do not retrieve the same information again without a reason.
- If a critical fact is unavailable and cannot be safely inferred, ask one focused question. Otherwise state a reasonable assumption and proceed.

### 3. Execute with controlled scope

- Prefer the simplest solution that meets the acceptance criteria and fits established project patterns.
- Edit only files necessary for the requested outcome.
- Preserve public interfaces, existing behavior, data contracts, and backward compatibility unless the user asks to change them.
- Do not install or upgrade packages unless required. Check whether the project already has a suitable dependency or command.
- Do not perform destructive, external, or irreversible actions without the required user authorization.

### 4. Verify and finish

- Run focused tests or checks first; expand the scope when the change, failure, or risk warrants it.
- Review the diff for unintended edits, missing cases, secrets, unsafe behavior, and accidental changes to user work.
- If a check cannot be run, explain why. If it fails, report the failure and distinguish pre-existing failures from failures introduced by the change when evidence permits.
- Stop when the acceptance criteria are met and the relevant checks provide sufficient confidence. Do not continue polishing or searching without a concrete expected benefit.

## On-demand references

Load supporting guidance only when it applies:

- Read [references/efficiency-policy.md](references/efficiency-policy.md) when a task involves broad repository exploration, many files, repeated tool use, large outputs, or context-management decisions.
- Read [references/quality-gates.md](references/quality-gates.md) when changing code, tests, data, security-sensitive behavior, deployment configuration, or when the user requests an audit or quality review.

Do not read both references automatically for every task. Do not load a reference that does not apply.

## Priority rule

The user's explicit requirements, project-specific instructions, platform/tool policies, and safety requirements take precedence over this skill. When efficiency conflicts with correctness, security, privacy, data integrity, or an explicit acceptance criterion, preserve quality and explain the necessary work.
