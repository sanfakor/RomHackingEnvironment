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

## Nächste Planungsaufgaben

1. Spezifikationen gegen alle ursprünglichen Anforderungen prüfen.
2. Repräsentative Plattformprofile und Testdatenstrategie planen.
3. Noch offene Technologieentscheidungen anhand nachvollziehbarer Kriterien bewerten.
4. Abnahmekriterien und Rückverfolgbarkeit mit dem Projektinhaber durchgehen.
5. Erst nach vollständiger Planung und ausdrücklicher Freigabe mit Implementierung beginnen.
