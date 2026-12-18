# Getting Started

OpenScan requires **Node.js >= 24** and **pnpm** (`pnpm@10.30.3`). `zod` is the only runtime dependency.

## Install

One command (checks Node >= 24, installs the scoped package globally and runs `doctor`):

```bash
curl -fsSL https://raw.githubusercontent.com/simonmak-ascent/openscan/main/install.sh | sh
```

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

The container bundles the tool set: `docker run --rm ghcr.io/simonmak-ascent/openscan:latest doctor --json` (see the container docs for which plugins are bundled).

## First scan

```bash
node src/cli.ts doctor                                        # which tools are installed?
node src/cli.ts scan --target targets/owasp-lab --plugin lab --format json
node src/cli.ts scan --target . --format sarif
node src/cli.ts scan --target targets/owasp-lab --plugin lab --format pdf --output openscan-report.pdf
node src/cli.ts report --targets targets.txt --format pdf       # one report per target + an index
node src/cli.ts serve                                          # http://127.0.0.1:3001
```

- `--target <dir|url|host:name-or-ip>`: a target directory (with `target.json`), an http(s) URL, or `host:<hostname-or-ip>` for network adapters such as ssh-audit and tlsx.
- `report --targets <file>` reads one target per line (blank lines and `#` comments ignored), scans each, and writes one report per target plus `index.json`/`index.md`; `--keep-going` skips invalid lines instead of stopping.
- `doctor [--json]` reports each tool's availability, version and install hint. It never installs anything.
- `--plugin <id>` limits the scan to one plugin; omit it to run the enabled plugins from `openscan.config.json`.
- `--format json|sarif|pdf` selects the report (default JSON).
- `--sort relevance|severity` orders findings; relevance is the default.
- `--explain` prints a plain-English "What this means / Next step" block per finding.
- `--fail-on <severity>` exits `2` when a finding is at or above the threshold, `0` otherwise.
- `--allow-active` is required before any DAST plugin (nuclei, ZAP baseline/full and other active adapters) runs.
- `--allow-remote` is required before scanning a non-loopback URL or host.
- `--scope-note <text> [--scope-owner <who>]` records the authorisation scope in the run metadata.

## Reading the output

Each run is stored under `.openscan/runs/<runId>/` (gitignored, private permissions) with `run.json`, `findings.json`, `trace.jsonl`, per-plugin logs and raw evidence. `trace <runId>` prints the checkpoints; the web UI shows the same history at `http://127.0.0.1:3001`.

## Safety

OpenScan runs local tools with your privileges. Only use plugins you have reviewed, never scan a target you are not authorised to test, and remember the bundled `targets/owasp-lab/` target is deliberately vulnerable and must never be deployed.

See [Tool Catalogue](Tool-Catalogue) and [Plugin Development](Plugin-Development) next.
