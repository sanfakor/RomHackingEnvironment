# Emulator- und Reverse-Engineering-Werkzeugbewertung

## 1. Bewertungsgrundsatz
Diese dokumentationsbasierte Recherche ist keine Integrationszusage. Vor Implementierung sind konkrete Version, Betriebssystem, Lizenz, Schnittstelle und Zielsystem erneut zu prüfen. Kriterien: Plattform-/Revisionsabdeckung, API/Automatisierung, Debuggerumfang, Schnittstellenstabilität, Offlinefähigkeit, Lizenz, Wartung, Testbarkeit und Sicherheit.

## 2. MAME – priorisierte Arcade-Integration
Die offizielle Dokumentation beschreibt einen interaktiven Debugger mit CPU-/Adressraumbezug, Register-/Speicheransichten, Ausführungskontrolle, Breakpoints, Watchpoints und Traces. Lua bindet Debuggersteuerung, CPU-Debuggerobjekte, Einzelschritt, Fortsetzen und Breakpoints an. Debuggeraktivierung erfolgt über die dokumentierte Debuggeroption.

Planung: eigener priorisierter Adapter. Zielkandidaten: Start/Stop, Pause/Fortsetzen, Maschinen-/Medienidentität, CPU-Instanzen, Register-/Speicherlesen, Break-/Watchpoints, Einzelschritt, Disassembly und Trace. Schreibzugriff bleibt separat privilegiert. Zu validieren: API-Kompatibilität je Version, Buildvarianten, Multi-CPU-Zuordnung, ROM-/BIOS-/CHD-Zuordnung und reproduzierbare Tests.

## 3. Ghidra – optionaler Reverse-Engineering-Partner
Ghidra beschreibt seinen Debugger als Plugin-Sammlung für externe Debugger-Backends. Beobachtungen können in Trace-Datenbanken gespeichert und später analysiert/zurückgespult werden. Trace RMI verbindet externe Backends; die Schnittstelle ist laut Entwicklerdokumentation in Bewegung und muss versionsgebunden bewertet werden.

Planung: Ghidra ist keine Pflichtabhängigkeit und kein Emulatorersatz. Optionale Integration für Disassembly, Decompiler, Symbole, Datentypen und – sofern Backend/Ziel passen – dynamische Traces. Zu validieren: CPU-Sprachen, Headless-/Scripting-Workflows, Trace-RMI-Version, externe Debugger, Lizenz und OS-Matrix.

## 4. RetroArch/libretro – Laufzeitadapter
libretro standardisiert vor allem Audio-/Video-/Eingabe-Callbacks und Lebenszyklus zwischen Frontend und Core. Daraus folgt keine allgemeine Debugger-API und kein garantierter Register-, Breakpoint- oder Watchpointzugriff.

Planung: optionaler Adapter für Start, Medien, Eingabe, Audio/Video und tatsächlich vorhandene Core-Funktionen. Debuggerfähigkeiten nur über zusätzliche nachgewiesene Schnittstellen deklarieren. Core-Unterschiede, Content-Handling, Save-States, Frame-Steuerung und Lizenz sind zu validieren.

## 5. BizHawk – Kandidat für ausgewählte Systeme
Die Projektdokumentation beschreibt Lua-Konsole, Skriptladen/-ausführung und mehrere Emulator-Cores. Fähigkeiten sind core-/systemabhängig; allgemeine Debuggerkompatibilität darf nicht vorausgesetzt werden.

Planung: Kandidat für plattformbezogene Speicher-/Frame-/Input-Analyse. Pro Core ist eine Capability-Matrix nötig. Lua-Skripte sind ausführbarer Code und unterliegen der RHE-Sicherheitsrichtlinie. Zu validieren: APIs pro Core, Register-/Speicherzugriff, Breakpoints, Frameadvance, Save-State-Stabilität, OS und Lizenz.

## 6. Weitere Kandidatenklassen
Spezialisierte Konsolenemulatoren, Arcade-Werkzeuge, Disassembler/Decompiler proprietärer CPUs, GDB-/LLDB-Backends bei geeignetem Remote-Protokoll, Disk-/CD-/CHD-Werkzeuge und spezialisierte Grafik-/Audio-/Kompressionswerkzeuge. Priorisierung nur bei belegtem Nutzen, Wartung, Lizenz, API und Testdaten.

## 7. Integrationsstrategie
Adapter sind optional und isoliert; Fähigkeiten werden zur Laufzeit erkannt; externe Prozesse erhalten kontrollierte Argumente und minimale Pfade/Rechte; Versionen und Medienidentität werden pro Sitzung gespeichert; Read-only zuerst; Schreibrechte separat; Adaptertests gegen simulierte und reale Instanzen.

## 8. Kandidatenmatrix
| Werkzeug | Laufzeitsteuerung | Debugger | API/Skripting | Rolle |
|---|---|---|---|---|
| MAME | ja | umfangreich, dokumentiert | Lua/Debuggerbefehle | Priorität 1 Arcade |
| Ghidra | externe Backends | externe Backends/Trace | Skripting/Trace RMI | Priorität 1 RE |
| RetroArch/libretro | ja, frontendorientiert | nicht allgemein garantiert | Core-/Frontend-abhängig | optional Laufzeit |
| BizHawk | ja, coreabhängig | coreabhängig | Lua-/Toolfunktionen | ausgewählte Systeme |
| GDB/LLDB | targetabhängig | remote-targetabhängig | CLI/Remote-Protokolle | generische Backendklasse |

## 9. Quellen (abgerufen 2026-12-01)
- MAME Debugger: https://docs.mamedev.org/debugger/index.html
- MAME Lua Debugger: https://docs.mamedev.org/luascript/ref-debugger.html
- MAME Lua: https://docs.mamedev.org/luascript/index.html
- MAME Command-line: https://docs.mamedev.org/commandline/commandline-index.html
- Ghidra Debugger: https://www.ghidradocs.com/11.2_PUBLIC/help/Debugger/help/topics/Debugger/Debugger.html
- Ghidra Developer Guide: https://github.com/NationalSecurityAgency/ghidra/blob/master/DevGuide.md
- Ghidra Getting Started: https://github.com/NationalSecurityAgency/ghidra/blob/master/GhidraDocs/GettingStarted.md
- RetroArch/libretro: https://github.com/libretro/RetroArch
- BizHawk: https://github.com/TASEmulators/BizHawk

## 10. Abnahme
Ein Werkzeug gilt nur für konkrete Version, Plattform, Fähigkeit, Rechte und erfolgreichen Integrationstest als unterstützt. CLI, Lua-Konsole oder Plugin allein beweisen keine vollständige Debuggerintegration.
