# Checkpoint and Resume Protocol

Use this procedure for task initialization, session handoff, interruption recovery, and continuation by a different AI agent.

## Lifecycle

```text
Discover existing state
        |
        v
Reconcile state with workspace
        |
        v
Initialize or resume task
        |
        v
Execute one bounded work unit
        |
        v
Verify the unit
        |
        v
Checkpoint state
        |
        +------> More work? ------> Execute next unit
        |
        v
Paused / Blocked / Completed
        |
        v
Write and verify final handoff
```

## Start or resume

### Locate

1. Identify the active project root.
2. Read applicable project instructions before making changes.
3. Check the configured continuation file, defaulting to `.agent-work/WORK-STATE.md`.
4. If it exists, read it. If absent, create one only for a qualifying multi-step or explicitly resumable task.

Do not search every folder, chat, or remote service for possible state. Start from the known path and expand only when the user or project configuration identifies another location.

### Reconcile

Before acting on a saved next step:

- Compare the recorded project/repository identity with the current workspace.
- Compare saved branch and commit with current branch and HEAD, when Git is available.
- Inspect `git status --short` or equivalent for new user changes.
- Check that target files and referenced artifacts still exist.
- Check whether acceptance criteria or user priorities changed in the latest request.
- Re-run only the minimal checks needed to establish facts that may have changed.

A commit mismatch is a signal to inspect, not a reason to reset the repository. A dirty worktree is not automatically an error; preserve it and determine whether changes belong to this task.

### Resolve discrepancies

If current workspace facts contradict saved state:

1. Do not overwrite, reset, clean, stash, or revert files to force a match.
2. Identify stale claims and new work.
3. Inspect only affected paths and relevant test results.
4. Update the state to the verified current position.
5. If ownership or intent cannot be determined safely, pause and ask one focused question before changing the conflicting area.

Current user instructions and the live workspace take precedence over historical state.

## Checkpoint cadence

Checkpoint after meaningful work, not after every low-level tool call.

| Trigger | Required state update |
|---|---|
| Task initialized | Objective, acceptance criteria, constraints, plan, first next action |
| Work unit completed | Outcome, changed paths, evidence, next action |
| Important decision | Decision, rationale, consequences |
| Test/build/check completed | Exact check, result, relevant evidence |
| Scope or instruction changed | Updated scope and acceptance criteria |
| Blocker discovered | Blocker, impact, needed input/action |
| Before risky operation | Intended operation, affected data/files, safeguards |
| Context is running low | Compact verified summary and next action |
| Session ends or handoff occurs | Status, workspace identity, completed/pending work, next action |

For long operations, checkpoint before starting and after the operation returns. For external or destructive operations, record intended scope and recovery plan before execution.

## Safe state writes

- Use the workspace's normal file-editing method.
- Inspect the existing file before replacing it; preserve relevant user edits.
- When supported, write a temporary sibling file and rename it over the state file to avoid partial writes.
- Read back the saved file or otherwise verify the write succeeded.
- Update `updated_at_utc` only after a successful write.
- If writing fails, preserve the last known-good file and report the failure. Provide a handoff block as a fallback, clearly marked **not saved**.

## Continue without repeating work

Use saved evidence to skip completed steps only when it still applies.

- Do not repeat successful tests if inputs and relevant environment have not changed.
- Re-run tests when source, configuration, dependencies, fixtures, environment, or test selection changed in a way that invalidates earlier results.
- Do not reread large files when concise state references and unchanged workspace evidence are sufficient.
- Inspect the actual current diff and relevant files before finalizing a change.
- Preserve completed decisions and implementation; continue with the next unfinished outcome.

## Cross-agent and cross-session handoff

The outgoing agent must leave a state file that a fresh agent can understand without the old transcript. Include project identity and state path, objective and acceptance criteria, status and phase, verified completed work, in-progress details, decisions and constraints, verification results and stale checks, one specific next action, and required access/artifacts.

The incoming agent must not assume access to another chat's hidden context, memory, local files, tools, or credentials. If state is not present in the workspace, ask the user to attach/paste it or make the shared workspace/repository available.

### Persistence tiers

| Tier | Storage | What survives |
|---|---|---|
| 1. Workspace-local | State file in the same accessible workspace | Session/chat/agent changes that share that filesystem |
| 2. Synchronized | State committed/pushed to an authorized shared remote | Different machines/agents with access to the remote |
| 3. Exported | State attached or pasted into the next session | Isolated chats or environments when explicitly transferred |

Do not imply Tier 1 provides Tier 2 or Tier 3 behavior. Remote synchronization is a separate action requiring authorization and successful verification.

## Status transitions

- `planned` → `in_progress`: first work unit begins.
- `in_progress` → `paused`: work is intentionally stopped and a next action exists.
- `in_progress` → `blocked`: progress depends on missing information, approval, or an external condition.
- `paused` / `blocked` → `in_progress`: continuation begins after reconciliation.
- `in_progress` → `completed`: every mandatory acceptance criterion and required verification passes.
- Any non-terminal status → `abandoned`: the user explicitly cancels or replaces the work.

Do not change `blocked` to `completed` merely because no further safe action is available.

## Recovery after unexpected interruption

If the prior agent stopped without a final checkpoint:

1. Read the last successfully saved state.
2. Inspect the current workspace and Git status.
3. Identify partial changes not described in the state.
4. Determine whether each partial operation completed, failed, or is indeterminate.
5. Preserve all files and user changes; do not blindly rerun a partially completed destructive or non-idempotent operation.
6. Reconcile and save corrected state before proceeding.

For external operations (deployments, payments, messages, migrations, uploads), verify the remote outcome before retrying. A timeout does not prove an operation failed.

## Handoff message template

```text
Work is [in progress / paused / blocked / completed].
Project: <project or repository>
State: <path or attachment>
Completed: <verified outcomes>
Next action: <one concrete action>
Persistence: <workspace-local / synchronized / exported>
Read the state and reconcile it with the current workspace before continuing.
```
