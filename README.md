# RomHackingEnvironment

**Universelle, plattformübergreifende ROM-Hacking-IDE – Planungsrepository**

Die RomHackingEnvironment (RHE) wird als kostenlose Open-Source-IDE für ROM-Hacking, Game-Modding und Reverse Engineering konzipiert. Langfristig bleibt die Plattformarchitektur erweiterbar. Der **erste Planungs- und Referenzumfang** konzentriert sich auf Videospielkonsolen, Handhelds und Arcade-Systeme; Heim-/Retrocomputer werden zunächst zurückgestellt und können später ergänzt werden. Dazu gehören ausdrücklich Neo Geo, CPS-1/CPS-2/CPS-3, Sega NAOMI und weitere Automatenplattformen.

Dieses Repository enthält ausschließlich die **Planung und Spezifikation**. Die Anwendung wird hier noch nicht programmiert. Die technische Grundrichtung ist C++20 für die Engine, Qt 6 für die Benutzeroberfläche und CMake für den Build; Zielbetriebssysteme sind Windows, Linux und macOS.

## Verbindliche Produktgrundsätze
- Vollständige ROM-Hacking-Arbeitsumgebung mit spezialisierten, integrierten Editoren und Werkzeugen.
- Universeller Zielumfang; Plattformen werden transparent nach tatsächlicher Fähigkeit und Testnachweis eingestuft.
- KI ist optional. Kernfunktionen müssen offline und vollständig ohne KI/Cloud nutzbar sein.
- MAME-Integration einschließlich korrekter Verwaltung komplexer Arcade-ROM-Sets.
- Nicht-destruktive Arbeitsweise und konsequenter Schutz der Originaldateien.
- Modulare Erweiterungen mit begrenzten Berechtigungen.
- Autonomer Entwicklungsagent als optionales Werkzeug für Bauen, Testen, Fehleranalyse und Dokumentation.


## AI Development

RHE is being planned and documented with substantial assistance from AI. AI contributions are recorded transparently; this does not imply that the application has already been implemented.

| Agent / System | Model | Role and contribution |
|---|---|---|
| ChatGPT | OpenAI GPT-6 | Primary AI planning and documentation assistance: requirements analysis, architecture and module specifications, platform/hardware research, acceptance criteria, traceability, repository documentation updates and review support. |

**Human oversight:** The project owner provides product direction, requirements and priorities; reviews architectural choices and research conclusions; validates decisions; and retains approval authority over implementation, security-sensitive changes, licensing, releases and scope changes.

**Development status:** The current repository work is specification/planning only. No application implementation is claimed. The AI contribution record will be updated when additional agents or models take on identifiable tasks. Model names describe the model used for the recorded work, not an endorsement or guarantee of correctness; technical claims remain subject to source verification and human review.

## Dokumentation

| Dokument | Inhalt |
|---|---|
| [Projektauftrag](docs/00-projektauftrag.md) | Vision, Ziele und Leitlinien |
| [Umfang und Plattformabdeckung](docs/01-umfang-und-plattformen.md) | Systemfamilien und Medien |
| [Funktionale Anforderungen](docs/02-funktionale-anforderungen.md) | Funktionale Anforderungen FR |
| [Architekturkonzept](docs/03-architekturkonzept.md) | Technische und logische Architektur |
| [Roadmap](docs/04-roadmap.md) | Planungs- und spätere Umsetzungsphasen |
| [Offene Entscheidungen](docs/05-offene-entscheidungen.md) | Noch nicht festgelegte Detailfragen |
| [Editoren und Werkzeugmodule](docs/06-editoren-und-werkzeugmodule.md) | Modulübersicht und gemeinsame Regeln |
| [MAME und Arcade-ROM-Verwaltung](docs/07-mame-und-arcade-romverwaltung.md) | Arcade-Sets, Abhängigkeiten und Debugging |
| [KI und autonomer Entwicklungsagent](docs/08-ki-und-entwicklungsagent.md) | Optionale KI-Funktionen |
| [Sicherheit und Arbeitsweise](docs/09-sicherheit-und-arbeitsweise.md) | Schutz- und Berechtigungsmodell |
| [Plugin- und Erweiterungssystem](docs/10-plugin-system.md) | Erweiterungsschnittstellen |
| [Plattform- und Kompatibilitätsmatrix](docs/11-plattformmatrix.md) | Plattformfamilien und Fähigkeitsstufen |
| [Detaillierte Editor-Spezifikationen](docs/12-editor-spezifikationen.md) | Datenmodelle, Workflows und Validierung |
| [Prioritäten und Abhängigkeiten](docs/13-prioritaeten-und-abhaengigkeiten.md) | Planungsreihenfolge und Modulabhängigkeiten |
| [Abnahmekriterien](docs/14-abnahmekriterien.md) | Messbare Produkt- und Qualitätskriterien |
| [Anforderungsnachverfolgung](docs/15-anforderungsnachverfolgung.md) | FR-zu-Modul-zu-Abnahme-Zuordnung |
| [Autonomer Entwicklungsprozess](docs/16-autonomer-entwicklungsprozess.md) | Modellunabhängiger Agentenvertrag und Ablauf |
| [Plattformfamilien-Katalog](docs/17-plattformfamilien-katalog.md) | Systemklassen, Hardwareprofile und Abdeckungsstrategie |
| [CPU- und Hardwarearchitekturen](docs/18-cpu-und-hardwarearchitekturen.md) | Prozessoren, Speicher- und Busmodelle |
| [Emulator- und Debugger-Integrationen](docs/19-emulator-debugger-integrationen.md) | Adapterfähigkeiten und Integrationsverträge |
| [Entwicklungsagent-Abnahmekriterien](docs/20-entwicklungsagent-abnahmekriterien.md) | Messbare Autonomie- und Übergabekriterien |
| [Grafik-, Audio- und Speicherarchitekturen](docs/21-grafik-audio-und-speicherarchitekturen.md) | Grafikchips, Audiochips, Busse und Mapping |
| [Plattform-Referenzkatalog](docs/22-plattform-referenzkatalog.md) | Konkrete Konsolen-, Computer- und Arcadefamilien |
| [Datenmodelle und Modulverträge](docs/23-datenmodelle-und-modulvertraege.md) | Gemeinsame Domänenobjekte und Schnittstellenverträge |
| [Agentenstatus und Wiederherstellung](docs/24-entwicklungsagent-status-und-wiederherstellung.md) | Checkpoints, Modellwechsel und Recovery |
| [Build-, Test- und Release-Spezifikation](docs/25-build-test-und-release-spezifikation.md) | Buildmatrix, Testpyramide, CI und Release |
| [Werkzeugbewertung](docs/26-emulator-und-reverse-engineering-werkzeugbewertung.md) | Dokumentationsbasierte Bewertung von Emulatoren und RE-Werkzeugen |
| [Technische Referenzprofile](docs/27-technische-referenzprofile.md) | Zehn konkrete Plattformfälle mit Hardware-, Speicher- und Testprofilen |
| [Modulweise Daten- und Schnittstellenverträge](docs/28-modulweise-daten-und-schnittstellenvertraege.md) | Eingaben, Ausgaben, Fähigkeiten und Invarianten jedes Werkzeugmoduls |
| [Format- und Kompressionskatalog](docs/29-format-und-kompressionskatalog.md) | Formatfamilien, Prioritäten und Adapteranforderungen |
| [Evidenz- und Testdatenregister](docs/30-evidenz-und-testdatenregister.md) | Quellenqualität, Claims, Testdatenrechte, TOSEC-Archivmetadaten und Testnachweise |
| [Vertiefte Referenzfälle und MAME-Quellcodeauswertung](docs/31-vertiefte-referenzfaelle-und-mame-quellcodeauswertung.md) | SNES, Saturn, CPS-2/3, Neo Geo, NAOMI und systematische MAME-Treiberanalyse |
| [Gepinnte MAME-Quelllandkarte](docs/32-gepinnte-mame-quelllandkarte.md) | Commit-gepinnte MAME-Treiberpfade, Blob-IDs, Fundstellen und offene Prüfungen |

| [Plattformprofile und Referenzkonfigurationen](docs/33-plattformprofile-und-referenzkonfigurationen.md) | Zehn festgelegte Konsolen-/Handheld-/Arcade-Referenzfälle und konkrete Profilidentitäten |
| [Machbarkeitstest autonomer Entwicklungsagent](docs/34-machbarkeitstest-autonomer-entwicklungsagent.md) | Reproduzierbarer Test für autonome Planungsvervollständigung ohne Chatverlauf |

## Planungsstatus

**Dieses Repository bleibt bis zu einer ausdrücklichen Freigabe ein Planungsrepository.** Dokumente dürfen spezifiziert, geprüft und überarbeitet werden. Es werden hier keine Anwendungsquelltexte, Build-Skripte oder lauffähigen Prototypen erstellt.

Die technische Grundrichtung lautet C++20, Qt 6 und CMake. Konkrete Bibliotheken, Datenbank, Plugin-IPC, Lizenz und weitere nicht entschiedene Details werden nicht vorweggenommen.
