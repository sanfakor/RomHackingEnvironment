# Editoren und Werkzeugmodule

## Ziel
Die RHE soll nicht nur ein ROM-Viewer oder eine Sammlung externer Programme sein, sondern eine integrierte IDE mit spezialisierten, miteinander verknüpften Editoren. Die nachfolgenden Module sind der geplante Produktumfang; die konkrete Unterstützung einzelner Formate wird über Plattformprofile und Formatadapter ausgewiesen.

## 1. Hex- und Binäreditor
- Hex-/ASCII-Ansicht mit konfigurierbarer Breite und Endianness
- Suche nach Bytes, Text, Mustern und bekannten Signaturen
- Auswahl, Markierungen, Kommentare, Labels und Adressreferenzen
- Vergleich zweier Dateien oder Versionen mit Diff-Ansicht
- Sprung zu Offsets, CPU-Adressen und gemappten Speicherbereichen
- strukturierte Datenansichten und Dateninterpretation
- Undo/Redo, Änderungsverlauf und sichere Transaktionen

## 2. Grafik- und Tile-Editor
- Tile-, Sprite-, Bitmap- und Grafikdaten darstellen
- Bittiefe, Tilegröße, Pixelreihenfolge und Planar-/Packed-Layouts konfigurieren
- Paletten anzeigen, bearbeiten und zwischen Formaten konvertieren
- Tilemaps und Sprite-Layouts visualisieren
- Änderungen mit den zugrunde liegenden ROM-Offsets verknüpfen
- Export und Import unterstützter Bildformate

## 3. Map- und Level-Editor
- Tilemaps, Layer, Kollisionsdaten und Levelstrukturen visualisieren
- Kachelsets und Paletten integrieren
- Koordinaten und Datenbereiche mit ROM-Adressen verknüpfen
- plattformspezifische Layout- und Kompressionsadapter verwenden
- Änderungen als nachvollziehbare Datenänderungen speichern

## 4. Text- und Übersetzungseditor
- Zeichensatz- und Encoding-Tabellen verwalten
- Pointertabellen und Textblöcke erkennen/anzeigen
- Kontrolle von Länge, Padding, Terminatoren und Textgrenzen
- Übersetzungs- und Originaltext gegenüberstellen
- plattformspezifische Textformate über Profile definieren

## 5. Audio-Werkzeuge
- Audioformate und Sampledaten analysieren
- unterstützte Sequenzen, Instrumente, Samples und Soundbanken anzeigen
- Audioressourcen extrahieren und ersetzen, soweit Format und Plattform bekannt sind
- Original- und bearbeitete Daten vergleichen
- plattformspezifische Soundchips und Audio-Engines über Module berücksichtigen

## 6. Code- und Disassembly-Editor
- Disassembly für unterstützte CPU-Architekturen
- Adressräume, Register, Labels, Symbole und Cross-References
- Kommentare, Funktionen und Datenbereiche
- Verknüpfung von statischer Analyse und Emulator-Debugger
- optional externe Disassembler/Decompiler integrieren

## 7. Kompressionswerkzeuge
- bekannte Kompressionsverfahren erkennen und anzeigen
- kontrolliertes Dekomprimieren und Re-Komprimieren
- Größen-, Offset- und Alignment-Anforderungen berücksichtigen
- unbekannte Verfahren nicht automatisch verändern
- Kompressionsadapter müssen Testvektoren und Validierung bereitstellen

## 8. Dateisystem- und Containereditor
- unterstützte Dateisysteme, Disk-Images und Container untersuchen
- Verzeichnisstrukturen und Dateimetadaten anzeigen
- Dateien kontrolliert extrahieren und ersetzen
- Image-Geometrie, Blockgrößen und Integrität prüfen
- Originalabbilder unverändert lassen

## 9. Patch-Studio
- Patches erstellen, anwenden, vergleichen und zurücknehmen
- Formate wie IPS, BPS, UPS und weitere nach Prüfung unterstützen
- Patch-Metadaten, Zielversion, Prüfsummen und Beschreibung verwalten
- Anwendbarkeit vor dem Schreiben validieren
- Export in getrennte Ausgabedateien

## 10. Asset-, Script-, Cheat- und Memory-Werkzeuge
- Asset-Browser mit Typ, Herkunft und ROM-Offset
- Script-Editor für ausdrücklich unterstützte Skriptsprachen
- Cheat-Verwaltung und Code-Listen pro Plattform/Emulator
- Memory-Viewer mit Suche, Watchlisten und symbolischen Referenzen
- Speicherzugriffe nur über explizit freigegebene Emulator-/Debugger-Schnittstellen

## Gemeinsame Anforderungen
Alle Editoren sollen einheitliche Projektintegration, Suchfunktionen, Undo/Redo, Änderungsverlauf, Diff, Validierung, sichere Speichertransaktionen und dokumentierte Exportpfade verwenden. Jeder Editor muss anzeigen, welche Formate er tatsächlich versteht und welche Änderungen er sicher durchführen kann.

## Priorisierung
Die Reihenfolge der Implementierung wird erst nach einer vollständigen Funktions- und Abhängigkeitsanalyse festgelegt. Die Editorgruppen selbst gehören zum angestrebten Gesamtprodukt.
