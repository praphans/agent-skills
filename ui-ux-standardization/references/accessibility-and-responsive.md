# Accessibility and Responsive Verification

Use W3C WCAG 2.2 as the reference for web accessibility and identify the applicable target. Evaluate relevant success criteria; this guide is not a substitute for the normative standard.

## Semantics
Use native elements and correct roles; provide programmatic names for controls and meaningful images; associate labels, help, and validation with fields; preserve landmarks and heading hierarchy; announce dynamic status/errors where appropriate.

## Keyboard and focus
Make functionality keyboard operable. Keep focus order logical and visible, and not obscured. Support expected keys for menus, tabs, dialogs, and custom controls. Manage focus on dialog open/close, navigation, and validation errors. Avoid accidental keyboard traps.

## Visual accessibility
Check text/non-text contrast, color-independent cues, zoom/reflow, text resizing, reduced motion, readability, and target sizes against applicable criteria. Do not assert ratios without measurement.

## Responsive behavior
Test navigation, form grouping, tables, dialogs, actions, long content, localization, validation, touch, and orientation as relevant. Do not merely shrink desktop layouts; decide what reflows, remains primary, or can be progressively disclosed.

## Verification
Combine automated scans with manual keyboard walkthroughs, screen-reader spot checks where feasible, contrast checks, viewport checks, and review of forms/custom widgets. Automated tools detect only subsets of issues. Report methods and exclusions honestly.

## References
- [WCAG 2.2 Recommendation](https://www.w3.org/TR/WCAG22/)
- [W3C WAI WCAG overview](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
