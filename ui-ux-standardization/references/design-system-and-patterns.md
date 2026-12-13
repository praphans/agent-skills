# Design System and Page Patterns

## Foundations

Start from users, product tasks, domain terminology, information density, accessibility needs, supported devices, brand assets, and existing components.

Use three token layers:
1. **Primitive:** raw palette, spacing, type scale, radii, elevations, breakpoints.
2. **Semantic:** purpose-based values such as surface, text, border, primary action, danger, focus, and muted content.
3. **Component:** component-specific values only when semantic tokens are insufficient.

Prefer semantic names in product components. Avoid scattered raw colors, arbitrary spacing, and duplicate sources of truth. Measure contrast; token labels alone do not prove accessibility.

For each shared component, document purpose, API/props, variants, default/hover/focus/active/disabled/loading/error/selected states, keyboard behavior, responsive behavior, content limits, and examples. Avoid variant explosion; prefer composition.

## Page patterns

### List/search
Define title/context, primary action, search and filters, sorting, pagination, selection/bulk action rules, row actions, loading, empty, no-results, error, and permission states. Choose columns based on user decisions. Preserve narrow-screen usability.

### Create/edit
Group fields by user mental model, not merely database tables. Standardize labels, required/optional cues, help text, control sizing, validation placement, submission state, save/cancel, unsaved-change handling, and server errors.

### Detail
Provide record identity/status, context, permission-aware actions, meaningful information groups, relationships/history/attachments where relevant, and loading/empty/error/restricted states. Tabs should represent meaningful content groups.

### Tables
Specify column labels, widths, truncation, formatting, sort/filter semantics, pagination, row selection, bulk safeguards, empty/loading/error states, responsive behavior, and accessible semantics. Do not force identical columns or actions across unrelated domains.

### Buttons and dialogs
Define primary, secondary, quiet, and destructive action tiers. Keep labels, sizes, placement, icons, disabled/loading states consistent. Destructive confirmations must match impact. Dialogs need clear purpose, accessible names, focus management, keyboard behavior, and dismissal rules.

### Exceptions and migration
Document justified exceptions with reason, scope, owner, and revisit condition. Migrate tokens/primitives first, shared components second, representative pages third. Validate one example per pattern before broad rollout.
