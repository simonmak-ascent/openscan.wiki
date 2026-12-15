# Getting Started

OpenScan requires **Node.js >= 24** and **pnpm** (`pnpm@10.30.3`). `zod` is the only runtime
dependency.

## Install

From a checkout:

```bash
pnpm install
node src/cli.ts doctor
```

From the npm package:

```bash
pnpm add -g @simonmak-ascent/openscan
openscan doctor
```

Or run without installing:

```bash
pnpm dlx @simonmak-ascent/openscan --help
```

## First scan

```bash
node src/cli.ts doctor                                        # which tools are installed?
node src/cli.ts scan --target targets/owasp-lab --plugin lab --format json
node src/cli.ts scan --target . --format sarif
node src/cli.ts scan --target targets/owasp-lab --plugin lab --format pdf --output openscan-report.pdf
node src/cli.ts serve                                         # http://127.0.0.1:3001
```

- `doctor [--json]` reports each tool's availability, version and install hint. It never installs
  anything.
- `--plugin <id>` limits the scan to one plugin; omit it to run the enabled plugins from
  `openscan.config.json`.
- `--format json|sarif|pdf` selects the report (default JSON).
- `--sort relevance|severity` orders findings; relevance is the default.
- `--explain` prints a plain-English "What this means / Next step" block per finding.
- `--fail-on <severity>` exits `2` when a finding is at or above the threshold, `0` otherwise.
- `--allow-active` is required before any DAST plugin (nuclei, zap-baseline) runs.
- `--allow-remote` is required before scanning a non-loopback URL.

## Reading the output

Each run is stored under `.openscan/runs/<runId>/` (gitignored, private permissions) with
`run.json`, `findings.json`, `trace.jsonl`, per-plugin logs and raw evidence. `trace <runId>` prints
the checkpoints; the web UI shows the same history at `http://127.0.0.1:3001`.

## Safety

OpenScan runs local tools with your privileges. Only use plugins you have reviewed, never scan a
target you are not authorised to test, and remember the bundled `targets/owasp-lab/` target is
deliberately vulnerable and must never be deployed.

See [Tool Catalogue](Tool-Catalogue) and [Plugin Development](Plugin-Development) next.
