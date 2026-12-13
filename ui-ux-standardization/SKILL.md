---
name: ui-ux-standardization
description: Audit, design, and standardize user interfaces across an existing application. Use when pages or components have inconsistent layouts, forms, buttons, tables, navigation, typography, spacing, colors, responsive behavior, or accessibility. Establishes evidence-based design patterns and reusable components, then applies them incrementally without breaking workflows, permissions, or business logic.
---

# UI/UX Standardization

Create a coherent, accessible, maintainable interface system that fits the application's users, domain, technology, and architecture. Discover current patterns first, define explicit rules, then migrate in controlled increments.

## Use when

Use for UI/UX audits, inconsistent pages, design-system creation, shared-component work, CRUD/detail page standardization, responsive improvements, or accessibility remediation. Do not use for backend-only changes.

## Principles

- User tasks and domain semantics take precedence over visual uniformity.
- Inspect the real frontend stack and existing design before choosing patterns.
- Establish one source of truth for tokens, components, and page patterns.
- Prefer semantic tokens and reusable components over duplicated page styles.
- Preserve business rules, permissions, navigation, and data behavior.
- Standardize consistent behavior, not merely identical appearance.
- Design for accessibility, responsive use, localization, and real content.
- Avoid broad redesigns when focused incremental changes meet the need.

## Workflow

### 1. Discover
Read project instructions. Identify framework, styling system, component library, routes, layout shells, and test/visual tools. Inspect representative list, form, detail, table, and dialog pages as applicable. Identify shared/duplicated patterns, pain points, devices, localization, role differences, and constraints. Do not assume the stack.

### 2. Audit
Classify findings by structure/navigation, information hierarchy, typography/color/spacing, forms/validation, actions, tables/filters, dialogs/notifications, responsive behavior, accessibility, and duplication. Record affected page/component, evidence, user impact, priority, and recommended standard. Distinguish usability defects from subjective preferences.

### 3. Define the system
Specify only what the product needs: primitive and semantic tokens, component variants and states, page patterns, responsive/accessibility rules, and documented exceptions. Reuse established tokens/components; do not create a competing system.

### 4. Implement incrementally
Start with tokens and shared primitives, then shared components, then representative pages. Validate consumers before expanding. Track migration. Preserve business logic, validation, API contracts, permissions, and navigation unless explicitly in scope.

### 5. Verify
Check supported viewports, keyboard operation, focus, labels, validation, loading/empty/error states, permissions, large/long content, localization, zoom/reflow, and primary workflows. Combine automated and manual checks where practical. An automated scan alone does not prove WCAG conformance.

## Deliverables

Select what the task needs: prioritized UI audit, tokens, component standards, page-pattern specification, migration plan, implementation changes, visual/accessibility evidence, and documented exceptions.

## On-demand references

- Read [references/design-system-and-patterns.md](references/design-system-and-patterns.md) for tokens, components, and page patterns.
- Read [references/accessibility-and-responsive.md](references/accessibility-and-responsive.md) for keyboard, accessibility, and responsive verification.
- Use [templates/UI-AUDIT.template.md](templates/UI-AUDIT.template.md) for an audit and [templates/design-tokens.template.json](templates/design-tokens.template.json) as an illustrative starter.

## Boundaries

Do not force every page into an unsuitable template. Do not redesign an entire application or add a framework without explicit scope and justification. Do not claim standards conformance without evidence. Use `solution-planning` for broader architecture decisions and `test-engineering` for test design.
