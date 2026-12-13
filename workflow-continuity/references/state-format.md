# State File Format

This reference defines the portable state contract used by `workflow-continuity`. The file is a concise operational snapshot for a future session or agent.

## Canonical file

Default: `.agent-work/WORK-STATE.md`

Use one canonical file for one active workstream. It must be readable as plain Markdown by any agent, editor, or person. Do not require a proprietary database, memory service, or plugin.

## Required metadata

Start the file with a compact metadata block:

| Field | Required | Meaning |
|---|---:|---|
| `state_version` | Yes | Schema version; start with `1`. |
| `task_id` | Yes | Stable short identifier for this work item. |
| `status` | Yes | `planned`, `in_progress`, `paused`, `blocked`, `completed`, or `abandoned`. |
| `updated_at_utc` | Yes | Last successful write, in ISO 8601 UTC. |
| `project_root` | Yes | Project/repository name or path, without machine-specific secrets. |
| `branch` | When available | Current Git branch. |
| `head_commit` | When available | Commit SHA observed at last checkpoint. |
| `worktree_state` | When available | `clean`, `modified`, `unknown`, or `not_git`. |
| `current_phase` | Yes | Present outcome-based phase. |
| `next_action` | Yes | One specific action another agent can execute first. |

If a value is unavailable, write `unknown` or `not_applicable`; do not invent one.

## Required content sections

Keep these sections in order. Adapt their contents, not their purpose.

### Objective

State the requested outcome and scope. Preserve the user's wording when precision matters. Do not silently broaden the task.

### Acceptance criteria

List observable completion conditions as checkboxes. Separate mandatory requirements from optional improvements.

### Constraints and invariants

Record user instructions, project constraints, compatibility requirements, forbidden actions, and assumptions that must remain true. Distinguish confirmed facts from assumptions.

### Current position

Record the active phase, last completed unit, and exact next action. Avoid vague text such as "continue coding".

### Completed work

Record only work that is actually complete. Include concise evidence such as changed paths, test names/results, commit SHAs, or validated outputs. Do not record an unverified intention as completed.

### In progress

Describe work already started but not yet complete, including partial files or operations and what remains to finish safely.

### Pending work

List remaining outcomes in dependency order. Keep the first item consistent with `next_action`.

### Decisions

Record durable decisions with a short rationale and impact. Do not copy the entire conversation. Mark superseded decisions as superseded instead of silently deleting important context.

### Changed files

List relevant files and whether they are created, modified, deleted, or inspected. Include a brief purpose. Exclude unrelated files and generated noise.

### Verification

For each meaningful check, record:
- Exact command or check name.
- Result: `passed`, `failed`, `not_run`, or `blocked`.
- Relevant concise output/evidence.
- Whether the result applies to the current workspace state.

Never convert an unrun check into a pass. If code changed after a successful check, mark the old result stale or rerun the check.

### Blockers and risks

Record unresolved questions, missing permissions, external dependencies, known risks, and the smallest action needed to unblock progress. Do not hide uncertainty.

### Handoff

Tell the next agent what to read first, what not to repeat, what must be rechecked, the next action, and whether the state is local-only, synchronized, or exported.

## Quality rules

1. Keep the default file concise. A useful target is 80–180 lines; exceed it only when work genuinely needs more detail.
2. Store facts and references, not a transcript or chain-of-thought. Summarize conclusions and evidence without exposing private reasoning.
3. Prefer repository-relative paths. Include absolute paths only when required to locate external resources.
4. Record dates in ISO 8601; use UTC for `updated_at_utc`.
5. Record commit hashes and test results as evidence, not as a guarantee that the workspace has not changed.
6. Update the timestamp only after the state write succeeds.
7. Keep exactly one actionable `next_action`. Future work may be listed separately, but the first action must be unambiguous.
8. When complete, retain the state and mark it `completed`. Start a new state for unrelated work.

## Multiple workstreams

Do not overload one file with unrelated tasks. For genuinely concurrent independent workstreams:

```text
.agent-work/
├── INDEX.md
└── tasks/
    ├── feature-a/
    │   └── WORK-STATE.md
    └── defect-b/
        └── WORK-STATE.md
```

The index contains task IDs, paths, statuses, and update timestamps only. Keep it current. Do not introduce this structure for a single task.

## Persistence and synchronization

A state file is durable only where it is stored:

- **Same workspace:** A local file can survive chat/session changes when the next agent can access the same filesystem.
- **Shared repository:** A file can travel across machines when committed and pushed to an accessible remote. Review it for sensitive content first.
- **Exported handoff:** For isolated environments, attach or paste the state file into the next agent. A short summary is less reliable than the canonical file.

Never commit, push, or upload state automatically unless authorized by the user or established project policy. Do not claim cross-machine continuity from a local-only file.
