<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L13     321B  Config dos geradores (gerado por `scripts/gen-configs.py` — não editar à mão) -->
<!--   L19     499B  gen-profinet -->
<!--   L38     1.3K  standardize-tags -->
<!--   L58     1.2K  gen-fault-ob -->
<!--   L73     1.3K  replicate-fc -->
<!--   L88     1.9K  gen-alarm-fc -->
<!--   L111    2.1K  replicate-instruments -->
<!--   L129    2.4K  plan-area -->
<!-- ======================= END NAV INDEX ======================= -->

# Config dos geradores (gerado por `scripts/gen-configs.py` — não editar à mão)

O `--config` é um JSON com os campos abaixo; campo omitido fica no default. Chave
desconhecida é erro de uso (exit 2), e chave iniciada por `_` é comentário.
Exemplo: `{"_comment": "só a área nova", "GroupPrefix": "HW_QA-05"}`.

## gen-profinet

`ProfinetConfig`, no núcleo do CLI.

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `Devices` | `List<ProfinetMapping>` | `null` |  |
| `StartByte` | `int` | `13000` |  |
| `TagFolder` | `string` | `"4. Comm"` |  |
| `TagTable` | `string` | `"DISPOSITIVOS_PROFINET"` |  |

Item de `ProfinetMapping`:

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `Hardware` | `string` | `null` |  |
| `EquipmentTag` | `string` | `null` |  |
| `DeviceNumber` | `int` | `0` |  |

## standardize-tags

`StandardizeConfig`, no núcleo do CLI.

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `RootFolder` | `string` | `"3. Partidas"` |  |
| `MemorySets` | `Dictionary<string, int>` | `[{ "MEDIDOR", 1000 }, { "MOTOR_", 2000 }, { "BOMBA", 3000 }, { "AGITADOR", 5000 …` | Memory set name -> start byte of its %M area. |
| `SetMapping` | `Dictionary<string, string>` | `[{ "MEDIDOR", "MEDIDOR" }, { "MOTOR_", "MOTOR_" }, { "BOMBA", "BOMBA" }, { "AGIT …` | Table-name keyword -> memory set. First match wins (insertion order). |
| `PrefixMappings` | `List<PrefixMapping>` | `[new PrefixMapping { Keyword = "HORIMETRO", Prefix = "HORIMETRO" }, new PrefixMa …` | Tag-name keyword -> functional prefix (CMD/STS/PV/SP...). First match wins. |
| `CommentMappings` | `Dictionary<string, string>` | `[{ "FALHA_TORQUE_ABERTURA", "Status: Falha de Abertura do equipamento {ID}" }, { …` | Tag-name keyword -> comment template ({ID} replaced). Longest key wins. |
| `AlarmOrder` | `List<string>` | `["LEITURA_MUITO_ALTA", "LEITURA_ALTA", "LEITURA_BAIXA", "LEITURA_MUITO_BAIXA", " …` | Alarm suffixes sorted before everything else, in this order. |

Item de `PrefixMapping`:

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `Keyword` | `string` | `null` |  |
| `Prefix` | `string` | `null` |  |

## gen-fault-ob

`FaultObConfig`, no núcleo do CLI.

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `GroupPrefix` | `string` | `"HW_QA-"` | Device groups named "<GroupPrefix>xx" are scanned; "HW_" is stripped for the QA name. |
| `Devices` | `Dictionary<string, string>` | `vazio` | QA name -> device name, para projeto cujos dispositivos não estão em grupos. |
| `TemplateFile` | `string` | `"docs/examples/ModuleErrorMolde.xml"` | Template OB XML (the house MODULE_ERROR_MOLDE export), so no molde OB lives in the project. |
| `TemplateOb` | `string` | `"MODULE_ERROR_MOLDE"` | Project molde OB, read only when TemplateFile does not exist (a legacy project). |
| `TargetFolder` | `string` | `@"3. Alarmes\/Eventos\/Falhas/3.5 Barramento de Módulos"` | Block folder path that receives the OBs and their iDBs (`\/` = a slash inside a name); --apply creates it. |
| `ObNamePrefix` | `string` | `"OB_DIAG_"` |  |
| `AlarmDb` | `string` | `"ALARMES_MODULOS"` | Struct whose WORD_n bits receive the per-module alarm. NOT a block: no padrão real vive dentro da DB global (DB GLOBAL.HARDWARE_INTERRUPT.ALARMES_MODULOS.QA-xx.WORD_n.xB) — só existe como Component do Symbol no FlgNet do template OB. |
| `CommentCultures` | `List<string>` | `["pt-BR", "en-US"]` |  |

## replicate-fc

`ReplicateFcConfig`, no núcleo do CLI.

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `BlocksFolder` | `string` | `null` | Folder under Program blocks whose subfolders hold one equipment each ("NAME (ID)"). |
| `EquipmentTypes` | `List<string>` | `null` | Folder-name keywords that define each equipment group (e.g. "BOMBA"). |
| `UdtNames` | `List<string>` | `null` | UDT type names whose instances in the global DB identify an equipment. |
| `SourceNumbersToReplace` | `List<string>` | `vazio` | Literal numbers in the template blocks replaced by each target's assigned number. |
| `GlobalDb` | `string` | `"DB GLOBAL"` |  |
| `StartNumber` | `int` | `300` | First assigned equipment number; increments per target across all groups. |
| `TemplateFolder` | `string` | `null` | Pasta-molde explícita ("Bomba Submersível (B-10A)"), em vez da primeira populada entre as irmãs. Área nova não tem irmã com blocos: sem isso o molde-semente saía do braço — export, patch de texto no XML, import-block e um create-instance-db por iDB (FP-06, §7, ~10 min). |
| `TargetFolder` | `string` | `null` | Escopo dos alvos: só as pastas de equipamento sob esta pasta (ela mesma incluída) são escritas. É o par do <see cref="TemplateFolder"/> — replicar de uma área para outra sem alcançar as 32 pastas prontas do resto do projeto. |

## gen-alarm-fc

`AlarmFcConfig`, no núcleo do CLI.

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `TargetRootFolder` | `string` | `"3.1 Alarmes Words"` |  |
| `TemplateFc` | `string` | `"FC_Modelo"` |  |
| `TemplateFolder` | `string` | `"3.1.0 Modelo"` |  |
| `ObTemplate` | `string` | `"OB_MOLDE_ALARMES"` |  |
| `GlobalDb` | `string` | `"DB GLOBAL"` |  |
| `AlarmTagsFolder` | `string` | `"2. Alarmes"` |  |
| `StartTagsFolder` | `string` | `"3. Partidas"` |  |
| `MasterFb` | `string` | `"FB BITS TO WORD"` |  |
| `CallObName` | `string` | `"CHAMADA_ALARMES"` |  |
| `CallObNumber` | `int` | `0` | 0 (unset) = keep the live OB's number on update (plant's is 130), 1 for a new OB. Set it only to renumber. |
| `IgnoreFolders` | `List<string>` | `vazio` |  |
| `IncludeFolders` | `List<string>` | `vazio` | Escopo: quando não vazia, só estas pastas de alarme (nome da pasta ou nome-base da área) são geradas. Sem isso, criar 1 área regenerava as 19 existentes — o raio de ação de uma escrita de área era o projeto inteiro (FP-06, T6). O OB de chamada continua saindo com TODAS as FCs que existem sob a pasta-raiz, não só as do escopo. |
| `Structs` | `Dictionary<string, string>` | `vazio` | Area base name -> global-DB top struct. Overrides the tag-name heuristic. |
| `Dbs` | `Dictionary<string, string>` | `vazio` | Area base name -> its own global DB (one DB per area): the words go at that DB's root (ALARMES.WORD_ALARMES_n), or under Structs[area] when that is mapped too. Unmapped = GlobalDb. |
| `TemplateFile` | `string` | `"docs/examples/FcModeloAlarmes.xml"` | FC template XML (an export of TemplateFc), read when the project has no TemplateFc. |
| `ObTemplateFile` | `string` | `"docs/examples/ObMoldeAlarmes.xml"` | Call-OB wrapper XML (the house OB_MOLDE_ALARMES export; only its header is kept), so no molde OB lives in the project. ObTemplate is read only when this file does not exist. |

## replicate-instruments

`InstrumentFcConfig`, no núcleo do CLI.

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `SourceTagsFolder` | `string` | `null` | Tag folder whose subfolders are plant areas holding instrument tags. |
| `TargetBlocksFolder` | `string` | `null` | Block folder that receives one subfolder + FC per area. |
| `GlobalDb` | `string` | `"DB GLOBAL"` |  |
| `TargetOb` | `string` | `null` | OB that calls every generated FC; skipped when empty. |
| `FcSuffix` | `string` | `"_ANALOGS"` | Sufixo do FC gerado por área. O projeto de referência tem duas famílias: "5.1 Aferição Analógica" → PRELIMINAR_ANALOGS, "5.2 Totalizadores" → PRELIMINAR_TOTALIZADOR. O script FINAL hardcoda "_ANALOGS" (linha 961) e geraria o nome errado — e uma chamada duplicada no OB — ao rodar sobre os totalizadores. |
| `IgnoreFolders` | `List<string>` | `vazio` |  |
| `IncludeFolders` | `List<string>` | `vazio` | Escopo por area (`--area`), como no gen-alarm-fc: vazio = todas as areas que sobrarem do IgnoreFolders. Casa pelo nome da pasta ou pelo nome base. |
| `TagFilters` | `List<string>` | `vazio` | Only tags whose name contains one of these substrings; empty = all. |
| `MoldInstrumentId` | `string` | `null` | Instrumento que o molde referencia (ex.: "INSTR_01"). Sem isso ele é adivinhado entre os instrumentos reais — o que exige que o molde seja o FC de um instrumento do próprio projeto. Molde genérico (vindo de biblioteca) só precisa existir na DB global. |
| `TemplateFile` | `string` | `null` | Template FC XML, so no molde FC lives in the project. Empty = the house export of the family: docs/examples/InstrumentTemplateTot.xml for FcSuffix "_TOTALIZADOR", else docs/examples/InstrumentTemplateFc.xml. A missing file falls back to the first FC under TargetBlocksFolder (a legacy project's molde). |
| `NextCommandIds` | `Dictionary<string, int>` | `[{ "Afericao", 100 }, { "Limites", 200 }]` | Next free command number per kind (defaults mirror the original script). Left at 100/200 with --area, numbering starts after the highest command the existing FCs already use. |

## plan-area

`RequirementsConfig`, no núcleo do CLI.

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `Area` | `string` | `null` | Nome da área, só para leitura humana. |
| `Equipment` | `Dictionary<string, RequirementEquipment>` | `vazio` | Equipamento por nome (RAS-01): kind e group opcional (bombas). |
| `States` | `Dictionary<string, RequirementState>` | `vazio` | Estado nomeado (torque_alto) e a condição que o liga. |
| `Interlocks` | `List<RequirementInterlock>` | `vazio` | Intertravamentos: o que derruba saída, e em que modo. |
| `Actions` | `List<RequirementAction>` | `vazio` | Ações: o que um estado liga ou desliga. |

Item de `RequirementEquipment`:

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `Kind` | `string` | `null` | Tipo do acionamento (direct), como no new-drive. |
| `Group` | `string` | `null` | Grupo do equipamento; `stop` e `set` aceitam o grupo (bombas, bombas.service). |

Item de `RequirementState`:

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `When` | `string` | `null` | `TAG`, `TAG for 5s`, `EQUIP on/off` ou `own breaker open`. |

Item de `RequirementInterlock`:

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `Ref` | `string` | `null` | Item do caderno (4.5), repetido na mensagem de conflito. |
| `Id` | `string` | `null` | Identificador citado nos conflitos. |
| `Stop` | `string` | `null` | Um equipamento, um grupo, ou `each` (cada um sobre si). |
| `When` | `string` | `null` | `TAG`, `TAG for 5s`, `EQUIP on/off` ou `own breaker open`. |
| `Modes` | `string` | `"all"` | `all`, `auto` ou `local`; só `all` entra na regra da contradição. |
| `Except` | `List<string>` | `vazio` | Ids de ação que este intertravamento deixa passar: a decisão levada ao cliente. |

Item de `RequirementAction`:

| Campo | Tipo | Default | Efeito |
|---|---|---|---|
| `Ref` | `string` | `null` | Item do caderno (4.4). |
| `Id` | `string` | `null` | Identificador citado no `except` e nos conflitos. |
| `On` | `string` | `null` | Nome de um estado de `states`. |
| `Set` | `Dictionary<string, string>` | `vazio` | `EQUIP` ou `grupo.service` → `on`/`off`. |
| `For` | `string` | `null` | Duração da ação (10min); só documenta. |
| `Release` | `string` | `null` | Como a ação termina (operator ack); só documenta. |
| `Alarm` | `Dictionary<string, string>` | `null` | Alarme da ação: after e class; só documenta. |
