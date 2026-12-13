<!--
  Agent Skills
  Central catalog for reusable AI agent skills.
-->

<div align="center">

# Agent Skills

**A growing collection of reusable skills for AI coding agents.**

Improve development workflows, strengthen engineering practices, and solve common technical tasks with focused, reusable instructions.

[Available Skills](#available-skills) · [Installation](#installation) · [Usage](#usage) · [Contributing](#contributing)

[![GitHub stars](https://img.shields.io/github/stars/praphans/agent-skills?style=flat)](https://github.com/praphans/agent-skills/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/praphans/agent-skills?style=flat)](https://github.com/praphans/agent-skills/commits/master)

</div>

---

## About

This repository is a central library of independent AI agent skills. Each skill focuses on a specific responsibility and can be installed, used, and maintained separately.

The collection will continue to grow as new skills and capabilities are added.

## Available Skills

| Skill | Description | Documentation |
|---|---|---|
| **efficient-agent-workflow** | Helps AI agents reduce unnecessary token usage, context consumption, tool calls, and execution overhead while maintaining quality, correctness, and safety. | [Overview](./efficient-agent-workflow/README.md) · [Instructions](./efficient-agent-workflow/SKILL.md) |

> This catalog lists the skills currently available in this repository. New skills will be added over time.

## Installation

The recommended installation method is **GitHub CLI**. It installs a skill directly from this repository and places it in the directory used by your selected coding agent.

### 1. Prerequisites

Install GitHub CLI and make sure the `gh skill` command is available.

- [Install GitHub CLI](https://cli.github.com/)
- [GitHub CLI skill commands](https://cli.github.com/manual/gh_skill)

Check your installation:

```bash
gh --version
gh skill --help
```

### 2. Preview the skill

Review the skill before installing it:

```bash
gh skill preview praphans/agent-skills efficient-agent-workflow
```

### 3. Install for your coding agent

Run the command from the root of the project where you want to use the skill. Replace the agent command with the tool you use.

<details open>
<summary><strong>Codex</strong></summary>

```bash
gh skill install praphans/agent-skills efficient-agent-workflow --agent codex
```

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```bash
gh skill install praphans/agent-skills efficient-agent-workflow --agent claude-code
```

</details>

<details>
<summary><strong>Cursor</strong></summary>

```bash
gh skill install praphans/agent-skills efficient-agent-workflow --agent cursor
```

</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

```bash
gh skill install praphans/agent-skills efficient-agent-workflow --agent github-copilot
```

</details>

<details>
<summary><strong>Other supported agents</strong></summary>

GitHub CLI supports additional coding agents. See the [supported agent list](https://cli.github.com/manual/gh_skill_install), then use the matching agent identifier:

```bash
gh skill install praphans/agent-skills efficient-agent-workflow --agent <agent-id>
```

</details>

By default, GitHub CLI installs at **project scope**. Run the command inside the target project to make the skill available there. Use `--scope user` instead when you want a user-level installation that is available across projects.

### Install to a custom directory

To choose the destination yourself, use `--dir`. This overrides the agent and scope directory selection.

**Example (Windows PowerShell):**

```powershell
gh skill install praphans/agent-skills efficient-agent-workflow --dir ".agents/skills"
```

**Example (macOS / Linux):**

```bash
gh skill install praphans/agent-skills efficient-agent-workflow --dir ".agents/skills"
```

The command creates the skill folder under the destination. For example:

```text
your-project/
└── .agents/
    └── skills/
        └── efficient-agent-workflow/
            ├── SKILL.md
            └── references/
                ├── efficiency-policy.md
                └── quality-gates.md
```

Use a custom directory only when it matches the skill discovery location supported by your coding agent.

### 4. Verify the installation

List skills installed for a specific agent:

```bash
gh skill list --agent codex
```

Or inspect a custom directory:

```bash
gh skill list --dir ".agents/skills"
```

You can also verify that the main instruction file exists:

```bash
test -f .agents/skills/efficient-agent-workflow/SKILL.md && echo "Skill installed"
```

For Windows PowerShell:

```powershell
Test-Path ".agents/skills/efficient-agent-workflow/SKILL.md"
```

## Updating a Skill

Update a previously installed skill from its source repository:

```bash
gh skill update efficient-agent-workflow
```

For a custom installation directory:

```bash
gh skill update efficient-agent-workflow --dir ".agents/skills"
```

To check for updates without changing files:

```bash
gh skill update efficient-agent-workflow --dry-run
```

## Usage

Start or restart your coding agent after installation if it does not detect the new skill automatically.

You can ask the agent to apply it explicitly:

```text
Use the efficient-agent-workflow skill for this task.
Minimize unnecessary context, tool calls, and repeated work.
Maintain correctness and complete all verification required by the task.
```

The skill may also be selected automatically by agents that support skill discovery, based on the task and the skill description. Activation behavior varies by agent.

## For AI Agents

When using a skill from this repository:

1. Read the skill's `SKILL.md` first.
2. Load files under `references/` only when they are relevant to the current task or explicitly required by the skill.
3. Follow the skill's stated scope, constraints, and quality checks.
4. Do not assume that installing a skill grants permission to perform actions outside the user's request.

## Security

Skills contain instructions that influence an AI agent's behavior. Review the contents before installing or using a skill, especially when it comes from a source you do not control.

GitHub CLI provides a preview command:

```bash
gh skill preview praphans/agent-skills efficient-agent-workflow
```

Installation does not grant the skill additional access to your files, accounts, or tools; actual capabilities depend on the permissions and tools configured for your agent.

## Repository Structure

```text
agent-skills/
├── README.md
└── efficient-agent-workflow/
    ├── SKILL.md
    ├── README.md
    └── references/
        ├── efficiency-policy.md
        └── quality-gates.md
```

Each top-level directory represents one independent skill. Supporting files such as references, scripts, templates, and examples belong inside the relevant skill directory and should be added only when needed.

## Adding a New Skill

1. Create a new top-level folder using a descriptive `kebab-case` name.
2. Add a `SKILL.md` with valid skill metadata and focused operating instructions.
3. Add a `README.md` when the skill needs user-facing documentation.
4. Add supporting material under `references/`, `scripts/`, `templates/`, or `examples/` only when useful.
5. Add the skill to the **Available Skills** table above.
6. Verify the file structure, links, installation instructions, and skill behavior.

## Design Principles

- **Modular:** Each skill has one clear responsibility.
- **Reusable:** Instructions work across relevant projects and agents where possible.
- **Focused:** Keep the main `SKILL.md` concise; load supporting guidance progressively.
- **Efficient:** Avoid duplicated instructions and unnecessary context consumption.
- **Reliable:** Prioritize correctness, safety, and verifiable results.
- **Maintainable:** Keep naming, structure, and documentation consistent.
- **Extensible:** Add new skills without restructuring existing ones.

## Compatibility

Skills use the `SKILL.md` entry point and the Agent Skills directory convention. Installation paths and activation behavior vary by coding agent and may change between agent versions.

For current installation options, refer to the [GitHub CLI documentation](https://cli.github.com/manual/gh_skill_install) and the documentation for your chosen agent.

## Contributing

When adding or updating a skill:

- Keep its purpose specific and avoid unnecessary overlap.
- Document prerequisites, limitations, and expected behavior.
- Test installation and instructions before publishing changes.
- Update this catalog when a skill is added, renamed, or removed.
- Avoid unrelated changes to other skill directories.

---

<div align="center">

**More skills will be added over time.**

</div>
