# OpenScan Wiki

Welcome to the **OpenScan** wiki — the community documentation for the local, plugin-driven
**OWASP Top 10:2025 security scanner**. OpenScan wraps open-source security tools (SAST, secrets,
dependencies, containers, IaC and DAST) behind one framework, one finding schema, and traceable runs
with JSON, SARIF and PDF reports.

- Repository: <https://github.com/simonmak-ascent/openscan>
- npm package: <https://www.npmjs.com/package/@simonmak-ascent/openscan>
- Documentation site: <https://simonmak-ascent.github.io/openscan/>
- Discussions: <https://github.com/simonmak-ascent/openscan/discussions>

## Wiki pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install OpenScan, run `doctor`, run a first scan, read the reports |
| [Tool Catalogue](Tool-Catalogue) | Every tool adapter and code plugin, its capability, binary and install hint |
| [Plugin Development](Plugin-Development) | The `plugin.json` contract, command adapters, code plugins and tests |
| [FAQ](FAQ) | Common questions about targets, evidence, OWASP mapping and the OWASP Lab target |
| [Contributing and Security](Contributing-and-Security) | DCO sign-off, tests, vulnerability reporting |

## What OpenScan is (and is not)

- **Local-first.** The CLI and web UI bind to loopback only; there is no hosted service to deploy.
- **One finding schema.** Every tool's output is normalised, fingerprinted and mapped to OWASP Top
  10:2025 via CWE or an explicit override — never guessed.
- **Never installs tools.** A missing binary becomes one `plugin-unavailable` finding quoting the
  install hint from the tool catalogue.
- **Not certified against OWASP.** OpenScan maps findings to the OWASP Top 10:2025 list; it does
  not claim any certification.

Repository documentation lives in [`docs/`](https://github.com/simonmak-ascent/openscan/tree/main/docs):
architecture, plugin authoring, tool catalogue, design documents and the release checklist.
