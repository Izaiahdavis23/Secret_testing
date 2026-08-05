# Automated Secret Scanning Pipeline (DevSecOps)

A CI/CD security pipeline that automatically detects hardcoded secrets — API keys,
tokens, and credentials — before they can be merged into the main branch. Built with
GitHub Actions and Gitleaks to enforce secure software development practices and
prevent accidental exposure of sensitive information in version control.

## Overview

Hardcoded secrets are one of the most common and costly security mistakes in software
development. This project integrates automated secret scanning directly into the
development workflow, so that every code change is checked before it reaches the
main branch. If a secret is detected, the pipeline fails and blocks the merge.

## Key Features

- **Automated scanning on every push and pull request** to the `main` branch
- **Pipeline fails on detection** — secrets block the build rather than slipping through
- **Manual scans on demand** via `workflow_dispatch`
- **GitHub Push Protection** enabled as a second layer of defense
- **Validated with simulated secrets** to confirm detection works end to end

## Tools & Technologies

| Category | Tools |
|----------|-------|
| CI/CD | GitHub Actions |
| Secret Detection | Gitleaks |
| Configuration | YAML |
| Version Control | Git, GitHub |
| Additional Protection | GitHub Push Protection |
| Environment | Visual Studio Code, macOS Terminal |

## How It Works

1. A GitHub Actions workflow (`.github/workflows/`) triggers on every push and pull
   request to `main`, and can also be run manually.
2. The workflow runs **Gitleaks** against the repository to scan for hardcoded secrets.
3. If Gitleaks finds a secret, the pipeline **fails**, preventing the change from being
   merged.
4. **GitHub Push Protection** provides an additional safeguard, blocking secrets at the
   push stage before they ever reach the repository.

## Testing & Validation

To validate the pipeline, I created **intentionally fake secrets** (dummy API keys and
credentials) and confirmed that:

- Gitleaks correctly detected them during the workflow run
- The pipeline failed as expected when secrets were present
- GitHub Push Protection blocked the exposed secrets before they reached the remote
- The pipeline passed cleanly once the test secrets were removed

The full commit history was scanned with `gitleaks detect --log-opts="--all"` to confirm
no real secrets exist anywhere in the repository or its branches.

## Skills Demonstrated

- CI/CD pipeline development
- DevSecOps and secure SDLC practices
- Secret detection and prevention
- GitHub Actions automation
- YAML configuration
- Git branching and pull request workflows
- Security automation and secure code review

## Why This Matters

Integrating security into the development pipeline — rather than bolting it on afterward —
is a core DevSecOps principle. Catching secrets automatically, before code is merged,
reduces the risk of credential leaks that can lead to breaches.
