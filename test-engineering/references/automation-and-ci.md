# Test Automation and CI

## Reuse the project toolchain

Inspect package scripts, build files, CI workflows, configuration, and documented commands. Prefer established runners and dependencies. Add tooling only when a concrete gap justifies maintenance cost.

## Test stages

A practical pipeline can separate fast checks (format, lint, static analysis, focused unit tests), change-level checks (affected integration/contract tests), mainline checks (broader suite/build), and scheduled/pre-release checks (slower E2E, performance, accessibility, and deeper security tests).

Adapt stages to risk and cost; do not prescribe identical pipelines for every repository.

## Reliability

- Isolate databases, queues, files, ports, and external services.
- Reset fixtures and clean temporary resources.
- Control runtime/dependency versions and test configuration.
- Capture actionable logs without leaking secrets.
- Use retries only for known infrastructure flakiness; do not mask product defects.
- Track flaky tests and fix root causes.

## Test selection and parallelism

Use change-aware selection only when dependency mapping is trustworthy. Run broader suites when changes cross shared modules, schemas, configuration, or public contracts. Parallelize only jobs with isolated state/resources. Avoid concurrent work against one mutable environment.

## Reporting

Record commit/environment, commands and suites, passed/failed/skipped/blocked results, flaky tests, artifacts, and excluded areas. A green pipeline is evidence only for checks that actually ran.
