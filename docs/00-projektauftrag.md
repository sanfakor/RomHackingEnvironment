# Projektauftrag und Leitbild

## Vision
Die RomHackingEnvironment (RHE) soll eine vollständige, universelle und lokal betreibbare ROM-Hacking-IDE werden. Sie soll alle Videospielkonsolen, Handhelds, Retrocomputer und Arcade-Systeme unterstützen – nicht nur eine ausgewählte Plattformfamilie. Die IDE vereint spezialisierte Editoren, Analysewerkzeuge, Emulatoren, Debugger, Patch-Verwaltung, Tests und Projektdokumentation in einer gemeinsamen Arbeitsumgebung.

## Produktziel
Ein Anwender soll ein Spiel als Projekt anlegen und möglichst den gesamten ROM-Hacking-Workflow in einer integrierten Umgebung durchführen können: Originalmaterial erfassen, ROM-Strukturen verstehen, Code und Assets untersuchen, Laufzeitverhalten debuggen, Änderungen entwickeln, Patches erzeugen, Tests ausführen und Ergebnisse reproduzierbar dokumentieren.

## Verbindliche Produktanforderungen
- **Universell:** Konsolen, Handhelds, Retrocomputer und Arcade-Systeme aller Hersteller und Generationen.
- **Vollständige IDE:** Hex-, Grafik-, Tile-/Map-, Text-, Audio-, Code-, Kompressions- und Dateisystem-Editoren sowie Patch-, Asset-, Script-, Cheat- und Memory-Werkzeuge.
- **Arcade-Unterstützung:** MAME-Integration und sachgerechte Verwaltung von Parent-/Clone-Sets, BIOS-Abhängigkeiten, Split-/Merged-Sets und CHD-Dateien.
- **Plattformübergreifend:** Windows, Linux und macOS.
- **Technische Grundrichtung:** C++20-Engine, Qt-6-Oberfläche und CMake-Buildsystem.
- **Open Source:** kostenlos und öffentlich auf GitHub. Die konkrete Open-Source-Lizenz ist noch festzulegen.
- **KI optional:** Die IDE muss ohne KI und ohne Cloud vollständig für ihre Kernaufgaben verwendbar sein. KI-Funktionen sind zuschaltbare Erweiterungen.
- **Offline-first:** Projektverwaltung, Editoren, Analyse, Build- und Testabläufe dürfen keine Cloud-Verbindung voraussetzen.
- **Sicher:** Originaldateien werden geschützt; unbekannte Formate werden nicht automatisch verändert; importierte Dateien werden nicht ungefragt ausgeführt.

## KI und Entwicklung
Ein optionaler autonomer Entwicklungsagent soll bei der Weiterentwicklung der RHE helfen können. Im kontrollierten Entwicklungsbereich soll er Aufgaben planen, Quellcode bearbeiten, Builds ausführen, Tests starten, Fehler analysieren und beheben sowie Dokumentation aktualisieren können. Diese Entwicklerautomatisierung ist von der normalen ROM-Hacking-Nutzung zu trennen und darf keine Schutzgrenzen der IDE umgehen.

## Zielgruppe
ROM-Hacker, Modder, Reverse Engineers, Entwickler von Fan-Patches und Übersetzungen sowie Erhaltungs- und Forschungsprojekte für klassische Software.

## Projektgrenze der aktuellen Phase
Dieses Repository enthält Planung und Spezifikation. Es wird noch keine Anwendung programmiert. Bereits vom Projektinhaber festgelegte Anforderungen werden als Vorgaben behandelt; nur tatsächlich noch nicht entschiedene Details bleiben offen.

## Erfolgskriterien
- Eine gemeinsame IDE für unterschiedliche Konsolen-, Computer- und Arcade-Plattformen.
- Umfangreiche, integrierte und erweiterbare Editor- und Analysewerkzeuge.
- Vollständige Kernnutzung offline und ohne KI.
- Zuverlässige MAME-Set-Verwaltung und Debugger-Integration.
- Nachvollziehbare, reversible Änderungen und reproduzierbare Tests.
- Sichere Erweiterungen und Schutz des Originalmaterials.
