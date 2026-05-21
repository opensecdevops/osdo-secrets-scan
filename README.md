# osdo-secrets-scan

> Part of the [OSDO Framework](https://github.com/opensecdevops/osdo) — Open SecDevOps

Scan for secrets and credentials in code using Gitleaks, TruffleHog, and detect-secrets

## Quick Start

```yaml
- uses: opensecdevops/osdo-secrets-scan@v2
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `path` | Path to scan for secrets | No | `.` |
| `scanners` | Scanners to use (gitleaks, trufflehog, detect-secrets, all) | No | `gitleaks` |
| `scan-mode` | Scan mode (all-history, staged, pre-commit, directory) | No | `directory` |
| `baseline-file` | Path to baseline file for known secrets (detect-secrets) | No | `""` |
| `fail-on-finding` | Fail the action if secrets are found | No | `true` |
| `gitleaks-config` | Path to custom Gitleaks config file | No | `""` |
| `results-dir` | Directory to store results | No | `.osdo/results` |

## Outputs

| Output | Description |
|--------|-------------|
| `findings` | Total secrets found |
| `secret-types` | Types of secrets found |
| `sarif-file` | Path to SARIF output file |

## Example

```yaml
name: Security Scan
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: opensecdevops/osdo-secrets-scan@v2
        with:
          path: "."
          scanners: "gitleaks,trufflehog"
          scan-mode: "directory"
          baseline-file: ".secrets.baseline"
          fail-on-finding: "true"
          gitleaks-config: ".gitleaks.toml"
```

## Part of OSDO

This action is part of the [OSDO Framework](https://github.com/opensecdevops/osdo). Use it standalone or combine with other OSDO actions:

- [osdo-sast](https://github.com/opensecdevops/osdo-sast) — Static Analysis
- [osdo-sca](https://github.com/opensecdevops/osdo-sca) — Dependency Scanning
- [osdo-secrets-scan](https://github.com/opensecdevops/osdo-secrets-scan) — Secret Detection
- [osdo-container-scan](https://github.com/opensecdevops/osdo-container-scan) — Container Security
- [osdo-iac-scan](https://github.com/opensecdevops/osdo-iac-scan) — IaC Scanning
- [osdo-sbom](https://github.com/opensecdevops/osdo-sbom) — SBOM Generation
- [osdo-sign](https://github.com/opensecdevops/osdo-sign) — Artifact Signing

## License

Apache-2.0
