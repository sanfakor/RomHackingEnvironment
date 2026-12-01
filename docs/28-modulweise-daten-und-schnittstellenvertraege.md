# Modulweise Daten- und Schnittstellenverträge

## 1. Verbindlichkeit
Dieses Dokument überführt die gemeinsamen Verträge aus D23 auf die Werkzeuggruppen aus D06/D12. Es legt fachliche Schnittstellen und erwartete Ergebnisse fest, keine C++-Klassen oder Implementierung. Jedes Modul ist ein eigenständiger Vertragspartner und darf keine internen Datenstrukturen eines anderen Moduls direkt verändern.

## 2. Gemeinsame Ein-/Ausgabehülle
Jede Operation erhält:
- Projekt- und Taskkontext;
- Quell-/Arbeitsartefakt-ID und erwartete Revision/Prüfsumme;
- Profil-/Format-ID und Version;
- Adapter-ID und Version;
- explizite Parameter einschließlich Adressraum, Bankzustand und Endianness, soweit relevant;
- angeforderte Fähigkeit und Berechtigungsnachweis;
- Abbruch-/Ressourcenlimits.

Jede Antwort enthält:
- Ergebnisstatus (success, partial, unsupported, invalid, conflict, denied, cancelled, timeout, error);
- erzeugte/berührte Objekt-IDs;
- verwendete Parameter und Versionen;
- betroffene Byte-/Adressbereiche;
- Validierungsbefunde und Warnungen;
- Provenienz-/Auditreferenz;
- reproduzierbare Test- oder Exportreferenz.

## 3. Modulverträge

### 3.1 Projekt- und Artefaktverwaltung
**Eingabe:** Importpfad/Stream, Projektkontext, Importoptionen.  
**Ausgabe:** unveränderliches SourceArtifact, Prüfsummen, erkannte Container-/Formatkandidaten, Herkunft und Schutzstatus.  
**Operationen:** importieren, inventarisieren, Arbeitskopie erzeugen, Versionen vergleichen, exportieren/archivieren.  
**Invarianten:** Import führt nichts aus; Quelle wird nicht überschrieben; IDs sind unabhängig vom Dateinamen; Duplikaterkennung ersetzt keine Identitätsentscheidung.  
**Fehler:** Zugriff verweigert, Datei geändert während Import, unvollständige Daten, Parserlimit, Formatmehrdeutigkeit.

### 3.2 Hex-/Binäreditor
**Eingabe:** Artefakt, Offsetbasis, Segmentdefinition, optionale Adressabbildung.  
**Ausgabe:** Byteansicht, Annotationen, Diff und ChangeSet.  
**Operationen:** lesen, suchen, vergleichen, markieren, strukturierte Werte interpretieren, begrenzte Änderung vorbereiten.  
**Invarianten:** Offsets bleiben an Quellrevision gebunden; unbekannte Bereiche werden nicht semantisch umgedeutet; Schreibzugriff erfordert ChangeSet und Schreibrecht.  
**Validierung:** Grenzen, Überlappungen, Prüfsummenbasis, unveränderte Bytes außerhalb des Änderungssatzes.

### 3.3 Grafik-/Tile-/Sprite-/Paletteneditor
**Eingabe:** Grafikressource, Layoutprofil, Palette, Bank-/Layerzustand.  
**Ausgabe:** dekodierte Pixel-/Tile-/Spriteansicht, Attributmodell, Export-/ChangeSet.  
**Operationen:** dekodieren, darstellen, markieren, Palette zuordnen, editieren, kodieren.  
**Invarianten:** Jeder Pixel muss auf Rohbits/-bytes zurückführbar sein; Vorschauparameter sind sichtbar; Farbkonvertierung darf nicht stillschweigend verlustbehaftet sein.  
**Validierung:** Tile-/Spritegrenzen, Bittiefe, Palette, Plane-/Packed-Layout, Bankgrenzen, Round-trip.

### 3.4 Map-/Level-/Szeneneditor
**Eingabe:** Map-/Levelressource, Dimensionen, Layer, Tile-/Objekt-/Kollisionsreferenzen.  
**Ausgabe:** strukturierte Map, Visualisierung, serialisiertes ChangeSet.  
**Operationen:** dekodieren, referenzieren, platzieren, verschieben, Layer ändern, serialisieren.  
**Invarianten:** Rohwert und Interpretation bleiben parallel sichtbar; alle Referenzen sind auflösbar oder als unbekannt markiert.  
**Validierung:** Dimensionen, Pointer, Layergrenzen, ungültige Tile-/Objekt-IDs, Kollisionen, Kompressions- und Banklimits.

### 3.5 Text-/Übersetzungseditor
**Eingabe:** Textbytes, Charset, Terminatoren, Pointerformat, Block-/Bankgrenzen.  
**Ausgabe:** dekodierter Text, Rohbytebezug, Übersetzungsstand, Pointer-/Text-ChangeSet.  
**Operationen:** dekodieren, bearbeiten, vergleichen, Platzbedarf berechnen, Pointer aktualisieren, exportieren.  
**Invarianten:** Unbekannte Steuerzeichen und Bytes bleiben erhalten; Zeichensatzinterpretation ist explizit; kein automatisches Verschieben ohne vollständige Pointeranalyse.  
**Validierung:** Terminator, Länge, Pointerziele, Überlappung, Encoding, Bankgrenzen.

### 3.6 Audio-/Sample-/Sequenzeditor
**Eingabe:** Audioressource, Codec/Chipprofil, Sample-/Sequenzparameter, Soundbankkontext.  
**Ausgabe:** dekodierte Ressource/Vorschau, Sample-/Sequenzmetadaten, ChangeSet.  
**Operationen:** analysieren, extrahieren, preview, editieren, re-encodieren, referenzieren.  
**Invarianten:** Vorschau wird nicht als Hardwareidentität ausgegeben; Re-Encoding dokumentiert alle Parameter; unbekannte Kompressions-/Sequenzformate bleiben read-only.  
**Validierung:** Sample-/Loopgrenzen, Rate, Kanal-/Instrumentenreferenz, Bankgröße, Codecparameter.

### 3.7 Code-/Disassembly-/Analysemodul
**Eingabe:** Codebereich, CPU-/ISA-Profil, Adressraum, Mappingzustand, optional Symbole/Trace.  
**Ausgabe:** Instruktionsliste, Labels, Cross-References, Analysehypothesen und Evidenz.  
**Operationen:** disassemblieren, annotieren, referenzieren, Funktionen markieren, Daten-/Codehypothesen verwalten.  
**Invarianten:** CPU-Modus und Bankzustand sind Teil der Analyseidentität; heuristische Ergebnisse sind als Hypothese gekennzeichnet; Analyse schreibt keine ROM-Bytes.  
**Validierung:** Instruktionsgrenzen, Branchziele, Adressraum, Modus, Mapping und Provenienz.

### 3.8 Kompressionsadapter
**Eingabe:** komprimierter Bereich, Algorithmusprofil, Parameter, erwartete Länge.  
**Ausgabe:** abgeleitetes Dekompressionsartefakt und Re-Kompressionsresultat.  
**Operationen:** identifizieren, dekomprimieren, validieren, komprimieren.  
**Invarianten:** keine automatische Erkennung mit Schreibfreigabe; Algorithmus-/Parameterunsicherheit wird offengelegt.  
**Validierung:** Testvektoren, Ausgabelänge, Grenzen, Alignment, Pointer und Round-trip.

### 3.9 Dateisystem-/Disk-/Optical-/Containereditor
**Eingabe:** Image/Container, Geometrie, Partitions-/Track-/Dateisystemprofil.  
**Ausgabe:** Strukturbaum, extrahierte Dateien, konsistentes neues Image.  
**Operationen:** analysieren, mount/read-only darstellen, extrahieren, Arbeitskopie bearbeiten, neu aufbauen.  
**Invarianten:** Originalimage bleibt unverändert; unbekannte Sektoren/Tracks bleiben erhalten; Dateisystem- und Rohsektorebene sind getrennt.  
**Validierung:** Geometrie, Allokation, Metadaten, Bootbereiche, Prüfsummen, Tracks und Referenzen.

### 3.10 Patch-Studio
**Eingabe:** Basisartefakt, ChangeSet(s), Zielformat, Zielmetadaten.  
**Ausgabe:** Patch, Prüfbericht und optional rekonstruierte Zielkopie.  
**Operationen:** erstellen, prüfen, anwenden, vergleichen, zurücknehmen, exportieren.  
**Invarianten:** Basisidentität wird geprüft; Teilanwendung nur nach expliziter Policy; Patch verändert keine Quelldatei.  
**Validierung:** Basisprüfsumme, Formatgrenzen, Patchintegrität, resultierende Prüfsumme, Idempotenz-/Round-trip-Fälle.

### 3.11 Asset-/Script-/Cheat-/Memory-Werkzeuge
**Eingabe:** Asset-/Script-/Cheatbeschreibung oder explizit verbundene Laufzeitsitzung.  
**Ausgabe:** Assetreferenzen, statische Annotationen, kontrollierte Skript-/Cheatdefinitionen, Laufzeitbeobachtungen.  
**Operationen:** suchen, klassifizieren, annotieren, importieren, ausführen nur nach Freigabe und isolierter Policy; Speicher lesen/schreiben getrennt.  
**Invarianten:** Import führt nichts aus; statischer ROM-Speicher und Laufzeitspeicher sind getrennt; Cheat-/Script-Ausführung ist privilegiert.  
**Validierung:** Rechte, Adapterfähigkeit, Adressraum, Sitzungskontext, Script-Sandbox, Audit.

### 3.12 Emulator-/Debuggeradapter
**Eingabe:** Emulatorinstanz, konkrete Version, Medien-/BIOSidentität, Profil, gewünschte Capability.  
**Ausgabe:** Session, CPU-/Speicherinstanzen, Debugbeobachtungen, Capability-Bericht.  
**Operationen:** starten/verbinden, pausieren, fortsetzen, Register/Speicher lesen, Break-/Watchpoints, Trace; Schreiboperationen separat.  
**Invarianten:** Adapter meldet nur nachgewiesene Fähigkeiten; alle Beobachtungen referenzieren Session/Frame/CPU/Adressraum; Debug-Schreiben ist nie implizit.  
**Validierung:** Emulatorversion, Medienidentität, CPU-Zuordnung, Capability-Vertrag, Wiederverbindung und Fehlerbehandlung.

### 3.13 Plugin-/Erweiterungsmanager
**Eingabe:** Pluginmanifest, Signatur/Hash, API-Version, angeforderte Capabilities.  
**Ausgabe:** isolierte Plugininstanz, deklarierte/erteilte Rechte, Kompatibilitäts- und Auditstatus.  
**Operationen:** prüfen, installieren, aktivieren, deaktivieren, aktualisieren, entfernen.  
**Invarianten:** kein implizites Vertrauen; minimale Rechte; Netzwerk/Dateizugriff separat; Pluginfehler isolieren.  
**Validierung:** Manifest, API-Kompatibilität, Signaturpolicy, Rechte, Isolation, Ressourcenlimits.

## 4. Gemeinsame Capability-Namensräume
- project.* / artifact.* / annotation.*
- format.identify / format.decode / format.encode / format.validate
- address.resolve / address.map / memory.read_static / memory.write_artifact
- graphics.decode / graphics.encode / audio.decode / audio.preview / audio.encode
- text.decode / text.encode / map.decode / map.encode
- compression.identify / compression.decode / compression.encode
- filesystem.inspect / filesystem.extract / filesystem.rebuild
- patch.create / patch.verify / patch.apply_to_copy
- disassembly.decode / analysis.annotate / analysis.cross_reference
- emulator.connect / emulator.control / debugger.read_* / debugger.write_*
- script.validate / script.execute / plugin.install / plugin.activate

Jede konkrete Capability erhält eine Schema-Version, Vorbedingungen, Input-/Outputschema, Side-Effect-Klasse, Berechtigungsstufe, Abbruchverhalten und Testnachweise. Wildcards oder Capability-Namen allein verleihen keine Rechte.

## 5. Modulübergreifende Abläufe
1. Grafikänderung: SourceArtifact → Profil/Mapping → Grafikressource → ChangeSet → Validierung → WorkingArtifact → Export → Round-trip.
2. Textänderung mit Kompression: SourceArtifact → Container/Kompressionsadapter → Texteditor → Pointer-/Längenvalidierung → Re-Kompression → ChangeSet → Export.
3. Codeanalyse mit Emulator: SourceArtifact → CPU-/Mappingprofil → Disassembly → EmulatorSession → DebugObservation → Annotation; Laufzeitdaten bleiben getrennt.
4. Arcade-Set: MAME-Maschinen-/Softwaremetadaten → Parent/Clone/BIOS/Device/CHD-Beziehungen → Artefaktinventar → Prüfsummen-/Setvalidierung → Emulatoradapter.
5. Patch: beliebige Editor-ChangeSets → Patch-Studio → Basisprüfung → Patchartefakt → Anwendung ausschließlich auf Kopie.

## 6. Fehler- und Transaktionsregeln
- Jeder Schreibvorgang bindet sich an erwartete Basisrevision und Prüfsumme.
- Ein Modul darf nur seine eigenen Objekte erzeugen/ändern; gemeinsame Objekte über definierte Services.
- Ein Fehler nach Teilverarbeitung muss entweder atomar zurückrollen oder einen explizit unvollständigen, wiederaufnehmbaren Zustand melden.
- Wiederholung nicht-idempotenter Operationen setzt Zustandsprüfung voraus.
- Fehlerberichte nennen Modul, Operation, Artefakt, Bereich, Profil-/Adapterversion und sichere nächste Schritte.
- Unbekannte Felder und Datenbereiche werden bei Import/Export soweit möglich erhalten.

## 7. Abnahme
Für jedes Modul sind Vertragstests für gültige, ungültige, mehrdeutige, veraltete, nicht unterstützte und abgebrochene Operationen erforderlich. Alle Moduloperationen müssen Provenienz, Rechte und betroffene Bereiche ausweisen. Module müssen unabhängig versionierbar sein und mit kompatiblen Schema-/API-Versionen arbeiten.


## 8. Ergänzende Verträge für komplexe Hardwareprofile (D31)

- Jede CPU-/DSP-/Sound-CPU-Instanz erhält eine stabile Device-/CPU-ID und einen eigenen Register-/Laufzeitkontext.
- AddressSpace ist stets an eine CPU-/Geräteinstanz und einen Bus-/Adressraumtyp gebunden. Ein nackter numerischer Offset ist kein vollständiger Adressbezug.
- AddressMapping muss bei zustandsabhängigem Banking den Mappingzustand oder die dafür relevanten Registerwerte referenzieren. Rückabbildungen dürfen mehrere mögliche Ergebnisse liefern.
- Bus-Aliase, Cache-through-/uncached-Sichten und physische Speicheridentität müssen getrennt repräsentierbar sein.
- DMA-Operationen benötigen Kanal, Quelle, Ziel, Länge, Trigger, Transferstatus und Zeitbezug. Ein DMA-Transfer darf nicht als gewöhnlicher CPU-Schreibzugriff verschleiert werden.
- ROM-Regions-Import muss Ladeoperationen (Interleave, Continue, Reload, Byte-/Word-Swap, Endianness) als reproduzierbare Transformationsschritte erhalten.
- Security-/Opcode-/Datenansichten sind getrennte DerivedArtifacts; Quell-ROMs bleiben unverändert und die Transformationskette wird protokolliert.
- Multi-Media-Systeme (CD, GD-ROM, SIMM/Flash) müssen Medien, BIOS, Flash-/SIMM-Inhalt und persistenten Security-/EEPROM-Zustand getrennt identifizieren.
- Ein Emulatoradapter muss melden, welche CPU-/Device-Instanzen tatsächlich debugbar sind; fehlende Multi-CPU-Unterstützung darf nicht durch eine künstliche Ein-CPU-Sicht kaschiert werden.
