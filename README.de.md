<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L21     3.7K  ⚡ tia-cli — KI-gestütztes PLC-Engineering für Siemens TIA Portal -->
<!--   L80     1.0K  Dabei zusehen, wie es arbeitet -->
<!--   L100    2.0K  Funktionsumfang -->
<!--   L129    761B  Ein KI-Agent schrieb ein PLC-Programm von Grund auf -->
<!--   L141    1.1K  Verwendung durch einen Agenten -->
<!--   L163    867B  Funktionsweise -->
<!--   L180    995B  Sicherheitsgrenzen -->
<!--   L195    759B  Trial verfügbar -->
<!--   L207    575B  Releases -->
<!--   L218    1.1K  Zugang und Lizenzierung -->
<!-- ======================= END NAV INDEX ======================= -->

> Übersetzt aus [README.md](README.md). **Die englische Fassung ist maßgeblich** — bei Widersprüchen gilt die englische Version.

<div align="center">

<img src="docs/assets/mascot.png" width="170" alt="tia-cli-Maskottchen — ein industrielles Steuerungsmodul mit einer Terminal-Eingabeaufforderung als Gesicht">

# ⚡ tia-cli — KI-gestütztes PLC-Engineering für Siemens TIA Portal

**Eine lokale, deterministische Kommandozeile zwischen einem KI-Agenten und TIA Portal Openness.**

*PLC-, Hardware-, Antriebs-, HMI-, Safety-, Multiuser- und Online-Engineering-Objekte mit 371
eindeutigen JSON-Verben prüfen, erzeugen und ändern. Es werden keine Daten an einen Cloud-Dienst gesendet, und
Projektänderungen bleiben Vorschauen, bis `--apply` ausdrücklich angegeben wird.*

## Schnellstart

Voraussetzungen: Windows x64, TIA Portal V19–V21 mit Openness, Ihr Benutzer in der Gruppe `Siemens TIA Openness` und Python 3. Die kostenlose 14-Tage-Testlizenz gibt es auf der [Produktseite](https://startautomation.com.br/tia-portal-cli/) (`tia.lic` im Download-Ordner lassen), dann in PowerShell:

```powershell
irm https://startautomation.com.br/tia-portal-cli/install.ps1 | iex   # Installation
tia env     # erstes Ergebnis: Portal, Produkte und Optionen auf diesem PC
tia tree    # mit geöffnetem Testprojekt: kompakte PLC-Übersicht, nur lesend
```

<img src="docs/assets/demo.gif" width="820" alt="tia-cli installiert eine Bausteinbibliothek auf einer S7-1500, während TIA Portal live aktualisiert wird">

![Produktlinie](https://img.shields.io/badge/produkt-v3-blue)
![Quellcode](https://img.shields.io/badge/quellcode-privat-lightgrey)
[![Lizenz](https://img.shields.io/badge/lizenz-AGPL--3.0%20%2F%20kommerziell-blue)](LICENSE)
[![.NET Framework 4.8](https://img.shields.io/badge/.NET-Framework%204.8-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
![TIA Portal V19–V21](https://img.shields.io/badge/TIA%20Portal-V19--V21-5A5A5A)
![Plattform](https://img.shields.io/badge/plattform-Windows%20x64-0078D6?logo=windows)
![Dry-run zuerst](https://img.shields.io/badge/schreiben-dry--run%20standardm%C3%A4%C3%9Fig-orange)

<!-- langs -->
**[English](README.md)** · **[Português (Brasil)](README.pt-BR.md)** · Deutsch
<!-- /langs -->

**Dieses Repository ist die öffentliche Produktvitrine. Aktueller Quellcode und Binärdateien sind privat.**

Die öffentliche Produktvitrine wird unter Codyte gepflegt. Das kommerzielle Evaluierungspaket und
die Lizenz nennen **START Automação Industrial Ltda.** als Anbieterin und Lizenzgeberin.

Kostenlos 14 Tage testen, in Eigenregie, auf der Produktseite. Für Quellcodezugang, eine kommerzielle
Lizenz, Integration oder eine Live-Demo schreiben Sie an **[contato@codyte.com](mailto:contato@codyte.com)**.

[![14 TAGE KOSTENLOS TESTEN](https://img.shields.io/badge/14_TAGE_KOSTENLOS_TESTEN-0A7F3F?style=for-the-badge)](https://startautomation.com.br/tia-portal-cli/)

<sub>Öffnet die Produktseite mit dem Testformular: Firmen-E-Mail, 6-stelliger Code, Lizenz und Download.</sub>

</div>

- **Dry-run ist der Standard.** Schreibverben geben die geplante Änderung zurück und handeln nur mit `--apply`.
- **Lokal und on-premises.** Agent, CLI, TIA Portal und Projekt bleiben auf dem Engineering-Rechner.
- **Agentenunabhängig.** Codex, Claude Code, Cursor, Copilot oder jeder Prozess, der einen Befehl
  ausführen und JSON lesen kann, kann das Produkt verwenden; eine bestimmte Editor-Erweiterung oder
  ein gehosteter Agentendienst ist nicht erforderlich.
- **Online-Zugriff ist explizit und geschützt.** Die Erkennung ist schreibgeschützt. Online-Schreiben
  erfordert `--apply`; eine physische Schnittstelle zusätzlich `--allow-physical`. `sim-run` ist auf
  S7-PLCSIM Advanced beschränkt.
- **Die API-Grenze wird eingehalten.** Das Produkt verwendet Siemens TIA Portal Openness sowie den
  regulären Ablauf mit Windows-Gruppe, Exe-Whitelist und Einwilligung — ohne UI-Scraping oder Schutzumgehung.

**Unterstützte Engineering-Umgebung:** Windows x64 mit einer lizenzierten Installation von TIA
Portal V19, V20 oder V21. Ein versionsspezifischer Worker wird gegen die auf diesem Rechner
installierten PublicAPI-Assemblies gebaut. Optionale Fähigkeiten schlagen dadurch ausdrücklich fehl,
statt unbemerkt Portal-Versionen zu vermischen.

<sub>Unabhängiges Projekt, <strong>nicht mit Siemens AG verbunden, von Siemens AG autorisiert oder
unterstützt</strong>. TIA Portal, SIMATIC, SINAMICS, STEP 7 und Openness sind Marken der Siemens AG.
Das Produkt erfordert die eigene lizenzierte Siemens-Installation des Kunden; hier werden weder
Siemens-Binärdateien noch Kundenprojektdaten verteilt.</sub>

---

## Dabei zusehen, wie es arbeitet

Drei Momente aus einer Agentensitzung an einem leeren Projekt. Die CLI steuert; TIA Portal aktualisiert live.

<img src="docs/assets/demo-hardware-ob1.gif" width="820" alt="tia-cli steckt Analogausgangsmodule und fügt zwei Motorstarter-Aufrufe in OB1 Main in KOP ein">

<sub>I/O-Module werden in den Baugruppenträger gesteckt und zwei Starter in `Main [OB1]` in KOP
aufgerufen. Übersetzungsergebnis: 0 Fehler, 0 Warnungen.</sub>

<img src="docs/assets/demo-blocks-audit.gif" width="820" alt="tia-cli auditiert in TIA Portal erzeugte Störungs- und Starterbausteine">

<sub>Bausteine werden pro Pumpe erzeugt und die Audit-Prüfungen bewerten das Ergebnis.</sub>

<img src="docs/assets/demo-compile.gif" width="820" alt="tia-cli fügt einen SINAMICS-Antrieb zu PROFINET hinzu, während der Compiler fehlende Konfiguration meldet">

<sub>Ein SINAMICS-Antrieb wird in PROFINET aufgenommen. Die Übersetzung endet mit drei Fehlern, und
die CLI meldet die fehlenden Angaben, statt ein unvollständiges Ergebnis zu verbergen.</sub>

---

## Funktionsumfang

Die aktuelle v3-Oberfläche umfasst **371 eindeutige Kommandozeilen-Verben** in **372 generierten
Help-Signaturen** (`find` hat zwei Formen), alle mit strukturierter JSON-Ausgabe und stabilen
Exitcodes. Repräsentative Bereiche:

| Bereich | Beispiele |
|---|---|
| Projektorientierung | `env`, `info`, `tree`, `find`, `xref`, `reachable`, `unused`, `trace` |
| PLC-Software | Bausteine, Schnittstellen, DB-Elemente, Tags, UDTs, Quellen, KOP-Aufrufe, Compile und Diff |
| Hardware und Netze | Geräte, Module, Racks, I/O-Adressen, Subnetze, PROFINET und CAx/AML |
| SINAMICS und Starter | Telegramme, Antriebsparameter, erzeugte Starterlogik und Simulationsszenarien |
| WinCC Classic | Bilder, Skripte, Tags, Verbindungen, Textlisten, Vorlagen und Objekt-Audits |
| WinCC Unified | Bilder, Elemente, Tags, Verbindungen, Alarme, Ereignisse, benannte Objekte und Runtime-Einstellungen |
| Safety | F-Programminformationen, Runtime-Gruppen, Einstellungen, Signaturen, Ausdrucke und Prüfungen |
| Motion | Technologieobjekte, Kurvenscheiben, Interpreterprogramme und Zuordnungen |
| Bibliotheken | globale Bibliotheken, Kopiervorlagen, Typen, Pakete und wiederholbare Installationen |
| Multiuser | Project-Server-Erkennung, lokale Sitzungen, Markierung, Commit und Check-in |
| Online und Simulation | Zielerkennung, Online/Offline, Vergleich, Download/Upload und PLCSIM Advanced |
| Batch und Audit | geprüfte Schrittdateien, Transaktionen, Probe/Rollback, Compile und Abnahme-Audits |

Die [öffentliche Funktionsübersicht](docs/CAPABILITIES.md) beschreibt Betriebsmodell,
Sicherheitsgrenzen und weitere repräsentative Befehle.

**Validierungsstand (19.10.2026):** Für 230 Verben liegen erfolgreiche Live-Nachweise unter V21
vor, für 100 Schreibverben V21-Dry-run-Nachweise, für 43 direkte V19-Nachweise und für 41 direkte
V20-Nachweise. Die Versionszahlen überlappen; 16 Verben haben noch keinen aufgezeichneten
Live-Nachweis und werden nicht als nachgewiesen dargestellt.

## Ein KI-Agent schrieb ein PLC-Programm von Grund auf

Für die blinden Engineering-Tests wurden Maschinenspezifikation und Bestehen/Nichtbestehen-Maßstab
vor jeder Runde von einer Person festgeschrieben, die die Arbeit nicht ausführte. Der Agent erhielt
nur diese Spezifikation und lieferte ein übersetzbares PLC-Programm. Das Ergebnis enthält die
Abnahmenachweise und die unterwegs aufgetretenen Fehler; das vollständige Testpaket ist in einer
Produktdemo verfügbar.

Der entscheidende Unterschied ist einfach: Das Modell wählt den Engineering-Vorgang, während
deterministischer C#-Code den Openness-Aufruf ausführt und maschinenprüfbare Nachweise zurückgibt.
Das Modell klickt nicht durch Portal-Dialoge und erfindet keinen ungeprüften Erfolg.

## Verwendung durch einen Agenten

Das installierte Produkt stellt einen einzelnen `tia`-Shim im `PATH` bereit:

```powershell
tia env                              # Portal-Prozesse, Produkte und Optionen; kein Attach
tia tree                             # kompakte PLC-Karte; schreibgeschützt
tia standardize-tags                 # nur Vorschau
tia standardize-tags --apply         # ausdrückliche Projektänderung
tia compile --apply                  # übersetzen und strukturierte Meldungen zurückgeben
```

Bei mehrstufigen Arbeiten kartiert der Agent das Projekt, studiert die einschlägigen Engineering-
Regeln, validiert einen Batch offline, probt ihn soweit möglich und wendet anschließend denselben
geprüften Batch an. Compile und Audit bilden die Abnahmeschritte. Eine einzelne Openness-Sitzung
führt die Sequenz aus; parallele Portal-Aufrufe werden abgewiesen.

Große Ergebnisse können in eine Datei geschrieben werden, während stdout nur eine begrenzte
Zusammenfassung erhält. Der Agentenmodus bietet außerdem die feste Hülle
`{verb, ok, action, data, warnings, next, ms}`, sodass die Automatisierung keinen menschlichen
Konsolentext auswerten muss.

## Funktionsweise

```mermaid
flowchart LR
    A["🤖 KI-Agent / Ingenieur<br/>(lokale Shell)"] -->|"tia &lt;Verb&gt; --json args"| B["tia-Worker<br/>(.NET Framework 4.8 x64)"]
    B -->|"TIA Portal Openness"| C["TIA Portal V19–V21<br/>(laufende Instanz)"]
    B -->|"SimaticML / AML / CSV / XLSX"| D[("lokaler Workspace")]
    C --> E["Engineering-Projekt"]
    B -. expliziter geschützter Pfad .-> F["PLCSIM oder Online-Ziel"]
```

Der Shim wählt den Worker, der für die Hauptversion des Ziel-Portals gebaut wurde. Der Worker hängt
sich über Openness an, verwendet typisierte APIs oder kontrollierte SimaticML/AML-Roundtrips und gibt
JSON auf stdout mit stabilem Prozess-Exitcode zurück. Ring-0-Diagnosen wie `env`, `licenses` und
`sim-diag` hängen sich nicht an Portal an; Engineering-Verben serialisieren den Zugriff auf die
einzelne Openness-Sitzung.

## Sicherheitsgrenzen

- Projektändernde Verben bleiben ohne `--apply` im Dry-run. Lebenszyklusvorgänge sind dokumentierte
  Ausnahmen, weil Öffnen, Speichern oder Schließen ihr eigentlicher Zweck ist.
- Destruktive Ersetzungsabläufe erzeugen zuerst einen lokalen Recovery-Export, sofern die API dies
  zulässt; dieses Sicherheitsnetz ersetzt keine Projektsicherung.
- Physischer Online-Zugriff ist nie implizit: Schreiben erfordert `--apply`, eine physische
  Schnittstelle zusätzlich `--allow-physical`. `sim-run` verweigert eine reale CPU.
- Das Produkt sendet weder Telemetrie noch Projektinhalte an einen gehosteten Dienst. Optionaler
  Project-Server-Zugriff geht nur an den vom Betreiber angegebenen Server; lokale Telemetrie bleibt lokal.
- Openness-Grenzen werden als Fähigkeitsfehler gemeldet. Die CLI umgeht fehlende APIs nicht durch
  Automatisierung der grafischen Oberfläche.

Melden Sie eine vermutete Schwachstelle bitte vertraulich gemäß [SECURITY.md](SECURITY.md).

## Trial verfügbar

Ein kostenloser **Test von 14 Tagen** in Eigenregie ist auf der Produktseite verfügbar, für einen
Engineering-Rechner und eine Kopie eines Testprojekts. Geben Sie eine Firmen-E-Mail an, bestätigen Sie
den 6-stelligen Code, und die Seite zeigt Ihre Lizenz und den Download. Die 14 Tage zählen ab der ersten
Nutzung. Das Projekt bleibt auf Ihrem Rechner; die CLI bestätigt nur die Lizenz bei
startautomation.com.br (Rechner-ID und Seriennummer), niemals Projektinhalte.

Siehe [Ablauf des Tests](docs/TRIAL.md). Die Seite nimmt auch den Kauf der unbefristeten Lizenz entgegen.

[![14 TAGE KOSTENLOS TESTEN](https://img.shields.io/badge/14_TAGE_KOSTENLOS_TESTEN-0A7F3F?style=for-the-badge)](https://startautomation.com.br/tia-portal-cli/)

## Releases

Das fertige Paket hängt an jedem [Release](https://github.com/Codyte/Tia-Portal-CLI/releases) — Byte
für Byte dieselbe Datei, die die Produktseite ausliefert, mit dem SHA-256 in den Release-Notes. Ohne
`tia.lic` tut es nichts, und nur die Produktseite stellt eine aus: der Download hier ersetzt den
Download, nie die Lizenz.

Das angehängte Paket ist **nicht** AGPL: es gilt die darin enthaltene `LICENSE.md`, deren Abschnitt
2.1 sagt, welche ihrer Dateien hier auch unter der AGPL veröffentlicht sind. Der Quellcode in diesem
Repository bleibt AGPL-3.0.

## Technische Dokumentation

Referenzhandbücher und Spezifikationen aus dem offiziellen Paket:

- [CLI-Verbreferenz](docs/VERBS.md) — vollständiger Befehls- und Flag-Katalog
- [Agenten-Betriebshandbuch](docs/AGENTS.md) — Workflows, Sicherheitsregeln und JSON-Verträge für KI-Agenten
- [Skill-Übersicht](docs/SKILL.md) — Skill-Auslöser, Einrichtung und Betriebsinvarianten
- [Verb-Abdeckungsmatrix](docs/COBERTURA.md) — Live-Verifikationsstatus in TIA Portal V19/V20/V21 je Verb
- [Generator-Konfigurationsschemas](docs/CONFIGS.md) — JSON-Schemas für `--config`-Generatoren
- [Benchmarks](docs/BENCHMARKS.md) — gemessene Laufzeiten und Ausgabevolumen
- [Installationshandbuch](docs/INSTALL.md) — Schritt-für-Schritt-Installation des kommerziellen Pakets
- [EULA](docs/EULA.md) — kommerzielle Endbenutzer-Lizenzvereinbarung
- [Installations- und Wiederherstellungsreferenz](references/installation.md) — Voraussetzungen, PATH und Wiederherstellung
- [Openness-Gruppenreferenz](references/openness-group.md) — Einrichtung der Windows-Gruppe `Siemens TIA Openness`
- [Awesome PLC Skills](https://github.com/Codyte/awesome-plc-skills) — kuratierte Sammlung von KI-Agenten-Skills, deterministischen CLIs, MCP-Bridges und Protokoll-Gateways für SPS-, HMI- und Industrieautomatisierung

## Zugang und Lizenzierung

Die aktuelle Produktlinie ist **v3**. Der genaue Evaluierungs- oder kommerzielle Build wird durch
`tia --version` identifiziert. Der Quellcode wird in diesem Vitrinen-Repository nicht
veröffentlicht; das verteilbare Paket hängt an den Releases oben, unter seiner eigenen Lizenz.

Copyright (c) 2026 Codyte.

Aktuelle Versionen sind unter **AGPL-3.0** oder einer separaten kommerziellen Lizenz verfügbar. Die
interne Nutzung der CLI für eigene Engineering-Projekte stellt für sich genommen keine Verteilung
der Software dar. Für Organisationen, die sie benötigen, ist eine kommerzielle Lizenz ohne
Copyleft-Verpflichtungen verfügbar.

Releases bis einschließlich **v2.0.0** wurden unter MIT veröffentlicht und bleiben MIT; diese
historische Gewährung ist unwiderruflich. Spätere private Versionen oder ihr Quellcode werden dadurch
nicht Teil dieses Repositorys.

Test und Lizenz finden Sie auf der [Produktseite](https://startautomation.com.br/tia-portal-cli/). Für Quellcodezugang, eine kommerzielle
Lizenz, Integration oder eine Live-Demo schreiben Sie an
**[contato@codyte.com](mailto:contato@codyte.com)**.
