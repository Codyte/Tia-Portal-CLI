<div align="center">

<img src="docs/assets/mascot.png" width="170" alt="tia-cli mascot — an industrial control module whose face is a terminal prompt">

# ⚡ Tia-Portal-CLI — AI-assisted PLC engineering for Siemens TIA Portal

**A local, deterministic command line between an AI agent and TIA Portal Openness.**

*Inspect, generate and change PLC, hardware, drive, HMI, Safety, Multiuser and online engineering
objects through 371 unique JSON verbs. Nothing is sent to a cloud service, and project writes are previews
until an explicit `--apply`.*

## Quick start

Needs Windows x64, TIA Portal V19–V21 with Openness, your user in the `Siemens TIA Openness` group, and Python 3. Get the free 14-day trial licence on the [product page](https://startautomation.com.br/tia-portal-cli/) (leave `tia.lic` in Downloads), then in PowerShell:

```powershell
irm https://startautomation.com.br/tia-portal-cli/install.ps1 | iex   # install
tia env     # first result: Portal, products and options on this PC
tia tree    # with a test project open: compact PLC map, read-only
```

<img src="docs/assets/demo.gif" width="820" alt="tia-cli installing a block library on an S7-1500 while TIA Portal updates live">

![Product line](https://img.shields.io/badge/product-v3-blue)
![Source](https://img.shields.io/badge/source-private-lightgrey)
[![License](https://img.shields.io/badge/license-AGPL--3.0%20%2F%20commercial-blue)](LICENSE)
[![.NET Framework 4.8](https://img.shields.io/badge/.NET-Framework%204.8-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
![TIA Portal V19–V21](https://img.shields.io/badge/TIA%20Portal-V19--V21-5A5A5A)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?logo=windows)
![Dry-run first](https://img.shields.io/badge/writes-dry--run%20by%20default-orange)

<!-- langs -->
English · **[Português (Brasil)](README.pt-BR.md)** · **[Deutsch](README.de.md)**
<!-- /langs -->

**This repository is the public product showcase. The current source and binaries are private.**

The public showcase is maintained under Codyte. The commercial evaluation package and licence
identify **START Automação Industrial Ltda.** as the supplier and licensor.

Try it free for 14 days, self-service, on the product page. For source access, a commercial licence,
integration work or a live demo, write to **[contato@codyte.com](mailto:contato@codyte.com)**.

[![DOWNLOAD](https://img.shields.io/badge/START_A_14--DAY_FREE_TRIAL-0A7F3F?style=for-the-badge)](https://startautomation.com.br/tia-portal-cli/)

<sub>Opens the product page with the trial form: corporate email, 6-digit code, licence and download.</sub>

</div>

> **Not an MCP server.** Tia-Portal-CLI is a command line: any AI agent that runs terminal commands (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) drives it and reads JSON back. [CLI vs MCP vs vendor AI, compared](https://startautomation.com.br/tia-portal-cli/ia-e-mcp/) (in Portuguese).


- **Dry-run is the default.** Write verbs return the proposed change and act only with `--apply`.
- **Local and on-premise.** The agent, CLI, TIA Portal and project stay on the engineering machine.
- **Agent-neutral.** Codex, Claude Code, Cursor, Copilot or any process that can run a command and
  read JSON can use it; there is no required editor extension or hosted agent service.
- **Online access is explicit and guarded.** Discovery is read-only. Online writes require
  `--apply`; a physical interface additionally requires `--allow-physical`. `sim-run` is restricted
  to S7-PLCSIM Advanced.
- **The API boundary is respected.** It uses Siemens TIA Portal Openness and the normal Windows
  group, executable whitelist and consent flow—no UI scraping or protection bypass.

**Supported engineering environment:** Windows x64 with a licensed TIA Portal V19, V20 or V21
installation. A version-specific worker is built against the PublicAPI assemblies installed on that
machine, so optional capabilities fail explicitly instead of silently crossing Portal versions.

<sub>Independent project, <strong>not affiliated with, authorised by, or endorsed by Siemens
AG</strong>. TIA Portal, SIMATIC, SINAMICS, STEP 7 and Openness are trademarks of Siemens AG. The
product requires the customer's own licensed Siemens installation; no Siemens binary or customer
project data is distributed here.</sub>

---

## Watch it work

Three moments from one agent session on an empty project. The CLI drives; TIA Portal updates live.

<img src="docs/assets/demo-hardware-ob1.gif" width="820" alt="tia-cli plugging analog output modules and adding two motor-starter calls to OB1 Main in ladder">

<sub>I/O modules are added to the rack and two starters are called from `Main [OB1]` in ladder.
Compile result: 0 errors, 0 warnings.</sub>

<img src="docs/assets/demo-blocks-audit.gif" width="820" alt="tia-cli auditing generated fault and starter blocks in TIA Portal">

<sub>Blocks are generated per pump and the audit checks grade the result.</sub>

<img src="docs/assets/demo-compile.gif" width="820" alt="tia-cli adding a SINAMICS drive to PROFINET while the compiler reports missing configuration">

<sub>A SINAMICS drive joins PROFINET. The compile closes with three errors, and the CLI reports what
is missing instead of hiding an incomplete result.</sub>

---

## What it covers

The current v3 surface contains **371 unique command-line verbs** across **372 generated help
signatures** (`find` has two forms), all with structured JSON output and stable exit codes.
Representative areas:

| Area | Examples |
|---|---|
| Project orientation | `env`, `info`, `tree`, `find`, `xref`, `reachable`, `unused`, `trace` |
| PLC software | blocks, interfaces, DB members, tags, UDTs, sources, LAD calls, compile and diff |
| Hardware and networks | devices, modules, racks, I/O addresses, subnets, PROFINET and CAx/AML |
| SINAMICS and starters | telegrams, drive parameters, generated starter logic and simulation scenarios |
| WinCC Classic | screens, scripts, tags, connections, text lists, templates and screen-object audits |
| WinCC Unified | screens, items, tags, connections, alarms, events, named objects and runtime settings |
| Safety | F-program information, runtime groups, settings, signatures, printouts and validation tests |
| Motion | technology objects, cams, interpreter programs and mappings |
| Libraries | global libraries, master copies, types, packages and repeatable installation workflows |
| Multiuser | Project Server discovery, local sessions, marking, commit and check-in |
| Online and simulation | target discovery, online/offline, compare, download/upload and PLCSIM Advanced |
| Batch and audit | checked step files, transactions, rehearsal/rollback, compile and acceptance audits |

See [the public capability map](docs/CAPABILITIES.md) for the operating model, safety boundaries and
more representative commands, and the
**[verb reference](https://startautomation.com.br/tia-portal-cli/verbos/)** for every verb of every family with
its signature and what it does.

**Validation snapshot (2026-10-19):** 230 verbs have successful live V21 evidence, 100 write verbs
have V21 dry-run evidence, 43 have direct V19 evidence and 41 have direct V20 evidence. Version
counts overlap; 16 verbs still have no recorded live evidence and are not presented as proven.

## An AI agent wrote a PLC program from scratch

For the blind engineering tests, the machine specification and pass/fail ruler were frozen before
each round by someone who did not execute the work. The agent received only that specification and
delivered a PLC program that compiled. The result includes the acceptance evidence and the failures
encountered along the way; the full test pack is available with a product demo.

The useful distinction is simple: the model chooses the engineering operation, while deterministic
C# code performs the Openness call and returns machine-checkable evidence. The model does not click
through Portal dialogs or invent an unverified success.

## How an agent uses it

The installed product exposes one `tia` shim on `PATH`:

```powershell
tia env                              # Portal processes, products and options; no attach
tia tree                             # compact PLC map; read-only
tia standardize-tags                 # preview only
tia standardize-tags --apply         # explicit project write
tia compile --apply                  # compile and return structured messages
```

For multi-step work, the agent maps the project, studies the relevant engineering rules, validates a
batch offline, rehearses it when possible, then applies that same reviewed batch with compile and
audit as acceptance steps. A single Openness session executes the sequence; concurrent Portal calls
are refused.

Large results can be written to a file while stdout receives only a bounded digest. Agent mode also
provides a fixed envelope—`{verb, ok, action, data, warnings, next, ms}`—so automation does not have
to scrape human console text.

## How it works

```mermaid
flowchart LR
    A["🤖 AI agent / engineer<br/>(local shell)"] -->|"tia &lt;verb&gt; --json args"| B["tia worker<br/>(.NET Framework 4.8 x64)"]
    B -->|"TIA Portal Openness"| C["TIA Portal V19–V21<br/>(running instance)"]
    B -->|"SimaticML / AML / CSV / XLSX"| D[("local workspace")]
    C --> E["Engineering project"]
    B -. explicit guarded path .-> F["PLCSIM or online target"]
```

The shim selects the worker compiled for the target Portal major. The worker attaches through
Openness, uses typed APIs or controlled SimaticML/AML round trips, and returns JSON on stdout with a
stable process exit code. Ring-0 diagnostics such as `env`, `licenses` and `sim-diag` do not attach
to Portal; engineering verbs serialize access to the single Openness session.

## Safety boundaries

- Project-changing verbs are dry-run unless `--apply` is present. Lifecycle operations are
  explicitly documented exceptions because opening, saving or closing is their purpose.
- Destructive replacement workflows create a local recovery export first when the API permits it;
  that safety net does not replace a project backup.
- Physical online access is never implicit: a write needs `--apply`, and a physical interface needs
  the additional `--allow-physical` opt-in. `sim-run` refuses a real CPU.
- The product sends no telemetry or project content to a hosted service. Optional Project Server
  access goes only to the server named by the operator; local telemetry, when enabled, stays local.
- Openness limitations are reported as capability errors. The CLI does not work around unavailable
  APIs by automating the GUI.

Please report a suspected vulnerability privately as described in [SECURITY.md](SECURITY.md).

## Trial available

A free, self-service **14-day trial** is available on the product page, for one engineering machine
and a test-project copy. Enter a corporate email, confirm the 6-digit code and the page shows your
licence and the download. The 14 days count from first use. The project stays on your machine; the CLI only confirms
the licence with startautomation.com.br (machine id and serial), never project content.

See [how the trial works](docs/TRIAL.md). The page also takes the purchase of the perpetual licence.

[![DOWNLOAD](https://img.shields.io/badge/START_A_14--DAY_FREE_TRIAL-0A7F3F?style=for-the-badge)](https://startautomation.com.br/tia-portal-cli/)

## Releases

The prebuilt package is attached to each [release](https://github.com/Codyte/Tia-Portal-CLI/releases),
byte for byte the file the product page serves, with its SHA-256 in the release notes. It needs a
`tia.lic` to do anything, and only the product page issues one, so downloading here replaces the
download step and not the licence.

The attached package is **not** AGPL: the `LICENSE.md` inside it governs it, and its section 2.1 says
which of its files are also published here under the AGPL. The source in this repository stays
AGPL-3.0.

## Technical Documentation

Reference manuals and specifications mirrored from the official package:

- [CLI Verb Reference](docs/VERBS.md) — complete command catalog and flags
- [Agent Operating Manual](docs/AGENTS.md) — workflows, safety rules, and JSON contracts for AI agents
- [Skill Overview](docs/SKILL.md) — agent skill trigger, setup, and operating invariants
- [Verb Coverage Matrix](docs/COBERTURA.md) — live Portal V19/V20/V21 verification status per verb
- [Generator Config Schemas](docs/CONFIGS.md) — JSON schemas for `--config` generators
- [Benchmarks](docs/BENCHMARKS.md) — measured wall-clock latency and output volume
- [Installation Runbook](docs/INSTALL.md) — step-by-step commercial package installation
- [EULA](docs/EULA.md) — commercial end-user licence agreement
- [Installation & Recovery Reference](references/installation.md) — prerequisites, PATH setup, and recovery
- [Openness Group Reference](references/openness-group.md) — `Siemens TIA Openness` Windows group setup
- [Awesome PLC Skills](https://github.com/Codyte/awesome-plc-skills) — curated directory of AI agent skills, deterministic CLIs, MCP bridges, and protocol gateways for PLC, HMI, and industrial automation engineering

## Access and licensing

The current product line is **v3**. The exact evaluation or commercial build is identified by
`tia --version`. Its source code is not published in this showcase repository; the distributable
package is attached to the releases above, under its own licence.

Copyright (c) 2026 Codyte.

Current versions are available under **AGPL-3.0** or a separate commercial licence. Using the CLI
internally on your own engineering projects does not by itself distribute the software. A commercial
licence without copyleft obligations is available for organizations that need it.

Releases through **v2.0.0** were published under MIT and remain MIT; that historical grant is
irrevocable. It does not make later private versions or their source part of this repository.

The trial and the licence are on the [product page](https://startautomation.com.br/tia-portal-cli/). For source access, a commercial
licence, integration work or a live demonstration, contact
**[contato@codyte.com](mailto:contato@codyte.com)**.
