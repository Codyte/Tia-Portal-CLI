---
name: tia
description: Drive Siemens TIA Portal (V19–V21, S7-1500/S7-1200, WinCC, 392 verbs) via JSON CLI `tia`. Use for `.ap19/.ap20/.ap21/.al21`, blocks, tags, HMI, or `tia init`.
allowed-tools: Bash(tia diag:*) Bash(tia capabilities:*)
---

> **Reference mirror** — Operating manual shipped inside the official Tia-Portal-CLI installer package (https://startautomation.com.br/tia-portal-cli/). Do not run commands from this showcase repository without installing Tia-Portal-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L15     292B  tia — TIA Portal Openness CLI -->
<!--   L21     739B  Families -->
<!--   L28     572B  Invariants -->
<!--   L36     762B  Feedback loop (`tia feedback`) -->
<!-- ======================= END NAV INDEX ======================= -->

# tia — TIA Portal Openness CLI

Start: `tia diag --brief` (Ring 0: `version`, `portals`, `license`, `readyWorkers`, `home`).
Call `tia` on PATH or `pwsh "$env:TIA_CLI_HOME\scripts\tia.ps1"`, never `tia.exe`.
Manual: `AGENTS.md`, `references/agent-guide.md` (`Get-Content` + `NAV INDEX`).

## Families

- Prefer `codyte` MCP or `tia capabilities --search "<q>"` -> `tia help <verb> --schema` (`< 2 KB`); no `--select` on `help`/`run --check`.
- **Ring 0:** `diag`, `env`, `capabilities`, `licenses`, `changelog`, `feedback`, `index-project`, `trace-index`, `rules-check`, `io-manifest`, `diff-simaticml`, `diff-textlist`, `check-scl-refactor`, `audit-drive-chain`, `decode-profidrive`, `textlist-classic`, `merge-hmi-tags`, `patch-screen-classic`, `export-doc --dir`, `support-bundle`, `rt-*`, `ua-*`, `web-*`.
- **Ring 1:** blocks, DB/UDT, tags, HW/IO, drives, Safety, WinCC Unified/Classic (`export-hmi-object --kind textlist`, `export-textlists`), `run --check --two-phase`, `compile`, `audit`.
- **Ring 2:** `sim-host.ps1`.

## Invariants

- Dry-run default; check ring & authorized task scope before `next`/`--apply`. Never parallelize Ring 1.
- PowerShell: `--select 'version,runtimeCompatible'`. Two-phase: `--atomic` then `compile`+`save-project`+`audit`.
- States: `preview` -> `rehearsed` -> `applied in memory` -> `compiled` -> `saved locally` -> `checked-in`.
- WinCC Classic/Comfort: `docs/examples/receitas/8-wincc-classic.steps`. Docs: `references/agent-guide.md`, `docs/VERBS.md`, `docs/OPERACAO.md`, `docs/LIMITES.md`, `references/installation.md`.

<!-- BEGIN START-CLI FEEDBACK -->
## Feedback loop (`tia feedback`)

Log real CLI bugs, gaps, and workarounds in `workspace/feedback.md` while working, never agent typos, never interrupting. At the end of a block offer to send. When the user asks to send feedback (also from the trial e-mail): run `tia feedback --draft --apply` (or `--draft` alone to preview read-only), read the draft, drop false positives, add the user's own opinion in `## O`, then run `tia feedback --file workspace/feedback.md --archive --apply`. The request is the approval, unless the user asked to read it first: then show the preview text and wait. For one remark use `tia feedback --note "..."`. Never invent an opinion for the user; ask for it in one short question if they gave none.
<!-- END START-CLI FEEDBACK -->
