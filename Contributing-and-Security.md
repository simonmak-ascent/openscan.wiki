# Contributing and Security

## Contributing

Read [`CONTRIBUTING.md`](https://github.com/simonmak-ascent/openscan/blob/main/CONTRIBUTING.md) and the
[Code of Conduct](https://github.com/simonmak-ascent/openscan/blob/main/CODE_OF_CONDUCT.md).

- **DCO sign-off.** Every commit needs a `Signed-off-by:` line (`git commit -s`). There is no CLA.
- **Plugin over core.** New tools go under `plugins/<id>/`; core holds the contract, runner,
  schemas and reports.
- **Test first.** Run `pnpm test`, `pnpm typecheck` and `pnpm --filter owasp-lab test`.
- **Strict boundaries.** Zod `safeParse` at every input, never `any`, never a shell.
- **No new npm dependency** without discussing it first.
- **Never commit generated output** — `.openscan/`, `evidence/` and `node_modules/` are gitignored.

Questions, ideas and show-and-tell belong in
[GitHub Discussions](https://github.com/simonmak-ascent/openscan/discussions); bugs and feature
requests use the issue templates.

## Security

- Report vulnerabilities privately through
  [GitHub Security Advisories](https://github.com/simonmak-ascent/openscan/security/advisories/new) —
  never a public issue. See
  [`SECURITY.md`](https://github.com/simonmak-ascent/openscan/blob/main/SECURITY.md).
- Scope: OpenScan runs locally; the loopback UI is read-only. Plugins are trusted local code by
  design. The deliberately vulnerable `targets/owasp-lab/` app is out of scope — never deploy it.
- Secrets in scanned targets are redacted in findings but remain in `.openscan/` raw evidence.
