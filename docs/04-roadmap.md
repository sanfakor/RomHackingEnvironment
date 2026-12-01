# Roadmap

Die Roadmap beschreibt die Planungs- und spätere Umsetzungsreihenfolge. Die aktuelle Repository-Arbeit bleibt auf der Spezifikationsebene.

## Phase 0 – Anforderungen konsolidieren
- Produktumfang, Editoren und Plattformfamilien vollständig erfassen
- Sicherheits- und Offline-Anforderungen festschreiben
- MAME-ROM-Set-Anforderungen präzisieren
- Muss-/Soll-/Kann-Prioritäten und Abnahmekriterien festlegen

**Ergebnis:** freigegebene Anforderungsbasis.

## Phase 1 – Plattform- und Werkzeuganalyse
- Plattformmatrix für Konsolen, Handhelds, Retrocomputer und Arcade aufbauen
- Emulatoren und Debugger nach Plattformfamilien erfassen
- MAME-Metadaten, Set-Beziehungen, BIOS, CHD und Set-Modi analysieren
- Editor- und Formatwerkzeuge vergleichen
- Lizenz-, Sicherheits- und Offline-Betrieb prüfen

**Ergebnis:** Integrations- und Supportmatrix.

## Phase 2 – Detaillierte Produkt- und Architekturplanung
- Editor-Framework und gemeinsame Dokumentmodelle spezifizieren
- C++20-/Qt-6-/CMake-Buildarchitektur konkretisieren
- Plugin- und Adapterverträge entwerfen
- Sicherheits- und Berechtigungsmodell festlegen
- KI-Option und separaten Entwicklungsagenten spezifizieren
- Datenmodell und Projektstruktur definieren

**Ergebnis:** vollständige technische Spezifikation und ADRs.

## Phase 3 – Kern-IDE und sicherer Dateiarbeitsablauf
Spätere Implementierungsphase: Projektverwaltung, Originalschutz, Arbeitskopien, Hex-Ansicht, Undo/Redo, Diff und nachvollziehbares Speichern.

## Phase 4 – Editor- und Formatmodule
Grafik/Tile, Map/Level, Text, Audio, Code/Disassembly, Kompression, Dateisysteme, Patches und Assetwerkzeuge schrittweise ergänzen.

## Phase 5 – Emulatoren, MAME und Debugging
MAME-Set-Verwaltung, Arcade-Debugging, weitere Emulatoradapter, Speicher-/Registeransichten, Breakpoints, Traces und automatisierte Vergleichsläufe.

## Phase 6 – Erweiterungen und optionale KI
Plugin-SDK, lokale/externe KI-Adapter, optionale ROM-Hacking-Agenten und separater autonomer Entwicklungsagent.

## Phase 7 – Plattformabdeckung und Veröffentlichung
Windows/Linux/macOS-Paketierung, Kompatibilitätsmatrix, Dokumentation, Tests, Release-Prozess und Open-Source-Veröffentlichung.

**Wichtig:** Keine Implementierungsphase beginnt, bevor die Planung ausreichend vollständig und vom Projektinhaber freigegeben ist.
