<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L6       40K  Cobertura por verbo: o que foi provado no Portal -->
<!-- ======================= END NAV INDEX ======================= -->

# Cobertura por verbo: o que foi provado no Portal

Gerado por o script da casa `verb-coverage.py`, não editar à mão. Uma linha por verbo dos 372 help lines de `docs/VERBS.md` (371 verbos; dois têm duas linhas).

| Status | Verbos | Significado |
|---|---|---|
| live-V21 | 301 | rodou com sucesso num TIA Portal V21 real (escrita: com `--apply`) |
| live-V21-dry | 52 | verbo de escrita que rodou no V21 só em simulação (sem `--apply`) |
| live-V19 | 43 | rodou num TIA Portal V19 real |
| live-V20 | 41 | rodou num TIA Portal V20 real |
| offline-only | 9 | só coberto por teste offline, sem Portal |
| never-run | 9 | nenhuma evidência registrada (pode ter rodado antes da telemetria: não prometer) |

**V19 e V20:** um lote de leitura (`docs/examples/receitas/7-leitura-cobertura.steps`) e a montagem do fixture rodaram num projeto novo de cada major (2026-10-19, C18); `docs/comercial/live-evidence.json` guarda os verbos aprovados e os que a API da major recusa. Verbo sem `live-V19`/`live-V20` não tem evidência própria nela.

Evidência: telemetria local da máquina V21 de desenvolvimento (contagens, sem conteúdo), custos medidos em `docs/OPERACAO.md`, notas de campo V19 e testes offline. A telemetria começa em 2026-09-16; trabalho ao vivo anterior a essa data só conta se `OPERACAO.md` o registrar, então a tabela subestima, não superestima.

| Verbo | Status | Evidência |
|---|---|---|
| `add-call` | live-V21 | telemetria V21: 88 chamadas ok, 81 com --apply, última 2026-10-09; docs/OPERACAO.md:689 |
| `add-connection` | live-V21 | telemetria V21: 71 chamadas ok, 46 com --apply, última 2026-10-05 |
| `add-db-member` | live-V21 | telemetria V21: 31 chamadas ok, 26 com --apply, última 2026-10-09; docs/OPERACAO.md:228 |
| `add-device` | live-V21 + live-V19 + live-V20 | telemetria V21: 238 chamadas ok, 221 com --apply, última 2026-11-14; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `add-device-group` | live-V21 | telemetria V21: 37 chamadas ok, 24 com --apply, última 2026-10-04 |
| `add-fb-param` | live-V21 | telemetria V21: 16 chamadas ok, 12 com --apply, última 2026-09-27 |
| `add-hmi-tag` | live-V21-dry | telemetria V21: 2 chamadas ok, 0 com --apply, última 2026-12-03 |
| `add-mapping-entry` | live-V21 | telemetria V21: 8 chamadas ok, 4 com --apply, última 2026-09-15 |
| `add-master-copy` | live-V21 | telemetria V21: 33 chamadas ok, 21 com --apply, última 2026-10-05 |
| `add-project-to-server` | never-run | nenhuma |
| `add-source` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `add-tag` | live-V21 | telemetria V21: 261 chamadas ok, 198 com --apply, última 2026-10-18 |
| `add-unified-item` | live-V21 | telemetria V21: 76 chamadas ok, 65 com --apply, última 2026-11-26 |
| `add-unified-object` | live-V21 | telemetria V21: 121 chamadas ok, 115 com --apply, última regressao- |
| `add-unified-tag` | live-V21 | telemetria V21: 113 chamadas ok, 103 com --apply, última regressao- |
| `add-workspace` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `add-workspace-object` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `archive-project` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `assign-process-image` | live-V21 | telemetria V21: 12 chamadas ok, 4 com --apply, última 2026-09-27 |
| `audit` | live-V21 + live-V19 + live-V20 | telemetria V21: 56 chamadas ok, última regressao-; docs/OPERACAO.md:138; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `audit-drive-chain` | live-V21 | telemetria V21: 1 chamadas ok, última 2026-12-03 |
| `audit-screen` | live-V21 | telemetria V21: 184 chamadas ok, última regressao- |
| `capabilities` | live-V21 | telemetria V21: 13 chamadas ok, última 2026-12-03 |
| `check-scl-refactor` | live-V21 | telemetria V21: 1 chamadas ok, última 2026-12-03 |
| `checksum` | live-V21 | telemetria V21: 18 chamadas ok, última regressao- |
| `clone` | live-V21 | telemetria V21: 139 chamadas ok, 134 com --apply, última 2026-10-03; docs/OPERACAO.md:369 |
| `close-project` | live-V21 | telemetria V21: 148 chamadas ok, última 2026-12-03 |
| `commit-session` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `compare-library` | live-V21 | telemetria V21: 9 chamadas ok, última regressao- |
| `compare-software` | live-V21 | telemetria V21: 5 chamadas ok, última 2026-09-27 |
| `compare-type` | live-V21 | telemetria V21: 16 chamadas ok, última regressao- |
| `compile` | live-V21 + live-V19 + live-V20 | telemetria V21: 437 chamadas ok, 395 com --apply, última 2026-11-28; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `connect-motion-hw` | live-V21 | telemetria V21: 14 chamadas ok, 5 com --apply, última 2026-09-27 |
| `connect-port` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `connect-subnet` | live-V21 | telemetria V21: 204 chamadas ok, 195 com --apply, última 2026-10-04; docs/OPERACAO.md:279 |
| `copy-project-type` | live-V21 | telemetria V21: 42 chamadas ok, 24 com --apply, última 2026-10-12 |
| `copy-screen-items` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `create-folder` | live-V21 | telemetria V21: 48 chamadas ok, 39 com --apply, última 2026-10-18 |
| `create-instance-db` | live-V21 + live-V19 + live-V20 | telemetria V21: 257 chamadas ok, 238 com --apply, última 2026-10-19; docs/OPERACAO.md:376; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `create-library` | live-V21 | telemetria V21: 6 chamadas ok, 2 com --apply, última 2026-10-05 |
| `create-library-doc` | live-V21 | telemetria V21: 6 chamadas ok, 2 com --apply, última 2026-09-27 |
| `create-motion` | live-V21 | telemetria V21: 20 chamadas ok, 14 com --apply, última 2026-09-28 |
| `create-prodiag-fb` | live-V21 | telemetria V21: 6 chamadas ok, 2 com --apply, última 2026-09-27 |
| `create-project` | live-V21 + live-V19 + live-V20 | telemetria V21: 55 chamadas ok, última 2026-11-26; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `create-safety-group` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `create-safety-test` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `create-session` | never-run | nenhuma |
| `create-tag-table` | live-V21 | telemetria V21: 43 chamadas ok, 31 com --apply, última 2026-10-17 |
| `create-unified-screen` | live-V21 | telemetria V21: 37 chamadas ok, 24 com --apply, última regressao- |
| `create-unit` | live-V21 | telemetria V21: 21 chamadas ok, 10 com --apply, última 2026-09-27 |
| `custom-identity` | live-V21-dry | telemetria V21: 10 chamadas ok, 0 com --apply, última 2026-12-03 |
| `db-snapshot` | live-V21 | telemetria V21: 9 chamadas ok, 1 com --apply, última 2026-09-28 |
| `db-snapshot-diff` | never-run | nenhuma |
| `decode-profidrive` | live-V21 | telemetria V21: 1 chamadas ok, última 2026-12-02 |
| `delete-block` | live-V21 | telemetria V21: 193 chamadas ok, 182 com --apply, última 2026-10-17 |
| `delete-connection` | live-V21 | telemetria V21: 48 chamadas ok, 43 com --apply, última 2026-09-27 |
| `delete-db-member` | live-V21 | telemetria V21: 16 chamadas ok, 12 com --apply, última 2026-09-27 |
| `delete-device` | live-V21 | telemetria V21: 52 chamadas ok, 47 com --apply, última 2026-09-29 |
| `delete-device-group` | live-V21 | telemetria V21: 12 chamadas ok, 8 com --apply, última 2026-09-27 |
| `delete-dynamization` | live-V21 | telemetria V21: 11 chamadas ok, 5 com --apply, última 2026-09-27 |
| `delete-fb-param` | live-V21 | telemetria V21: 16 chamadas ok, 12 com --apply, última 2026-09-27 |
| `delete-folder` | live-V21 | telemetria V21: 30 chamadas ok, 24 com --apply, última 2026-10-18 |
| `delete-hmi-object` | live-V21 | telemetria V21: 9 chamadas ok, 3 com --apply, última 2026-09-27 |
| `delete-hmi-script` | live-V21 | telemetria V21: 10 chamadas ok, 3 com --apply, última 2026-09-27 |
| `delete-hmi-tag-folder` | live-V21 | telemetria V21: 5 chamadas ok, 1 com --apply, última 2026-11-26 |
| `delete-mapping-entry` | live-V21 | telemetria V21: 10 chamadas ok, 4 com --apply, última 2026-09-27 |
| `delete-master-copy` | live-V21 | telemetria V21: 17 chamadas ok, 11 com --apply, última 2026-10-12 |
| `delete-motion` | live-V21 | telemetria V21: 17 chamadas ok, 13 com --apply, última 2026-09-27 |
| `delete-network` | live-V21 | telemetria V21: 9 chamadas ok, 5 com --apply, última 2026-09-27 |
| `delete-opcua` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `delete-opcua-user` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `delete-project` | live-V21 + live-V19 + live-V20 | telemetria V21: 26 chamadas ok, 22 com --apply, última 2026-11-26; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `delete-project-type` | live-V21 | telemetria V21: 21 chamadas ok, 11 com --apply, última 2026-10-12 |
| `delete-safety-group` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `delete-safety-test` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `delete-screen` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `delete-screen-part` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `delete-session` | never-run | nenhuma |
| `delete-source` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `delete-tag` | live-V21 | telemetria V21: 15 chamadas ok, 11 com --apply, última 2026-09-27 |
| `delete-tag-table` | live-V21 | telemetria V21: 22 chamadas ok, 14 com --apply, última 2026-10-04; docs/OPERACAO.md:602 |
| `delete-telecontrol-point` | live-V21 | telemetria V21: 6 chamadas ok, 2 com --apply, última 2026-09-27 |
| `delete-type` | live-V21 | telemetria V21: 15 chamadas ok, 9 com --apply, última 2026-10-12 |
| `delete-type-version` | live-V21 | telemetria V21: 12 chamadas ok, 4 com --apply, última 2026-09-27 |
| `delete-unified-item` | live-V21 | telemetria V21: 6 chamadas ok, 4 com --apply, última 2026-09-27 |
| `delete-unified-object` | live-V21 | telemetria V21: 8 chamadas ok, 5 com --apply, última 2026-10-13 |
| `delete-unified-screen` | live-V21 | telemetria V21: 112 chamadas ok, 104 com --apply, última 2026-10-15 |
| `delete-unified-tag` | live-V21 | telemetria V21: 9 chamadas ok, 7 com --apply, última 2026-09-27 |
| `delete-unit` | live-V21 | telemetria V21: 16 chamadas ok, 8 com --apply, última 2026-09-27 |
| `delete-watch-table` | live-V21 | telemetria V21: 19 chamadas ok, 11 com --apply, última 2026-09-27 |
| `delete-webserver-user` | live-V21 | telemetria V21: 14 chamadas ok, 5 com --apply, última 2026-09-27 |
| `delete-workspace` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `diag` | live-V21 | telemetria V21: 23 chamadas ok, última 2026-12-03 |
| `diff-block` | live-V21 | telemetria V21: 5 chamadas ok, última regressao- |
| `diff-simaticml` | live-V21 | telemetria V21: 2 chamadas ok, última 2026-12-03 |
| `diff-textlist` | live-V21 | telemetria V21: 1 chamadas ok, última 2026-12-03 |
| `discard-type-version` | live-V21 | telemetria V21: 12 chamadas ok, 4 com --apply, última 2026-09-27 |
| `disconnect-port` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `doctor` | live-V21 + live-V19 + live-V20 | telemetria V21: 18 chamadas ok, última regressao-; references/FIELD-NOTES.md (2026-08-24 e 2026-09-09, w10-v19-a: `ok: true` num projeto de teste); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `download` | live-V21 | telemetria V21: 45 chamadas ok, 36 com --apply, última 2026-10-04 |
| `edit-call-pin` | live-V21 | telemetria V21: 4 chamadas ok, 2 com --apply, última 2026-12-03 |
| `edit-db-member` | live-V21 | telemetria V21: 16 chamadas ok, 12 com --apply, última 2026-09-27 |
| `edit-type-version` | live-V21 | telemetria V21: 16 chamadas ok, 8 com --apply, última 2026-09-27 |
| `env` | live-V21 + live-V19 | telemetria V21: 203 chamadas ok, última 2026-11-28; docs/OPERACAO.md:110; references/FIELD-NOTES.md (2026-09-09, w10-v19-a) |
| `explain-block` | live-V21 + live-V19 + live-V20 | telemetria V21: 87 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `export-alarm-classes` | live-V21 | telemetria V21: 20 chamadas ok, última regressao-; docs/OPERACAO.md:591 |
| `export-alarm-texts` | live-V21 | telemetria V21: 3 chamadas ok, última 2026-09-18 |
| `export-block` | live-V21 + live-V19 + live-V20 | telemetria V21: 40 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `export-cam` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-27 |
| `export-card-config` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-27 |
| `export-cax` | live-V21 + live-V19 | telemetria V21: 2 chamadas ok, última 2026-09-16; docs/OPERACAO.md:626; quatro HMIs omitidos reproduzidos, 2026-09-11 |
| `export-doc` | live-V21 | telemetria V21: 6 chamadas ok, última regressao- |
| `export-drive-safety-report` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `export-gsd` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-27 |
| `export-hmi-object` | live-V21 | telemetria V21: 11 chamadas ok, última regressao- |
| `export-hmi-script` | live-V21 | telemetria V21: 13 chamadas ok, última regressao- |
| `export-hmi-tags` | live-V21 | telemetria V21: 28 chamadas ok, última regressao- |
| `export-interpreter` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-27 |
| `export-library-doc` | live-V21 | telemetria V21: 9 chamadas ok, 3 com --apply, última 2026-10-10 |
| `export-motion` | live-V21 | telemetria V21: 27 chamadas ok, última 2026-09-27 |
| `export-opcua` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-27 |
| `export-opcua-ml` | live-V21 | telemetria V21: 9 chamadas ok, última 2026-09-27 |
| `export-project-texts` | live-V21 | telemetria V21: 17 chamadas ok, última regressao- |
| `export-resource-assignment` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `export-safety-printout` | live-V21 | telemetria V21: 19 chamadas ok, última regressao- |
| `export-safety-test-report` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-27 |
| `export-screen` | live-V21 | telemetria V21: 88 chamadas ok, última regressao- |
| `export-screen-part` | live-V21 | telemetria V21: 34 chamadas ok, última regressao-; docs/OPERACAO.md:584 |
| `export-supervisions` | live-V21 | telemetria V21: 9 chamadas ok, última 2026-09-27 |
| `export-sysdiag-settings` | live-V21 | telemetria V21: 12 chamadas ok, última 2026-09-27 |
| `export-tags` | live-V21 | telemetria V21: 6 chamadas ok, última regressao- |
| `export-telecontrol-points` | live-V21 | telemetria V21: 5 chamadas ok, última 2026-09-26 |
| `export-textlists` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-12-03 |
| `export-type` | live-V21 | telemetria V21: 43 chamadas ok, última regressao- |
| `export-unified` | live-V21 | telemetria V21: 12 chamadas ok, última 2026-09-15 |
| `export-unified-screen` | live-V21 | telemetria V21: 126 chamadas ok, última 2026-11-26 |
| `feedback` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-12-03 |
| `find` | live-V21 + live-V19 + live-V20 | telemetria V21: 190 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `find-hmi-tag` | live-V21 | telemetria V21: 6 chamadas ok, última 2026-12-03 |
| `find-module-types` | live-V21 | telemetria V21: 19 chamadas ok, última regressao- |
| `fingerprint` | live-V21 | telemetria V21: 25 chamadas ok, última regressao- |
| `fingerprint-station` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-26 |
| `free-memory` | live-V21 | telemetria V21: 13 chamadas ok, última regressao- |
| `gen-alarm-fc` | live-V21 | telemetria V21: 25 chamadas ok, 12 com --apply, última 2026-10-12; docs/OPERACAO.md:219 |
| `gen-fault-ob` | live-V21 | telemetria V21: 24 chamadas ok, 15 com --apply, última 2026-10-04 |
| `gen-profinet` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `gen-source` | live-V21 + live-V19 + live-V20 | telemetria V21: 68 chamadas ok, última 2026-09-27; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `generate-loadable` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-09-27 |
| `generate-safety-baseid` | live-V21 | telemetria V21: 14 chamadas ok, 4 com --apply, última 2026-09-27 |
| `go-offline` | live-V21 | telemetria V21: 43 chamadas ok, 34 com --apply, última 2026-10-14 |
| `go-online` | live-V21 | telemetria V21: 44 chamadas ok, 37 com --apply, última 2026-10-19 |
| `help` | live-V21 | telemetria V21: 168 chamadas ok, última 2026-12-03 |
| `hmi-tree` | live-V21 | telemetria V21: 5 chamadas ok, última regressao- |
| `import-alarm-classes` | live-V21 | telemetria V21: 26 chamadas ok, 5 com --apply, última 2026-09-27 |
| `import-alarm-texts` | live-V21 | telemetria V21: 10 chamadas ok, 3 com --apply, última 2026-09-27 |
| `import-block` | live-V21 | telemetria V21: 24 chamadas ok, 20 com --apply, última 2026-10-04 |
| `import-cam` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `import-cax` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `import-doc` | live-V21 | telemetria V21: 10 chamadas ok, 4 com --apply, última 2026-09-27 |
| `import-hmi-object` | live-V21 | telemetria V21: 9 chamadas ok, 3 com --apply, última 2026-09-25 |
| `import-hmi-script` | live-V21 | telemetria V21: 10 chamadas ok, 3 com --apply, última 2026-09-27 |
| `import-hmi-tags` | live-V21 | telemetria V21: 21 chamadas ok, 11 com --apply, última 2026-11-27 |
| `import-interpreter` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `import-ladder` | live-V21 | telemetria V21: 222 chamadas ok, 179 com --apply, última 2026-10-09 |
| `import-library-type` | live-V21 | telemetria V21: 7 chamadas ok, 2 com --apply, última 2026-09-27 |
| `import-master-copy` | live-V21 | telemetria V21: 8 chamadas ok, 3 com --apply, última 2026-10-05 |
| `import-motion` | live-V21 | telemetria V21: 28 chamadas ok, 12 com --apply, última 2026-09-27 |
| `import-opcua` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `import-project-texts` | live-V21 | telemetria V21: 14 chamadas ok, 4 com --apply, última 2026-09-27 |
| `import-project-type` | live-V21 | telemetria V21: 24 chamadas ok, 14 com --apply, última 2026-09-27 |
| `import-screen` | live-V21 | telemetria V21: 7 chamadas ok, 1 com --apply, última 2026-12-03 |
| `import-screen-part` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `import-source` | live-V21 + live-V19 + live-V20 | telemetria V21: 232 chamadas ok, 182 com --apply, última 2026-10-19; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `import-supervisions` | live-V21 | telemetria V21: 14 chamadas ok, 4 com --apply, última 2026-09-27 |
| `import-sysdiag-settings` | live-V21 | telemetria V21: 9 chamadas ok, 3 com --apply, última 2026-09-27 |
| `import-tags` | live-V21 | telemetria V21: 21 chamadas ok, 16 com --apply, última 2026-09-27 |
| `import-telecontrol-points` | live-V21 | telemetria V21: 6 chamadas ok, 1 com --apply, última 2026-09-27 |
| `import-textlists` | live-V21 | telemetria V21: 11 chamadas ok, 2 com --apply, última 2026-12-03 |
| `import-type` | live-V21 | telemetria V21: 14 chamadas ok, 5 com --apply, última 2026-10-12 |
| `import-unified` | live-V21 | telemetria V21: 14 chamadas ok, 5 com --apply, última 2026-09-27 |
| `import-unified-screen` | live-V21 | telemetria V21: 137 chamadas ok, 122 com --apply, última 2026-11-26 |
| `index-project` | live-V21 | telemetria V21: 1 chamadas ok, 1 com --apply, última 2026-12-03 |
| `info` | live-V21 + live-V19 + live-V20 | telemetria V21: 681 chamadas ok, última regressao-; docs/OPERACAO.md:118; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `init` | live-V21 | docs/OPERACAO.md:95 |
| `insert-telegram` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `install-tech-extension` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `kb` | live-V21 | telemetria V21: 3 chamadas ok, última 2026-10-16 |
| `lib-harmonize-project` | live-V21 | telemetria V21: 14 chamadas ok, 4 com --apply, última 2026-09-27 |
| `lib-update-check` | live-V21 | telemetria V21: 4 chamadas ok, última regressao- |
| `lib-update-project` | live-V21-dry | telemetria V21: 12 chamadas ok, 0 com --apply, última 2026-12-03 |
| `licenses` | live-V21 | telemetria V21: 15 chamadas ok, última 2026-12-01 |
| `list-alarm-textlists` | live-V21 + live-V19 + live-V20 | telemetria V21: 20 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-attrs` | live-V21 | telemetria V21: 95 chamadas ok, última regressao- |
| `list-axis-hw-conn` | live-V21 | telemetria V21: 16 chamadas ok, última regressao- |
| `list-blocks` | live-V21 + live-V19 + live-V20 | telemetria V21: 76 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-catalog` | live-V21 + live-V19 + live-V20 | telemetria V21: 68 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-certificates` | live-V21 | telemetria V21: 13 chamadas ok, última regressao- |
| `list-channels` | live-V21 + live-V19 + live-V20 | telemetria V21: 24 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-connections` | live-V21 | telemetria V21: 76 chamadas ok, última regressao- |
| `list-db-members` | live-V21 + live-V19 + live-V20 | telemetria V21: 29 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-device-groups` | live-V21 + live-V19 + live-V20 | telemetria V21: 27 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-device-rights` | live-V21 | telemetria V21: 19 chamadas ok, última regressao- |
| `list-devices` | live-V21 + live-V19 + live-V20 | telemetria V21: 36 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-drive-fi` | live-V21 | telemetria V21: 6 chamadas ok, última regressao- |
| `list-drive-modules` | live-V21 | telemetria V21: 4 chamadas ok, última regressao- |
| `list-drive-params` | live-V21 | telemetria V21: 5 chamadas ok, última regressao- |
| `list-drive-projection` | live-V21 | telemetria V21: 3 chamadas ok, última 2026-09-26 |
| `list-drive-safety-tests` | live-V21 | telemetria V21: 4 chamadas ok, última regressao- |
| `list-dynamizations` | live-V21 | telemetria V21: 24 chamadas ok, última 2026-09-15 |
| `list-force-tables` | live-V21 + live-V19 + live-V20 | telemetria V21: 29 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-gsd` | live-V21 | telemetria V21: 6 chamadas ok, última regressao- |
| `list-hmi` | live-V21 | telemetria V21: 23 chamadas ok, última regressao- |
| `list-hmi-scripts` | live-V21 | telemetria V21: 12 chamadas ok, última regressao- |
| `list-interface` | live-V21 + live-V19 + live-V20 | telemetria V21: 79 chamadas ok, última regressao-; docs/OPERACAO.md:611; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-io-map` | live-V21 + live-V19 + live-V20 | telemetria V21: 27 chamadas ok, última regressao-; docs/OPERACAO.md:40; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-library` | live-V21 | telemetria V21: 26 chamadas ok, última regressao- |
| `list-markings` | never-run | nenhuma |
| `list-motion` | live-V21 + live-V19 + live-V20 | telemetria V21: 52 chamadas ok, última regressao-; docs/OPERACAO.md:359; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-mrp` | live-V21 | telemetria V21: 5 chamadas ok, última regressao- |
| `list-net` | live-V21 | telemetria V21: 28 chamadas ok, última regressao-; docs/OPERACAO.md:60 |
| `list-online-targets` | live-V21 | telemetria V21: 16 chamadas ok, última regressao- |
| `list-opcua` | live-V21 + live-V19 + live-V20 | telemetria V21: 10 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-opcua-access` | offline-only | teste offline |
| `list-opcua-users` | live-V21 | telemetria V21: 17 chamadas ok, última regressao- |
| `list-plc-access` | live-V21 + live-V19 + live-V20 | telemetria V21: 47 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-portal-settings` | live-V21 | telemetria V21: 8 chamadas ok, última regressao- |
| `list-ports` | live-V21 | telemetria V21: 11 chamadas ok, última regressao- |
| `list-process-image` | live-V21 + live-V19 + live-V20 | telemetria V21: 18 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-project-library` | live-V21 | telemetria V21: 92 chamadas ok, última regressao- |
| `list-project-roles` | live-V21 | telemetria V21: 10 chamadas ok, última regressao- |
| `list-project-users` | live-V21 | telemetria V21: 15 chamadas ok, última regressao- |
| `list-protection` | live-V21 + live-V19 + live-V20 | telemetria V21: 30 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-safety-groups` | live-V21 | telemetria V21: 7 chamadas ok, última regressao- |
| `list-safety-tests` | live-V21 | telemetria V21: 4 chamadas ok, última regressao- |
| `list-screen-items` | live-V21 | telemetria V21: 5 chamadas ok, última regressao- |
| `list-screen-parts` | live-V21 | telemetria V21: 17 chamadas ok, última regressao- |
| `list-server-groups` | never-run | nenhuma |
| `list-server-projects` | never-run | nenhuma |
| `list-servers` | live-V21 | telemetria V21: 1 chamadas ok, última 2026-09-21 |
| `list-simple-webserver-users` | live-V21 | telemetria V21: 2 chamadas ok, última 2026-09-26 |
| `list-sources` | live-V21 + live-V19 + live-V20 | telemetria V21: 9 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-supervisions` | live-V21 + live-V19 + live-V20 | telemetria V21: 12 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-syslog` | live-V21 | telemetria V21: 9 chamadas ok, última regressao- |
| `list-system-blocks` | live-V21 + live-V19 + live-V20 | telemetria V21: 5 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-system-types` | live-V21 + live-V19 + live-V20 | telemetria V21: 5 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-tags` | live-V21 + live-V19 + live-V20 | telemetria V21: 26 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-tech-extensions` | live-V21 | telemetria V21: 6 chamadas ok, última regressao- |
| `list-telecontrol-points` | live-V21 | telemetria V21: 5 chamadas ok, última 2026-09-26 |
| `list-telegrams` | live-V21 | telemetria V21: 6 chamadas ok, última regressao- |
| `list-text-categories` | live-V21 | telemetria V21: 14 chamadas ok, última regressao- |
| `list-transfer-areas` | live-V21 | telemetria V21: 15 chamadas ok, última regressao- |
| `list-type-instances` | live-V21 | telemetria V21: 25 chamadas ok, última regressao- |
| `list-types` | live-V21 + live-V19 + live-V20 | telemetria V21: 11 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-unified-items` | live-V21 | telemetria V21: 27 chamadas ok, última 2026-10-15 |
| `list-unified-objects` | live-V21 | telemetria V21: 42 chamadas ok, última 2026-12-03 |
| `list-unified-tags` | live-V21 | telemetria V21: 50 chamadas ok, última 2026-12-03 |
| `list-units` | live-V21 + live-V19 + live-V20 | telemetria V21: 29 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-watch-tables` | live-V21 + live-V19 + live-V20 | telemetria V21: 18 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `list-web-pages` | live-V21 | telemetria V21: 11 chamadas ok, última regressao- |
| `list-webserver-tables` | live-V21 | telemetria V21: 29 chamadas ok, última regressao- |
| `list-webserver-users` | live-V21 | telemetria V21: 30 chamadas ok, última 2026-09-15 |
| `list-workspaces` | live-V21 | telemetria V21: 20 chamadas ok, última regressao- |
| `map-interpreter` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `mark-object` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `mark-state` | never-run | nenhuma |
| `merge-hmi-tags` | offline-only | teste offline |
| `move-block` | live-V21 | telemetria V21: 19 chamadas ok, 13 com --apply, última 2026-10-18; docs/OPERACAO.md:156 |
| `move-type` | live-V21 | telemetria V21: 8 chamadas ok, 2 com --apply, última 2026-12-03 |
| `net-layout` | live-V21 | telemetria V21: 4 chamadas ok, 2 com --apply, última 2026-10-04 |
| `net-scan` | live-V21 | telemetria V21: 13 chamadas ok, última regressao- |
| `new-certificate` | live-V21 | telemetria V21: 10 chamadas ok, 4 com --apply, última 2026-09-27 |
| `new-drive` | live-V21 | telemetria V21: 810 chamadas ok, 550 com --apply, última 2026-10-12 |
| `normalize-module-type` | live-V21 | telemetria V21: 10 chamadas ok, última regressao- |
| `object-id` | live-V21 | telemetria V21: 19 chamadas ok, última regressao- |
| `online-state` | live-V21 | telemetria V21: 14 chamadas ok, última regressao- |
| `open-project` | live-V21 | telemetria V21: 149 chamadas ok, última 2026-12-03 |
| `open-session` | never-run | nenhuma |
| `password-policy` | live-V21 | telemetria V21: 85 chamadas ok, 24 com --apply, última 2026-09-27 |
| `patch-screen-classic` | offline-only | teste offline |
| `plan-area` | live-V21 | telemetria V21: 36 chamadas ok, 11 com --apply, última regressao- |
| `plc-compile-settings` | live-V21 | telemetria V21: 51 chamadas ok, 21 com --apply, última 2026-10-19 |
| `plug-module` | live-V21 | telemetria V21: 898 chamadas ok, 874 com --apply, última 2026-10-04; docs/OPERACAO.md:567 |
| `protect-block` | live-V21 | telemetria V21: 13 chamadas ok, 2 com --apply, última 2026-12-03 |
| `reachable` | live-V21 + live-V19 + live-V20 | telemetria V21: 14 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `release-type-version` | live-V21 | telemetria V21: 14 chamadas ok, 6 com --apply, última 2026-09-27 |
| `rename-block` | live-V21 | telemetria V21: 20 chamadas ok, 16 com --apply, última 2026-09-27 |
| `replicate-fc` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `replicate-instruments` | live-V21-dry | telemetria V21: 9 chamadas ok, 0 com --apply, última 2026-09-27; docs/OPERACAO.md:222 |
| `retrieve-library` | live-V21 | telemetria V21: 5 chamadas ok, 1 com --apply, última 2026-09-27 |
| `retrieve-project` | offline-only | teste offline |
| `rt-ack` | live-V21 | telemetria V21: 2 chamadas ok, 1 com --apply, última 2026-09-22 |
| `rt-alarms` | live-V21 | telemetria V21: 5 chamadas ok, última 2026-09-25 |
| `rt-browse` | live-V21 | telemetria V21: 11 chamadas ok, última 2026-09-25 |
| `rt-read` | live-V21 | telemetria V21: 11 chamadas ok, última 2026-09-24 |
| `rt-write` | live-V21 | telemetria V21: 7 chamadas ok, 5 com --apply, última 2026-09-24 |
| `run` | live-V21 + live-V19 + live-V20 | telemetria V21: 917 chamadas ok, última 2026-12-03; docs/OPERACAO.md:379; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `safety-info` | live-V21 | telemetria V21: 10 chamadas ok, última regressao- |
| `safety-signatures` | live-V21 | telemetria V21: 14 chamadas ok, última regressao- |
| `save-library-as` | live-V21 | telemetria V21: 8 chamadas ok, 2 com --apply, última 2026-12-03 |
| `save-project` | live-V21 + live-V19 + live-V20 | telemetria V21: 148 chamadas ok, última 2026-11-27; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `save-project-as` | live-V21 | telemetria V21: 15 chamadas ok, 10 com --apply, última 2026-11-27 |
| `scaffold` | live-V21 | telemetria V21: 19 chamadas ok, 13 com --apply, última 2026-10-04 |
| `set-address` | live-V21 | telemetria V21: 163 chamadas ok, 156 com --apply, última 2026-10-04 |
| `set-attr` | live-V21 | telemetria V21: 178 chamadas ok, 171 com --apply, última 2026-10-04 |
| `set-attrs` | live-V21 | telemetria V21: 48 chamadas ok, 36 com --apply, última 2026-10-04 |
| `set-block-comment` | live-V21 | telemetria V21: 9 chamadas ok, 3 com --apply, última 2026-09-27 |
| `set-default-type-version` | live-V21 | telemetria V21: 12 chamadas ok, 4 com --apply, última 2026-09-27 |
| `set-drive-module-type` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-drive-object-active` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-drive-object-type` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-drive-param` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-drive-projection` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-drive-safety-test` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-drive-security` | live-V21 | telemetria V21: 18 chamadas ok, 12 com --apply, última 2026-09-27 |
| `set-dynamization` | live-V21 | telemetria V21: 29 chamadas ok, 18 com --apply, última 2026-09-27 |
| `set-force-table` | live-V21 | telemetria V21: 57 chamadas ok, 13 com --apply, última 2026-09-27 |
| `set-io-address` | live-V21 | telemetria V21: 20 chamadas ok, 12 com --apply, última 2026-09-27; docs/OPERACAO.md:68 |
| `set-mapping-entry` | live-V21 | telemetria V21: 10 chamadas ok, 4 com --apply, última 2026-09-27 |
| `set-memory-bytes` | live-V21 | telemetria V21: 17 chamadas ok, 11 com --apply, última 2026-10-04 |
| `set-motion-param` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-network` | live-V21 | telemetria V21: 8 chamadas ok, 2 com --apply, última 2026-12-03 |
| `set-opcua-user` | live-V21-dry | telemetria V21: 12 chamadas ok, 0 com --apply, última 2026-12-03 |
| `set-plc-access` | live-V21 | telemetria V21: 34 chamadas ok, 27 com --apply, última 2026-10-19 |
| `set-portal-setting` | live-V21 | telemetria V21: 11 chamadas ok, 4 com --apply, última 2026-09-27 |
| `set-project-comment` | live-V21 | telemetria V21: 7 chamadas ok, 2 com --apply, última 2026-09-27; docs/OPERACAO.md:608 |
| `set-retain` | live-V21 | telemetria V21: 37 chamadas ok, 33 com --apply, última 2026-09-27 |
| `set-safety-setting` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-screen-items` | live-V21 | telemetria V21: 8 chamadas ok, 4 com --apply, última 2026-11-27 |
| `set-simple-webserver-user` | live-V21 | telemetria V21: 6 chamadas ok, 1 com --apply, última 2026-09-27 |
| `set-system-web-pages` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `set-tag` | live-V21 | telemetria V21: 77 chamadas ok, 70 com --apply, última 2026-10-04 |
| `set-telecontrol-point` | live-V21 | telemetria V21: 17 chamadas ok, 13 com --apply, última 2026-09-27 |
| `set-type-comment` | live-V21 | telemetria V21: 6 chamadas ok, 1 com --apply, última 2026-09-27 |
| `set-unified-item` | live-V21 | telemetria V21: 129 chamadas ok, 60 com --apply, última 2026-11-26 |
| `set-unified-object` | live-V21 | telemetria V21: 52 chamadas ok, 28 com --apply, última 2026-10-15 |
| `set-unified-setting` | live-V21 | telemetria V21: 156 chamadas ok, 84 com --apply, última regressao- |
| `set-watch-table` | live-V21 | telemetria V21: 17 chamadas ok, 11 com --apply, última 2026-09-27 |
| `set-webserver-table` | live-V21 | telemetria V21: 24 chamadas ok, 12 com --apply, última 2026-09-27 |
| `set-webserver-user` | live-V21 | telemetria V21: 21 chamadas ok, 10 com --apply, última 2026-09-27 |
| `show-in-editor` | live-V21 | telemetria V21: 27 chamadas ok, última 2026-11-14 |
| `sim-diag` | live-V21 | telemetria V21: 33 chamadas ok, última 2026-11-28 |
| `sim-mem` | live-V21 | telemetria V21: 42 chamadas ok, 22 com --apply, última 2026-09-24 |
| `sim-run` | live-V21 | telemetria V21: 116 chamadas ok, 106 com --apply, última 2026-10-19 |
| `sim-snapshot` | live-V21 | telemetria V21: 15 chamadas ok, 10 com --apply, última 2026-09-23 |
| `sim-time` | live-V21 | telemetria V21: 41 chamadas ok, 31 com --apply, última 2026-09-23 |
| `snapshot` | live-V21 | telemetria V21: 496 chamadas ok, última regressao- |
| `standardize-tags` | live-V21-dry | telemetria V21: 6 chamadas ok, 0 com --apply, última 2026-12-03 |
| `support-bundle` | live-V21 | telemetria V21: 1 chamadas ok, última 2026-12-03 |
| `sync-workspace` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `textlist-classic` | live-V21-dry | telemetria V21: 1 chamadas ok, 0 com --apply, última 2026-12-03 |
| `trace` | live-V21 | telemetria V21: 17 chamadas ok, última regressao- |
| `trace-index` | live-V21 | telemetria V21: 1 chamadas ok, última 2026-12-03 |
| `tree` | live-V21 + live-V19 + live-V20 | telemetria V21: 14 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
| `ua-browse` | live-V21 | telemetria V21: 5 chamadas ok, última 2026-09-22 |
| `ua-info` | live-V21 | telemetria V21: 2 chamadas ok, última 2026-09-23 |
| `ua-read` | live-V21 | telemetria V21: 6 chamadas ok, última 2026-09-23 |
| `ua-write` | live-V21 | telemetria V21: 4 chamadas ok, 2 com --apply, última 2026-09-23 |
| `unified-info` | live-V21 | telemetria V21: 30 chamadas ok, última 2026-11-26 |
| `unmark-object` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `unprotect-block` | live-V21 | telemetria V21: 6 chamadas ok, 2 com --apply, última 2026-12-03 |
| `unused` | live-V21 | telemetria V21: 4 chamadas ok, última 2026-10-12 |
| `update` | offline-only | teste offline |
| `update-module-description` | live-V21-dry | telemetria V21: 16 chamadas ok, 0 com --apply, última 2026-12-03 |
| `upload-station` | live-V21-dry | telemetria V21: 4 chamadas ok, 0 com --apply, última 2026-09-27 |
| `validate-unified` | live-V21 | telemetria V21: 14 chamadas ok, última 2026-12-03 |
| `version` | live-V21 | telemetria V21: 3 chamadas ok, última 2026-11-26 |
| `web-browse` | offline-only | teste offline |
| `web-diag` | offline-only | teste offline |
| `web-info` | offline-only | teste offline |
| `web-read` | offline-only | teste offline |
| `xref` | live-V21 + live-V19 + live-V20 | telemetria V21: 15 chamadas ok, última regressao-; docs/comercial/live-evidence.json V19 (2026-10-19); docs/comercial/live-evidence.json V20 (2026-10-19) |
