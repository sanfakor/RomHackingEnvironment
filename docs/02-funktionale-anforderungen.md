# Funktionale Anforderungen

Die Anforderungen beschreiben das angestrebte Verhalten, nicht bereits implementierte Funktionen.

## Projektverwaltung
- **FR-001:** Eigene Arbeitsbereiche für Spiele und Softwareprojekte anlegen.
- **FR-002:** Plattform, Hardwarevariante, Region, Revision und Eingabematerial erfassen.
- **FR-003:** Arbeitsstände und Experimente voneinander trennen.
- **FR-004:** Sitzungen mit Fortschritt, Erkenntnissen, Aufgaben und offenen Fragen wiederaufnehmen.

## Eingabematerial und Integrität
- **FR-010:** Originaldateien unverändert und getrennt von Arbeitskopien aufbewahren.
- **FR-011:** Dateien mit geeigneten Prüfsummen identifizieren.
- **FR-012:** Herkunft, Revision, Größe und erkannte Struktur dokumentieren.
- **FR-013:** Gängige ROM-, Disk-, CD- und plattformspezifische Abbildformate berücksichtigen.

## Analyse
- **FR-020:** Binärdaten anzeigen, durchsuchen und vergleichen.
- **FR-021:** Disassembler, Decompiler und statische Analysewerkzeuge integrieren können.
- **FR-022:** Adressen, Speicherbereiche, Funktionen, Datenstrukturen und Symbole annotieren.
- **FR-023:** Analyseergebnisse mit Herkunft und Werkzeugkontext speichern.
- **FR-024:** Plattformabhängige Analysefunktionen über Profile und Erweiterungen bereitstellen.

## Debugging
- **FR-030:** Emulatoren und Debugger über Adapter anbinden.
- **FR-031:** MAME für unterstützte Arcade-Systeme als priorisierte Integration prüfen.
- **FR-032:** Breakpoints, Speicheransichten, Register, Disassembly und Traces zugänglich machen, soweit das Zielwerkzeug dies unterstützt.
- **FR-033:** Laufzeitbeobachtungen mit statischen Analyseobjekten verknüpfen.
- **FR-034:** Nicht verfügbare Funktionen ausdrücklich kennzeichnen.

## Änderungen und Patches
- **FR-040:** Änderungen nur auf Arbeitskopien oder versionierten Änderungsständen ausführen.
- **FR-041:** Änderungen als nachvollziehbare Patches oder Änderungssätze exportieren.
- **FR-042:** Integrität und Anwendbarkeit vor dem Export prüfen.
- **FR-043:** Originaldateien niemals stillschweigend überschreiben.
- **FR-044:** Änderungen mit Begründung, Analysebezug und Teststatus dokumentieren.

## Tests
- **FR-050:** Testfälle und Vergleichsszenarien definieren.
- **FR-051:** Original und modifizierten Stand unter möglichst gleichen Bedingungen vergleichen.
- **FR-052:** Testergebnisse, Logs und relevante Zustände speichern.
- **FR-053:** Regressionen und Abweichungen sichtbar machen.

## KI und Automatisierung
- **FR-060:** KI soll Aufgaben planen, Hypothesen formulieren, Analysen erklären und Ergebnisse dokumentieren.
- **FR-061:** Spezialisierte Agenten und dynamische Zusammenarbeit ermöglichen.
- **FR-062:** Agentenaktivitäten und Werkzeugaufrufe protokollieren.
- **FR-063:** Aussagen soweit möglich auf Dateien, Adressen, Logs, Traces oder Werkzeugergebnisse zurückführen.
- **FR-064:** Unsichere und widersprüchliche Ergebnisse kenntlich machen.
- **FR-065:** Kritische Dateioperationen und externe Aktionen durch Sicherheitsregeln begrenzen.
- **FR-066:** Modell- und Anbieterwechsel ermöglichen.

## Wissen und Bedienung
- **FR-070:** Projektbezogene Erkenntnisse dauerhaft speichern und auffinden.
- **FR-071:** Allgemeines Plattformwissen von projektspezifischen/vertraulichen Daten trennen.
- **FR-072:** Entscheidungen, offene Fragen und verworfene Hypothesen nachvollziehbar halten.
- **FR-080:** CLI/TUI und eine mögliche grafische Oberfläche als Bedienwege berücksichtigen.
- **FR-081:** Kernfunktionen über dokumentierte Schnittstellen erreichbar machen.
- **FR-082:** Plattformprofile und Werkzeugadapter modular erweitern.
