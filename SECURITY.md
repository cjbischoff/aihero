# Security Policy

## Reporting a vulnerability

Do not open a public issue for a security problem. Use GitHub private vulnerability reporting:
**Security** tab, then **Report a vulnerability**.

## Scope

This repository holds course notebooks and learning code. No release is supported.
Fixes go to `main` only.

## Automated scanning

| Tool | What it checks |
|------|----------------|
| CodeQL (default setup) | Python and GitHub Actions source code |
| Secret scanning and push protection | Leaked credentials in commits and pushes |
| Dependabot alerts, security updates, version updates | Vulnerable and outdated dependencies and actions |
| Dependency review | New vulnerable dependencies in pull requests |
| OSV-Scanner | Lockfile vulnerabilities |
| Semgrep | Source code patterns, secrets, OWASP Top 10 |
| Trivy | Vulnerabilities, secrets, misconfiguration |
| zizmor | GitHub Actions workflow security |
| OpenSSF Scorecard | Repository security practices |

Findings appear in the **Security** tab under **Code scanning**.
