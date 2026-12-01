# Plattformfamilien-Katalog

## 1. Ziel und Geltungsbereich

Die RHE soll alle Videospielkonsolen, Handhelds, Retrocomputer und Arcade-Systeme berücksichtigen. Dieser Katalog definiert eine offene Taxonomie, mit der Plattformen erfasst und systematisch spezifiziert werden. Er ist ausdrücklich keine abschließende Liste und keine Beschränkung auf die genannten Beispiele.

Jede konkrete Plattform wird als Profil mit Hersteller, Systemfamilie, Modell, Revision, Medien, Hardware, Formaten, Emulatoren und Fähigkeitsnachweisen erfasst.

## 2. Plattformklassen

### 2.1 Heimkonsolen und Hybridkonsolen
- frühe diskrete und programmierbare Konsolen;
- 8-Bit-, 16-Bit-, 32-Bit-, 64-Bit- und spätere Generationen;
- Cartridge-, Modul-, optische und proprietäre Medien;
- Systeme mit Mappern, Memory-Management-Controllern und Spezialchips;
- Mehrprozessor-, Co-Prozessor- und DSP-basierte Systeme;
- hybride und portable Konsolen.

### 2.2 Handhelds und mobile Spielsysteme
- dedizierte Handheld-Konsolen;
- Farb- und Monochromsysteme;
- Cartridge-, Flash- und optische Medien;
- Systeme mit ARM-, x86-, MIPS-, SH- und proprietären CPU-Familien;
- Systeme mit separaten Grafik-/Audio-Prozessoren.

### 2.3 Heimcomputer und Retrocomputer
- 8-/16-/32-Bit-Heimcomputer;
- BASIC- und ROM-basierte Systeme;
- Disketten-, Band-, Festplatten- und Cartridge-Systeme;
- Systeme mit Erweiterungsbussen und Zusatzprozessoren;
- Computer mit mehreren Betriebssystemen, Dateisystemen oder Bootformaten.

### 2.4 Arcade und Spielautomaten
- diskrete Logik- und frühe Mikroprozessorboards;
- 8-/16-/32-Bit-Arcade-Plattformen;
- Multi-CPU- und Multi-Board-Systeme;
- Cartridge-/ROM-Board-Systeme;
- CD-/GD-ROM- und Festplatten-basierte Systeme;
- Systeme mit Sicherheits-MCUs, DSPs, Sound-CPUs und Spezialhardware;
- Neo Geo MVS/AES, Capcom CPS-1/CPS-2/CPS-3, Sega NAOMI und verwandte Systeme ausdrücklich im Zielumfang;
- Taito-, Namco-, Konami-, Irem-, Atari- und weitere Herstellerfamilien.

### 2.5 Weitere spielrelevante Computerplattformen
- DOS-/PC-basierte Spieleumgebungen;
- frühe Windows- und andere Desktop-Spielplattformen;
- Workstations und spezialisierte Systeme, sofern ROM-/Firmware-/Asset-Analyse relevant ist;
- eingebettete und proprietäre Systeme mit dokumentierbaren Speicher- und Medienformaten.

## 3. Plattforminventar und Vollständigkeitsprinzip

Eine universelle Zielsetzung ist nicht durch eine statische Namensliste nachweisbar. Die RHE benötigt daher einen fortlaufenden, versionierten Plattformkatalog.

Jeder Eintrag enthält:
- kanonischen Systemnamen und alternative Namen;
- Hersteller und Systemfamilie;
- Generation und Veröffentlichungszeitraum, falls bekannt;
- Modelle und Revisionen;
- verwandte Plattformen und Hardwarevererbung;
- CPU-/Co-Prozessoren und Bus-/Speichermodelle;
- Medien und ROM-/Firmware-Strukturen;
- Grafik-, Audio- und Peripherieeigenschaften;
- relevante Formate, Kompressionen und Container;
- Emulatoren, Debugger und externe Werkzeuge;
- Quellen, Referenzdaten und Vertrauensgrad;
- Status je RHE-Fähigkeit und bekannte Einschränkungen.

Keine Plattform wird als „vollständig unterstützt“ bezeichnet, nur weil ihr Name im Katalog steht.

## 4. Plattformbeziehungen

Profile können Beziehungen ausdrücken:
- Nachfolger/Generation;
- Hardwarefamilie/Variante;
- Parent-/Clone-Beziehung, soweit für die jeweilige Plattform relevant;
- gemeinsame CPU-/Grafik-/Audio-Komponenten;
- kompatible Medien oder Formate;
- abweichende Revisionen und regionale Varianten.

Vererbung darf nur gemeinsame Eigenschaften übernehmen. Abweichende Hardware, Mappingregeln und Medienstrukturen müssen explizit überschrieben werden.

## 5. Abdeckungsdimensionen

Für jedes Profil werden getrennte Fähigkeiten bewertet:
1. Identifikation und Metadaten;
2. Import und Integritätsprüfung;
3. Binär-/Hex-Analyse;
4. Grafik-/Tile-/Sprite-/Palette;
5. Map-/Level-/Objektstrukturen;
6. Text-/Zeichensatz-/Pointerdaten;
7. Audio-/Sounddaten;
8. Kompression und Container;
9. CPU-/Code-/Disassembly;
10. Emulatorstart und Steuerung;
11. Debugger-/Laufzeitanalyse;
12. Patch-Erstellung und -Prüfung;
13. automatisierte Vergleichs- und Regressionstests.

## 6. Auswahl der Referenzplattformen

Die ersten detailliert ausgearbeiteten Profile sollen unterschiedliche technische Herausforderungen repräsentieren. Auswahlkriterien:
- verschiedene CPU-/ISA-Familien;
- lineare und bankgeschaltete Speicherabbildungen;
- unterschiedliche Grafik- und Audioarchitekturen;
- Cartridge-, Disketten-, optische und Arcade-Medien;
- unterschiedliche Kompressions- und Dateisystemformate;
- Multi-CPU-/Co-Prozessor-Systeme;
- vorhandene, belastbare Debugger- und Emulatorzugänge;
- reproduzierbare und rechtlich nutzbare Testdaten.

Die Auswahl ist eine Reihenfolge für die Spezifikation und späteren Nachweis, kein Ausschluss anderer Systeme.

## 7. Pflege und Qualität

- Neue Profile müssen Quellen und Unsicherheiten dokumentieren.
- Profiländerungen sind versioniert und nachvollziehbar.
- Abweichende Revisionen dürfen nicht unbemerkt zusammengeführt werden.
- Adapterkompatibilität muss gegen Profilversionen deklarieren.
- Veraltete oder widersprüchliche Informationen werden gekennzeichnet.
- Die Plattformmatrix und Anforderungsnachverfolgung werden bei Änderungen aktualisiert.

## 8. Abnahme

Ein Plattformprofil gilt als spezifiziert, wenn alle bekannten Pflichtfelder ausgefüllt oder ausdrücklich als unbekannt markiert sind, relevante Beziehungen dokumentiert sind, Quellen vorliegen und die geplanten Fähigkeiten samt Nachweisen abgegrenzt wurden.
