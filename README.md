# RomHackingEnvironment

**Universelle, plattformübergreifende ROM-Hacking-IDE – Planungsrepository**

Die RomHackingEnvironment (RHE) wird als kostenlose Open-Source-IDE für ROM-Hacking, Game-Modding und Reverse Engineering konzipiert. Zielplattformen sind **alle Videospielkonsolen, Handhelds, Retrocomputer und Arcade-Systeme**. Dazu gehören ausdrücklich Neo Geo, CPS-1/CPS-2/CPS-3, Sega NAOMI und weitere Automatenplattformen.

Dieses Repository enthält ausschließlich die **Planung und Spezifikation**. Die Anwendung wird hier noch nicht programmiert. Die technische Grundrichtung ist C++20 für die Engine, Qt 6 für die Benutzeroberfläche und CMake für den Build; Zielbetriebssysteme sind Windows, Linux und macOS.

## Verbindliche Produktgrundsätze
- Vollständige ROM-Hacking-Arbeitsumgebung mit spezialisierten Editoren und Werkzeugen.
- KI ist optional. Kernfunktionen müssen offline und vollständig ohne KI/Cloud nutzbar sein.
- MAME-Integration einschließlich korrekter Verwaltung komplexer Arcade-ROM-Sets.
- Nicht-destruktive Arbeitsweise und konsequenter Schutz der Originaldateien.
- Modulare Erweiterungen mit begrenzten Berechtigungen.
- Autonomer Entwicklungsagent als optionales Werkzeug für Bauen, Testen, Fehleranalyse und Dokumentation.

## Dokumentation
- [Projektauftrag](docs/00-projektauftrag.md)
- [Umfang und Plattformabdeckung](docs/01-umfang-und-plattformen.md)
- [Funktionale Anforderungen](docs/02-funktionale-anforderungen.md)
- [Architekturkonzept](docs/03-architekturkonzept.md)
- [Roadmap](docs/04-roadmap.md)
- [Offene Entscheidungen](docs/05-offene-entscheidungen.md)
- [Editoren und Werkzeugmodule](06-editoren-und-werkzeugmodule.md)
- [MAME und Arcade-ROM-Verwaltung](07-mame-und-arcade-romverwaltung.md)
- [KI und autonomer Entwicklungsagent](08-ki-und-entwicklungsagent.md)
- [Sicherheit und Arbeitsweise](09-sicherheit-und-arbeitsweise.md)
- [Plugin- und Erweiterungssystem](10-plugin-system.md)
- [Plattform- und Kompatibilitätsmatrix](11-plattformmatrix.md)

**Projektstatus:** Anforderungs- und Architekturplanung. Keine Anwendungsimplementierung.
