# Detaillierte Editor-Spezifikationen

## 1. Zweck und Verbindlichkeit

Die modulübergreifenden Eingabe-/Ausgabe-, Capability-, Fehler- und Invariantenverträge sind in [D28 – Modulweise Daten- und Schnittstellenverträge](28-modulweise-daten-und-schnittstellenvertraege.md) zusammengeführt. Dieses Dokument bleibt die fachliche Editor- und Workflow-Spezifikation; D28 ergänzt die verbindlichen Modulgrenzen.

Dieses Dokument konkretisiert die funktionalen Verträge der Editorgruppen. Es beschreibt erwartete Datenmodelle, Arbeitsabläufe, Validierung, Adressbezug und Qualitätsanforderungen. Es ist eine Produktspezifikation, keine technische Implementierungsanweisung und kein Nachweis bereits vorhandener Funktionen.

Ein Editor darf nur Daten verändern, deren Struktur und Grenzen durch ein Plattformprofil oder einen Formatadapter ausreichend beschrieben sind. Unbekannte Daten bleiben lesbar/analysierbar, soweit möglich, aber schreibgeschützt.

## 2. Gemeinsames Daten- und Dokumentmodell

### 2.1 Dokumentarten

- **Quelldatei:** importiertes Original, unveränderlich im Projekt referenziert.
- **Arbeitsartefakt:** explizite Kopie oder abgeleitete Arbeitsdatei.
- **Interpretationsansicht:** dekodierte Sicht auf einen Teil der Quelldatei, ohne eigene Schreibrechte.
- **Editierbares Dokument:** definierter Datenbereich mit bekanntem Formatmodell und Änderungsregeln.
- **Änderungssatz:** nachvollziehbare Menge von Byte- oder Strukturänderungen, die noch nicht exportiert sein muss.
- **Exportartefakt:** neu erzeugte Datei oder Patch mit eigener Identität und Prüfsummen.

### 2.2 Pflichtmetadaten eines editierbaren Dokuments

- Projekt-ID und Dokument-ID;
- Quelldatei-ID und Quellprüfsumme;
- Format-/Plattformprofil und Revision;
- Adapter-ID und Adapterversion;
- Offsetbereich und – falls definiert – logischer Adressbereich;
- Dekodierungsparameter wie Endianness, Bittiefe, Tilegröße oder Zeichensatz;
- Änderungsstatus und zugehöriger Änderungssatz;
- Validierungsstatus, Warnungen und Fehler;
- Herkunft jeder automatisch ermittelten Interpretation.

### 2.3 Adress- und Offsetmodell

Die RHE muss folgende Begriffe auseinanderhalten:

- **Datei-Offset:** Position innerhalb einer konkreten Datei.
- **ROM-/Medienoffset:** Position innerhalb eines Mediums oder Images.
- **Physische Adresse:** Hardware-/Busadresse, soweit das System sie definiert.
- **Logische Adresse:** von CPU oder Software verwendete Adresse.
- **Laufzeitadresse:** Adresse im konkreten Emulator-/Debugging-Zustand.
- **Bank-/Mappingzustand:** Parameter, die eine logische Adresse auf Daten oder physische Speicherbereiche abbilden.

Eine Abbildung ist nur dann gültig, wenn Profil und Zustand sie definieren. Mehrdeutige oder zustandsabhängige Abbildungen müssen als solche angezeigt werden. Die RHE darf einen Datei-Offset nicht pauschal als CPU-Adresse ausgeben.

### 2.4 Gemeinsame Operationen

Jeder Editor beschreibt, welche der folgenden Operationen er unterstützt:

1. Erkennen und Metadaten lesen.
2. Daten dekodieren und darstellen.
3. Suchen, markieren und annotieren.
4. Daten exportieren, ohne die Quelle zu verändern.
5. Änderungen in einem Arbeitsartefakt vorbereiten.
6. Änderungen validieren.
7. Änderungssatz anwenden oder zurücknehmen.
8. Exportartefakt erzeugen.
9. Export erneut einlesen und Round-trip prüfen.

Diese Fähigkeiten sind getrennt auszuweisen. „Öffnen“ bedeutet nicht automatisch „bearbeiten“.

## 3. Hex- und Binäreditor

### Datenmodell
Bytefolge mit Offsetbasis, optionalen Segmenten, Annotationen, Labels, Datentypinterpretationen und Änderungsbereichen.

### Eingaben
ROM-/Disk-/Containerdateien, extrahierte Bereiche, Vergleichsstände und Adapterbeschreibungen.

### Workflow
1. Datei identifizieren und Prüfsumme erfassen.
2. Offsetbasis und bekannte Speicherabbildung anzeigen.
3. Such-/Analysebereiche auswählen.
4. Treffer und Annotationen projektbezogen speichern.
5. Änderungen in begrenztem Bereich vorbereiten.
6. Grenzen, Überlappungen und Referenzen prüfen.
7. Änderungssatz validieren und als neues Artefakt exportieren.

### Validierung
- Datei- und Segmentgrenzen;
- Überlappung mit geschützten Bereichen;
- erwartete Quellprüfsumme;
- gültige Offset-/Adressabbildung;
- Schreibkonflikte mit anderen Editoren;
- unveränderte Bytes außerhalb des Änderungssatzes.

### Abnahmerelevante Eigenschaften
Große Dateien müssen blockweise navigierbar sein; Suchtreffer müssen reproduzierbare Offsets liefern; Diff muss Einfügungen, Löschungen und Ersetzungen korrekt unterscheiden.

## 4. Grafik-, Tile-, Sprite- und Paletteneditor

### Datenmodell
Grafikressource mit Pixel-/Bitplane-Layout, Tilegeometrie, Tile-Reihenfolge, Palette, Attributen, Quellbereich und optionalen Sprite-/Layerbeziehungen.

### Eingaben
Rohdatenbereiche, Plattformprofil, Grafikadapter, Palettendaten und optionale Metadaten.

### Workflow
1. Layoutparameter aus Profil übernehmen oder ausdrücklich manuell festlegen.
2. Vorschau erzeugen und Parameter sichtbar halten.
3. Pixel/Tiles/Sprites auswählen und Datenherkunft anzeigen.
4. Änderungen als strukturierte Grafikänderung erfassen.
5. Kodierung zurück in das Zielmodell durchführen.
6. Bytebereich, Palette, Tileanzahl und Größenlimits validieren.
7. Ergebnis in ein Arbeitsartefakt exportieren.

### Validierung
- Bittiefe und Pixelwerte;
- Paletteinträge und Farbformat;
- Tile-/Spritegrenzen;
- Planar-/Packed-Konsistenz;
- Bank-/Pointer-/Alignment-Anforderungen;
- Erhalt nicht editierter Daten.

### Abnahmerelevante Eigenschaften
Eine unveränderte Import-/Export-Runde muss – sofern das Format verlustfrei und vollständig unterstützt wird – identische Quelldaten ergeben. Verlustbehaftete Konvertierungen müssen vor dem Export deutlich gemeldet werden.

## 5. Map- und Level-Editor

### Datenmodell
Map aus Dimensionen, Layern, Tile-/Metatile-Referenzen, Attributen, Objekten, Koordinaten, Kollisionsdaten und Verweisen auf Grafikressourcen.

### Workflow
1. Map-Struktur und Abhängigkeiten dekodieren.
2. Layer und Rohwerte parallel anzeigen.
3. Elemente auswählen, verschieben oder ändern.
4. referenzierte Tiles/Paletten auflösen.
5. Daten in das plattformspezifische Layout serialisieren.
6. Pointer, Dimensionen, Grenzen und Kollisionen validieren.

### Validierung
Keine ungültigen Tile-/Objektreferenzen, Pointer außerhalb zulässiger Bereiche, Layerdimensionen außerhalb des Formats oder unzulässigen Kollisionswerte exportieren.

## 6. Text- und Übersetzungseditor

### Datenmodell
Textressource aus Rohbytes, Zeichensatzmapping, Steuersequenzen, Terminator, Pointerreferenzen, Blockgrenzen und Übersetzungsmetadaten.

### Workflow
1. Zeichensatz und Pointermodell auswählen/erkennen.
2. Rohbytes und dekodierten Text parallel anzeigen.
3. Textsegment und Zielpointer eindeutig zuordnen.
4. Übersetzung bearbeiten und Längen-/Platzbedarf anzeigen.
5. Terminatoren, Steuerzeichen und Pointer neu berechnen, soweit unterstützt.
6. Kollisionen und Grenzen prüfen.
7. Ausgabe in Arbeitsartefakt erzeugen.

### Validierung
- nicht darstellbare Bytes und unbekannte Steuerzeichen erhalten;
- Terminator vorhanden und korrekt;
- Pointerziel innerhalb des gültigen Bereichs;
- Textlänge und Pufferkapazität;
- Encoding- und Alignment-Regeln;
- keine unbeabsichtigte Änderung benachbarter Textblöcke.

## 7. Audio-Werkzeuge

### Datenmodell
Audioressource mit Codec/Format, Sampleparametern, Sequenzereignissen, Instrumenten, Loopbereichen, Kanälen und Verweisen auf Soundbank/Hardware.

### Workflow
1. Format und Audioengine identifizieren.
2. unterstützte Daten dekodieren und Vorschau bereitstellen.
3. Ressourcen und Referenzen anzeigen.
4. Ersatz/Änderung in Arbeitskopie vorbereiten.
5. Sample-, Sequenz-, Bank- und Größenlimits validieren.
6. Re-Encoding und Export mit dokumentierten Parametern.

### Validierung
Sampleformat, Abtastrate, Loopgrenzen, Sequenzereignisse, Instrumentenreferenzen, Speicher-/Banklimits und Kompressionsanforderungen.

### Grenzen
Audio-Wiedergabe ist eine Vorschau der dekodierten Ressource und kein Beweis für identisches Verhalten auf Originalhardware. Hardware-/Emulatorvergleich bleibt ein separater Test.

## 8. Code- und Disassembly-Editor

### Datenmodell
Code-/Datenbereich mit CPU-Architektur, ISA-Modus, Basisadresse, Mappingzustand, Instruktionsgrenzen, Symbolen, Labels, Referenzen und Analyseherkunft.

### Workflow
1. CPU-/ISA-Profil und Adressraum bestimmen.
2. Code-/Datenbereiche markieren oder analysieren.
3. Disassembly mit Rohbytes und Adressen anzeigen.
4. Symbole, Kommentare und Cross-References pflegen.
5. Laufzeitadressen und Emulatorzustand optional zuordnen.
6. Codeänderung nur über passenden Assembler-/Patchadapter vorbereiten.
7. Branch-/Adress-/Relokationsbedingungen validieren.

### Validierung
Instruktionskodierung, Ausrichtung, Branchreichweite, Adressraum, Bankzustand, Überschreiben anderer Datenbereiche und Konsistenz der Referenzen. Heuristische Codeerkennung ist als unsicher zu kennzeichnen.

## 9. Kompressionswerkzeuge

### Datenmodell
Komprimierter Block mit Algorithmus, Parametern, Quellbereich, erwarteter Ausgabelänge, Referenzen und Prüfdaten.

### Workflow
Erkennung → Parameterprüfung → Dekompression in separates Artefakt → Bearbeitung in zuständigem Editor → Re-Kompression → Größen-/Referenzprüfung → Export.

### Validierung
Testvektoren, Dekompressionskonsistenz, Ausgabelänge, zulässige Blockgrenzen, Alignment, Pointer und Speicherbudget. Mehrdeutige Erkennung führt zu manuellem Prüfbedarf und verhindert automatisches Schreiben.

## 10. Dateisystem- und Containereditor

### Datenmodell
Image/Container mit Geometrie, Partitionen, Dateisystem, Verzeichnissen, Dateien, Metadaten, Allokationsinformationen und Integritätsdaten.

### Workflow
Image identifizieren → read-only analysieren → Struktur anzeigen → Inhalte in Arbeitsbereich extrahieren → Änderungen vorbereiten → Allokation und Metadaten aktualisieren → vollständige Konsistenzprüfung → neues Image exportieren.

### Validierung
Geometrie, Sektor-/Blockgrenzen, Dateinamenregeln, Allokation, Verzeichnisreferenzen, Prüfsummen, Boot-/Systembereiche und Kapazitätsgrenzen. Nicht verstandene Bereiche bleiben unverändert.

## 11. Patch-Studio

### Datenmodell
Patchformat, Basisidentität, Zielidentität, Änderungssätze, Metadaten, Prüfsummen und Kompatibilitätsbedingungen.

### Workflow
Basisdatei identifizieren → Patch analysieren → Vorbedingungen prüfen → Anwendung in neue Arbeitskopie → Ergebnis prüfen → Patch/Artefakt exportieren.

### Validierung
Basisgröße und Prüfsummen, Zielgröße, Formatgrenzen, vollständige Anwendbarkeit und Konfliktfreiheit. Teilanwendung erfordert eine explizite, protokollierte Entscheidung; Standardverhalten ist Abbruch ohne Änderung.

## 12. Asset-, Script-, Cheat- und Memory-Werkzeuge

### Asset-Browser
Führt Ressourcen, Typ, Quellbereich, Herkunft, Referenzen, Vorschau und verwendende Editoren zusammen. Asset-Erkennung ist nicht gleich Editierbarkeit.

### Script-Werkzeuge
Deklarieren Sprache, Interpreter/Laufzeit, Dateizugriff, Netzwerkzugriff und weitere Rechte. Importierte Skripte sind standardmäßig inaktiv und werden nicht automatisch gestartet.

### Cheat-Werkzeuge
Verwalten Codes mit Plattform-, Spiel-, Revision- und Emulatorbezug. Unbekannte Codeformate werden als Text/Metadaten behandelt und nicht ausgeführt.

### Memory-Werkzeuge
Zeigen Laufzeitspeicher über einen Emulator-/Debuggeradapter. Eintrag enthält Prozess-/Emulatorinstanz, Speicherbereich, Adresse, Größe, Symbolbezug und Zeitpunkt. Schreibzugriff erfordert explizite Freigabe.

## 13. Gemeinsame UX- und Fehleranforderungen

- Jeder Editor zeigt Projekt, Quelle, Arbeitskopie, Profil, Adapter und Änderungsstatus.
- Jede Ansicht kennzeichnet eindeutig read-only, analysierbar und editierbar.
- Fehler enthalten betroffenen Bereich, Ursache, Schweregrad und sichere nächste Handlung.
- Warnungen zu Datenverlust oder unvollständiger Formatunterstützung erscheinen vor der Änderung bzw. dem Export.
- Lange Analyseaufgaben zeigen Fortschritt und erlauben sichere Abbrüche.
- Benutzeraktionen sind über Undo/Redo oder nachvollziehbare Änderungssätze rücknehmbar.
- Ein Wechsel zwischen verknüpften Editoren erhält Auswahl und Quellbezug, soweit eindeutig.
- Konflikte werden angezeigt; automatische Konfliktauflösung darf keine Daten verwerfen.

## 14. Querschnitts-Abnahmeregeln

Ein Editor gilt für eine konkrete Plattform-/Formatkombination erst als abnahmefähig, wenn:
1. der unterstützte Umfang klar deklariert ist;
2. gültige und ungültige Referenzdaten getestet sind;
3. Grenzfälle und Fehlerzustände geprüft sind;
4. Schreibvorgänge auf Arbeitsartefakte beschränkt sind;
5. Undo/Redo und Konfliktbehandlung nachgewiesen sind;
6. Exportvalidierung und Prüfsummen dokumentiert sind;
7. bei verlustfreiem Format ein Round-trip-Test bestanden ist;
8. die Fähigkeitsstufe in der Plattformmatrix dem Teststand entspricht.


## 15. Verbindliche Modulverträge

Für die Modulgrenzen gelten ergänzend die Verträge in D28:
- Projekt-/Artefaktverwaltung: D28 §3.1
- Hex-/Binäreditor: §3.2
- Grafik-/Tile-/Sprite-/Paletteneditor: §3.3
- Map-/Level-/Szeneneditor: §3.4
- Text-/Übersetzungseditor: §3.5
- Audioeditor: §3.6
- Code-/Disassembly-/Analysemodul: §3.7
- Kompressionsadapter: §3.8
- Dateisystem-/Containereditor: §3.9
- Patch-Studio: §3.10
- Asset-/Script-/Cheat-/Memory-Werkzeuge: §3.11
- Emulator-/Debuggeradapter: §3.12
- Pluginmanager: §3.13

Ein Modul ist erst vollständig spezifiziert, wenn sowohl sein fachlicher Workflow in diesem Dokument als auch sein Modulvertrag in D28 und die zugehörigen Plattform-/Formatprofile dokumentiert sind.
