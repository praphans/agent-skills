# Security Audit

A risk-based AI agent skill for assessing application and repository security through authorized, evidence-based review.

## Capabilities

- Establish scope, authorization, exclusions, and test constraints.
- Build threat models and abuse cases.
- Review authentication, authorization, tenant isolation, and sensitive-data handling.
- Assess injection, validation, cryptography, configuration, APIs, and business logic.
- Inspect dependencies, secrets handling, CI/CD, and supply-chain controls.
- Validate findings, prioritize risk, and verify remediation.

## Structure

```text
security-audit/
├── SKILL.md
├── README.md
├── references/
│   └── threat-modeling-and-coverage.md
└── templates/
    └── SECURITY-REPORT.template.md
```

## Usage

```text
Use security-audit to perform a read-only security review of this repository.
First establish scope, then inspect architecture, source, configuration,
and dependencies. Prioritize evidence-backed findings with impact and fixes.
Do not perform active testing or modify systems without explicit authorization.
```

## Safety

Review only authorized targets. Prefer read-only inspection. Obtain explicit approval for active/disruptive tests. Never expose secrets. Distinguish confirmed vulnerabilities from leads and hardening advice. Do not claim certification or comprehensive coverage without evidence.

## Frameworks

- [OWASP Top 10:2025](https://top10.owasp.org/)
- [OWASP ASVS 5.0.0](https://asvs.owasp.org/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST SP 800-218 SSDF](https://csrc.nist.gov/Pubs/sp/800/218/Final)

Check official releases before applying version-specific requirements. This skill is guidance, not certification.
