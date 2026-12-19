# github-actions-security

**English** | [Русский](README.md)

Example GitHub Actions workflow for basic security checks in a repository.

## Checks

- `gitleaks` - secrets scanning
- `semgrep` - static analysis
- `trivy fs` - dependency/filesystem vulnerability scan

## Workflow

See [.github/workflows/security.yml](.github/workflows/security.yml).

## Why

I wanted a simple baseline pipeline that can catch obvious issues before merge.
