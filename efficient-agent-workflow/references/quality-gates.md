# Quality Gates

Use the checks that apply to the requested deliverable and its risk. This checklist is a minimum quality framework, not a requirement to run every possible test on every change.

## Universal acceptance checks

Before finishing, confirm:

- The output addresses the user's actual request and all explicit constraints.
- Relevant existing behavior and user-owned changes have been preserved.
- The solution is consistent with the project's conventions and supported environment.
- No unrelated files, generated artifacts, credentials, secrets, or personal data were added accidentally.
- The final diff or deliverable was inspected.
- Any assumptions, incomplete checks, and known limitations are stated accurately.

## Code changes

Select checks based on the change:

- **Small isolated change:** Run the narrowest relevant unit test, targeted validation, or formatter/linter check when available.
- **Feature or multi-file change:** Run relevant tests plus applicable type checking, linting, build, or integration checks.
- **Refactor:** Verify behavior with existing tests and inspect public interfaces, call sites, and data contracts.
- **Bug fix:** Confirm the reported failure is addressed; add or update a regression test when practical.
- **Dependency or configuration change:** Validate versions, configuration syntax, compatibility, and the affected build/runtime path.

Use the repository's documented commands and existing test framework. Do not invent a test command and report it as project-standard. Do not run an entire expensive suite when a focused check provides sufficient confidence, unless project policy or risk requires the full suite.

## Security, data, and high-impact changes

Increase verification for authentication, authorization, secrets, personal data, payments, database migrations, destructive operations, deployment, and externally visible behavior.

- Check access control and trust boundaries, not only the happy path.
- Consider invalid input, missing permissions, failure handling, and unintended data exposure.
- For migrations or destructive changes, inspect reversibility, backup/rollback expectations, and data-loss risk.
- Do not expose secrets in logs, examples, generated files, or final responses.
- Never claim a security audit is comprehensive when only a limited review was performed.
- Obtain required user approval before irreversible or externally consequential actions.

## Documentation and non-code outputs

- Check factual consistency with the source material and the requested audience.
- Verify links, filenames, commands, examples, and formatting where practical.
- Keep examples aligned with the actual implementation; label illustrative examples clearly.
- For generated artifacts, verify the file exists, opens, and contains the expected content when tools allow.

## Failure handling

- Report the exact relevant check and whether it passed, failed, or was not run.
- Include concise failure evidence, not an unfiltered log dump.
- Do not hide failures, downgrade them to warnings without justification, or claim success based on an incomplete run.
- When a failure may predate the current change, compare against available baseline evidence before attributing its cause.

## Final response checklist

Provide only the sections needed, usually:

1. **Result:** What was completed.
2. **Changes:** Important files or behaviors changed.
3. **Verification:** Checks actually run and their outcomes.
4. **Limitations:** Anything not verified, blocked, or intentionally left unchanged.

Keep the report concise, but never omit a material failure or risk merely to save tokens.
