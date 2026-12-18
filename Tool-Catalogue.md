# Tool Catalogue

OpenScan ships **62 tool adapters plus the demo `lab` code plugin (63 plugins)**. The authoritative, always-current table is [`docs/tools.md`](https://github.com/simonmak-ascent/openscan/blob/main/docs/tools.md); this page explains how to read it instead of duplicating it.

Run `openscan doctor [--json]` (or `node src/cli.ts doctor`) to check which tools are installed on your machine, their versions and the install hint for any missing one. OpenScan never installs tools: a missing binary becomes one `plugin-unavailable` finding quoting the install hint.

## Reading docs/tools.md

| column | meaning |
|---|---|
| tool | the adapter id |
| capability | sast, secrets, dependencies, container, iac, dast, binary, mobile or lab |
| binary | what must be on `PATH` |
| install hint | printed, never executed |
| parser | the named output parser |
| default enabled | whether `openscan.config.json` enables it |

DAST adapters (nuclei, ZAP baseline/full and others) send traffic and need `--allow-active`; a non-loopback URL also needs `--allow-remote`. Credential attacks, exploitation consoles, wireless/hardware tools and social-engineering servers are deliberately not adapters: see the "Pentest non-goals" section of docs/tools.md for the reason for each.

Enable or disable any plugin in `openscan.config.json` and validate it with `openscan config validate`.
