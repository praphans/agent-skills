# Work State

> Durable handoff record for one active workstream. Keep it factual and concise. Update at meaningful checkpoints. Do not store secrets or chat transcripts.

```yaml
state_version: 1
task_id: "<short-stable-task-id>"
status: planned
updated_at_utc: "YYYY-MM-DDTHH:MM:SSZ"
project_root: "<repository-or-workspace-name>"
branch: "unknown"
head_commit: "unknown"
worktree_state: "unknown"
current_phase: "initialization"
next_action: "Inspect project instructions and files directly related to the task."
```

## Objective

<Describe the requested outcome, scope, and user intent.>

## Acceptance Criteria

- [ ] <Observable mandatory outcome 1>
- [ ] <Observable mandatory outcome 2>
- [ ] <Required verification passes>

## Constraints and Invariants

- <Explicit user/project constraints>
- <Actions that are not authorized>
- <Confirmed facts and assumptions, clearly distinguished>

## Current Position

**Current phase:** <phase>

**Last completed unit:** <unit and evidence, or None>

**Next action:** <One concrete action that can be started immediately.>

## Completed Work

- <Completed outcome> — Evidence: <path, commit, test result, or artifact reference>.

## In Progress

- <Started work, current partial state, and what remains.>

## Pending Work

1. <Next remaining outcome>
2. <Following outcome, if any>

## Decisions

- <Decision> — Reason: <brief rationale>. Impact: <what this constrains or enables>.

## Changed Files

| Path | Change | Purpose / status |
|---|---|---|
| <repository-relative path> | <created / modified / deleted / inspected> | <brief purpose> |

## Verification

| Check | Result | Evidence / applicability |
|---|---|---|
| <command or check> | <passed / failed / not_run / blocked> | <concise output; current or stale> |

## Blockers and Risks

- <Blocker/risk, impact, and smallest required resolution, or None.>

## Handoff

**Read first:** This file and the applicable project instructions.

**Do not repeat:** <Verified work that should not be redone without new evidence.>

**Recheck:** <Assumptions, environment, or verification that may have changed.>

**Next action:** <Repeat the exact next action from the metadata block.>

**Persistence:** <workspace-local / synchronized / exported / not yet saved>

**Additional context:** <Essential references, links, issue numbers, or artifact paths only.>
