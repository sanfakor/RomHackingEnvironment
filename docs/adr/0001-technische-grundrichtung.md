# ADR-0001: Technische Grundrichtung und Zielplattformen

- **Status:** Angenommen (Vorgabe des Projektinhabers)
- **Datum:** 2026-12-01

## Kontext
Die RHE soll eine universelle, kostenlose Open-Source-ROM-Hacking-IDE für Windows, Linux und macOS werden. Sie soll eine native, leistungsfähige Engine und eine plattformübergreifende integrierte Oberfläche besitzen.

## Entscheidung
Die technische Grundrichtung wird wie folgt festgelegt:

- C++20 für die Kern-Engine und performancekritische Komponenten.
- Qt 6 für die plattformübergreifende Benutzeroberfläche.
- CMake als Build- und Projektkonfigurationssystem.
- Windows, Linux und macOS als Zielbetriebssysteme.

Die IDE muss offline und ohne KI vollständig nutzbar sein. KI ist eine optionale Schicht und darf keine zwingende Abhängigkeit des Kernsystems werden.

## Begründung
Diese Grundrichtung wurde vom Projektinhaber vorgegeben und bildet die Planungsbasis für die weitere Architektur- und Werkzeugauswahl.

## Konsequenzen
- Die Architekturplanung muss C++20, Qt 6 und CMake berücksichtigen.
- Build-, Test- und Paketierungsplanung muss Windows, Linux und macOS abdecken.
- Qt-Module, Compiler-Mindestversionen, Toolchains, externe Bibliotheken und Paketierungsdetails bleiben Gegenstand separater Detailentscheidungen.
- KI- und Cloud-Dienste dürfen nicht im kritischen Pfad der Kernfunktionen liegen.

## Nicht Bestandteil dieser Entscheidung
Diese ADR legt weder eine konkrete Datenbank noch ein Plugin-IPC-Protokoll, eine Open-Source-Lizenz oder konkrete Emulator-/Debuggerbibliotheken fest.
