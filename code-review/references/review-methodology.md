# Review Methodology and Severity

## Change boundary

Identify base/head revisions, changed paths, diff hunks, generated/vendor files, and pre-existing user modifications. Review the requested scope and expand only to relevant call sites, contracts, and tests.

## Behavior map

For each material change, inspect entry points/callers, inputs/trust boundaries, validation, state changes, permissions/ownership, transactions, external calls, error/retry paths, and public interfaces. Trace actual code; do not infer a guard from a function name.

## Defect categories

Consider incorrect conditions/calculations/defaults; null, empty, invalid, and boundary input; partial state updates; missing authorization; cross-tenant access; inconsistent transactions; retries/races; swallowed exceptions; API/schema/dependency incompatibility; resource exhaustion; and ineffective/missing tests.

## Evidence standard

A useful finding establishes: (1) changed behavior or newly exposed path, (2) preconditions and reachable input/state, (3) incorrect/missing control, (4) observable consequence, and (5) why existing guards do not prevent it. If a material link is uncertain, lower confidence, seek context, or omit the claim.

Ask whether the issue existed on the base revision, whether the patch created/exposed/worsened it, whether the path is reachable, and whether framework/runtime guarantees prevent it. Pre-existing issues belong in a separate section only when broader review was requested.

## Severity

Follow repository conventions when defined. Otherwise use this practical qualitative scale; it is not a formal CVSS score.

| Level | Meaning | Typical response |
|---|---|---|
| Critical | Reachable defect with severe compromise, broad sensitive-data exposure, irreversible high-impact data loss, or major service impact. | Release blocker; urgent response. |
| High | Realistic path to significant security, data, or core-business failure. | Fix before merge/release unless risk accepted explicitly. |
| Medium | Important but bounded workflow impact, specific preconditions, or meaningful workaround. | Fix in cycle or track. |
| Low | Limited-impact edge case or non-critical issue. | Fix when practical. |
| Informational | Non-blocking observation, not a confirmed defect. | Optional follow-up. |

Assess reachability, prerequisites, affected users/data, likelihood, impact, and compensating controls. Do not inflate severity because a pattern looks suspicious.

## Confidence and finding format

- **High:** Direct evidence and a clear execution path.
- **Medium:** Strong evidence with one material runtime/configuration assumption.
- **Low:** Plausible concern requiring material evidence; do not present as confirmed.

**[HIGH] <Short title>**
- **Location:** `path/to/file.ext:line`
- **Scenario:** <Preconditions and trigger>
- **Impact:** <Concrete consequence>
- **Evidence:** <Specific behavior and why guards fail>
- **Recommendation:** <Focused remediation>

Use changed lines where possible. For interaction defects, cite all relevant locations. Run focused tests when useful and state exactly what ran. Never modify source to make review checks pass unless authorized.

If no issues are found, say "No actionable findings were identified in the reviewed scope", then state scope/checks/limitations. Do not say "bug-free", "fully secure", or "safe to merge" without evidence.
