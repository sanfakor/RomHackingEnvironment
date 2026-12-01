# Funktionale Anforderungen

Die Anforderungen beschreiben den angestrebten Produktumfang. Sie sind Spezifikationsziele, keine bereits implementierten Funktionen.

## Projekt- und Arbeitsbereichsverwaltung
- **FR-001:** Eigene Projekte für Spiele, Konsolen, Retrocomputer und Arcade-Titel anlegen.
- **FR-002:** Plattform, Hardwarevariante, Region, Revision, Medien und Eingabematerial erfassen.
- **FR-003:** Originale, Arbeitskopien, Experimente und Veröffentlichungsstände strikt trennen.
- **FR-004:** Sitzungen mit Fortschritt, Erkenntnissen, Aufgaben und offenen Fragen wiederaufnehmen.
- **FR-005:** Projektartefakte, Symbole, Patches, Notizen und Testresultate zentral verwalten.

## Eingabematerial und Integrität
- **FR-010:** Originaldateien unverändert und getrennt von Arbeitskopien aufbewahren.
- **FR-011:** Dateien mit Prüfsummen identifizieren und Integrität überwachen.
- **FR-012:** Herkunft, Revision, Größe, Format und erkannte Struktur dokumentieren.
- **FR-013:** ROM-, Disk-, CD-, CHD-, Archiv- und plattformspezifische Abbildformate berücksichtigen.
- **FR-014:** Unbekannte Formate zunächst nur erkennen/analysieren; keine automatische Veränderung.

## Editor- und Werkzeugmodule
- **FR-020:** Hex-Editor mit Suche, Vergleich, Markierungen, Adressbezug und strukturierten Ansichten.
- **FR-021:** Grafik-/Tile-Editor mit Paletten-, Tile-, Sprite- und Bildansichten.
- **FR-022:** Map-/Level-Editor für unterstützte Karten-, Layout- und Levelstrukturen.
- **FR-023:** Text-Editor für Zeichensätze, Tabellen, Pointer und Textdaten.
- **FR-024:** Audio-Werkzeuge zur Analyse und Bearbeitung unterstützter Musik-, Sample- und Sounddaten.
- **FR-025:** Code-Editor und Disassembly-Ansicht mit Symbolen, Adressen und Referenzen.
- **FR-026:** Kompressionswerkzeuge zur Erkennung, Dekompression, Bearbeitung und Re-Kompression unterstützter Formate.
- **FR-027:** Dateisystem- und Container-Editoren für unterstützte Medien und Dateisysteme.
- **FR-028:** Patch-Werkzeuge zum Erstellen, Anwenden, Vergleichen, Prüfen und Exportieren von Patches.
- **FR-029:** Asset-, Script-, Cheat- und Memory-Werkzeuge für unterstützte Plattformen und Emulatoren.

## Analyse und Reverse Engineering
- **FR-030:** Binärdaten durchsuchen, visualisieren, annotieren und vergleichen.
- **FR-031:** Disassembler, Decompiler und statische Analysewerkzeuge integrieren.
- **FR-032:** Adressen, Speicherbereiche, Funktionen, Datenstrukturen und Symbole projektbezogen verwalten.
- **FR-033:** Ergebnisse mit Eingabedatei, Offset/Adresse, Werkzeugversion und Herkunft verknüpfen.
- **FR-034:** Plattformabhängige Analysefunktionen über Profile und Adapter bereitstellen.

## Emulatoren und Debugging
- **FR-040:** Emulatoren und Debugger über Adapter anbinden.
- **FR-041:** MAME für Arcade-Systeme einschließlich Debugger- und Lua-/Plugin-Möglichkeiten integrieren.
- **FR-042:** Breakpoints, Watchpoints, Register, Speicher, Disassembly, Traces und Screenshots zugänglich machen, soweit unterstützt.
- **FR-043:** Laufzeitbeobachtungen mit statischen Analyseobjekten verknüpfen.
- **FR-044:** Nicht unterstützte Funktionen und systemabhängige Einschränkungen ausdrücklich anzeigen.
- **FR-045:** Weitere Emulatoren für Konsolen und Computer modular ergänzen.

## Arcade-ROM-Verwaltung
- **FR-050:** MAME-Software- und ROM-Set-Metadaten einlesen und darstellen.
- **FR-051:** Parent-/Clone-Beziehungen und geerbte ROM-Dateien berücksichtigen.
- **FR-052:** BIOS- und Geräteabhängigkeiten erkennen und auflösen.
- **FR-053:** Split-, Merged- und Non-Merged-Set-Strukturen unterscheiden.
- **FR-054:** CHD-Dateien und deren Zuordnung zu Sets berücksichtigen.
- **FR-055:** Fehlende, zusätzliche, falsch benannte oder fehlerhafte ROM-Dateien anhand von MAME-Metadaten/Prüfsummen erkennen.
- **FR-056:** Originale Set-Dateien nicht automatisch umstrukturieren oder überschreiben.

## Änderungen, Patches und Tests
- **FR-060:** Änderungen nur auf Arbeitskopien oder versionierten Änderungsständen ausführen.
- **FR-061:** Änderungen als nachvollziehbare Patches oder Änderungssätze exportieren.
- **FR-062:** Integrität und Anwendbarkeit vor Export prüfen.
- **FR-063:** Originaldateien niemals stillschweigend überschreiben.
- **FR-064:** Änderungen mit Begründung, Analysebezug und Teststatus dokumentieren.
- **FR-065:** Testfälle, Vergleichsszenarien und reproduzierbare Ausgangszustände definieren.
- **FR-066:** Original und modifizierten Stand unter gleichen Bedingungen vergleichen.
- **FR-067:** Logs, Screenshots, Traces und Testergebnisse speichern; Regressionen sichtbar machen.

## KI und Automatisierung (optional)
- **FR-070:** KI soll optional Aufgaben planen, Hypothesen formulieren, Analysen erklären und Ergebnisse dokumentieren.
- **FR-071:** Alle Kernfunktionen müssen ohne KI, Cloud und Internetverbindung verwendbar sein.
- **FR-072:** Lokale Modelle und externe Anbieter sollen über austauschbare Adapter möglich sein; externe KI nur nach ausdrücklicher Aktivierung.
- **FR-073:** KI-Aussagen sollen auf konkrete Dateien, Adressen, Logs oder Werkzeugergebnisse verweisen.
- **FR-074:** Agentenaktivitäten und Werkzeugaufrufe müssen protokolliert werden.
- **FR-075:** Unsichere und widersprüchliche Ergebnisse müssen als solche gekennzeichnet sein.

## Erweiterbarkeit und Bedienung
- **FR-080:** Plattformprofile, Editoren, Emulatoren und Werkzeugadapter modular erweitern.
- **FR-081:** Kernfunktionen über dokumentierte Schnittstellen verfügbar machen.
- **FR-082:** Eine integrierte, konsistente IDE-Oberfläche bereitstellen.
- **FR-083:** Projekt- und Werkzeugfunktionen soweit sinnvoll skriptbar und automatisierbar machen.
- **FR-084:** Plugin-Berechtigungen begrenzen und Plugins nicht ungefragt ausführen.
