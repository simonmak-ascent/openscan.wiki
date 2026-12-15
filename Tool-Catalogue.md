# Tool Catalogue

OpenScan ships **14 command adapters** plus the `lab` code plugin. Run
`node src/cli.ts doctor [--json]` to check which tools are installed on your machine, their
versions and the install hint for any missing one. The authoritative table is
[`docs/tools.md`](https://github.com/simonmak-ascent/openscan/blob/main/docs/tools.md).

| tool | capability | binary | install hint | default enabled |
|---|---|---|---|---|
| semgrep | sast | `semgrep` | `pipx install semgrep` | yes |
| gitleaks | secrets | `gitleaks` | `brew install gitleaks` (or release binary) | yes |
| trivy | dependencies, container, iac | `trivy` | `brew install trivy` | yes |
| osv-scanner | dependencies | `osv-scanner` | `go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest` | yes |
| pnpm-audit | dependencies | `pnpm` | pnpm is already required | yes |
| nuclei | dast | `nuclei` | `go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` | yes (`--allow-active`) |
| bandit | sast | `bandit` | `pipx install bandit` | yes |
| njsscan | sast | `njsscan` | `pipx install njsscan` | yes |
| gosec | sast | `gosec` | `go install github.com/securego/gosec/v2/cmd/gosec@latest` | no |
| trufflehog | secrets | `trufflehog` | `go install github.com/trufflesecurity/trufflehog/v3@latest` | no |
| grype | dependencies, container | `grype` | `brew install grype` | no |
| checkov | iac | `checkov` | `pipx install checkov` | no |
| hadolint | iac | `hadolint` | `brew install hadolint` | no |
| zap-baseline | dast | `zap-baseline.py` | Install ZAP's `zap-baseline.py`; needs Docker and `pip install zaproxy` | no (`--allow-active`) |
| lab | lab (demo code plugin) | `node`, `pnpm` | `pnpm install` in `targets/owasp-lab` | via `--plugin lab` |

## Why some tools are opt-in

- **gosec** exits non-zero on non-Go targets, so enabling it by default would fail ordinary scans.
- **hadolint** needs a root `Dockerfile`.
- **trufflehog** is heavy and AGPL-licensed.
- **grype**, **checkov** and **zap-baseline** need network or Docker assets.
- **nuclei** and **zap-baseline** are DAST tools: they send traffic and need `--allow-active`.

Enable or disable any plugin in `openscan.config.json`; validate it with
`node src/cli.ts config validate`.
