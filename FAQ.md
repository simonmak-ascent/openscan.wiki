# FAQ

## Is OpenScan a hosted scanner or SaaS?

No. OpenScan is a local CLI and loopback web UI. There is no service to deploy; the web UI binds
`127.0.0.1:3001`, is read-only, and requires the `x-openscan-request: 1` header on API calls.

## What does it mean that OpenScan maps to OWASP Top 10:2025?

The finding schema maps each finding to an OWASP Top 10:2025 category via its CWE or an explicit
override in the plugin manifest. Findings with no CWE and no override are counted as **unmapped** —
OpenScan never guesses. It is not certified against OWASP and does not claim to be.

## Why does a plugin report `plugin-unavailable`?

The tool's binary is not installed. OpenScan never installs tools; the finding quotes the install
hint from the catalogue. Run `node src/cli.ts doctor` to see availability, version and hints, then
install the tool yourself. See [Tool Catalogue](Tool-Catalogue).

## Why did nuclei or zap-baseline not run?

DAST plugins send traffic and require `--allow-active`. Scanning a non-loopback URL also needs
`--allow-remote`. Only scan targets you are authorised to test.

## Where is evidence stored, and can it contain secrets?

Runs go to `.openscan/runs/<runId>/` (gitignored, 0700/0600). Findings redact secret values, but
raw tool output in `.openscan/` evidence can contain a secret — never commit or share `.openscan/`.

## What is `targets/owasp-lab/`?

A deliberately vulnerable demo target with 12 challenges across OWASP Top 10:2025 and LLM01. Its
weaknesses are intentional; it must never be deployed or exposed, and its 21 tests are its contract.
Use it to exercise the `lab` plugin.

## What are the exit codes?

`0` success, `2` when `--fail-on <severity>` is met, `1` usage or run error. `trace <runId>` exits
`1` on an unknown run.

## How do I add a new tool?

Write a plugin under `plugins/<id>/`; see [Plugin Development](Plugin-Development) and
[`docs/plugins.md`](https://github.com/simonmak-ascent/openscan/blob/main/docs/plugins.md).
