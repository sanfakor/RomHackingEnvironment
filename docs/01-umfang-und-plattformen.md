# Umfang und Plattformabdeckung

## Grundsatz
Die RHE ist eine universelle ROM-Hacking-IDE mit modular erweiterbarem Plattformmodell. Der erste Planungs- und Referenzumfang konzentriert sich auf Videospielkonsolen, Handhelds und Arcade-Systeme. Heim-/Retrocomputer werden für diesen ersten Entwurf ausdrücklich zurückgestellt und können später ergänzt werden. Die Plattformliste bleibt offen und erweiterbar.

## Konsolen und Handhelds
Zu berücksichtigen sind 8-, 16-, 32- und 64-Bit-Systeme, Handhelds, modulbasierte Systeme, Flash-Speicher, Disketten, optische Medien und hybride Formate. Dazu zählen unter anderem Plattformen von Atari, Nintendo, Sega, Sony, Microsoft, NEC, SNK und weiteren Herstellern.

## Retrocomputer
Auch klassische Heimcomputer und computerbasierte Spielplattformen gehören zum Zielumfang. Dazu zählen unterschiedliche CPU-Familien, Speicherlayouts, Disketten- und Bandformate, Dateisysteme, ausführbare Formate und Peripherie.

## Arcade-Systeme
Arcade-Systeme sind gleichwertiger Kernbereich. Ausdrücklich einzuplanen sind:
- SNK Neo Geo / MVS / AES
- Capcom CPS-1, CPS-2 und CPS-3
- Sega-Systeme einschließlich NAOMI und verwandter Plattformen
- Taito, Namco, Konami, Irem, Atari und weitere Arcade-Boards
- Proprietäre Boards, Multi-CPU-Systeme, Sound-CPUs, DSPs und Spezialcontroller

MAME ist eine zentrale Integration für Arcade-Emulation, Debugging und ROM-Set-Verwaltung. Die konkrete Funktionsunterstützung wird je System dokumentiert.

## Medien und Formate
- ROM-Cartridges und Speicherabbilder
- Disketten-, Festplatten- und optische Datenträgerabbilder
- Arcade-ROM-Sets und CHD-Medien
- Container, Archive, komprimierte und verschlüsselte Formate
- Dateisysteme und plattformspezifische Paketformate
- Assets, Grafiken, Tilemaps, Texte, Audio und ausführbarer Code

## Unterstützungsstufen
Jedes System erhält eine differenzierte Bewertung:
1. Identifikation von Plattform, Revision und Dateiformat
2. Import, Integritätsprüfung und statische Dateianalyse
3. Editoren für unterstützte Daten- und Assettypen
4. CPU-/Codeanalyse und Disassembly
5. Emulator- und Debugger-Anbindung
6. Patch-Erstellung und Validierung
7. Automatisierte Tests und Vergleichsläufe

Eine Plattform kann stufenweise unterstützt werden. Die Matrix muss reale Fähigkeiten, benötigte externe Werkzeuge, Nachweise und Einschränkungen ausweisen.

## Nicht-Ziele
- Keine Beschränkung auf ein einzelnes Spiel oder eine einzelne Hardwaregeneration.
- Keine Pflicht zur KI- oder Cloud-Nutzung.
- Keine automatische Veränderung unbekannter Dateiformate.
- Keine ungefragte Ausführung importierter Programme, Skripte oder Plugins.
- Keine Verteilung urheberrechtlich geschützter ROM-Inhalte.
