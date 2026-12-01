# Offene Entscheidungen

Dieses Dokument verhindert, dass Vorschläge versehentlich als festgelegte Projektentscheidungen behandelt werden.

| Thema | Zu klärende Frage | Status |
|---|---|---|
| Programmiersprache | Eine Kernsprache oder mehrere klar getrennte Komponenten? | Offen |
| UI | CLI/TUI zuerst, GUI parallel oder später? | Offen |
| GUI-Framework | Welche Optionen sind plattformübergreifend und wartbar? | Offen |
| KI-Orchestrierung | Agentenframework, eigene Orchestrierung oder hybride Lösung? | Offen |
| LLM-Anbindung | Lokale Modelle, APIs, OpenAI-kompatible Schnittstellen, Modellwechsel? | Offen |
| Persistenz | Relationale Daten, Dateisystem, Suchindex oder Hybrid? | Offen |
| Erweiterungssystem | Prozessisolation, Protokoll, Manifest, Versionierung und Berechtigungen? | Offen |
| Emulatoren | MAME als priorisierte Arcade-Integration; welche weiteren Emulatoren? | Zu bewerten |
| Debugger | Wie werden unterschiedliche Debugger-Fähigkeiten vereinheitlicht? | Offen |
| Analysewerkzeuge | Welche Disassembler und Reverse-Engineering-Tools werden integriert? | Offen |
| Patchformate | IPS, BPS, UPS, xdelta und plattformspezifische Formate? | Offen |
| Lizenz | Welches Lizenzmodell passt zu Abhängigkeiten und Projektzielen? | Offen |
| Betriebssysteme | Welche Systeme sollen zuerst unterstützt werden? | Offen |

## Entscheidungsverfahren
Grundlegende Technologie- und Architekturentscheidungen werden als Architecture Decision Records (ADR) dokumentiert. Ein ADR enthält Kontext, Problem, Alternativen, Kriterien, Entscheidung, Begründung, Konsequenzen und Status.

## Nächste fachliche Klärungen
1. Welche Funktionen müssen in der ersten nutzbaren Version zwingend enthalten sein?
2. Soll MAME primäre Arcade-Umgebung oder ein Adapter unter mehreren sein?
3. Soll die erste Bedienoberfläche ausschließlich CLI/TUI sein oder von Beginn an eine GUI mitgeplant werden?
4. Wie sollen KI-Autonomie, manuelle Kontrolle und Freigaben bei Dateiänderungen austariert werden?
5. Welche Betriebssysteme sollen zuerst unterstützt werden?
