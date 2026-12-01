# Offene Entscheidungen

Dieses Dokument enthält nur Punkte, die tatsächlich noch nicht festgelegt sind. Bereits bestätigte Anforderungen und inzwischen spezifizierte Produktverhalten werden nicht fälschlich als offene Grundsatzfragen geführt.

## Bereits festgelegte Vorgaben

- Produkt: universelle ROM-Hacking-IDE für alle Videospielkonsolen, Handhelds, Retrocomputer und Arcade-Systeme.
- Technische Grundrichtung: C++20-Kern, Qt-6-Oberfläche, CMake.
- Zielbetriebssysteme: Windows, Linux und macOS.
- Kostenloses Open-Source-Projekt, öffentlich auf GitHub; konkrete Lizenz noch offen.
- KI optional; Kernfunktionen vollständig offline und ohne KI/Cloud nutzbar.
- MAME als wichtige Arcade-Integration mit Parent/Clone, BIOS, Split/Merged/Non-Merged und CHD-Unterstützung.
- Originalschutz, nicht-destruktive Bearbeitung und keine automatische Ausführung importierter Dateien.
- Die Repository-Arbeit bleibt bis zur ausdrücklichen Freigabe auf Planung und Spezifikation beschränkt.

## Spezifizierte Produktbereiche

Die Editorgruppen, gemeinsamen Editorverträge, Plattformprofilfelder, Fähigkeitsstufen, Nachweispflichten, Priorisierungsannahmen und Abnahmekategorien sind in den Dokumenten 06 und 11–15 beschrieben. Die dort noch nicht festgelegten konkreten Implementierungsentscheidungen bleiben offen.

## Noch offene Detailentscheidungen

| Thema | Zu klärende Detailfrage | Status |
|---|---|---|
| Open-Source-Lizenz | Welche Lizenz passt zu gewünschter Nutzung und Abhängigkeiten? | Offen |
| Qt 6 | Welche Qt-Module und Lizenz-/Deployment-Variante werden verwendet? | Offen |
| Compiler/Toolchains | Welche Mindestversionen und CI-Matrizen für Windows, Linux und macOS? | Offen |
| Plugin-IPC | In-Process-Plugins, separater Prozess oder Hybrid? | Offen |
| Plugin-Manifest | Format, Signatur, Versionierung und Kompatibilitätsregeln? | Offen |
| Persistenz | Dateibasiert, relationale Datenbank oder Hybrid? | Offen |
| Erste Plattformprofile | Welche repräsentativen Profile werden zuerst als Referenz spezifiziert? | Zu priorisieren |
| Emulatoren | Welche Konsolenemulatoren werden neben MAME zuerst integriert? | Zu priorisieren |
| MAME-Schnittstelle | Welche Funktionen über Lua, Debugger-Konsole oder weitere Schnittstellen? | Zu spezifizieren |
| KI-Adapter | Welche lokalen Laufzeitadapter und externen API-Standards? | Offen |
| Entwicklungsagent | Welche Build-/Testumgebung und welche Freigabestufen für Änderungen? | Zu spezifizieren |
| Paketierung | Installer, portable Pakete und Updateverfahren pro Betriebssystem? | Offen |
| Testdatenstrategie | Welche legal bereitstellbaren Referenzdateien, Test-ROMs und Prüfsummen werden genutzt? | Zu spezifizieren |
| Internationalisierung | Welche UI-Sprachen und Dokumentationssprachen werden zum Start verbindlich? | Offen |

## Entscheidungsverfahren

Grundlegende Architektur- und Technologieentscheidungen werden als ADR dokumentiert. Ein ADR enthält Kontext, Alternativen, Kriterien, Entscheidung, Begründung, Konsequenzen und Status.

## Durch die Dokumente 21–26 konkretisierte Bereiche

- Grafik-, Audio-, Speicher- und Busprofile einschließlich dynamischer Mappingzustände: Dokument 21.
- Konkreter Referenzkatalog für Konsolen, Handhelds, Retrocomputer und Arcade-Boards: Dokument 22.
- Gemeinsame Domänenobjekte, Artefaktidentität, ChangeSets, Fähigkeiten, Fehler- und Modulverträge: Dokument 23.
- Persistente Agentenzustände, Checkpoints, Modellwechsel, Recovery und sichere Unterbrechung: Dokument 24.
- Buildmatrix, Testpyramide, Testdatenrechte, Sicherheits-/Performanceprüfungen und Releasevoraussetzungen: Dokument 25.
- Dokumentationsbasierte Werkzeugbewertung von MAME, Ghidra, RetroArch/libretro und BizHawk: Dokument 26.

## Noch nicht abschließend entschieden

| Thema | Nächster erforderlicher Schritt |
|---|---|
| Open-Source-Lizenz | Lizenzvergleich mit Qt- und geplanten Abhängigkeiten; Entscheidung als ADR |
| Persistenz | Dateibasiertes Projektformat vs. Datenbank/Hybrid anhand Offline-, Migrations-, Backup- und Teamwork-Anforderungen bewerten |
| Plugin-Isolation | In-Process, separater Prozess oder Hybrid anhand Sicherheit, Performance und API-Stabilität bewerten |
| Qt-/Compiler-Mindestversionen | Kompatibilitäts- und Supportmatrix für alle Zielbetriebssysteme festlegen |
| Referenzprofile | Exakte Revisionen, Quellen und legale Testdaten für die zehn Referenzfälle bestimmen |
| Emulatorpriorisierung | Konkrete Emulatorversionen und Capability-Tests je Referenzprofil auswählen |
| MAME-Transport | Lua, Debuggerkonsole, externe Kommunikation und mögliche Kombinationen praktisch gegen Zielversionen prüfen |
| KI-/Agentenadapter | Modellneutrale Tool- und Kontextschnittstelle sowie lokale Laufzeitoptionen auswählen |
| Projektdateiformat | Versionierung, Migration, Backup, Recovery und Portabilität in ADR konkretisieren |
| Internationalisierung | UI-Sprachen, Dokumentationssprache und Übersetzungsworkflow verbindlich festlegen |

## Nächste Planungsaufgaben

1. Spezifikationen gegen alle ursprünglichen Anforderungen prüfen.
2. Repräsentative Plattformprofile und Testdatenstrategie planen.
3. Noch offene Technologieentscheidungen anhand nachvollziehbarer Kriterien bewerten.
4. Abnahmekriterien und Rückverfolgbarkeit mit dem Projektinhaber durchgehen.
5. Erst nach vollständiger Planung und ausdrücklicher Freigabe mit Implementierung beginnen.


## Aktualisierter Planungsstand nach D27 und D28

Die zehn Referenzfälle sind jetzt als technische Profile strukturiert; die Modulgruppen aus D06/D12 besitzen modulweise Daten- und Schnittstellenverträge. Die folgenden Aufgaben bleiben vor einer Implementierungsfreigabe offen:

1. CPS-3, NAOMI, Saturn und SNES: vollständige revisionsgenaue Speicher-/Register-/DMA-Profile aus Primärquellen und festgelegtem MAME-Quellstand ergänzen.
2. Für alle zehn Profile konkrete Revisionen, BIOS-/Firmwarestände und legal nutzbare Testdaten festlegen.
3. Pro Modul die konkreten Formatfamilien/Kompressionsverfahren/Container und deren Priorität katalogisieren.
4. Plugin-Isolation, Projektpersistenz, Projektdateiformat, Lizenz und Toolchain als ADR-Entscheidungen vorbereiten.
5. Die Traceability-Matrix automatisierbar gegen alle FR-/AC-IDs prüfen; fehlende oder verwaiste Anforderungen schließen.
6. Den Gesamtplan gegen universellen Plattformumfang, Offlinefähigkeit, Originalschutz und Modellunabhängigkeit auf Widersprüche prüfen.

D27/D28 sind Spezifikationen, keine Implementierungsfreigabe.


## Ergänzungen nach D29 und D30

Die Format- und Testdatenstrategie ist jetzt als verbindliche Spezifikation beschrieben. Noch offen bleiben konkrete Auswahl, Priorisierung und Belegarbeit:

1. Für jede P0-Formatfamilie konkrete Versionen/Varianten und synthetische Fixtures definieren.
2. Für P1/P2-Formate je Referenzplattform die tatsächlich benötigten Varianten und Decoder-/Encodergrenzen bestimmen.
3. Für alle zehn Referenzprofile Claims, genaue Quellfundstellen und gepinnte MAME-/Emulatorstände ergänzen.
4. Rechte- und Speicherortmanifest für lokale kommerzielle ROM-/BIOS-Testdaten festlegen; öffentliche Testdaten ausschließlich T0–T2.
5. Die P0/P1-Formatreihenfolge mit der Produktpriorisierung und den Abhängigkeiten in D13 abgleichen.
6. Alle AC-IDs und FR-IDs automatisiert auf fehlende oder verwaiste Verknüpfungen prüfen.
7. ADRs für Lizenz, Persistenz/Projektformat, Plugin-Isolation, Toolchain und Qt-Deployment vorbereiten.

D29/D30 beschreiben die Regeln und Nachweispflichten; sie behaupten nicht, dass die genannten Formate bereits implementiert oder vollständig erforscht sind.


## Vertiefung nach D31 – Plattformprofile und MAME-Auswertung

D31 ergänzt konkrete technische Konsequenzen für SNES-Mapping, Saturn-Multi-Bus/Multi-CPU, CPS-3-Security-/SIMM-/CD-Kette, CPS-2-Artefaktansichten, Neo-Geo-CPU-/ROM-Regionen und NAOMI-Medienvarianten.

Noch nicht als abgeschlossen gelten:
1. Die zehn Referenzfälle benötigen konkrete, revisionsgenaue Modell-/Board- und Regionsidentitäten.
2. Alle MAME-Treiber müssen auf konkrete Commits/Releases gepinnt und die relevanten Adressmaps, Maschinenkonfigurationen, ROM-/Diskregionen und Init-Pfade mit genauen Fundstellen erfasst werden.
3. Für NAOMI ist der konkrete aktuelle Treiberpfad im MAME-Quellbaum noch zu identifizieren; historische Forks dienen nur als Recherchehinweis.
4. Offizielle oder starke Hardwareunterlagen müssen die MAME-Annahmen für Busse, DMA, Timing, Schutz und physische Bestückung gegenprüfen.
5. Die in D31 beschriebenen Erweiterungen müssen in D23/D28 umgesetzt und mit synthetischen Testvektoren hinterlegt werden.
6. AC-106 bis AC-108 sind in spätere Verifikations- und Testplanung aufzunehmen.

D31 ist eine vertiefte Spezifikation auf Basis sichtbarer Recherchequellen, aber noch kein vollständiges Claim-Register mit gepinnten Commits und exakten Codefundstellen.
