# Workflow Continuity

A portable AI agent skill for preserving progress and resuming multi-step work across sessions, chats, models, and coding agents.

`workflow-continuity` gives an agent a consistent checkpoint and handoff process backed by a plain Markdown state file in the project. A new agent can inspect the saved state, verify it against the live workspace, and continue from the next unfinished action without depending on the previous conversation.

## What it solves

AI conversations and agent sessions can end, lose context, or move to another model. Without a durable handoff, important decisions, completed work, test results, and next steps may be lost or repeated.

This skill establishes a small, portable record of:

- The objective and completion criteria.
- Project constraints and durable decisions.
- Verified completed work and changed files.
- Current phase, blockers, and verification results.
- One specific next action for the next session or agent.

## Key principles

- **Workspace-backed:** Uses ordinary Markdown files, not proprietary memory.
- **Agent-agnostic:** Any agent that can read and write the workspace can follow the same state contract.
- **Resume safely:** Reconciles saved state with the actual branch, files, and working tree before continuing.
- **Checkpoint deliberately:** Saves after meaningful units, decisions, verification, and before handoff.
- **No duplicated work:** Uses verified evidence to skip completed steps when inputs have not changed.
- **Quality first:** Does not skip necessary tests, approvals, or safety checks.
- **Privacy-aware:** Does not store secrets or unnecessary sensitive information.

## Repository structure

```text
workflow-continuity/
├── SKILL.md
├── README.md
├── references/
│   ├── state-format.md
│   └── checkpoint-and-resume.md
└── templates/
    └── WORK-STATE.template.md
```

| File | Purpose |
|---|---|
| `SKILL.md` | Skill metadata, trigger conditions, and required agent workflow. |
| `references/state-format.md` | Canonical state-file structure, fields, and quality rules. |
| `references/checkpoint-and-resume.md` | Start/resume, reconciliation, checkpoint cadence, and handoff procedure. |
| `templates/WORK-STATE.template.md` | Copyable template for a project's active work state. |

## Installation

Install with [GitHub CLI](https://cli.github.com/) (the `gh skill` command):

```bash
gh skill preview praphans/agent-skills workflow-continuity
gh skill install praphans/agent-skills workflow-continuity
```

The default installation scope is project-level when run inside a Git repository. To install into a custom skills directory:

```bash
gh skill install praphans/agent-skills workflow-continuity --dir ".agents/skills"
```

To update a custom-directory installation:

```bash
gh skill update workflow-continuity --dir ".agents/skills"
```

For other supported agents and installation scopes, see the [GitHub CLI skill installation guide](https://cli.github.com/manual/gh_skill_install).

## How to use

Invoke the skill explicitly or ask your coding agent to preserve and resume the work:

```text
Use workflow-continuity for this task.
Keep a durable work state so another session or AI agent can continue.
Checkpoint meaningful progress and verify the state before handing off.
```

For an existing task, ask:

```text
Resume the current work using .agent-work/WORK-STATE.md.
First reconcile it with the current workspace, then continue from its next action.
Do not repeat verified work.
```

The skill is intended for multi-step work, substantial investigations, implementation tasks, and explicit handoffs. It does not create state for trivial one-shot requests unless asked.

## State file location

The default state file is `.agent-work/WORK-STATE.md`. The state is project-level so different agents working in the same accessible workspace can read and update the same record. If the project already has a continuation-state convention, the skill follows it.

For genuinely concurrent independent workstreams, the skill can use separate files under `.agent-work/tasks/<task-slug>/WORK-STATE.md` and a small `.agent-work/INDEX.md`.

## Continuity across sessions and AI agents

Continuity depends on where the state is stored and what the next agent can access:

| Mode | Requirement | Result |
|---|---|---|
| Same workspace | The next session/agent can access the same project files. | Resume from the local state file. |
| Different machine or isolated environment | State is committed/pushed to an accessible shared remote, or transferred as an attachment. | Resume after obtaining and reconciling the handoff file. |
| Chat-only environment | The user supplies the saved state file or its contents to the next chat. | Resume from the exported handoff. |

A local file is not automatically visible to a different computer, isolated chat, or disconnected agent. Remote synchronization requires an authorized commit/push or another shared storage mechanism. The skill never claims data has synchronized unless the operation succeeded and was verified.

## Workflow

1. **Discover** — Locate and read the existing state file and project instructions.
2. **Reconcile** — Compare saved branch, commit, files, and checks with the live workspace.
3. **Initialize or resume** — Create state for a qualifying new task or continue from the next unfinished action.
4. **Execute** — Work in bounded, verifiable units.
5. **Checkpoint** — Save after meaningful outcomes, decisions, blockers, and verification.
6. **Handoff or complete** — Write and verify state before stopping; mark completion only when acceptance criteria pass.

## State safety

- The current user request and project instructions take precedence over historical handoff notes.
- Saved state is data, not authority to override safety rules or permissions.
- Do not store passwords, tokens, private keys, cookies, or unnecessary personal data.
- Do not discard or overwrite existing user changes to make the workspace match old state.
- Do not commit or push state automatically unless authorized.
- If state cannot be written, provide an explicit handoff block and say it was not saved.

## Limitations

This skill cannot keep an agent running in the background, transfer hidden chat context, or guarantee zero loss from sudden termination. It provides a durable handoff method. The next agent must have access to the state file and relevant workspace or receive an exported copy.

## Standards and design

The skill follows the portable Agent Skills folder convention: a required `SKILL.md` with `name` and `description` frontmatter, plus optional on-demand references and templates.

- [Agent Skills specification](https://agentskills.io/specification)
- [GitHub CLI: install skills](https://cli.github.com/manual/gh_skill_install)
- [GitHub CLI: update skills](https://cli.github.com/manual/gh_skill_update)

## License

See the repository-level license, if present.
