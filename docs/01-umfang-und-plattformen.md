# Umfang und Plattformabdeckung

## Grundsatz
Die RHE ist für alle relevanten Videospielkonsolen und Videospielautomaten konzipiert. Die Plattformliste ist ausdrücklich nicht abschließend. Neue Systeme müssen über Profile, Adapter oder Erweiterungen ergänzt werden können.

## Konsolen
Zu berücksichtigen sind frühe 8-Bit- und 16-Bit-Systeme, Handhelds, 32-Bit- und 64-Bit-Konsolen sowie Systeme mit proprietären CPUs, Grafik- und Audioarchitekturen. Ebenso sind unterschiedliche Medien zu berücksichtigen: Modul-ROMs, Flash-Speicher, Disketten, optische Datenträger und hybride Formate.

Beispiele sind Systeme von Atari, Nintendo, Sega, Sony, Microsoft, NEC, SNK und weiteren Herstellern. Diese Aufzählung ist keine Einschränkung.

## Arcade-Systeme
Arcade-Systeme sind ein gleichwertiger Kernbereich und kein nachrangiger Sonderfall. Ausdrücklich einzuplanen sind unter anderem:
- SNK Neo Geo / MVS / AES
- Capcom CPS-1, CPS-2 und CPS-3
- Sega-Systeme einschließlich NAOMI und verwandter Plattformen
- Taito, Namco, Konami, Irem, Atari und weitere Arcade-Boards
- Proprietäre Boards, Multi-CPU-Systeme, Sound-CPUs, DSPs und Spezialcontroller

MAME ist als zentrale mögliche Integration für Emulation, Debugging und Laufzeitbeobachtung einzuplanen. Der tatsächliche Funktionsumfang ist pro System zu bewerten.

## Funktionsbereiche
- ROM-/Abbildverwaltung, Format- und Headeranalyse, Prüfsummen
- Binärvergleich und strukturierte Differenzanalyse
- Disassembly, Codeanalyse, Symbole und Annotationen
- Emulator- und Debugger-Anbindung, Traces und Laufzeitbeobachtung
- Patch-Erstellung, Versionierung, Validierung und Export
- Testfälle, Regressionstests und Vergleichsszenarien
- KI-gestützte Recherche, Analyse, Aufgabenplanung und Dokumentation
- Projektwissen, Plattformwissen und Sitzungsverwaltung

## Unterstützungsstufen
Jedes System erhält eine differenzierte Bewertung:
1. Identifikation von System und Dateiformat
2. Statische ROM-/Dateianalyse
3. CPU- und Codeanalyse / Disassembly
4. Emulator- und Debugger-Anbindung
5. Automatisierte Tests und Vergleichsläufe
6. Patch-Workflow

Eine Plattform kann in einzelnen Stufen unterstützt werden, ohne dass alle Fähigkeiten verfügbar sind. Die Support-Matrix muss Nachweise und Einschränkungen enthalten.
