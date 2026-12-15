<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L15     235B  Installation and recovery -->
<!--   L20     288B  Contents -->
<!--   L30     1.3K  Contract -->
<!--   L50     4.7K  Agent workflow -->
<!--   L163    832B  Reading the JSON -->
<!--   L183    1.3K  Scenarios -->
<!--   L203    4.1K  Compatibility matrix -->
<!--   L267    966B  Actions, limits, and recovery -->
<!--   L285    614B  Field note (last runbook step) -->
<!--   L295    415B  Validated case -->
<!-- ======================= END NAV INDEX ======================= -->

# Installation and recovery

This runbook is the source of truth for installing, updating, moving, or diagnosing `Tia-Portal-CLI` on
Windows 10/11 with TIA Portal V19–V21. Keep one physical checkout and start with JSON diagnostics.

## Contents

- [Contract](#contract)
- [Agent workflow](#agent-workflow)
- [Reading the JSON](#reading-the-json)
- [Scenarios](#scenarios)
- [Compatibility matrix](#compatibility-matrix)
- [Actions, limits, and recovery](#actions-limits-and-recovery)
- [Validated case](#validated-case)

## Contract

- Support Windows 10/11 x64 and TIA Portal V19, V20, or V21 with Openness installed.
- Treat V19/V20 as `monolithic` APIs and V21 as `split`.
- Build an isolated worker for each detected V19–V21 PublicAPI; route by the call's target.
- Keep one physical checkout (the Openness whitelist is stored by executable path and scheduled
  tasks keep absolute paths). Use junctions/aliases for discovery by other hosts; the report
  separates CLI integration from host skill discovery, so a missing host alias does not invalidate
  the CLI.
- Run `-Check` without writing. Its JSON must not contain usernames, hostnames, profile paths,
  serial numbers, secrets, or project names.
- Do not open TIA Portal, choose a project, or change a PLC during installation.
- Run `tia doctor` only after a human opens a test project.

The clone contains no Openness assemblies, `.al2?` libraries, or client data (gitignored; each
machine supplies its own). Builds reference the official PublicAPI directly; only `lib/*.dll`
(Siemens-licensed build references copied by `init` from the local installation, notably PLCSIM
Advanced) stays in gitignored `lib/`. Client `*.al21` library payloads are baked with `bake-lib.ps1`
from a project that already contains the library. No Siemens DLL may enter Git or a release.

## Agent workflow

### 1. Locate or create the single checkout

Search in this order:

```powershell
$repo = $env:TIA_CLI_HOME
if (-not $repo) { $repo = [Environment]::GetEnvironmentVariable('TIA_CLI_HOME','User') }
$tia = Get-Command tia -ErrorAction SilentlyContinue
if (-not $repo -and $tia) { $repo = Split-Path (Split-Path $tia.Source) }
```

If absent, extract the package you received into a stable folder (`INSTALL.md` at its root is the
runbook). For use across hosts:

```powershell
$sharedRoot = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Force $sharedRoot | Out-Null
$repo = Join-Path $sharedRoot 'tia-portal-cli'   # move the extracted folder here
```

Do not duplicate the checkout for Codex and Claude. Each host can point to the same directory
through a junction. Only create one when the host root exists and the alias does not:

```powershell
New-Item -ItemType Junction -Path '<host-root>\tia' -Target '<physical-checkout>'
```

Resolve both paths before creating the junction and confirm its target is exactly the checkout.
Never automatically remove or replace an existing directory.

Discovery paths checked against product documentation on 2026-08-24: **Claude Code** reads
`~/.claude/skills` and `.claude/skills`; **Codex** reads `~/.codex/skills` and `.codex/skills`;
**Cursor** natively reads `~/.agents/skills` and `~/.cursor/skills`, plus the preceding paths for
compatibility. The physical checkout therefore lives in `~/.agents/skills`, the vendor-neutral
path with the widest discovery; other hosts use junctions. That check found no path read by every host.

### 2. Diagnose without changing anything

```powershell
pwsh "$repo\scripts\init.ps1" -Check -Json
```

Exit `0` means all applicable gates passed. Exit `1` still returns valid JSON: read `nextAction`
and the first `gates` object with `applicable=true` and `ok=false`.

To inspect one major version:

```powershell
pwsh "$repo\scripts\init.ps1" -Check -Json -PortalMajor 19
```

### 3. Resolve gates requiring human action

- `os`: use Windows 10/11 x64.
- `openness-group`: an administrator adds the user to `Siemens TIA Openness`; then **log off/on**.
  A new shell does not refresh an authenticated session's token. Give the administrator
  `references/openness-group.md`, which explains this requirement.
- `dotnet`: required only for a source checkout. Install .NET SDK 8 or later.
- `portal`: install the selected major's Openness component.
- `build-libraries`: source builds also require S7-PLCSIM Advanced; simulation code depends on its
  API at build time. A release needs it only for `sim-*` verbs.
- `binary-layout`: historical gate name; it now verifies the exact major, layout, and
  `tia.exe`/`Tia.Core.dll` hashes in the schema 2 manifest. A V19 package is rejected on V20.

Do not install external software or change groups without explicit user authorization.

### 4. Apply the installation

```powershell
pwsh "$repo\scripts\init.ps1"
pwsh "$repo\scripts\init.ps1" -PortalMajor 19  # accepts 19, 20, or 21 when multiple versions coexist
```

The command may request one UAC prompt to register/repair tasks. It detects all compatible
PublicAPIs, computes a fingerprint per major, skips current workers, builds the rest in staging,
promotes each build only after tests, updates the whitelist, and adds the shim to PATH.

`TIA_CLI_HOME` remains a compatibility location for old shells. There is no persistent major
variable or active-selection file. Manifests in `runtime\v<major>` are rebuildable state.

### 5. Verify, sync project `AGENTS.md`, and run a controlled smoke test

```powershell
pwsh "$repo\scripts\init.ps1" -Check -Json
& "$repo\scripts\tia.ps1" --version
& "$repo\scripts\tia.ps1" diag
```

Confirm that `selectedPortal.major`/`layout` match `compiledPortalMajor`, `compiledOpennessLayout`,
and `runtimePortalMajor` from `--version`, with `runtimeCompatible: true`. `tia diag` and `tia
capabilities` run in Ring 0 (no Portal attach) and confirm ready workers, session ID, and PATH.

Inside each user project folder where an AI agent will work with TIA Portal, run once:

```powershell
tia init --project    # fast path: syncs ./AGENTS.md only (or plain `tia init` for full setup + junctions + license + ./AGENTS.md)
```

This creates or refreshes a managed `<!-- BEGIN TIA-PORTAL-CLI AGENTS -->` block in `./AGENTS.md`
without touching existing user rules, so every future session in that project loads the CLI
guidelines automatically. Use `tia init --check` for a single read-only JSON check across machine
gates, skill junctions, license, and `./AGENTS.md`.

Then ask the human to open Portal with a test project and run:

```powershell
& "$repo\scripts\tia.ps1" doctor
```

`No running TIA Portal instance found` before that is expected and does not indicate installation failure.

## Reading the JSON

The current schema is `schemaVersion: 1`:

| Field | Purpose |
|---|---|
| `ok` | all applicable gates passed |
| `mode` | `source` or `release` |
| `os`, `powershell`, `dotnet` | platform and toolchain without local identity |
| `portals[]` | detected majors, Openness presence, and layout |
| `selectedPortal` | selected major/layout and selection source |
| `gates[]` | uniform contract `{id,name,applicable,ok,hint}` |
| `tasks`, `whitelist` | elevated component state |
| `agentIntegrations[]` | boolean discovery per host; no profile paths |
| `live` | session, Portal count, and library payload presence |
| `nextAction` | first required action or recommended smoke test |

Consume fields by name, never position. Schema 1 allows additional fields; breaking changes
require a `schemaVersion` increment.

## Scenarios

| Situation | Action |
|---|---|
| First source installation | `-Check -Json`, resolve gates, run `init`, verify all workers |
| Release installation | check major/layout/hashes in `binary-layout`; no SDK/build libraries required |
| Update through `git pull` | rerun `init`; fingerprints avoid unnecessary rebuilds |
| Moved checkout | run `init` at the new path to repair env, tasks, and whitelist |
| Two majors installed | `init` prepares both; `tia info --portal <project|PID>` resolves the worker automatically |
| Requested major absent | fail; never silently fall back to another version |
| Shell predates init | call by full path; the shim reads local config |
| Newly added group membership | log off/on; another terminal is insufficient |
| Portal closed | installation may pass; open a test project before `doctor` |
| Multiple Portals open | pass `--portal <project|PID>` to verbs, not `init` |
| Shell in session 0 | use `tia.ps1`; the task routes to the interactive session |
| No PLCSIM Advanced | releases work except `sim-*`; source builds cannot compile |
| No `.al2?` | only `install-lib` is unavailable; bake with `bake-lib.ps1` |
| Codex/Claude cannot discover | create a junction to the same checkout; do not reclone |
| Old release without manifest | treat as unverified; use source or a current release |

## Compatibility matrix

| OS | V19 | V20 | V21 |
|---|---|---|---|
| Windows 10 x64 | validated on a real machine (2026-10-19: worker built with Startdrive V19, live smoke) | validated on a real machine (2026-10-19: worker built with Startdrive V20, live smoke) | validated on a real machine |
| Windows 11 x64 | expected | expected | expected |

`Expected` means covered by detection, contracts, and offline tests, but not yet recorded on a
real installation in this matrix. Mark `validated` only after `init -Check -Json`, build, and
`tia --version` pass on that combination. This table does not establish official Siemens support;
check the installed product/Update's compatibility when the project requires it.

### API surface by version

Assembly layout does not prove API member parity: V19 and V20 are monolithic, but their types,
services, and overloads differ. Before compilation, `scripts/openness-capabilities.ps1` reads
only public metadata from the selected DLLs and generates per-feature `TIA_HAS_*` symbols plus
the major/layout embedded in the binary. It does not load the DLL, open Portal, or touch a
project. C# compilation verifies full signatures.

Runtime accepts only the major and assembly identities used to build it. The shim selects a
worker by Portal PID/name or `.ap*`/`.amc*`/`.zap*` extension. An incompatible temporary
`TIA_ENGINEERING_DIR` override fails before attach. Offline `tia --version` reports
`compiledPortalMajor`, `compiledOpennessLayout`, `runtimePortalMajor`, `runtimeCompatible`,
`runtimeError` when applicable, and `availableFeatures`.

On V19, operations without an equivalent API return `NotSupportedException` and error JSON.
These include communication connections, Safety validation assistant, drive modules/reports,
OPC UA access control, interpreter mapping, project texts and persistent IDs, VCI mapping/sync,
I-device GSD export, process-image assignment, multiuser server groups, PLC compile resources/settings,
DB snapshots, object marking, system Web pages, and library version/type editing through documents.
Supported operations in those same families remain available.

Missing optional properties return `null`, preserving the distinction from zero/false. Partial
MRP, Safety, and syslog reads disclose the limitation in their result. Technology extension
installation uses V19's `Install` overload; query the identifier afterwards with `list-tech-extensions`.
V19 card export does not accept a password.

Acceptance on 2026-09-09: V19 build with no errors/warnings; offline suite including early rejection
of missing features; metadata scanner test; manifest distinguishing V19/V20/V21 and rejecting
changed hashes; `init -Check -Json -PortalMajor 19`; version/runtime and local multiuser session
queries on V19 U5. V20/V21 require the same commands on a machine with their official DLLs:

```powershell
pwsh scripts/init.ps1 -PortalMajor 21
pwsh scripts/init.ps1 -Check -Json -PortalMajor 21
tia --version
```

On V21, `scripts/test-openness.ps1` requires all known optional features; an outdated requirement
or regression fails the rebuild. On V20, features come from the real DLL and may fall between
V19 and V21. Since 2026-10-19 one machine builds all three workers (V19, V20 and V21, each with Startdrive of
its major) and each passed a live create/add-device/compile smoke. This validation excludes downloads, physical
execution, and project writes.

V21 acceptance on 2026-09-09, original machine: all twelve gates passed, offline suite ALL PASS,
V21 worker installed, offline `tia --version`, and `doctor` with `ok: true` on the test project
(331 ms attach). Acceptance exposed three defects preventing any machine from finishing
`rebuild.ps1`, all fixed: dot-sourcing `openness-capabilities.ps1` reset `test-openness.ps1`'s
`param()` by redeclaring `$ReferenceDir` in the caller's scope; `init.ps1`'s whitelist gate compared
the registry `Path` with `bin\Debug` instead of `runtime\v<major>`; and the worker's `codeBase`
pointed to `lib/`, a copy Openness rejects with `Unable to connect ... "Copy Local"`. The worker
now binds to the official installation of its major; `lib/` holds build references only.

## Actions, limits, and recovery

Without `-Check`, the script may write only the PLCSIM reference in `lib/`, workers/staging in
`runtime/`, build output, the Openness registry through the protected task, its own tasks, user
PATH, and `TIA_CLI_HOME`. It removes the old persistent `TIA_ENGINEERING_DIR` variable and legacy
`workspace/tia-install.json` cache.

During bootstrap, never open/edit a TIA project, run a write verb, copy Siemens DLLs into Git/a
release, duplicate the checkout, delete an existing alias, or change unrelated tasks.

Recovery:

- Missing/stale worker: rerun `init`; only necessary majors are rebuilt.
- Task points to an old path: rerun `init`; setup replaces only its own three tasks.
- Stale whitelist after build: `rebuild.ps1` updates it by hash.
- PATH/env still invisible to the shell: use `scripts/tia.ps1`; open a new shell when convenient.
- Invalid JSON: validate `init.ps1` syntax; `-Check -Json` stdout must contain only JSON.

## Field note (last runbook step)

After installation, append an entry **at the top** of `references/FIELD-NOTES.md` and commit only
that file. Use a public alias (`w10-v19-a`), never a machine, user, or project name. Write five
fields in English: **alias**, **environment** (OS/build, Portal major + layout, .NET), **commands run**
(`-Check`, `init`, `rebuild`, `--version`, `doctor`), **blockers**, and **first-verb duration**.

`Blockers: none` is mandatory when nothing blocked the run. Without it, a clean installation is
indistinguishable from an untested one, the same trap as `audit`'s `complete: false`.

## Validated case

First migration recorded on 2026-08-24, without machine identity:

- Windows 10 x64, build 19045;
- PowerShell 7.6.5 and .NET SDK 9.0.317;
- TIA Portal V19 Update 5, Openness `monolithic`;
- S7-PLCSIM Advanced 7.0;
- build with zero errors/warnings, offline suite passed, whitelist/tasks/PATH passed;
- `tia --version` loading `PublicAPI\V19`;
- no project opened or changed during installation.
