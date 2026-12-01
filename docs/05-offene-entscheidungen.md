# Offene Entscheidungen

Dieses Dokument enthält nur Punkte, die tatsächlich noch nicht festgelegt sind. Bereits bestätigte Anforderungen werden nicht erneut als offene Fragen geführt.

## Bereits festgelegte Vorgaben
- Produkt: universelle ROM-Hacking-IDE für Konsolen, Handhelds, Retrocomputer und Arcade-Systeme.
- Technische Grundrichtung: C++20-Kern, Qt-6-Oberfläche, CMake.
- Zielbetriebssysteme: Windows, Linux und macOS.
- Kostenloses Open-Source-Projekt, öffentlich auf GitHub.
- KI optional; Kernfunktionen vollständig offline und ohne KI/Cloud nutzbar.
- MAME als wichtige Arcade-Integration mit Parent/Clone, BIOS, Split/Merged und CHD-Unterstützung.
- Originalschutz, nicht-destruktive Bearbeitung und keine automatische Ausführung importierter Dateien.

## Noch offene Detailentscheidungen

| Thema | Zu klärende Detailfrage | Status |
|---|---|---|
| Open-Source-Lizenz | Welche Lizenz passt zu gewünschter Nutzung und Abhängigkeiten? | Offen |
| Qt 6 | Welche Qt-Module und Lizenz-/Deployment-Variante werden verwendet? | Offen |
| Compiler/Toolchains | Welche Mindestversionen und CI-Matrizen für Windows, Linux und macOS? | Offen |
| Plugin-IPC | In-Process-Plugins, separater Prozess oder Hybrid? | Offen |
| Plugin-Manifest | Format, Signatur, Versionierung und Kompatibilitätsregeln? | Offen |
| Persistenz | Dateibasiert, relationale Datenbank oder Hybrid? | Offen |
| Editorpriorität | Welche Editoren bilden den ersten nutzbaren Umfang? | Zu priorisieren |
| Emulatoren | Welche Konsolenemulatoren werden neben MAME zuerst integriert? | Zu priorisieren |
| MAME-Schnittstelle | Welche Funktionen über Lua, Debugger-Konsole oder weitere Schnittstellen? | Zu spezifizieren |
| KI-Adapter | Welche lokalen Laufzeitadapter und externen API-Standards? | Offen |
| Entwicklungsagent | Welche Build-/Testumgebung und welche Freigabestufen für Änderungen? | Zu spezifizieren |
| Paketierung | Installer, portable Pakete und Updateverfahren pro Betriebssystem? | Offen |

## Entscheidungsverfahren
Grundlegende Architektur- und Technologieentscheidungen werden als ADR dokumentiert. Ein ADR enthält Kontext, Alternativen, Kriterien, Entscheidung, Begründung, Konsequenzen und Status.

## Nächste Planungsaufgaben
1. Alle Editorgruppen mit konkreten Funktionen und Datenmodellen spezifizieren.
2. MAME-Set-Verwaltung und Debugger-Funktionen detaillieren.
3. Sicherheitsmodell und Plugin-Berechtigungen festschreiben.
4. Offline-Kern und optionale KI sauber voneinander abgrenzen.
5. Abnahmekriterien und priorisierte erste Produktversion definieren.
