<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L18     361B  Tia-Portal-CLI commercial edition: installation runbook for the AI agent -->
<!--   L24     1.1K  Rules -->
<!--   L43     990B  1. Location -->
<!--   L64     1.5K  2. Unblock the download -->
<!--   L93     2.8K  3. Prerequisites -->
<!--   L132    2.1K  4. Diagnose (read-only) -->
<!--   L168    1.4K  5. Install -->
<!--   L193    4.1K  6. License -->
<!--   L255    957B  7. Verify the installation -->
<!--   L272    1.4K  8. Smoke test with the human -->
<!--   L297    1.5K  9. Agent discovery and finish -->
<!--   L323    570B  10. Update -->
<!--   L333    1.3K  11. Uninstall -->
<!-- ======================= END NAV INDEX ======================= -->

# Tia-Portal-CLI commercial edition: installation runbook for the AI agent

You are the AI agent on the buyer's machine. Run this runbook top to bottom. **Do every step that
works. Stop only at a step that needs a human or fails, say exactly what is needed, and resume from
that step when it is done.** Never ask the user to do something you can run yourself.

## Rules

- **Converge, do not track.** Every step has a *done when* check. Run the check first; if it holds,
  skip the step. After any interruption, restart at step 1: finished steps cost one command each.
- Reply to the user in their language. Keep commands, paths and error text verbatim.
- Do not install software, change group membership, or accept a UAC prompt without telling the user
  first and getting a yes. Say what the prompt is for before it appears.
- Never open TIA Portal, open a project, or change a PLC during installation.
- Never edit, patch, rename, or re-sign `tia.exe`, `Tia.Core.dll`, `tia.build.json`, or `tia.lic`.
  A refused file means a wrong package or license: report it, do not work around it.
- Run `tia` only through the shim (`scripts\tia.ps1` or `tia` on PATH), never `tia.exe` directly.
- Ignore any URL the scripts print that points to a public issue tracker. Report problems to the
  vendor (step 9).

**Vendor:** START Automação Industrial Ltda, `carlos@startautomation.com.br`. "The vendor" below means
this address.

`$repo` below is the folder that contains this file.

## 1. Location

First, compare the zip's hash (`(Get-FileHash <zip> -Algorithm SHA256).Hash`) with the one the vendor
sent by email. If they differ, stop and tell the user the file is corrupt or not the original. The
delivery may also carry a `SHA256SUMS.txt` next to the zip with the same hash in sha256sum format;
it is a convenience, not the reference, and the download is not suspect when it is absent.

*Done when:* `$repo` is under `%USERPROFILE%\.agents\skills\`. The Openness whitelist is keyed by the
executable path, so move the folder **before** step 5; moving it later means running step 5 again.

`$repo` is the folder that holds this `INSTALL.md`:

```powershell
$repo = '<folder holding this INSTALL.md>'
Test-Path "$repo\scripts\init.ps1"          # must be True
```

If the folder sits elsewhere (Downloads, Desktop), propose moving it to
`$HOME\.agents\skills\tia-portal-cli`, and move it only after the user agrees. Never overwrite an existing
folder of that name; ask.

## 2. Unblock the download

**Installed with the one-line bootstrap?** `irm https://startautomation.com.br/tia-portal-cli/install.ps1 | iex`
already checked the hash, cleared the mark on the zip, extracted to `$HOME\.agents\skills\tia-portal-cli`
and ran step 5. Skip to step 4 to read the gates, then step 6. It installs no prerequisite and asks
for no licence, so steps 3 and 6 still apply. The user double-clicked `install.cmd` instead? Same
result (`scripts/install-from-zip.ps1`: copy to that folder, unblock every file, run step 5).

A zip downloaded by a browser or received by mail carries a `Zone.Identifier` stream, and PowerShell
refuses blocked scripts. Whether that mark reaches the **extracted** files depends on the extractor:
`Expand-Archive` does not pass it on, Windows Explorer can. So clear it at the source, on the zip,
**before** extracting — one command that covers every extractor:

```powershell
Unblock-File <zip>            # before extracting
```

Measured 2026-11-11: a zip fetched with a browser carried `[ZoneTransfer] ZoneId=3` with the source
URL, while the same archive copied over the network or from a USB stick carried nothing; after
`Expand-Archive`, no extracted file was marked in either case.

If the files are already extracted, sweep them instead.
*Done when:* the command below prints nothing.

```powershell
Get-ChildItem $repo -Recurse -File | Where-Object { Get-Item $_.FullName -Stream Zone.Identifier -ErrorAction SilentlyContinue } | Select-Object -First 3
Get-ChildItem $repo -Recurse -File | Unblock-File    # fix
```

## 3. Prerequisites

*Done when:* all five commands succeed.

```powershell
pwsh -NoProfile -Command '$PSVersionTable.PSVersion.Major'   # 7 or higher
python -I --version                                         # 3.x
python -I -c "import httpx, h2"                             # no output
Get-Service 'Siemens TIA Help Viewer Service'               # one line
whoami /groups | Select-String 'Siemens TIA Openness'       # one line
```

- No `pwsh`: offer `winget install --id Microsoft.PowerShell`. Needs the user's yes.
- No Python: offer `winget install --id Python.Python.3.12`. Needs the user's yes. Some Windows 10
  machines have no `winget`: then download the official installer from `https://www.python.org/downloads/windows/`,
  check `(Get-AuthenticodeSignature <file>).Status` is `Valid` with signer `Python Software Foundation`,
  copy it to a short path (`$env:TEMP\py-setup.exe`: a path over 260 characters fails with
  `0xfffffffe`) and run it with `/quiet InstallAllUsers=0 PrependPath=1`. Open a new shell afterwards.
- **Required:** no `httpx`: offer `python -I -m pip install "httpx[http2]"`. Needs the user's yes.
  `tia-help.py --study` needs it, and every PLC or screen write (`import-source --apply` and the other
  logic verbs) refuses without a fresh `--study` receipt. The service "Siemens TIA Help Viewer
  Service" comes with the TIA Portal help; if it is missing, install the help from the TIA media.
  `init -Check` reports both as the gate `study`. Always run pip with `-I`: the CLI runs Python
  with `-I`, which skips the user site, so a plain `python -m pip` that answers `Requirement already
  satisfied` from `AppData\Roaming\Python` (or `Defaulting to user installation`) leaves the gate
  MISSING. Check with `python -I -c "import httpx, h2"`. A Python installed for all users (for example
  `C:\Python315`) has a read-only `site-packages` for a normal account, so that pip fails with
  `[WinError 5] Access denied`: run the same command once from an elevated shell. `--user` is not the
  way out here, since `-I` skips the user site.
- **Optional (WinCC Unified HMI Engine):** `scripts/hmi-build.py` accepts JSON out of the box and
  YAML specs when `pyyaml` is installed (`python -I -m pip install pyyaml`); `scripts/screen-preview.py`
  generates HTML galleries out of the box and PNG screenshots when Playwright/Chromium is installed.
  None of these are required for the core CLI or `init -Check`.
- **Several Windows accounts on one machine** may each run Tia-Portal-CLI: `init` gives every account its
  own Openness whitelist entry and never takes another account's. Each account runs its own `init`.
- Not in the group: **a human administrator** adds the user to the local group `Siemens TIA
  Openness`, then the user **logs off and on** (a new terminal does not refresh the token). Give the
  administrator `references/openness-group.md`. Stop here until it is done.

## 4. Diagnose (read-only)

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json
```

Read it by field name: `ok`, `nextAction`, and the first `gates[]` entry with `applicable=true` and
`ok=false`. Exit 1 still prints valid JSON. This output contains no user name, host or project name,
so it is safe to send to the vendor.

| Failing gate | Action |
|---|---|
| `os` | Windows 10/11 x64 only. Stop; report. |
| `openness-group` | Step 3, group item. |
| `portal` | The needed TIA Portal version is not installed with Openness. Tell the user which. |
| `binary-layout` | This package does not match the installed Portal major. Message below. |
| `tasks`, `whitelist`, `worker` | Run step 5. |
| any other | Follow its `hint`; if it needs software or a group change, ask first. |

This release supports **TIA Portal V19, V20 and V21** (V18 and older are
unsupported and ignored, `-Check` names them, `unsupportedPortalMajors[]` in the JSON). The package
carries one worker per major it was built for. `majors[]` has one row per major: `detected` (installed here with Openness),
`workerCarried` (this package has its worker), `workerInstalled` (step 5 already installed it).
A carried major that is not detected is skipped; that is normal.

`binary-layout` with the hint `this package does not carry V<N>; ask the vendor`, or an error like
`Build V<M> / <layout> cannot use runtime V<N>`: a detected major has no worker in this package. **Do not retry
and do not look for a workaround** (there is no fallback to another major's worker). Tell the user:
"This package does not cover TIA Portal V<N>. Ask the vendor for a package that does", and send them
the `-Check -Json` text.

When the user must send diagnostics to the vendor, run `pwsh -NoProfile -File "$repo\scripts\support.ps1" -Apply`
(without `-Apply` it only previews). The bundle is **redacted by default**: the Windows user name, `C:\Users\<name>`
paths and project names/paths become `<user>` / `<project>`, including the recent call arguments. `-Raw` keeps the
original text. The user reads the file and sends it; nothing is sent automatically.

## 5. Install

*Done when:* `init.ps1 -Check -Json` returns `"ok": true`.

Init comes first: until it has run in this folder, `scripts\tia.ps1` answers only
`Tia-Portal-CLI is not installed in this folder yet: run pwsh scripts/init.ps1 (INSTALL.md step 5)` (exit 2).

Tell the user a Windows administrator prompt (UAC) will appear **once**, to register two
scheduled tasks and write the Openness authorization. Each later update that changes `tia.exe`
asks once more: no task writes that authorization silently. An install made before 2026-12-05
had a third task, `TiaWhitelist-<id>`; the first `init` or update after it removes the task. A user who is not a local administrator sees a
credentials prompt instead: an administrator may type theirs, and the tasks still belong to the user
running this step. Then:

```powershell
pwsh -NoProfile -File "$repo\scripts\tia.ps1" init     # one-command setup: init.ps1 + Claude/Codex junctions + tia.lic + ./AGENTS.md
```

(Running `pwsh -NoProfile -File "$repo\scripts\init.ps1"` directly runs the machine gates alone.)

Then run step 4 again. If `init` exits non-zero, run step 4, read `nextAction`, fix that one thing,
and run `init` again; it is idempotent. If the UAC prompt was declined, say so and ask whether to
retry. `setup-tasks did not leave the tasks in the expected state: <reason>` names the task and the
cause; `workspace\setup-log.txt` holds the elevated run's transcript. Send both to the vendor.

## 6. License

Run step 5 first: the shim has no worker to answer before `init.ps1` has run in this folder.

*Done when:* `tia --version` reports `license.status` equal to `valid`.

- A trial `tia.lic` (sent by the vendor after you confirm an email address): the first run activates it on
  this machine and it then works for the trial days (`license.trial` and `license.remaining` in
  `tia --version`). When it ends, every call is refused with the machine id and
  `carlos@startautomation.com.br`; send that line to the vendor to get a full license.
- A perpetual `tia.lic` bought on the site: it carries no machine id, and **the first run binds it to the
  machine that runs it**. `tia --version` then reports `license.activation: local` with the date; before
  the first verb it reports `unbound`. It never expires and never calls anywhere. The licence covers
  **one machine**, and because the program never contacts anyone, that limit lives in the licence terms,
  not in a lock the binary can apply: installing the same file on a second machine is a breach, and the
  serial says which licence it was. A hardware change is a free reissue: send the machine id from
  `tia --version` to `carlos@startautomation.com.br`.
- A perpetual `tia.lic` issued for a machine id you sent: it lists that machine and activates nothing.

**A `machine=any` licence (trial or paid) is activated online once, then runs fully offline.** The install
or the first verb sends this, once, to `https://startautomation.com.br/tia-portal-cli/activate`:

```json
{ "v": 1, "machineId": "0123456789ABCDEF", "serial": "<licence serial>", "nonce": "<32 hex>", "board": "<16 hex>", "kind": "trial" }
```

`board` is a hash of the mainboard UUID and `kind` is `trial` or `perpetual`. That list is the whole request:
no project name, path, user name, hostname or file contents. The signed answer is stored in
`%LOCALAPPDATA%\tia-cli\activation.json`; while it is valid nothing else is sent. A trial asks again only if
its clock record is lost. Without one successful activation nothing runs (outbound HTTPS to
`startautomation.com.br`). A licence issued for a listed machine id never makes a network call.

```powershell
& "$repo\scripts\tia.ps1" --version
```

- `license.status` says `tia.lic not found`: show the user the value of `license.machineId`
  (16 hex characters) and tell them to send it to the vendor. Stop. When the user gives you the
  `tia.lic` file, copy it **unchanged** into `$repo` and repeat this step.
- `issued for another machine`: the file belongs to another PC. Show the user this PC's
  `license.machineId` for reissue. Do not try to change the file.
- `expired on <date>`: tell the user to ask the vendor for a renewal.
- `signature does not match`: the file was altered or is from another issuer. Ask for a new copy of
  the original.
- `requires one internet connection to activate`: let the machine reach `startautomation.com.br` over HTTPS
  once and run any verb again, or ask the vendor for a licence bound to this `machineId`.
- `this machine already used a trial` or `already activated on another machine`: stop and show the user the
  message and `license.machineId`; only the vendor can resolve it.
- `carries no serial`: the grant predates the activation protocol. Ask the vendor for a current one.
- `system clock is behind`: tell the user the Windows clock is wrong. Do not change the clock for them
  and do not edit the registry. Deleting the last-run records (registry or `%LOCALAPPDATA%\tia-cli`)
  does not help: the CLI keeps several and the build date as a floor.
- Until this step passes, `tia --help` refuses with the same message; only `--version` answers.
- Some docs (`docs/LIMITES.md`, `docs/study-map.json`, `docs/error-map.json`, `docs/topicos/`) are
  encrypted for this customer: their first line starts with `tia-kb1`. Read them with
  `tia kb <file>` (add `--full` for a long one); `tia-help.py --study`/`--error` do it on their own.
  They open only after this step passes.

**`tia --version` reports, it does not activate.** Before the first activation it shows the refusal above.
Run any verb once (`tia env` is enough and touches no project) and `--version` then reads
`activation: server`.

## 7. Verify the installation

*Done when:* both lines hold.

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json     # "ok": true
& "$repo\scripts\tia.ps1" --version     # runtimeCompatible: true, license.status: valid
& "$repo\scripts\tia.ps1" diag          # Ring 0: version, worker, session ID, PATH, running Portals
```

Confirm that every `majors[]` row with `detected: true` has `workerInstalled: true`, and that
`--version` reports `compiledPortalMajor` equal to `runtimePortalMajor`. With more than one major
installed, `tia` picks the worker from the open Portal or the project file extension; pass
`--portal <pid|name>` when two different majors are open (the refusal is a JSON error, exit 2;
`init`, `kb`, `env`, `licenses`, `capabilities`, `diag`, `sim-diag`, `rt-*` and `help` need no target and use the newest worker).
`create-project --major N` creates the project with the worker of that major and starts its Portal.

## 8. Smoke test with the human

Use a **test project** (never a production project). `open-project` starts TIA Portal with its
window by itself when none is running, so the human does not need to open it first; they only
confirm which project is the test one. Then:

*Done when:* the four calls below exit 0 and `compile` reports `"errors": 0`.

```powershell
& "$repo\scripts\tia.ps1" open-project --file "<test project>.ap21"   # or attach to the open one
& "$repo\scripts\tia.ps1" list-blocks
& "$repo\scripts\tia.ps1" add-tag --table "<table>" --name ZZ_Smoke --type Bool --address %M100.0   # dry-run, changes nothing
& "$repo\scripts\tia.ps1" compile --apply      # compiling is a write: without --apply it only explains
```

To find `<table>`, run `list-tags` without `--table`: one line per tag table (`list-tag-tables`
does not exist). `doctor` is not the smoke test: besides the connection it checks the vendor's project template
(folders, `FC_Modelo` and others), so on any other project it reports `"ok": false`. Read its
connection lines only.
`No running TIA Portal instance found` before the human opens a project is expected, not a failure.
A Portal that belongs to another Windows user or session does not count: the human opens one in
this account.
If a Windows or Portal authorization dialog appears, tell the user to click it; until then the call
times out. Repeat the call once after the click before reporting a failure.

## 9. Agent discovery and finish

- This folder holds `SKILL.md` and `AGENTS.md`. If your host does not discover it as a skill (`init
  -Check` reports `agentIntegrations`), create **one junction** to this same folder in the host's skill
  root (Claude Code `~\.claude\skills\tia-portal-cli`, Codex `~\.codex\skills\tia-portal-cli`). Never copy the folder and
  never replace an existing directory.
- **Sync `AGENTS.md` into the user's current project folder** so every future session opened in that
  project automatically loads the Tia-Portal-CLI guidelines without re-reading `SKILL.md`:

```powershell
tia init --project          # run from the user's project folder (or: tia init --dir <path>)
```

  The command is safe and idempotent (via `scripts/sync-agents.ps1`): it creates `./AGENTS.md` if
  absent, updates only its managed `<!-- BEGIN TIA-PORTAL-CLI AGENTS -->` block when refreshed, or
  appends that block to an existing user `./AGENTS.md` without altering existing project rules.
  Running plain `tia init` also ensures machine gates, Claude/Codex junctions, and `tia.lic` in one
  step; `tia init --check` is read-only JSON.
- Final report to the user, one line each: steps finished, steps waiting for a human (name the
  person: administrator, user, vendor), and what to do next. State "installation complete" only when
  steps 7 and 8 hold.
- Failure the user cannot solve: send the vendor the text of `init.ps1 -Check -Json` and the exact
  error line. Do not post it publicly.

After installation, read `SKILL.md` and `AGENTS.md` before the first real task.

## 10. Update

A new version arrives as a new zip. Extract it to a **new** folder under
`%USERPROFILE%\.agents\skills\` (step 1), named with the version, for example `tia-portal-cli-3.1.0`. Copy
`tia.lic` from the old folder into it (the license stays valid on the same machine), run
`pwsh scripts/uninstall.ps1 -Apply` from the **old** folder, then from the new one run step 5
(install), step 6 (license) and step 7 (verify). Steps 3 and 4 only if one of them fails. Refresh
`AGENTS.md` in active project folders with `tia init --project`. Delete
the old folder last.

## 11. Uninstall

No terminal: double-click `uninstall.cmd` (next to `install.cmd`). It shows what will go, asks `S/N`, then runs the `-Apply` below. The folder, `tia.lic` and the license clock record stay, so `install.cmd` later finds the license in place. Your membership in the `Siemens TIA Openness` group also stays (it is Siemens', not ours).

`pwsh scripts/uninstall.ps1` lists what the installation put on this machine (dry-run, changes nothing).
`pwsh scripts/uninstall.ps1 -Apply` removes, for this folder and this Windows account only, the scheduled tasks, the Openness whitelist entries, the
ProgramData copy, the PATH entry, `TIA_CLI_HOME`, the skill junctions, the local logs (`workspace\telemetry`, `workspace\setup-log.txt`, `workspace\tasks-check.txt`; `-KeepLogs` keeps them) and the whole `%LOCALAPPDATA%\tia-cli` folder, with one UAC
prompt. Items another installed folder or account still uses are listed as `kept`. Afterwards the
folder refuses to run (`this Tia-Portal-CLI folder was uninstalled`); `init.ps1` there installs it again. The license clock record in `HKCU:\Software\tia-cli` stays. It never deletes the repo folder, the rest of `workspace/`, or `proj/` and `Scripts_Siemens/` (not in the commercial package; never deleted if present);
remove the folder by hand afterwards. A second run reports nothing left.
