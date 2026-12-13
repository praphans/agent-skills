# Severity and Reporting

Follow repository-specific review policy when one exists. Otherwise use this qualitative scale as a prioritization aid, not as a formal CVSS score.

| Level | Meaning | Typical response |
|---|---|---|
| Critical | A reachable defect creates severe compromise, broad sensitive-data exposure, irreversible high-impact loss, or major service impact. | Release blocker; urgent response. |
| High | A realistic path causes significant security, data, or core-business failure. | Fix before merge/release unless explicitly risk-accepted. |
| Medium | Important but bounded workflow impact, specific preconditions, or a meaningful workaround. | Fix in cycle or track explicitly. |
| Low | Limited-impact edge case or non-critical defect. | Fix when practical. |
| Informational | Non-blocking observation, not a confirmed defect. | Optional follow-up. |

Assess reachability, prerequisites, affected users/data, likelihood, impact, and compensating controls. Do not inflate severity because a pattern looks suspicious. Use CVSS only when evidence supports a defensible vector.

## Confidence

- **High:** Direct evidence and a clear execution path.
- **Medium:** Strong evidence with one material runtime/configuration assumption.
- **Low:** Plausible concern requiring more evidence; do not present as a confirmed finding.

## Finding format

**[HIGH] <Short, imperative title>**

- **Location:** `path/to/file.ext:line`
- **Scenario:** <Preconditions and triggering action>
- **Impact:** <Concrete consequence>
- **Evidence:** <Specific code behavior and why existing guards fail>
- **Recommendation:** <Focused remediation>

Use a location in the changed lines where possible. For interaction defects, identify all relevant locations. Avoid duplicate findings for the same root cause.

## Review summary

State:
- Scope and base/head examined.
- Findings by severity.
- Tests and checks actually performed.
- Areas not examined or not verifiable.
- Whether findings block merge/release under the stated criteria.

If no issues are found, say: "No actionable findings were identified in the reviewed scope." Then state the scope, checks, and residual risk. Never say "bug-free", "fully secure", or "safe to merge" without sufficient evidence.

See [../templates/REVIEW-REPORT.template.md](../templates/REVIEW-REPORT.template.md) for the report structure.
