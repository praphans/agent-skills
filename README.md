# Agent Skills

<div align="center">

**A growing collection of reusable skills for AI coding agents.**

Improve planning, interface consistency, code quality, testing, security, efficiency, and workflow continuity with focused, reusable instructions.

[Available Skills](#available-skills) · [Installation](#installation) · [Usage](#usage) · [Contributing](#contributing)

[![GitHub stars](https://img.shields.io/github/stars/praphans/agent-skills?style=flat)](https://github.com/praphans/agent-skills/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/praphans/agent-skills?style=flat)](https://github.com/praphans/agent-skills/commits/master)

</div>

---

## About

A central library of independent AI agent skills. Each skill focuses on a specific engineering responsibility and can be installed, used, and maintained separately.

## Available Skills

| Skill | Purpose | Documentation |
|---|---|---|
| **solution-planning** | Turn business needs into requirements, solution options, architecture decisions, and delivery plans. | [Overview](./solution-planning/README.md) · [SKILL.md](./solution-planning/SKILL.md) |
| **right-sized-engineering** | Choose the smallest complete engineering solution; control scope and complexity without weakening quality or safety. | [Overview](./right-sized-engineering/README.md) · [SKILL.md](./right-sized-engineering/SKILL.md) |
| **ui-ux-standardization** | Standardize design tokens, reusable components, page patterns, accessibility, and responsive behavior. | [Overview](./ui-ux-standardization/README.md) · [SKILL.md](./ui-ux-standardization/SKILL.md) |
| **code-review** | Review changes for evidence-backed defects, regressions, and maintainability risks. | [Overview](./code-review/README.md) · [SKILL.md](./code-review/SKILL.md) |
| **test-engineering** | Design, implement, and improve risk-based, deterministic software tests. | [Overview](./test-engineering/README.md) · [SKILL.md](./test-engineering/SKILL.md) |
| **security-audit** | Assess application security within an authorized scope and report validated risks and remediation. | [Overview](./security-audit/README.md) · [SKILL.md](./security-audit/SKILL.md) |
| **efficient-agent-workflow** | Reduce avoidable token, context, tool-call, and execution overhead without sacrificing quality. | [Overview](./efficient-agent-workflow/README.md) · [SKILL.md](./efficient-agent-workflow/SKILL.md) |
| **workflow-continuity** | Preserve and resume multi-step work across sessions, chats, models, and agents with durable checkpoints. | [Overview](./workflow-continuity/README.md) · [SKILL.md](./workflow-continuity/SKILL.md) |

## Installation

### Prerequisites

Install [GitHub CLI](https://cli.github.com/) and verify the `gh skill` command:

```bash
gh --version
gh skill --help
```

Preview any skill before installing:

```bash
gh skill preview praphans/agent-skills <skill-name>
```

### Install individual skills

Run these commands from the target project root. Install only the skills relevant to your work:

```bash
gh skill install praphans/agent-skills solution-planning
gh skill install praphans/agent-skills right-sized-engineering
gh skill install praphans/agent-skills ui-ux-standardization
gh skill install praphans/agent-skills code-review
gh skill install praphans/agent-skills test-engineering
gh skill install praphans/agent-skills security-audit
gh skill install praphans/agent-skills efficient-agent-workflow
gh skill install praphans/agent-skills workflow-continuity
```

### Install into a custom directory

For agents configured to discover skills in `.agents/skills`:

```bash
gh skill install praphans/agent-skills solution-planning --dir ".agents/skills"
gh skill install praphans/agent-skills right-sized-engineering --dir ".agents/skills"
gh skill install praphans/agent-skills ui-ux-standardization --dir ".agents/skills"
gh skill install praphans/agent-skills code-review --dir ".agents/skills"
gh skill install praphans/agent-skills test-engineering --dir ".agents/skills"
gh skill install praphans/agent-skills security-audit --dir ".agents/skills"
gh skill install praphans/agent-skills efficient-agent-workflow --dir ".agents/skills"
gh skill install praphans/agent-skills workflow-continuity --dir ".agents/skills"
```

Update an installed skill in the same directory:

```bash
gh skill update <skill-name> --dir ".agents/skills"
```

See the [GitHub CLI install guide](https://cli.github.com/manual/gh_skill_install) and [update guide](https://cli.github.com/manual/gh_skill_update) for supported agents and current options. Paths and automatic activation behavior depend on the selected agent.

## Usage

1. Browse the catalog and select the skill relevant to the task.
2. Preview and install it.
3. Start or restart the coding agent if it does not detect newly installed skills.
4. Invoke it explicitly or describe a task that matches its description.
5. Combine skills only when their responsibilities complement the task.

## Suggested engineering workflow

1. **solution-planning** — clarify the problem, requirements, architecture, and delivery approach.
2. **right-sized-engineering** — choose a justified implementation scope and complexity while preserving quality boundaries.
2. **ui-ux-standardization** — standardize interface patterns when the work involves a user-facing application.
3. **efficient-agent-workflow** — minimize unnecessary context and tool use during execution.
4. **workflow-continuity** — checkpoint and hand off multi-step work.
5. **test-engineering** — design and run tests appropriate to the risk.
6. **code-review** — review changes for actionable defects.
7. **security-audit** — perform a scoped security assessment when warranted.

This is a suggested sequence, not a mandatory pipeline. Select only the skills relevant to the task.

## Repository Structure

```text
agent-skills/
├── README.md
├── solution-planning/
│   ├── SKILL.md
│   ├── README.md
│   ├── references/
│   │   ├── requirements-and-architecture.md
│   │   └── delivery-and-risk.md
│   └── templates/
│       ├── SOLUTION-BRIEF.template.md
│       └── ADR.template.md
├── right-sized-engineering/
│   ├── SKILL.md
│   ├── README.md
│   ├── references/
│   │   ├── decision-framework.md
│   │   └── quality-boundaries.md
│   └── templates/
│       └── CHANGE-SCOPE.template.md
├── ui-ux-standardization/
│   ├── SKILL.md
│   ├── README.md
│   ├── references/
│   │   ├── design-system-and-patterns.md
│   │   └── accessibility-and-responsive.md
│   └── templates/
│       ├── UI-AUDIT.template.md
│       └── design-tokens.template.json
├── code-review/
│   ├── SKILL.md
│   ├── README.md
│   ├── references/
│   │   ├── review-methodology.md
│   │   └── severity-and-reporting.md
│   └── templates/
│       └── REVIEW-REPORT.template.md
├── test-engineering/
│   ├── SKILL.md
│   ├── README.md
│   ├── references/
│   │   ├── test-strategy-and-design.md
│   │   └── automation-and-ci.md
│   └── templates/
│       └── TEST-PLAN.template.md
├── security-audit/
│   ├── SKILL.md
│   ├── README.md
│   ├── references/
│   │   └── threat-modeling-and-coverage.md
│   └── templates/
│       └── SECURITY-REPORT.template.md
├── efficient-agent-workflow/
│   ├── SKILL.md
│   ├── README.md
│   └── references/
└── workflow-continuity/
    ├── SKILL.md
    ├── references/
    └── templates/
```

Each top-level directory is one independent skill. Add references, templates, scripts, or examples only when they solve a real need. Keep each `SKILL.md` focused and load detail progressively.

## Standards and References

Where applicable, the skills reference primary sources:

- [Agent Skills specification](https://agentskills.io/specification)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)
- [OWASP Top 10:2025](https://top10.owasp.org/)
- [OWASP ASVS 5.0.0](https://asvs.owasp.org/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)

These references guide practice; they do not automatically establish certification or standards compliance. Check official sources for current versions before applying version-specific controls.

## Adding a Skill

1. Create a top-level folder with a descriptive `kebab-case` name.
2. Add a `SKILL.md` with valid Agent Skills metadata and focused instructions.
3. Add a user-facing `README.md`.
4. Add references/templates/scripts only when useful.
5. Add the skill to this catalog and update the structure.
6. Verify frontmatter, internal links, commands, examples, and scope boundaries.

## Design Principles

- **Modular:** Each skill has one clear responsibility.
- **Reusable:** Applicable across relevant projects and agents.
- **Focused:** Concise main instructions and progressive disclosure.
- **Efficient:** No duplicated guidance or unnecessary context loading.
- **Reliable:** Evidence, verification, and explicit limitations.
- **Safe:** Respect authorization, user data, and project constraints.
- **Maintainable:** Consistent naming and documentation.
- **Extensible:** New skills do not require restructuring existing ones.

## Compatibility

Skills follow the portable Agent Skills convention and use `SKILL.md` as the entry point. Installation paths, commands, and activation vary by agent and version. Refer to the [Agent Skills specification](https://agentskills.io/specification) and your chosen agent's documentation.

## Contributing

- Keep each skill's responsibility specific.
- Document prerequisites, limitations, and expected behavior.
- Test installation instructions and examples before publishing.
- Update this catalog when a skill is added, renamed, or removed.
- Preserve the independence of existing skills.
- Never claim tests, audits, or conformance that were not verified.

---

<div align="center">

**More skills will be added over time.**

</div>
