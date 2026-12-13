# UI/UX Standardization

A reusable AI agent skill for auditing and standardizing interfaces through consistent design tokens, components, page patterns, accessibility, and responsive behavior.

## Capabilities

- Audit layout, navigation, visual hierarchy, forms, actions, tables, dialogs, and responsive behavior.
- Define semantic design tokens and component variants.
- Standardize list, create/edit, detail, dashboard, and dialog patterns.
- Improve keyboard access, focus, labels, validation, and responsive layouts.
- Plan incremental migration and document justified exceptions.
- Verify functional, visual, and accessibility regressions.

## Structure

```text
ui-ux-standardization/
├── SKILL.md
├── README.md
├── references/
│   ├── design-system-and-patterns.md
│   └── accessibility-and-responsive.md
└── templates/
    ├── UI-AUDIT.template.md
    └── design-tokens.template.json
```

## Usage

```text
Use ui-ux-standardization to audit the existing application.
Identify inconsistent page patterns, components, forms, buttons, and tables.
Propose a reusable design system and migration plan before changing files.
Preserve existing business logic, workflows, and permissions.
```

## Standards

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C WCAG overview](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)

This skill provides guidance; it does not certify WCAG or ISO conformance.
