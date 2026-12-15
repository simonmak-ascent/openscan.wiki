# Plugin Development

A plugin is a directory with a validated `plugin.json` manifest. There are two kinds:

- **Command adapter** — runs an external binary with an argv array (never a shell), declares exit
  codes and one built-in output parser.
- **Code plugin** — TypeScript in-process code exporting `run(ctx)`.

Start from the template:

```bash
node src/cli.ts plugins init my-plugin
# edit plugins/my-plugin/plugin.json and index.ts
node src/cli.ts plugins validate plugins/my-plugin
pnpm exec vitest run plugins/my-plugin
```

Read the full contract in
[`docs/plugins.md`](https://github.com/simonmak-ascent/openscan/blob/main/docs/plugins.md) —
manifest fields, parser ids, security model, `links`/`valueAdd` back-links, and worked example.

## Contract essentials

- Manifests are versioned (`schemaVersion: 1`), strict Zod schemas, plugins are inert until enabled.
- Argv arrays only. `{target}`, `{workDir}` and `{evidenceDir}` are substituted single-pass; a
  standalone `{target}` gets `--` inserted automatically.
- A missing binary becomes one `plugin-unavailable` finding quoting `install.hint`; OpenScan never
  installs tools.
- Findings must carry severity, confidence, a CWE when known and remediation where available.
  Secret values never appear in findings — only redacted.
- New parsers are fixture-tested under `src/core/parsers/`.
- DAST plugins must declare the exclusive/active model so `--allow-active` gates them.

## Where things live

| path | purpose |
|---|---|
| `plugins/<id>/plugin.json` | manifest |
| `plugins/<id>/index.ts` | code plugin entry (when not a command adapter) |
| `templates/plugin/` | self-contained starting template |
| `src/core/` | contract, schemas, registry, runner, parsers, reports |
| `docs/plugins.md` | authoritative plugin authoring guide |

Prefer a plugin over core changes: a new tool belongs in `plugins/<id>/`. See
[Contributing and Security](Contributing-and-Security) for DCO sign-off and tests.
