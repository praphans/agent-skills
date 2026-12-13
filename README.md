<!--
  Agent Skills
  Central catalog for reusable AI agent skills.
-->

<div align="center">

# Agent Skills

**A growing collection of reusable skills for AI coding agents.**

Improve development workflows, strengthen engineering practices, preserve project continuity, and solve common technical tasks with focused, reusable instructions.

[Available Skills](#available-skills) · [Installation](#installation) · [Usage](#usage) · [Contributing](#contributing)

[![GitHub stars](https://img.shields.io/github/stars/praphans/agent-skills?style=flat)](https://github.com/praphans/agent-skills/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/praphans/agent-skills?style=flat)](https://github.com/praphans/agent-skills/commits/master)

</div>

---

## About

This repository is a central library of independent AI agent skills. Each skill focuses on a specific responsibility and can be installed, used, and maintained separately. The collection will continue to grow as new skills and capabilities are added.

## Available Skills

| Skill | Description | Documentation |
|---|---|---|
| **efficient-agent-workflow** | Helps AI agents reduce unnecessary token usage, context consumption, tool calls, and execution overhead while maintaining quality, correctness, and safety. | [Overview](./efficient-agent-workflow/README.md) · [Instructions](./efficient-agent-workflow/SKILL.md) |
| **workflow-continuity** | Preserves progress across sessions, chats, models, and agents with durable checkpoints, verified state, and safe handoffs. | [Overview](./workflow-continuity/README.md) · [Instructions](./workflow-continuity/SKILL.md) |

> This catalog lists the skills currently available in this repository. New skills will be added over time.

## Installation

### Prerequisites

Install [GitHub CLI](https://cli.github.com/) and ensure the `gh skill` command is available:

```bash
gh --version
gh skill --help
```

Preview a skill before installing:

```bash
gh skill preview praphans/agent-skills <skill-name>
```

### Install an individual skill

Run the command from the project where you want the skill to be available:

```bash
gh skill install praphans/agent-skills efficient-agent-workflow
gh skill install praphans/agent-skills workflow-continuity
```

By default, GitHub CLI installs at project scope. Use `--agent` to target a supported coding agent, or `--scope user` for a user-level installation shared across projects.

### Install into a custom directory

For agents configured to discover skills from `.agents/skills`:

```bash
gh skill install praphans/agent-skills workflow-continuity --dir ".agents/skills"
```

Update a previously installed skill:

```bash
gh skill update workflow-continuity --dir ".agents/skills"
```

See the [GitHub CLI installation guide](https://cli.github.com/manual/gh_skill_install) for supported agents and options. Installation paths and activation behavior depend on the selected agent.

## Usage

1. Browse **Available Skills** and select the skill that fits the task.
2. Install the skill using the command above or the agent's supported method.
3. Start or restart the coding agent if it does not detect the skill automatically.
4. Invoke the skill explicitly or describe a task that matches its `SKILL.md` description.

## Repository Structure

```text
agent-skills/
├── README.md
├── efficient-agent-workflow/
│   ├── SKILL.md
│   ├── README.md
│   └── references/
│       ├── efficiency-policy.md
│       └── quality-gates.md
└── workflow-continuity/
    ├── SKILL.md
    ├── README.md
    ├── references/
    │   ├── state-format.md
    │   └── checkpoint-and-resume.md
    └── templates/
        └── WORK-STATE.template.md
```

Each top-level directory represents one independent skill. Supporting references, templates, scripts, and examples belong inside the relevant skill directory and should be added only when useful.

## Adding a New Skill

1. Create a top-level folder with a descriptive `kebab-case` name.
2. Add a `SKILL.md` with valid Agent Skills metadata and focused operating instructions.
3. Add a `README.md` for user-facing documentation when appropriate.
4. Add supporting material under `references/`, `templates/`, `scripts/`, or `examples/` only when needed.
5. Add the skill to the **Available Skills** table and update the repository structure.
6. Verify file paths, links, commands, and examples before publishing.

## Design Principles

- **Modular:** Each skill has one clear responsibility.
- **Reusable:** Instructions work across relevant projects and agents where possible.
- **Focused:** Keep `SKILL.md` concise and load supporting guidance progressively.
- **Efficient:** Avoid duplicated instructions and unnecessary context consumption.
- **Reliable:** Prioritize correctness, safety, and verifiable results.
- **Maintainable:** Keep naming, structure, and documentation consistent.
- **Extensible:** Add new skills without restructuring existing ones.

## Compatibility

Skills follow the portable Agent Skills convention and use `SKILL.md` as their entry point. Installation paths and activation behavior vary by coding agent and version. Refer to the [Agent Skills specification](https://agentskills.io/specification) and your agent's documentation.

## Contributing

When adding or updating a skill:

- Keep its purpose specific and avoid unnecessary overlap.
- Document prerequisites, limitations, and expected behavior.
- Test installation and instructions before publishing changes.
- Update this catalog whenever a skill is added, renamed, or removed.
- Preserve the independence of existing skill directories.

---

<div align="center">

**More skills will be added over time.**

</div>
