# Plattform- und Kompatibilitätsmatrix

## Zweck
Die RHE beansprucht einen universellen Zielumfang, aber nicht jede Plattform wird am ersten Tag denselben Funktionsumfang besitzen. Dieses Dokument definiert, wie Unterstützung transparent erfasst und schrittweise erweitert wird.

## Plattformfamilien
Die Matrix muss mindestens folgende Familien abdecken und jederzeit erweiterbar bleiben:

| Familie | Beispiele (nicht abschließend) | Besondere Aspekte |
|---|---|---|
| 8-/16-Bit-Konsolen | Atari, Nintendo, Sega, NEC, SNK | Bank Switching, Mapper, Tile-/Sprite-Grafik, ältere CPUs |
| 32-/64-Bit-Konsolen | Sony, Nintendo, Sega, Microsoft und weitere | komplexe Speicherlayouts, mehrere Prozessoren, optische Medien |
| Handhelds | Nintendo, Sega, Sony und weitere | kompakte Medien, spezielle Grafik-/Audiohardware |
| Retrocomputer | 8-/16-/32-Bit-Heimcomputer | Disketten, Dateisysteme, Speicherbereiche, Peripherie |
| Arcade | Neo Geo, CPS, NAOMI, Taito, Namco, Konami und weitere | ROM-Sets, BIOS, Parent/Clone, CHD, Multi-CPU |
| Proprietäre Systeme | kundenspezifische und schwer dokumentierte Hardware | Profile, manuelle Zuordnung, begrenzte Supportstufen |

## Fähigkeitsstufen
Jede Plattform erhält eine Matrix mit diesen unabhängigen Fähigkeiten:
- Identifikation und Metadaten
- ROM-/Medienimport und Integritätsprüfung
- Hex-/Binäranalyse
- Grafik-/Tile-/Map-Ansicht
- Text- und Audioanalyse
- Kompressions- und Dateisystemunterstützung
- Codeanalyse und Disassembly
- Emulatorstart und Steuerung
- Debugger, Register, Speicher, Break-/Watchpoints
- Patch-Workflow
- automatisierte Tests und Vergleich
- KI-Adapter, sofern aktiviert

## Statuswerte
Jede Fähigkeit wird als eine der folgenden Stufen ausgewiesen:
- **Geplant:** noch nicht untersucht oder umgesetzt.
- **In Analyse:** technische Machbarkeit wird geprüft.
- **Teilweise:** nur bestimmte Revisionen oder Formate unterstützt.
- **Unterstützt:** getestet und mit dokumentiertem Umfang verfügbar.
- **Eingeschränkt:** nutzbar, aber mit klar benannten Grenzen.
- **Nicht unterstützt:** derzeit keine Funktion vorhanden.

## Nachweispflicht
Jede Einstufung „Unterstützt“ benötigt einen reproduzierbaren Testnachweis, relevante Werkzeug-/Adapterversionen und bekannte Einschränkungen. Vermutete Kompatibilität darf nicht als bestätigte Unterstützung dargestellt werden.

## Priorisierung
Die Reihenfolge der Plattformimplementierung wird nach Nutzerbedarf, Werkzeugverfügbarkeit, Repräsentativität der Hardware und Aufwand festgelegt. Der universelle Zielumfang bleibt bestehen; eine frühe Priorisierung einzelner Plattformen ist keine dauerhafte Ausschließung anderer Systeme.
