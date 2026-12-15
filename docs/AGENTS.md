> **Reference mirror** — Operating manual shipped inside the official Tia-Portal-CLI installer package (https://startautomation.com.br/tia-portal-cli/). Do not run commands from this showcase repository without installing Tia-Portal-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L26     757B  AGENTS.md — driving `tia` from an AI agent -->
<!--   L38     2.0K  0. The working loop: map, study, plan, then one batch -->
<!--   L65     4.7K  1. Find the executable -->
<!--   L130    5.0K  2. Call it through the shim, never `tia.exe` directly -->
<!--   L194    1.5K  3. Learn the verbs from one file -->
<!--   L218    988B  4. Invariants (ignoring them costs a session) -->
<!--   L232    6.9K  4.1 Calls, errors, exit codes -->
<!--   L313    4.9K  4.2 Batches and transactions -->
<!--   L369     98B  4.3 Simulation -->
<!--   L373    374B  4.4 Hardware and I/O -->
<!--   L381    144B  4.5 Blocks, calls, generators -->
<!--   L385    146B  4.6 Portal, multiuser, library -->
<!--   L389    3.5K  5. Before writing PLC code, study first -->
<!--   L439    3.1K  6. Research the API before probing it -->
<!--   L486    2.9K  7. Triage before you write: research and planning scale with the task -->
<!--   L531     57B  8. Context budget: CLI output can overflow a session -->
<!--   L533    4.2K  8.1 Keep CLI output small -->
<!--   L585    2.6K  8.2 Work in phases: one batch per phase, not N calls -->
<!--   L623    4.7K  8.3 Shell calls: one batch, a new call only by dependency -->
<!--   L687    8.1K  9. When `tia` will not run: sessions, the task route, the authorization dialog -->
<!--   L790    2.2K  10. Reference: read from the repository, do not infer -->
<!-- ======================= END NAV INDEX ======================= -->

# AGENTS.md — driving `tia` from an AI agent

`tia` is a CLI over the Siemens TIA Portal Openness API: 388 verbs, JSON in and JSON out, meant to
be called by an agent. There is no library to bind and no server to run — spawn the process, read
stdout. Any host that can run a shell command can drive it. The CLI opens no connection to the
internet: telemetry is local only (`workspace/telemetry`, off with `TIA_TELEMETRY=0`), and the only
HTTP is to localhost (Unified runtime, help viewer).

**This file is the operating manual for the CLI, and the only place that text lives.** `SKILL.md`
(Claude Code) and `agents/openai.yaml` (Codex) are thin entry points that point back here;
`CLAUDE.md` covers developing this repository, not operating the tool.

## 0. The working loop: map, study, plan, then one batch

Tokens go on round-trips, not on verbs: each call resends the whole conversation. A task solved as
map → plan → one batch costs 2-3 calls; the same task probed one verb at a time costs 20. Before the
first write, run this loop — its depth scales with the class in §7, but the order does not change.

1. **Classify** the request (§7): A create/restructure, B change existing, C read-only.
2. **Map the terrain in one read-only batch** — `docs/examples/receitas/0-mapear.steps` with the
   names the task cites, `run --steps … --digest`. Project identity, devices, the blocks and tags
   the task touches, their interfaces and xref, the DB members, orphans, the I/O map. If the plan
   later needs a fact the map lacks, **add the line to the map batch and rerun it**; a second
   loose discovery call means the map failed.
3. **Study** (§5): `tia-help.py --study "<task>"`, the R1-R9 rules it names in
   `docs/BOAS-PRATICAS.md`, and the **closest recipe** in `docs/examples/receitas/README.md`
   (official library before authored code; recipe before a sequence invented from scratch).
4. **Plan** in writing (§7 class A: the one-page plan; class B: blast radius from the map). Every
   step names its verb and options, checked against `tia help <verb>` — not recalled.
5. **Build the batch**: copy the recipe to `workspace/`, replace the names, one command per line.
   `run --steps F --check` validates verbs, options and files without the Portal.
6. **Preview**: `run --rehearse` when every step fits a transaction (it applies and rolls back);
   otherwise the dry run of the first write steps (no `--apply`), which shows what would change.
7. **Apply** the same file with `--apply` on its steps, `--fail-fast --digest`, and `compile` +
   `audit` as the last lines — the acceptance lives inside the batch, not in a later call.

A failure in step 7 is read from the digest and fixed in the file (comment out the steps that
passed), never by switching to loose calls. Skip steps 3-6 only for class C.

## 1. Find the executable

**Start every session with `tia diag --brief`** (Ring 0, no attach): it proves the shim is on PATH
and prints live worker/Portal state in one call. `tia` on PATH is the normal case, but a shell older
than the install does not have it, and `tia diag --brief` then fails with a shell error ("command
not found") rather than a broken CLI. When it does, do not improvise a path to `tia.exe` (forbidden,
section 2) and do not install anything on your own: locate the checkout below, or report it and
point at `pwsh scripts/init.ps1 -Check` (read-only gate report, exit 1 while a gate is red) and
`references/installation.md`, the install runbook.

Stop at the first that answers:

```powershell
Get-Command tia -ErrorAction SilentlyContinue                 # the shim on PATH: then `tia <verb>` is the call
$env:TIA_CLI_HOME                                             # set by init.ps1
[Environment]::GetEnvironmentVariable('TIA_CLI_HOME','User')  # a shell older than the install misses the line above
```

**`tia` on PATH is the normal case, and `tia <verb>` from any directory is then the shortest correct
call** — `init.ps1` puts `<repo>\scripts` on the user PATH, where `tia.ps1` (PowerShell) and `tia`
(POSIX, for Git Bash) are the same shim as the long form below. **There is no `tia.cmd` since
2026-10-17**: cmd.exe reparses `%*` inside a batch file, so an argument holding `^"`, `>` or `&`
redirected the output over any file (client fuzz R1/A3); no quoting makes that safe. From cmd.exe,
run `pwsh -NoProfile -File <repo>\scripts\tia.ps1 <verb>`. Confirm with `tia -v`, which needs no
Portal and prints the version, the worker `tia.exe` it resolved and the Openness directory. `Source` in
`Get-Command` also tells you which checkout answers, which matters when a host alias/junction
points at it under another name.

The third line is not redundant: `init.ps1` writes the variable to the user profile, and an
already-running process never receives it — the same reason a shell opened before the install does
not have the new PATH either, while everything is correctly installed. Calling the full path
(`& "$repo\scripts\tia.ps1" <verb>`) always works and restarts nothing.

PATH missing while the repo is there → `pwsh <repo>\scripts\init.ps1` puts it back (idempotent; the
`path` gate in `init.ps1 -Check` is what reports it). Never edit the PATH by hand for this.

Once the shim answers, **`tia diag` and `tia env` are the cheapest next calls** (both Ring 0, no
attach): `tia diag` consolidates CLI version, resolved worker exe, Openness runtime, `TIA_CLI_HOME`,
current Windows session ID, `PATH` entries, ready workers, and running Portals in one call; `tia
capabilities [--verb NAME]` lists supported features and verbs for the active major; and `tia env`
lists which TIA Portal processes are running, which products and options are installed in each,
which project each one has open, and who is already attached. With several supported majors `env` aggregates every ready worker. None of them attach — no ~7 s attach, no authorization dialog, no consuming
the single Openness session — so they are safe to run before anything else, and work with no
project open (empty list when no Portal is running). Pair them with `info`, whose `usedProducts` says
what the open project *requires*: that cross-check answers "can this machine open this project?"
before a failed open answers it the hard way.

Nothing answers → the tool is not installed here. `pwsh scripts/init.ps1 -Check -Json` reports why
in a machine-readable form and exits 1 while any gate is red; `references/installation.md` is the
install runbook. **Never install software or change Windows groups without being asked to.**

Before diagnosing an install that misbehaves, read `references/FIELD-NOTES.md`: one entry per real
machine, newest first — Portal major, what was run, what broke. An empty file means nobody reported
yet, not that nothing breaks.

To report friction to the vendor: **never ask the user before drafting or appending locally to
`workspace/feedback.md`** — log real CLI bugs, missing capabilities, or workarounds continuously and
silently while working without interrupting the engineering flow. Run
`tia feedback --draft --out workspace/feedback.md` (Ring 0, triages local
`workspace/telemetry/*.jsonl` into deduplicated high-signal `## A<n>` blocks without sending) and/or append manual
`## A<n>` blocks for CLI gaps/workarounds at the end of a batch. Review `workspace/feedback.md` before sending.
Ask/wait only before sending: send only when the user asked to; that request is the approval, so run
`tia feedback --file workspace/feedback.md --apply --archive` directly (no preview, no second confirmation), then clear or
archive the draft. It refuses while a `{{...}}` placeholder is left. Needs a signed `tia.lic`.

## 2. Call it through the shim, never `tia.exe` directly

```powershell
tia <verb> [args]                                    # shim on PATH — same thing, from any directory
pwsh "$env:TIA_CLI_HOME\scripts\tia.ps1" <verb> [args]   # explicit form, when PATH is not there yet
```

Both run `scripts/tia.ps1`. What is forbidden is `tia.exe`: the shim routes around a Windows
boundary — a shell born in **session 0** cannot see the Portal running in session 1, and every
attach returns `No running TIA Portal instance found`. That is an OS boundary, not a setting —
section 9 has the whole mechanism, needed only when something misroutes.

**Use the macro scripts instead of hand-choreographing verbs.** All of them live in `scripts/` and
route through the same shim:

- `tia init [--check|--project|--dir DIR|--major N]` — **one-command Ring-0 setup** (works even
  before workers are installed): runs `scripts/init.ps1` if any machine gate needs repair, creates
  non-destructive `~/.claude/skills` and `~/.codex/skills` junctions, locates `tia.lic`, and syncs
  `AGENTS.md` into the user's current project folder inside a managed
  `<!-- BEGIN TIA-PORTAL-CLI AGENTS -->` block (preserving existing user rules). `--project` runs
  only the fast `./AGENTS.md` sync (`sync-agents.ps1`); `--check` is read-only JSON.
- `use-project.ps1 <name|path.ap21> [-Save]` — makes sure a project is open (no-op when it already
  is; closes the current one without saving by default). Opening costs 2-4 min: run it in the
  background.
- `prep-project.ps1 <name> [-Apply]` — `use-project` plus `doctor` (and `compile --apply` plus save
  only with `-Apply`). A real project arrives uncompiled; run this before any export.
- `raio-x.ps1 <name>` — read-only sweep into `workspace/<project>/`: doctor, snapshot, devices,
  tags, types, `plc-navi.md`, AML, xref of the OBs.
- `clone-hw.ps1 <source> <target> [-Apply]` — copies hardware through CAx/AML.
- **WinCC Unified HMI Engine (`scripts/`):** `hmi-build.py` (declarative multi-screen YAML/JSON
  compiler → Overview, paginated L2 grids, reusable dynamic popups, `build.steps` with
  `import-unified-screen --sync --prune`), `svghmi-pack.py` (packs standard SVGs into Siemens
  `svg14-hmi.dtd` `.svghmi` widgets or P&ID backgrounds with IGL collision guard),
  `unified-screen-gen.py` (compiles screen specs to `tia-cli/unified-screen` JSON, auto-compiling
  `CustomWidgetContainer` `Interface.*` bindings to `Events.Loaded` `CreateSubscription`), and
  `screen-preview.py` (standalone parallel PNG + HTML gallery preview with `--svg-dir` and
  `--audit` ISA-101 badges). See `docs/topicos/telas-unified.md` and `docs/examples/plant-hmi.yaml`.
- **WinCC Classic Screen Previewer (`scripts/screen-preview-classic.py`):** offline SimaticML
  screen/popup SVG+PNG renderer and layout auditor (`MultilingualText`, `FontItem`, alignment,
  `<clipPath>`, `collisions`, `outOfBounds`, `textClips`; `--culture`, `--samples`, `--tags`,
  `--labels`, `--show-disabled`).
- **Read a screen as text before looking at it (both previewers).** An image costs ~1.5k tokens and
  is resent every turn; the JSON answers most questions. `--find [FIELD:]PATTERN` (repeatable, AND;
  `name`/`kind`/`tag`/`event`/`text`, Classic also `layer`) and `--som` list items with bounds, tag
  and events; add `--no-png` to stop there. For a **single full-screen PNG preview** (no `--views`,
  `--find`, `--focus`, `--crop`, `--no-png`), both previewers now default to `--views all`
  (Classic: `operator,audit,wiring,events,states,layers`; Unified: `operator,wiring,events,states`),
  while batches (`> 1` screen) and targeted queries default to `operator`; every JSON report also
  emits `availableViews` and contextual `hints` (`--ruler`, `--focus`, `--diff`, Classic
  `tia classic-rt-capture`). With 2+ views it also writes `<stem>.sheet.png` (JSON `sheetPng`): a
  contact sheet, 2 columns × N rows (Classic 2×3, Unified 2×2; landscape screens keep cells large),
  one image for triage. **Open `sheetPng` first**; never load all the per-view PNGs. Open one view or
  a crop only for fine text, cropped with `--focus NAME` or `--crop X,Y,W,H` (2x), and share the paths of the other
  generated views with the user. After an edit, `--diff BEFORE AFTER` reports added/removed/moved/
  changed as JSON instead of comparing two images.
- `install-lib.ps1 "<package>[,<package>]" -Plc X [-Apply] [-IoSystem N]` — installs packages from
  the `.al21` onto a PLC (clock byte, hardware from the `devices` block, level-1 base blocks, the
  package itself, UDTs and tag tables from the library's own `extras` folder, instance DBs,
  compile). No package argument lists what is available. It skips what already exists, so repeating
  is a no-op. `bake-lib.ps1` does the reverse (PLC → library). **Not in the commercial package:**
  it ships no block library and neither script; use the project's own library through the
  `--portal`/library verbs (`docs/topicos/portal-biblioteca.md`).
- `tia doctor` — preflight of six verbs before any smoke test.

## 3. Learn the verbs from one file

`docs/VERBS.md` — every verb signature, generated from `tia --help`, ~90 lines. Read it instead of
grepping the source. The same help is JSON: `tia --help --full`. Cost, edge cases and the measured
trap of each verb are in `docs/OPERACAO.md` (NAV INDEX, 11 sections — read the section, not the
file).
The `--config` JSON of each generator (`gen-fault-ob`, `gen-alarm-fc`, `replicate-fc`, …) —
field, default and effect — is in `docs/CONFIGS.md`, generated from the C# config classes.

Before calling a verb, run `tia help <verb>` for the runtime contract; use `docs/VERBS.md` when
several verbs must be compared. Then read only the task-specific source:

- a verb refusal, cost or measured trap → its NAV section in `docs/OPERACAO.md`;
- a suspected Openness, Portal or PLCSIM boundary → its NAV section in `docs/LIMITES.md` before
  probing, then `python scripts/tia-help.py --sdk "term"` only if the recorded evidence is missing;
- PLC code/data creation or restructuring → `tia-help.py --study "topic"` and the applicable R1–R9
  in `docs/BOAS-PRATICAS.md` before the plan or any write;
- generator JSON → that verb in `docs/CONFIGS.md`; an exception → `tia-help.py --error "message"`.

If runtime help and checkout docs disagree, run `tia -v` and compare the reported `version`/`exe`
with the checkout before diagnosing the verb. Pulling source does not rebuild the installed worker;
`init.ps1` is the idempotent update path. Never compensate for a stale runtime by guessing options
from newer docs.

## 4. Invariants (ignoring them costs a session)

**Three rings, one executable.** Which invariants apply depends on the ring a verb lives in, and
`tia.exe` decides it before any attach (`Program.Ring0`):

| Ring | Who is there | Cost | Rules |
|---|---|---|---|
| **0 — no Portal** | `init`, `env`, `licenses`, `capabilities`, `diag`, `sim-diag`, `rt-*`, `version`, `help` | no attach | **may run concurrently**; no mutex, no Portal, no project |
| **1 — Openness** | every `case` of the CLI's verb switch, plus `open-project`/`create-project`/`delete-project` and the session/server verbs | attach ~0.4–11 s + mutex + whitelist | single session, never concurrent |
| **2 — out of process** | `sim-host.ps1` (the PLCSIM API needs session 1) | its own process | markers in `workspace/`, a task to cross session 0/1 |

A ring-0 verb states it in its own `--help` line ("ring 0, no Portal needed"), and the offline test
`Cli.Rings` fails if one of them goes back behind the mutex.

### 4.1 Calls, errors, exit codes

- **Write verbs are dry-run by default.** `--apply` is explicit, and never against a production
  project.
- **`delete-project` removes only `ZZ_TESTE_*` folders** (A242). The name guard runs before the disk
  or any Portal is touched and no option overrides it, `--force` included: the protected fixtures
  are an irreversible loss. Any other project leaves the disk by hand, never through the CLI.
- **An `--apply` that sets a security-named attribute needs manual mode up front** (A126). The host's
  auto-mode classifier refused `set-unified-setting --apply` on a test fixture as `[Security Weaken]`
  only because the attribute name carried `Security`/`Guest`, and a permission rule does not override
  it. Ask for manual mode before a compile/download cycle that includes such a write, so the session
  does not stop halfway. Nothing to fix in the CLI.
- **One call at a time in ring 1.** Openness is single-session; the executable rejects a second
  concurrent ring-1 call (`Another tia call is running`). Never parallelize a ring-1 verb, including
  across subagents. Ring 0 is exempt: `env`, `licenses`, `sim-diag` and `rt-*` take no mutex, so a diagnosis
  during a 53 s `compile` is allowed and does not disturb it.
- **Other Openness clients take that same single session.** Classic PLCSIM is not the only
  occupant: Siemens' own Eigen (v1.4.1) attaches through Openness as well and raises Portal modals
  of its own. With Eigen running, a `tia` call can hang on a dialog nobody is watching — close it
  before a battery, and treat "the CLI hangs at ~0 CPU" as a dialog first (section 9), not an
  API bug.
- **Discovery is one batched command, not one call per file.** The conversation is resent in full
  with every call, so `git`, `grep` and `sed` over the repository are chained in a single call with
  `;` and a label per piece, each piece still filtered. Section 8 has the arithmetic and the phase
  batch rules.
- **An unknown option exits 2 before attaching.** A scope typo (`--ara` for `--area`) combined with
  `--apply` used to run a generator across the whole project. The known set is derived from the
  `--help` lines themselves, so writing the option into its verb's line is what registers it.
- **A missing option value also exits 2 before attaching.** `--name --type Bool` is never allowed to
  turn `--type` into the name. If a literal value itself begins with `--`, make the boundary
  explicit as `--name=--type`; bare `--` is not a positional-value terminator in this CLI.
- **A relative path you type resolves against your current folder** (`--file`, `--steps`, `--script`,
  `--config`, `--requirements`, `--manifest`, `--baseline`, `--out`, `--out-file`, `--to-dir`; since
  2026-10-17). An input missing there but present under the repo still resolves under the repo, so the
  repo-relative examples in these docs keep working. Defaults (`workspace\...`) stay in the repo;
  paths inside a `run` batch resolve against the repo.
- **Exit codes are honest: a top-level `error` field exits 1**, and a batch step with an embedded
  error counts toward `failed`. An `error` field on an item inside a list stays partial.
- **An error has one shape, top-level and in every failed `run` step**: `error` is the reason only,
  `type`, `exitCode` (2 usage, 3 file, 4 Portal/Openness, 5 `--timeout` expired, 1 other), `api` (`Type.Method`) when
  Openness hid the reason behind `Error when calling method 'M' of type 'T'`, and `internal: true`
  plus `at` when the exception is a CLI defect (`NullReferenceException` and kin) — report that as a
  bug, do not retry with other input. `known: "docs/LIMITES.md § <section>"` means the message
  matches a limit already measured: read that section instead of retrying or searching. Every `run` result carries `step`, its index in the script.
- **A service the CPU or project does not expose is exit 4 on a write.** Read and bare listing forms
  answer `supported: false` with exit 0; a write verb given a target or `--apply` refuses with the
  same reason (`NotSupportedException`, exit 4), so a batch never counts a step that never looked at
  its target (A193, `ErrorText.UnsupportedWrite`).
- **`--file` with a directory part starts at the working directory** when its first folder exists
  there (`--file workspace/f111/x.dat` writes `workspace/f111/x.dat`); a bare name lands in `--out`
  (`workspace/exports`). Each export verb used to join it to `--out`, so older runs left copies under
  `workspace/exports/workspace/` (A149).
- **A rewritten argument is echoed.** When `--file` does not exist but exists in the export
  directory, the CLI uses that one, and the result (or the error, or the `run` step) carries
  `resolved: {"--file": {"from", "to"}}`. A silent rewrite is how A30 surfaced five steps later.
- **`--timeout` is refused with `--apply`.** A timeout abandons the call halfway, with no
  cancellation and no rollback: on a read it costs the result, on a write it leaves the project in
  an unknown state.
- **Never kill `tia.exe` mid-call; kill its caller instead.** A hard-killed Openness client can
  leave the Portal refusing every attach with `Connection to TiaPortal failed.` until it restarts
  (`docs/LIMITES.md`, A108). Git Bash `timeout` kills the whole tree on the direct route, `tia.exe`
  included, so do not wrap `tia` or `fb-diff.py` in it. When the process that ran the shim dies,
  `run` and `sim-run` stop at the next step boundary on their own (`cancelled: the caller exited`),
  a cancelled `--atomic` batch rolls back, and the next call is accepted within seconds.
- **Orient the user when the CLI cannot do something.** Verify the boundary in `docs/LIMITES.md`
  and with `tia-help.py --sdk`, state the evidence, and give the safe alternative plus the exact
  human action required. Never invent a verb, repeatedly probe a proven API limit, bypass it
  through the GUI without an explicit request, or claim the operation succeeded.
- **`--password-env VAR` through the shim reads the USER-scope environment, not your shell's.**
  From session 0 the shim runs `tia.exe` as the `TiaSmokeRun` task in session 1, which inherits
  only the persisted user environment: `$env:VAR = ...` in the calling shell arrives empty
  (`--password-env VAR is not set`). Set it with
  `[Environment]::SetEnvironmentVariable('VAR', $value, 'User')` and remove it the same way when
  done (measured 2026-09-22, F91). Since A185 `tia.exe` also reads the User scope from the registry
  when its own environment lacks VAR, so a variable set after the editor started works without a
  restart. Applies to every verb with `--password-env` (`download`, `set-plc-access --secret`,
  `set-drive-security --dde`, the `rt-*` verbs).
- **`rt-*` verbs talk to the WinCC Unified RUNTIME over GraphQL, not to Openness** (F91): no Portal,
  no project, no attach; they are answered before the switch. `rt-write`/`rt-ack --apply` are
  refused for any non-loopback `--url` (D8: only the local RT wired to PLCSIM is writable).

### 4.2 Batches and transactions

- **An applied write runs inside an Openness transaction.** `--apply` opens `ExclusiveAccess` plus
  a `Transaction` around the whole verb, and the commit is requested only after the verb returns
  without throwing — so an exception halfway through a multi-step write **rolls the whole thing
  back** instead of leaving the project half-written. The N writes also become **one undo unit** in
  the Portal, so a human undoes an entire `tia` call at once. The result carries `transacted:
  true|false` (absent on dry-run): `false` means the persistence refused a transaction and only the
  multiuser lock applied. **The error JSON carries it too** — the call that failed is the one where
  "was there a rollback net?" matters, and the field used to vanish exactly there (F24, measured by
  inducing the failure: a 200-char block name in `create-instance-db --folder A/B --apply`, which
  writes the folder before the block; the folder was gone after the refusal). What triggers the rollback is an **exception**, not a verdict — a verb
  that returns an embedded `error` without throwing still commits, exactly as before.
- **`run --atomic` / `run --rehearse` put the whole batch in one transaction.** `--atomic`
  commits only if every step passed (one undo in the Portal, implies `--fail-fast`); `--rehearse`
  always rolls back, which is the dry-run that chains: each `--apply` step sees what the previous
  one wrote, and nothing stays (hardware creation included, measured 2026-09-16). Both refuse a
  step that writes outside a transaction (compile, clone, add-call, `*-db-member`, set-retain,
  delete-network, import-doc, add-connection, import-alarm-classes) and report `transaction:
  committed|rolledBack`. Outside them, an `--apply` that dies on `Inconsistent blocks` compiles the
  PLC once and retries, flagged `autoCompiled: true`.
- **`--apply` goes on each write step, never on `run` alone.** A `run --apply` whose steps carry no
  `--apply` ran the whole batch dry and said nothing; it is refused before the attach, exit 2 (A268).
- **A plain dry-run `run` marks dependencies instead of failing them.** A step that fails with
  "'X' not found" where X is what an earlier dry write step would create comes back as
  `PENDING <- #i` (`dependsOn`, `notYet`), counted in `pending`, not in `failed`, and the exit stays 0.
  Anything left in `failed` is a real error.
- **`--force` exports before deleting.** It writes to `workspace/recovery/<verb>-<timestamp>/` and
  returns the path in `recoveryDir`; a failed export **aborts the delete**. `--no-backup` deletes
  without a safety net and must be stated explicitly. There is no automatic rollback — the saved XML
  is what `import-block` reads back.
- **`run --script --fail-fast` stops at the first failing step**, and what remains comes back under
  `aborted`. Without it the batch isolates steps and continues, which is right for a diagnostic
  battery and wrong for a write chain, where the next step works on what the previous one failed to
  produce.
- **`run --script` requires the project to be open already.** The attach happens once, before the
  first step, so `open-project` / `create-project` cannot be steps (fail-fast aborts the whole
  batch). Open it in a call of its own — or with `use-project.ps1` — and let the batch work on top.
- **Check the batch before paying for the attach: `run --check`.** It validates every step (verb
  exists, options belong to that verb, script parses) and exits without attaching, so a typo costs
  no session and no Portal. A malformed script used to surface as `Unknown verb ''` or
  `Could not cast String[]` **after** the ~7 s attach, with part of a write chain already applied.
- **`run --steps ops.txt` is the same batch as one command per line**, with shell quoting and `#`
  comments — no array of arrays to assemble in PowerShell, which is where two batches of the blind
  run died with zero steps executed. `--script` (JSON) and `--steps` are mutually exclusive.
- **Compilation between steps is automatic since 2026-08-13.** Every import leaves the target
  inconsistent, and Openness refuses to export an inconsistent block. All 16 exports go through
  `Ops.ExportFresh`, which compiles **only the target** and continues, so `clone`, `diff-block`,
  `explain-block`, `list-interface` and the four generators no longer need a full-PLC
  `compile --apply` first (that was ~20 of FP-06's 49 minutes). The rare case remains:
  inconsistency coming **from outside** the block (a UDT or DB it uses) is not cleared by compiling
  the block, and the message then asks for `compile --apply`. The verbs that edit through XML
  (`add`/`edit`/`delete-db-member`, `add-call`, `delete-network`, `set-retain`) still **prove** the
  patch: import with `Override`, compile, re-export. Without that proof, two consecutive writes to
  the same block made the second read a stale export and the first vanished with `ok: true`.

### 4.3 Simulation

Moved to `docs/topicos/simulacao.md` (sim-host, sim-run, sim-diag, fb-diff).

### 4.4 Hardware and I/O

Moved to `docs/topicos/hardware-io.md` (catalog, devices, modules, I/O addresses, telegrams, `\/` in folder paths).

- `net-layout` (canvas positions) edits `System/PEData.plf` with no Openness: only on a CLOSED copy of
  the project, then open, compile and save it once in the Portal; `--apply` refuses while any Portal
  holds the project open.

### 4.5 Blocks, calls, generators

Moved to `docs/topicos/blocos-chamadas.md` (list-interface, add-call, imports, generators, the study gate).

### 4.6 Portal, multiuser, library

Moved to `docs/topicos/portal-biblioteca.md` (`--portal`, dialogs, multiuser check-in, library update gate).

## 5. Before writing PLC code, study first

```powershell
python "$env:TIA_CLI_HOME\scripts\tia-help.py" --study "<what you are about to do>"
```

Runs without the Portal open, so studying costs no attach. It also writes the receipt the logic-writing verbs require (§4). Returns, for the topic: F1 topics to read
(`--topic <ItemId>`), Openness API members, **the official Siemens library that already solves it**
(LGF, DriveLib — do not rewrite scale, filter or string functions), the hardware constraint that
sinks the project when found late, the applicable R1-R9 rules, and the next verb. A topic that
matches no domain still returns the platform `catalog`: the point is knowing the thing exists and
where to look, not knowing how to do everything.

**Screens study too**: before a WinCC Unified screen write, read `docs/BOAS-TELAS.md` (S1–S8); `create-unified-screen`, `import-unified-screen`, `add-unified-item`, `set-unified-item` and `set-dynamization` with `--apply` need the same receipt, and the refusal names that guide.

Three facts that only surface through reading and have already cost projects:

- **Coordinated motion (arm, gantry, delta) requires an S7-1500T.** A standard 1500 CPU handles
  isolated axes.
- **Positioning can live in the drive** (EPos + telegram 111 + `SINA_POS`) without a technology
  object.
- **Safety is supported when the installed Safety assemblies and the CPU expose it.** Start with
  `safety-info`; runtime groups, settings, signatures, printout, F-BaseID and validation-test verbs
  exist. A capability refusal means that version/option/fixture lacks the API — do not generalize
  one unavailable capability into a blanket refusal or route the user to the GUI by default.

The curated knowledge is **data, not code**: `docs/study-map.json`. A new domain is one more object
there. Matching is by whole word and accent-insensitive (`ob` does not match inside `robótico`,
`código de barras` matches the `codigo de barras` key).

**A new plant area has an executed recipe**: `docs/examples/area-nova/1-hardware.steps` (station,
cards, network, addresses; fits `run --rehearse`) and `2-software.steps` (tag tables, global-DB
members, blocks, calls, scoped generators, compile, audit; `--fail-fast`). Copy them and change the
names; the comment above each step says what it needs from the previous one. For a new name,
`plan-area` and `new-drive --kind direct|reversing` write the software part as a `.steps` file checked against
the open project (`exists` comes commented out, a `missing` prerequisite exits 1); apply it with
`run --steps <file> --fail-fast --digest`. `reachable` answers what no OB calls.

Then `--sdk "term"` for an exact Openness signature, `--search`/`--deep` for the official help
(section 6). `docs/LIMITES.md` lists what Openness and PLCSIM genuinely cannot do, each with its
evidence and its exit path — read it before probing an API that "should exist". The house standard,
where it is deliberately stricter than Siemens, and the free library entry IDs (LGF 109479728,
DriveLib 206539) are in `docs/GUIA-SIEMENS.md`. **Official library before authored code.**

Hit an exception instead? `--error "<message>"` maps the known ones to cause and way out
(authorization dialog, stale whitelist, session 0, `FileLoadException` by wrong Openness major vs.
mark-of-the-web, inconsistent block, busy Portal, second concurrent call). Offline, no service, and
cheaper than a web search — the Siemens forum body is not readable by fetch at all
(`docs/LIMITES.md`, section "Pesquisa na web").

## 6. Research the API before probing it

`--sdk "term"` searches the **31,448 documented members** of the IntelliSense XML of the 14 Openness
assemblies and returns `Assembly|signature|summary`. It gives two things the F1 index cannot: the
**exact signature**, and a match in the **body** of the text rather than only the title. It is local,
needs no service and no network.

`--search "term"` searches the **45,518 topics** of the TIA Portal help (the same one F1 opens), of
which 1,083 are Openness; `--topic "PKG/TOC/ID.htm"` returns the clean text, read straight from
`Help/<culture>/<PKG>.zip` under the Portal install (the help viewer is only the fallback, so its 502s do
not matter). It matches by an **AND
of words in the title**, so a term that exists only in the body returns 0 hits — for those,
`--deep "term"` ranks candidates by title, downloads the bodies of the best `--scan` ones (40 by
default, ~6 s) and greps them, returning the excerpt. Bodies are cached in `workspace/help-cache/`.

`--sdk` and `--search` print a `note` whenever they truncate (`hits` vs. `shown`): a silent cut at 15
hits once produced a false "the API does not exist" entry in `docs/LIMITES.md`.

If `--sdk` finds a member the build cannot compile, the assembly may not be in `lib/`: gate 3 of
`init.ps1` copies the four the build references, while `--sdk` indexes all 14 straight from the
installation. Add the DLL to `$dllNames` and a `<Reference>` in `Tia.Core.csproj`.

**Signatures the index gives; behavior it does not — and before probing behavior, reflect over the
DLL.** The cheap order is `--study` → `--sdk` → **static reflection** → a probe with the Portal open.
Reflection costs about 2 seconds, needs no Portal, and answers what the index cannot: the real return
type of a property, whether a composition has `Create`, the full member list of an enum, the
`AccessMode` of an attribute. Use **Windows PowerShell**, not `pwsh` — the assemblies are net48:

```powershell
$lib = "C:\Program Files\Siemens\Automation\Portal V21\PublicAPI\V21\net48"
[AppDomain]::CurrentDomain.add_AssemblyResolve({ param($s,$e)
  $n = ($e.Name -split ',')[0]; $p = Join-Path $lib "$n.dll"
  if (Test-Path $p) { [Reflection.Assembly]::LoadFrom($p) } else { $null } })
$a = [Reflection.Assembly]::LoadFrom((Join-Path $lib 'Siemens.Engineering.Step7.dll'))
$a.GetType('<FullTypeName>').GetMembers('Public,Instance,DeclaredOnly') |
  ForEach-Object { "$($_.MemberType) $_" }
```

A type that "does not exist" is usually the wrong namespace; scan by name instead
(`$a.GetExportedTypes() | ? { $_.Name -match 'UpdateCheck' }`). Measured 2026-08-25: that is how
`UpdateCheckResult` turned up in `Siemens.Engineering.Library.Types` rather than
`Siemens.Engineering.Library`, where the SDK index search had suggested it. Leave to a live probe
only what is genuinely **behavior** — what `Create()` actually returns, whether the import accepts
the XML, what it costs. A throwaway probe should print the **maximum output in one go** (stack trace
included): every `rebuild.ps1` with the Portal open changes the `tia.exe` hash and can hang
everything on the authorization dialog until someone clicks.

## 7. Triage before you write: research and planning scale with the task

Decide which of three classes the request is **before** running any verb.

**Class A — create or restructure.** A new project, a new area, a library, "build this from the
attached PDF", anything that starts from an external specification. No write verb runs before a
written plan exists. The plan is one page with five fixed headings:

1. **Requirements pulled from the source** — one line per requirement, citing the page or section it
   came from. A requirement that does not become a line here does not exist in the rest of the plan.
2. **What already solves it** — the `--study` output: the official Siemens library, the hardware
   constraint that sinks the project when found late, the R1-R9 rules that apply. Official library
   before authored code.
3. **Decisions in layer order** — decisions (no Portal) then naming, folder structure, data (global
   DB and tags), generators, compile and audit. Changing an upper layer after building a lower one
   means rebuilding the lower one.
4. **Execution as one batch** — the steps in a single `run --steps` file built from the closest
   recipe in `docs/examples/receitas/` (§0), `--check` and a preview first, `--apply` on the same
   file afterwards, with `--fail-fast`, because a write chain is not a diagnostic battery.
5. **Acceptance** — `compile --apply` plus `audit` as the last steps inside that same batch.
   Compiling is not the acceptance; `audit` against R1-R9 is.

A plan that does not fit on one page means the scope is too large for one batch and belongs in two
phases.

**Class B — change what already exists, creating nothing.** Rename a device, move an address, adjust
a parameter, fix a comment. No plan document. The mandatory research is about blast radius, not
theory: `find --pattern` or `xref` to learn who uses the object, a dry run to read exactly what would
change, then `--apply`. `rename-block` carries the references with it; renaming by hand does not.

**Class C — a read-only question.** Answer it. No plan, no `--apply`.

**Exception: a tag in a table that already exists is class B-light.** Map, dry run, apply — the
table, the free name and the free address from `docs/examples/receitas/3-tag-nova.steps` — with no
one-page plan. A new table or folder is still class A.

**Escalation, the clause that matters in practice.** A class B task that turns out to require
**creating** anything (a folder, block, tag, UDT, table), or that reaches more objects than the
request names, stops and becomes class A. Say what appeared and why the class changed before writing
anything. The usual signal is a dry run reporting creation where the request said change.

Class A is not a licence to sweep. The research budget is `--study`, `--sdk`, and what
`docs/LIMITES.md` and `docs/BOAS-PRATICAS.md` already answer. Probing an API that `LIMITES.md` has
proven absent is waste, not diligence.

## 8. Context budget: CLI output can overflow a session

### 8.1 Keep CLI output small

- **Orient in a new project with `tia tree`** → `plc-navi.md` (39 KB for 476 blocks), and nothing
  else. Then use a verb that answers the question: `trace`, `xref`, `explain-block` or
  `find --pattern`.
- **Use `--out-file F.json`** on every read verb: the full JSON goes to the file while stdout returns
  `{file,bytes,count,head}`. Without it, `find --pattern "*" --kind tag` on a real project costs
  821 KB of context. Output above 60,000 chars spills to `workspace/` on its own and stdout gets a
  stub — pass `--full` when a script parses stdout.
- **Ask only for the fields you need: `--select "a[].b,c"`** (any verb, also inside a `run` step).
  `list-devices` drops from 118 KB to 5 KB with `--select "device"`. Status and error fields always
  survive, and a path that matched nothing comes back in `selectMissing` — an empty projection is a
  typo, not an empty project; `selectKeys` lists the keys that do exist. Under v2 the path is
  relative to `data` (`data.x` and `x` are the same).
- **AI agent hosts auto-select `--format v2`; set `TIA_AGENT=1` for full agent mode:** every verb answers the fixed envelope
  `{verb, ok, action, data, warnings[], next, ms}` (and auto-spill keeps the envelope under `data.spilled`; the four verbs whose own `--format`
  means a file format, such as `export-library-doc`, take the envelope from `TIA_FORMAT=v2` or agent detection). Override with `--format v1`, `TIA_FORMAT=v1`, or `TIA_AGENT=0`.
  `TIA_AGENT=1` additionally turns on `--digest` for `run` and lowers the stdout spill ceiling to 12k chars. `ok` is the call's success; a verb's own verdict (the `audit` `ok`)
  stays inside `data`.
- **Do not pipe `tia` into `head`/`tail`/`Select-Object -First`.** 84% of past invocations did,
  including verbs that print five lines; a cut JSON loses the error (`tail`) or is no longer JSON
  (`head`). Size is controlled by `--select`, `TIA_AGENT=1` and `--out-file`, not by the pipe.
- **Never run unfiltered `list-blocks`** (about 480 blocks): use `--folder A/B` (which picks up
  subfolders), `--type FB|FC|OB|GlobalDB|InstanceDB`, or `--count`.
- **Batch with `run --script ops.json --summary`**: one attach (~7 s) instead of one per call.
- **The read-only battery is `docs/examples/diag-battery.json`** — `doctor`, `audit` and
  `list-blocks --count`, every step with `--out-file`. Call it as
  `tia run --script docs/examples/diag-battery.json --summary`, without `--fail-fast`: a battery
  isolates steps. It answers "is this project sound?" and nothing else; when the question is
  *where* something lives, run `scripts/raio-x.ps1 <name>`, the wider sweep in two attaches
  (`plc-navi.md`, snapshot, devices, tags, AML, xref of the OBs).
  Measured against the template project on 2026-09-02, before and after the cut: the five-step
  version cost 40.2 s and **164 KB** on disk, of which `find --kind block` (109 KB) and `tree`
  (42 KB, 17.7 s) were duplicating what `raio-x.ps1` already writes. The three that were kept
  cost 3/3 steps, 11.9 s and 13 KB in the same
  project — 3.4x faster, 12x lighter. `doctor.json` plus `audit.json` is 3.5 KB — the pair reads whole; anything
  bigger gets `grep -c` first.
- **`compile` without `--apply` diagnoses nothing** — it returns `{wouldCompile, applied:false}`.
  Compilation errors require `compile --apply --errors`, a write against the project, so a field
  project has no read-only route to them. State that instead of reporting a clean battery as
  "it compiles".
- **Read the outcome with `grep -c` first and the excerpt second.** `--summary` names the failing
  steps in `errors[]`; the files on disk are for counting first, and only then for the excerpt that
  failed. A read step without `--out-file` under `--summary` loses its data: getting it back costs
  the whole batch again, one more attach included.
- **Every filter over `tia` JSON keeps `"error"`** (`grep -E '"(error|count|name)"'`). A filter
  without it turns a refusal into an empty result, and the next call is spent learning that the
  Portal was closed (A164).
- **An artefact in `workspace/<project>/` written by this same session is reusable** — read the file
  instead of re-attaching. From an earlier session, re-run the battery: the project may have changed
  underneath it.

### 8.2 Work in phases: one batch per phase, not N calls

Apply this to any task with more than two steps. Portal is not the bottleneck; the conversation is,
because it is **resent in full with every call**. Ten separate calls cost ten copies of the context;
one ten-step batch costs one.

1. **One phase equals one `run --script`.** Attach costs about 7 s **per call**, not per step. A
   cheap step therefore enters the batch for free; include the read needed by the next phase in the
   same attach.
2. **Always use `--summary`.** The conversation receives `{steps, failed, ms, slowest[3], errors[]}`
   (about 10 lines) instead of every step's result. This rule does the most to contain session size.
   Each failure now carries `known` (the measured limit it matches), `api`, `resolved` and the
   step's warnings, so a failing batch rarely has to be run again to find out what happened.
   **`--digest` adds one line per step** — action, target, warnings, `known` — and implies
   `--summary`: it is how you review what a dry run would do without opening each step's result.
   With `--out-file F` the file also keeps every step's entry under `results` (A249); stdout is unchanged.
3. **Give every read step an `--out-file`.** Keep full JSON on disk, then `grep` the file and only
   inspect what failed. Never read the entire file into context; it sticks and is resent every turn.
4. **Use the same file for dry run and apply.** The only difference is `--apply` on the steps.
   Fixing and repeating means editing one line, not rebuilding the batch.
5. **Use `--fail-fast` for a write chain; omit it for a diagnostic battery.**

**Re-enter by step index.** `errors[]` from `--summary` identifies the failure: fix that step and run
the same file. Most verbs are cheap to repeat (`create-folder` = `reuse`, `gen-alarm-fc` =
`in-sync`, `compile` is idempotent, identical XML = `changed: false` without import). `run --script`
also measures time: every step carries `ms`, the batch carries the total, and `--summary` carries
`slowest[3]`, so there is no need for an external `Measure-Command`.

**Layers — use this order to avoid rework.** Each layer addresses the one above it by name; changing
an upper layer after building a lower one means rebuilding the lower one:

`decisions (0 Portal)` → `naming` → `folder structure` → `data (global DB / tags)` →
`generators` → `compile + audit`

Place the gate (`compile --apply` + `audit`) as the **last steps in the phase batch**, never as a
separate call; this makes it cost zero additional attaches. For a worked example with actual counts
(11 calls instead of 80+).

### 8.3 Shell calls: one batch, a new call only by dependency

**The same arithmetic applies to the shell.** Repository discovery — `git`, `grep`, `sed` over
`docs/` and `src/` — is resent with every call exactly like verb output,
so opening a phase is **one** command, not one per file. Chain the pieces with `;` and label them
(`echo "=== VERBS ==="`), never `&&`: one miss must not kill the batch. Keep the filter (`head`,
`cut`, `grep -v`) on every piece — trading ten calls for one giant dump is worse, because the dump
sticks in context and is resent every turn. Only a step that needs the previous result stays out of
the batch, and there ask for slightly more in a single pass instead of making two narrow ones.

**One shell call, several answers.** A piece earns its place by deciding something. The opening of a
diagnosis is a single call that says which project, which state, and what is already on disk, before
any attach:

```bash
git pull --rebase                                              # always the first piece
echo "=== navi ==="   ; head -20 __navi__.md
echo "=== env ==="    ; tia env                                # no attach, no dialog
echo "=== disk ==="   ; ls -t workspace/*/*.json 2>/dev/null | head -10
```

- **Read by line range, never a whole file.** `__navi__.md` and the NAV INDEX header give the range,
  so `sed -n '120,160p' docs/LIMITES.md` is the read and `cat` of a 650-line document is not. A file
  read in full sticks in the conversation and is resent on every turn that follows.
- **A piece that decides nothing does not enter the batch.** The measure of a good call is questions
  answered per call, not files touched: five filtered pieces answering five questions beat five
  calls, and beat one unfiltered dump that answers the same five and is then paid for forever.
- **A new call is earned by dependency, never by subject.** Pieces with nothing to do with each
  other — `git status`, a doc `grep`, an `ls`, the `param(` line of a macro script — cost less
  together than apart, so "different topic" is not a reason to split. Only a value the previous
  call produced earns a call of its own; where the next branch is already known, the probes for
  both branches ride along, because two 100-byte probes are cheaper than one round trip. Label
  pieces by number (`=== 1 ===`, `=== 2 ===`, `=== 2.1 ===` for a sub-piece) so ten answers
  arriving at once stay attributable, and cap the width of every one of them (`cut -c1-140`) so a
  fat piece cannot truncate the ones behind it. Measured in this repo on 2026-09-02: a session
  spent 14 calls where 5 answered everything, and the resent context of the 9 extra cost more than
  the whole diagnostic battery.
- **Aim the second call, do not repeat the first.** What the batch leaves open is one narrow call
  (`grep -c`, the failing excerpt, one verb), never the same sweep with a wider net.

**How many pieces fit: count bytes, not pieces.** The ceiling is the tool's, the target is the
conversation's. The Bash tool truncates the result at **50 000 chars** (PowerShell at 30 000) — that
is the wall, not the budget, because whatever comes back is resent on every turn that follows. Aim
at **≤ 12 000 chars per call**, which is about **8-12 content pieces** at `head -25 | cut -c1-140`
(measured in this repo: `head -20 __navi__.md` = 2.9 KB, a filtered `grep` over a source file =
3.1 KB, `git log -3` + `git status --short` = 0.2 KB, but `sed -n '93,205p' docs/VERBS.md` alone =
14 KB, over the whole budget in a single piece). Counting pieces (`grep -c`, `wc -c`, `git status
--short`) cost 50-200 chars each, so twenty of those still fit. Three rules keep the batch inside
the budget and cut the follow-up calls the budget would otherwise force:

- **Slice by marker, never by line number.** A line number has to come from a previous call, which
  is the most common way one question becomes three calls. `sed -n '/5\. Varrer/,/6\. Provar/p'`
  and `grep -n PATTERN -B 12 file | grep -E 'case "|PATTERN'` answer *where* and *what* in the same
  piece; `grep -n` followed by `sed -n 'N,Mp'` answers them in two calls. Anchor the marker on text
  that does not change: `- [ ]` becomes `- [x]` the moment the step is done, and the slice silently
  returns nothing.
- **A piece whose size you do not know gets `head -c 400`.** `cat` of a fixture is how a batch hits
  the 50 000-char truncation and loses the pieces that came after it.
- **Count before you sample.** `wc -c`/`grep -c` costs about 50 chars and decides whether the
  excerpt is worth pulling at all — cheaper than pulling it and cheaper than a second call.

RTK rewrites `grep` on this machine (elided lines, a `"` in the pattern matching nothing): the
traps and the bypass live in the onecall skill, `~/.agents/skills/onecall/SKILL.md` § The method, rule 3.

## 9. When `tia` will not run: sessions, the task route, the authorization dialog

`pwsh scripts/tia.ps1 <args>` already resolves all of this. Read this section when a call misroutes,
hangs, or dies on a lock.

A shell born in **session 0** of Windows (service isolation, `UserInteractive=False`) cannot see TIA
Portal and the desktop, which live in **session 1**: `TiaPortal.GetProcesses()` does not enumerate
processes of another session, so `Attach()` returns `No running TIA Portal instance found` even with
the Portal on screen. It is an OS boundary, not a configuration; `--no-ui` does not fix it (it only
swaps the mode error for a whitelist one). An agent shell **may** be born in session 1 (VS Code
running in the user's session), in which case everything runs directly — check with
`(Get-Process -Id $PID).SessionId`.

`Invoke-Tia` (`scripts/_common.ps1`, dot-sourced by every macro) routes: session ≠ 0 runs
`tia.exe` through `cmd.exe` with the output redirected to a temporary file; session 0 goes through the `TiaSmokeRun` task (`LogonType Interactive` = session
1).

**Why through `cmd.exe` and not `& tia.exe` directly (measured 2026-09-07).** The TIA Portal that
Openness starts **inherits the handles of whoever launched `tia.exe`**, and it outlives `tia.exe` by
hours. On the call that *opens* the Portal (`open-project` / `create-project` with no Portal
running), the JSON is printed, `tia.exe` exits — and a caller reading through a **pipe** never sees
EOF: the shell call hangs for as long as the Portal lives, with the project already open on screen
and no result returned. It is the same defect `taskrun.ps1` measured on 2026-08-10 and fixed only on
the session-0 route; the direct route kept `&` until 2026-09-07. Redirecting only `tia.exe`'s stdout
is **not** enough: with `Start-Process -NoNewWindow` the child still inherits the shim's handles, and
the measurement is unambiguous — the shim returned in 18 s while the caller's pipe stayed stuck past
a 100 s timeout (`rc=124`). The route that holds is `cmd.exe` started by **ShellExecute**
(`-WindowStyle Hidden`, no `-NoNewWindow`, no `-Redirect*`): ShellExecute passes no handle at all,
and the `1>`/`2>` of `cmd` hands `tia.exe` a **file** handle, which holds nobody. `stderr` is still
streamed live while the call runs, so `abrindo ... projeto grande leva minutos` still tells
"opening" apart from "stuck". If a call ever hangs again with the project visibly open, this is the
first thing to suspect — and the second is the dialog below. The caller sees no difference — `$LASTEXITCODE`, stdout and stderr hold on both routes.
`TIA_VIA_TASK=1` forces the task route (that is how the session-1 branch is tested);
`TIA_TIMEOUT` is in seconds (default 600).

The task protocol, if you ever need it by hand: `workspace/taskio/cmd.json` receives
`{"id":"<run>","args":[...]}` (or a bare array `["doctor"]`, the legacy form) →
`Start-ScheduledTask -TaskName TiaSmokeRun` → poll for `exit-<run>.txt`; output lands in
`out-<run>.txt` / `err-<run>.txt` (stdout and stderr **separate**; without `id` the names are
`out.txt`/`err.txt`/`exit.txt`). A unique name per round is mandatory: a verb that starts the Portal
leaves the inherited output-file handle open for as long as the Portal lives. The runner is
`scripts/taskrun.ps1`; it needs no interactive window opened by the user (`scripts/smokeloop.ps1` is
an alternative route on the same protocol, useful only to watch output live). The Portal dies with
the task only when the task **started** it (it sits in that process tree); a Portal opened by hand
survives.

**Since 2026-09-21 the task starts `pwsh` under `conhost.exe --headless`, so no console window
appears in session 1** (before that one blinked on every call; `-WindowStyle Hidden` and
`window=hidden` only hide it after it is created). Rerun `setup-tasks.ps1` (or `init.ps1`) on a machine
registered earlier. The window settings below apply only to a task registered without `--headless`.
Before that change the window reopened
where it was left. Nothing to configure: `taskrun.ps1` writes the geometry to
`workspace/taskio/console-rect.txt` (state, not configuration) and reads it back on the next call.
Before that it always returned to the host's default position, because Windows stores console
position **per shortcut** and the task does not run from one.

To **opt out** of that behavior there is `workspace/console.json` (local, gitignored; template in
`docs/examples/console.json`): `window` = `default` (the old behavior) · `remember` (the default) ·
`hidden` · `"X,Y,W,H"` in pixels; `show` = `none` (the default) · `command` (prints the command line
before running) · `all` (also prints stdout/stderr and `exit=N` at the end).

**`show` stays at `none` for a reason: a console with QuickEdit — the Windows default — blocks
whoever writes to it while a mouse selection exists.** One click on the window would hang the runner,
and with it the `busy.lock` and the next call. Turning on `command`/`all` is accepting that risk; the
real output is always in `workspace/taskio/out-<id>.txt`.

End-of-run work (printing output, storing the geometry) happens **before** `exit-<id>.txt`. The
client only releases `busy.lock` once the task has actually stopped (`_common.ps1`), so a runner
still working after the end signal leaves the lock held and the next call dies with
`outra chamada tia em andamento` until the orphan collector — which since 2026-08-24 requires the
task **stopped** plus 30 s of lock, not the 600 s of the timeout: the strong witness is the task, and
mtime only covers the window between creating the lock and `Start-ScheduledTask` picking it up. The
`finally` waits up to 5 s for the task to stop before deciding (2026-08-24): `exit-<id>.txt` appears
while the task is still shutting down, `State` read at that instant said `Running`, and the lock
stayed held for the collector's 600 s — the next call died for nothing. On a real timeout the task
keeps running far beyond those 5 s and the lock stays held, which is what protects the live Openness
session. For the same reason there is no "keep the window open N seconds".

**`EngineeringSecurityException` plus `The operation has timed out` is the modal authorization
dialog waiting for a click on screen, not a failure.** Since 2026-09-25 `whitelist.ps1` writes
the entry the dialog's own "allow" writes — `HKLM\SOFTWARE\Siemens\Automation\Openness\AllowList\tia.exe\Entry (N)`
(`Path`, `DateModified` UTC, `FileHash` SHA-256 Base64) — and an open Portal honors it without the
dialog (measured with two rebuilds). The version key `<ver>\Whitelist\tia.exe` alone does **not**
stop the dialog on an open Portal. On V21 the AllowList entry alone is enough (measured 2026-10-18);
V19/V20 need an entry under `<ver>.0\Whitelist\tia.exe` too (2026-10-19, C21), so when another account's
existing exe owns the `Entry` slot, `whitelist.ps1` leaves it untouched and writes ours as `Entry (N)`. So the dialog now means the AllowList step did not run (whitelist
not current: `init.ps1 -Check`). If the user clicked OK after the verb blew
its timeout, **run the same verb again before reporting a failure**.

A stale whitelist is also an `EngineeringSecurityException`. Redo it with `pwsh scripts\init.ps1`
(one UAC, which the user approves). There is no silent `TiaWhitelist-<id>` task on a customer install
since A340 (2026-12-05): its elevated `pwsh` inherited the user's environment and module path. On a
developer machine that set `TIA_WHITELIST_TASK=1` before `init`, `rebuild.ps1` starts that task.

**Task names are per account and checkout (C22, 2026-10-19).** `TiaWhitelist`, `TiaSmokeRun` and
`TiaSimHost` carry a `-<id>` suffix, 8 hex digits of SHA-256 over the account SID and the real
checkout path (`runtime.ps1 Get-TiaTaskName`); the protected copy lives in
`%ProgramData%\tia-cli\<id>\whitelist.ps1`. The global names let the last account to run `init`
take the other's tasks, and an old folder's `uninstall.ps1` removed the new one's. `init` drops a
pre-C22 global task only when this account owns it and its action points into this checkout;
`uninstall.ps1` removes only this checkout's items and leaves `workspace\uninstalled`, after which
the shim refuses to run from that folder (JSON exit 2 naming the active `TIA_CLI_HOME`).

## 10. Reference: read from the repository, do not infer

| Need | Where |
|---|---|
| install, update, move or recover the CLI | `references/installation.md` — W10/W11 and V19–V21 runbook covering source/release, multiple majors, and agent hosts |
| signatures of all 388 verbs | `docs/VERBS.md` (~90 lines, generated from the help) |
| **what to study before acting** | `python scripts/tia-help.py --study "topic"` — first stop for every engineering task; runs with the Portal closed |
| **cost, edge case and measured trap of a verb** | `docs/OPERACAO.md` — 11 sections with a NAV INDEX; read the section, not the file. **Check here before saying a verb cannot do X**: nearly every refusal is documented with the measurement behind it |
| **what the API does NOT do** | `docs/LIMITES.md` — API limit vs. repository decision vs. missing DLL, each with evidence and an exit path. **Read before probing an API that "should exist."** |
| official Siemens guidance and free libraries | `docs/GUIA-SIEMENS.md` (SIOS entry IDs and where house rules are stricter) |
| house rules for PLC code (R1–R9) | `docs/BOAS-PRATICAS.md` — the acceptance is `audit` plus R1–R9, not compiling |
| WinCC Unified screens, HMI Engine, and Dynamic SVGs | `docs/BOAS-TELAS.md` (ISA-101 S1–S9) + `docs/topicos/telas-unified.md` + `docs/examples/plant-hmi.yaml` + `docs/examples/svghmi-tank/` |
| domains known by `--study` | `docs/study-map.json` — a new domain is one more object there; no code changes |
| **an exception you just hit** | `python scripts/tia-help.py --error "<message>"` — curated map (`docs/error-map.json`) of cause and way out. Offline, no service. **Check here before searching the web** — the Siemens forum body is not readable by fetch (`docs/LIMITES.md`, Pesquisa na web) |
| an exact Openness API signature | `python scripts/tia-help.py --sdk "term"` — 31,448 members from the IntelliSense XML of 14 assemblies; searches summary bodies |
| how the Openness API behaves | `python scripts/tia-help.py --search "term"` — 45,518 official F1 help topics, 1,083 of them Openness |
| developing this repository (build, tests, commits) | `CLAUDE.md` — repo rules, not CLI operation |
