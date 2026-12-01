# Editoren und Werkzeugmodule

## Ziel und Geltungsbereich

Die RHE ist als integrierte ROM-Hacking-IDE geplant, nicht als einzelner ROM-Viewer und nicht als lose Sammlung unverbundener Programme. Die Module teilen Projekt-, Dokument-, Änderungs-, Such-, Validierungs- und Exportfunktionen. Ihre spezialisierten Datenmodelle bleiben jedoch getrennt und formatbewusst.

Die Modulübersicht beschreibt den Produktumfang. Detaillierte Datenmodelle, Workflows, Validierung und Abhängigkeiten stehen in [12 – Detaillierte Editor-Spezifikationen](12-editor-spezifikationen.md).

## Modulgruppen

1. **Binärgrundlage:** Hex-/Binäreditor, Diff, Prüfsummen, Offset- und Adressnavigation.
2. **Grafik:** Grafik-/Tile-/Sprite-Editor, Paletteneditor, Tilemap- und Map-Ansichten.
3. **Level und Struktur:** Map-/Level-Editor, Szenen-, Layout- und Kollisionsdaten.
4. **Text:** Text-/Übersetzungseditor, Zeichensatz- und Pointertabellen.
5. **Audio:** Sample-, Sequenz-, Instrumenten- und Soundbank-Werkzeuge.
6. **Code und Analyse:** Disassembly, Symbole, Cross-References, statische Analyse und Debugger-Verknüpfung.
7. **Datenformate:** Kompressionswerkzeuge, Dateisystem- und Containereditoren.
8. **Änderungen:** Patch-Studio, Änderungssätze, Versionen und Integritätsprüfung.
9. **Laufzeit und Hilfsmittel:** Asset-Browser, Script-, Cheat- und Memory-Werkzeuge.
10. **Systemintegration:** Plattformprofile, Emulator-/Debugger-Adapter und Plugins.

## Gemeinsame Editor-Vertragsanforderungen

Jeder Editor und jeder Formatadapter muss mindestens folgende Eigenschaften deklarieren:

- unterstützte Plattformfamilien, konkrete Hardwareprofile und Revisionen;
- erkannte Dateitypen, Container, Varianten und gegebenenfalls Signaturen;
- Datenmodell und Interpretationsparameter;
- Byte-Offsets, logische Adressen und deren Abbildung, sofern vorhanden;
- lesende, analysierende und schreibende Fähigkeiten als getrennte Berechtigungen;
- bekannte Einschränkungen und nicht unterstützte Varianten;
- Validierungsregeln und Fehlerklassen;
- Undo-/Redo- und Transaktionsverhalten;
- Import-, Export- und Round-trip-Eigenschaften;
- Herkunft und Version des verwendeten Adapters.

Ein Modul darf eine Fähigkeit nicht als unterstützt ausweisen, nur weil es eine Datei öffnen oder Bytes darstellen kann. Schreibfähigkeit setzt eine definierte Struktur, Validierung und einen sicheren Exportweg voraus.

## Einheitliches Dokument- und Änderungsmodell

- Quelldatei und Arbeitskopie bleiben getrennt.
- Eine Editoransicht bearbeitet ein nachvollziehbares Dokument bzw. eine definierte Datenregion.
- Änderungen werden zunächst als Änderungssatz im Projektkontext geführt.
- Undo/Redo muss die semantische Änderung und nicht nur die Bildschirmdarstellung rückgängig machen.
- Bei parallelen Änderungen muss ein Konflikt erkannt werden; stilles Überschreiben ist unzulässig.
- Speichern/Export erzeugt einen neuen Stand oder eine explizit bestätigte Ausgabe.
- Vor Export werden Grenzen, Struktur, Integrität und plattformspezifische Bedingungen geprüft.
- Jeder Export ist mit Quelle, Adapterversion, Parametern und Prüfsummen nachvollziehbar.

## 1. Hex- und Binäreditor

- Hex-/ASCII-/Binäransicht mit konfigurierbarer Breite, Gruppierung und Endianness.
- Suche nach Bytefolgen, Text, Wildcards, Masken und bekannten Signaturen.
- Auswahl, Markierungen, Kommentare, Labels und Datenbereiche.
- Dateivergleich, Versionsvergleich und konfigurierbare Diff-Ansichten.
- Sprung zu Datei-Offsets und – nur bei vorhandener Abbildung – CPU-/Busadressen.
- Strukturierte Interpretation primitiver und adapterdefinierter Datentypen.
- Prüfsummen- und Integritätsinformationen.
- Sichere, begrenzte Schreibtransaktionen mit Undo/Redo.

## 2. Grafik-, Tile-, Sprite- und Paletteneditor

- Darstellung von planaren und gepackten Pixel-/Bitplane-Daten, sofern der Adapter das Layout beschreibt.
- Konfigurierbare Tileabmessungen, Bittiefe, Bit-/Byte-Reihenfolge und Tileanordnung.
- Palettenansicht mit Rohwerten, Farbformat und Umrechnung.
- Sprite- und Kachelansichten einschließlich möglicher Flip-, Bank- und Prioritätsattribute.
- Zuordnung dargestellter Pixel und Attribute zu den zugrunde liegenden Datenbereichen.
- Import/Export von Bilddateien mit expliziter Konvertierungs- und Verlustwarnung.
- Round-trip-Prüfung, damit ein unverändertes Bild nicht unbeabsichtigt andere ROM-Daten verändert.

## 3. Map- und Level-Editor

- Darstellung von Tilemaps, Layern, Metatiles, Objekten, Kollisions- und Triggerdaten.
- Koordinaten-, Raster-, Layer- und Kameraansichten.
- Verknüpfung von Map-Einträgen mit Tile-/Sprite-Daten und Paletten.
- Anzeige von Rohwerten und dekodierten Attributen nebeneinander.
- Plattformadapter definieren Kompression, Pointer, Bankgrenzen und Layout.
- Validierung von Referenzen, Dimensionen, Grenzen und unerreichbaren/ungültigen Einträgen.
- Bearbeitung muss auf bekannte Datenregionen begrenzt bleiben.

## 4. Text- und Übersetzungseditor

- Zeichensatz-/Encodingtabellen mit bytegenauer Zuordnung.
- Textblöcke, Terminatoren, Steuerzeichen, Zeilenumbrüche und Padding.
- Pointertabellen mit Zielbereich, Adressbasis und Pointerformat.
- Längen-/Kapazitätsanzeige und Prüfung von Pointerkollisionen.
- Originaltext und Übersetzung parallel, mit Platzhaltern und Metadaten.
- Dekompressions- und Re-Kompressionsadapter, wenn Text komprimiert gespeichert ist.
- Unbekannte Steuersequenzen müssen erhalten bleiben und sichtbar markiert werden.

## 5. Audio-Werkzeuge

- Analyse unterstützter Audioformate, Samples, Sequenzen, Instrumente und Soundbanken.
- Darstellung von Sampleparametern, Loop-Punkten, Kanälen und Sequenzereignissen, sofern bekannt.
- Zuordnung zu Soundchip, Audio-CPU oder plattformspezifischer Engine über Profile.
- Extraktion und Ersatz nur bei bekanntem Container- und Datenformat.
- Prüfung von Größenlimits, Sampleformaten, Referenzen und Kompressionsanforderungen.
- Original-/Arbeitsstandvergleich und verlustbewusste Konvertierung.

## 6. Code- und Disassembly-Editor

- CPU-/ISA-spezifische Disassembly mit Architektur- und Modusangabe.
- Trennung von Datei-Offset, physischer Adresse, logischer Adresse und Laufzeitadresse.
- Register, Flags, Labels, Symbole, Funktionen und Cross-References.
- Manuelle und automatische Code-/Datenmarkierungen mit Herkunft.
- Verknüpfung zu Emulator-Debugger, Traces, Breakpoints und Speicheransichten.
- Optional integrierte externe Disassembler/Decompiler über Adapter.
- Unsichere oder heuristische Analyseergebnisse werden als solche gekennzeichnet.
- Assembler-/Code-Patching nur bei explizit unterstütztem Ziel und validiertem Ausgabeweg.

## 7. Kompressionswerkzeuge

- Erkennung bekannter Verfahren anhand belastbarer Signaturen oder expliziter Profile.
- Manuelle Parameterwahl, wenn Erkennung nicht eindeutig ist.
- Dekompression in getrennte Arbeitsartefakte.
- Re-Kompression mit Prüfung von Ausgabegröße, Alignment, Grenzen und Referenzen.
- Testvektoren und Round-trip-Tests je Algorithmus/Adapter.
- Keine automatische Veränderung bei unbekanntem Verfahren oder mehrdeutiger Erkennung.

## 8. Dateisystem- und Containereditor

- Analyse unterstützter Disk-Images, optischer Medien, Dateisysteme und proprietärer Container.
- Anzeige von Geometrie, Sektoren/Blöcken, Partitionen, Verzeichnissen und Metadaten.
- Extraktion und Ersatz einzelner Dateien in einer Arbeitskopie.
- Prüfung von Allokation, Größenlimits, Checksummen und internen Verweisen.
- Umgang mit Bootbereichen, versteckten Bereichen und Overlays nur bei explizitem Formatwissen.
- Export als neues Image; Originalabbild bleibt unverändert.

## 9. Patch-Studio

- Erstellen, Prüfen, Anwenden, Vergleichen und Zurücknehmen von Änderungssätzen.
- Geplante Formate: IPS, BPS, UPS und weitere nach gesonderter Spezifikation.
- Zielidentität über Größe, Prüfsummen und optionale Plattform-/Revisionsmetadaten.
- Vorabprüfung, ob Patch-Basis und erwarteter Zielstand übereinstimmen.
- Konflikt- und Teilanwendungsfälle dürfen nicht stillschweigend akzeptiert werden.
- Export in separate Datei mit Beschreibung, Autor-/Versionsmetadaten und Prüfsummen.

## 10. Asset-, Script-, Cheat- und Memory-Werkzeuge

- Asset-Browser mit Typ, Herkunft, Datenbereich, Verknüpfungen und Vorschau.
- Script-Editor nur für ausdrücklich deklarierte und freigegebene Skriptsprachen.
- Cheat-Verwaltung mit Plattform-/Emulatorbezug und dokumentiertem Codeformat.
- Memory-Viewer mit Suchbereichen, Watchlisten, Symbolen und Laufzeitbezug.
- Laufzeit-Speicherzugriff ausschließlich über freigegebene Emulator-/Debugger-Adapter.
- Skripte und importierte Inhalte werden niemals automatisch ausgeführt.

## 11. Gemeinsame Qualitätseigenschaften

- Plattformübergreifend konsistente Bedienung unter Windows, Linux und macOS.
- Tastaturbedienung, konfigurierbare Shortcuts und barrierearme Statusinformationen.
- Große Dateien und lange Analysen dürfen die UI nicht unkontrolliert blockieren.
- Fehler müssen Quelle, betroffenen Bereich und mögliche Folgen benennen.
- Editorstatus muss zwischen „erkannt“, „lesbar“, „analysierbar“ und „schreibbar“ unterscheiden.
- Alle Module müssen offline ohne KI und Cloud funktionieren, sofern ihre lokale Funktion keine externe Laufzeit benötigt.

## Priorisierung

Die Editorgruppen gehören zum angestrebten Gesamtprodukt. Eine erste Reihenfolge ist in [13 – Prioritäten und Abhängigkeiten](13-prioritaeten-und-abhaengigkeiten.md) als Planungsannahme beschrieben. Sie begrenzt nicht den langfristigen universellen Zielumfang.
