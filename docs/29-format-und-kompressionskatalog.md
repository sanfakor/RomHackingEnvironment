# Format- und Kompressionskatalog

## 1. Zweck und Geltungsbereich

Dieses Dokument konkretisiert die Formatfamilien, die RHE erkennen, analysieren, dekodieren, bearbeiten oder exportieren können soll. Es ist ein Planungs- und Priorisierungskatalog, keine Behauptung bereits vorhandener Unterstützung.

Ein Formatname allein reicht nicht als Identifikation. Jeder Adapter muss Formatvariante, Version, Container-/Payload-Ebene, Plattformbezug, Parameter, Grenzen und Evidenz ausweisen. Dateiendungen sind Hinweise, keine Beweise.

## 2. Verbindliche Formatklassen

| Klasse | Beispiele / Kandidaten | Primäre RHE-Funktionen | Besondere Anforderungen |
|---|---|---|---|
| Rohdaten | Binärdatei, ROM-Dump, Flash-Dump | Identifizieren, Hashen, Hex, Diff | Keine Struktur ohne Evidenz annehmen |
| Cartridge-Container | iNES, NES 2.0, UNIF (Legacy), Header-basierte Varianten | Header, Trainer, PRG/CHR, Mapper/Submapper | Header gegen Länge und Mapperprofil validieren |
| Cartridge-Mapping | LoROM, HiROM, ExHiROM; PC Engine MPR; C64/C128 Banking; Mapperboards | Offset-/Adressabbildung | Mappingzustand und Revision sind Teil der Adresse |
| Arcade-ROM-Sets | MAME XML/Software-Listen, ROM-Regionen, BIOS-/Device-ROMs | Setinventar, Abhängigkeiten, Prüfsummen | MAME-Version und Setdefinition pinnen |
| Arcade-Board-/ROM-Layout | Neo Geo P-/S-/C-/M-/V-/BIOS-Regionen; CPS A/B-Board; CPS-3 CD/SIMM; NAOMI ROM-Board/DIMM/GD-ROM | Chip-/Regionzuordnung, Analyse | Keine generische Regionsannahme; Treiber-/Boardrevision nötig |
| Diskettenabbilder | D64, D71, D81, G64, ADF, ATR, ST, DSK, IMG, TD0, SCP | Geometrie, Tracks, Sektoren, Dateisystem | Rohspur und logischer Sektor sind getrennte Ebenen |
| Optische Medien | ISO, BIN/CUE, CHD, CDI, GDI, CCD/IMG/SUB, TOC-basierte Images | Tracks, Sessions, Sektoren, Daten-/Audio-Trennung | Tracktyp, Subchannel und Redump-/Dumpkonvention dokumentieren |
| Festplatten-/Wechselmedien | HDF, VHD, HDD-Images, proprietäre Images | Partitionen, Geometrie, Dateisystem | Schreibschutz und Partitionsgrenzen |
| Dateisysteme | FAT12/16/32, exFAT, ISO 9660, Joliet, UDF, Amiga OFS/FFS, FAT-ähnliche Systeme, CBM-DOS | Verzeichnisbaum, Extraktion, Rebuild | Unbekannte Sektoren/Metadaten erhalten |
| Archive | ZIP, 7z, TAR, GZIP, XZ, BZIP2 | Inventar, sichere Extraktion | Pfad-Traversal, Bomben, Symlinks und Größenlimits |
| Patchformate | IPS, BPS, UPS, APS, PPF, xdelta/VCDIFF, BSDiff | Erstellen, Prüfen, Anwenden auf Kopie | Basisidentität, Prüfsumme, Ergebnis-Hash |
| Grafik-Rohformate | Planar/Bitplane, Packed Pixel, Tile-/Sprite-Arrays, Palette-/CLUT-Daten | Dekodieren, Visualisieren, Re-Encode | Layoutparameter explizit und reversibel |
| Bildcontainer | PNG, BMP, GIF, JPEG, TIFF, QOI (Import/Export-Hilfsformate) | Vorschau, Import/Export | Keine Annahme, dass Spielressourcen diese Container direkt verwenden |
| Audio-Container | WAV, AIFF, FLAC, Ogg Vorbis, MP3 (Vorschau/Import/Export) | Vorschau, Konvertierung | Codec-/Lizenz- und verlustbehaftete Konvertierung kennzeichnen |
| Spielinterne Audioformate | PCM, ADPCM-Varianten, Samplebanks, Tracker-/Sequenzformate, Chip-Registerstreams | Analyse, Dekodierung, Sequenzdarstellung | Chip-/Spiel-/Versionprofil nötig |
| Text-/Charsetformate | ASCII, PETSCII, ATASCII, Shift-JIS, benutzerdefinierte Tabellen, DTE/MTE | Dekodierung, Tabelleneditor, Pointeranalyse | Steuerzeichen und unbekannte Bytes erhalten |
| Code-/Symbolformate | ELF, COFF, Mach-O, PE, DWARF, PDB, MAP-/SYM-Dateien | Symbole, Relocations, Disassembly-Kontext | Plattform-/Toolchain-Version und Adressraumbezug |
| Komprimierte Spielressourcen | LZSS-Varianten, LZ77/LZ10/LZ11, LZ4, zlib/DEFLATE, gzip, RLE, Huffman, LZMA, proprietäre LZ-/Dictionary-Varianten | Identifizieren, Dekomprimieren, Komprimieren | Algorithmusfamilie allein identifiziert keine Variante |

Die Liste ist offen. Neue Formate werden als versionierte Einträge ergänzt, ohne die Domänenmodelle zu ändern.

## 3. Priorisierung

### P0 – Infrastruktur und verlustfreie Grundlagen
- Rohdateien, Hashes, Bytebereiche, Hex/Diff.
- ZIP und sichere Archivinspektion.
- IPS und BPS als erste Patchkandidaten; weitere Patchformate folgen nach Spezifikation.
- iNES/NES 2.0 Headeranalyse.
- MAME-Setmetadaten und ROM-Regioninventar.
- ISO/BIN-CUE/CHD-Containerinventar und Trackmetadaten.
- Unveränderte Round-trip- und Integritätstests.

### P1 – Häufige Plattform- und Editorgrundlagen
- SNES LoROM/HiROM/ExHiROM-Mapping.
- Neo-Geo- und CPS-ROM-Regionmodelle.
- C64 D64/D71/D81 und G64; Amiga ADF; Atari ST/Atari 8-bit Disk-Images.
- FAT und ISO 9660/UDF-Analyse.
- Planar-/Bitplane- und Packed-Tile-Dekoder.
- WAV/PCM und verbreitete ADPCM-Varianten als Audio-Grundlage.
- Tabellenbasierte Charsets und Pointermodelle.

### P2 – Erweiterte Formate und Spezialfälle
- GDI/CDI und weitere optische Medienvarianten.
- CPS-3 CD/SIMM- und NAOMI GD-ROM/DIMM-Konfigurationen.
- Proprietäre Sequenz-/Sampleformate.
- Komplexe Tracker-/Musikformate und plattformspezifische Soundbanks.
- xdelta/VCDIFF, UPS, PPF und weitere Patchvarianten.
- Kompressionsvarianten mit Dictionary-/Block-/Stream-Parametern.

### P3 – Nischen- und experimentelle Formate
- Seltene oder unzureichend dokumentierte Container.
- Unbekannte/proprietäre Kompressionsverfahren.
- Teilweise rekonstruierte Dateisysteme.
- Experimentelle Decoder mit explizitem Analyse-/Read-only-Status.

Priorität beschreibt die geplante Reihenfolge, nicht eine Garantie oder Ausschlussentscheidung.

## 4. Formatadapter-Vertrag

Jeder Formatadapter muss mindestens deklarieren:

1. stabile Format-ID, Name, Version und Aliasnamen;
2. Container-, Dateisystem-, Track-, Chip- oder Payload-Ebene;
3. Erkennungssignaturen und zusätzliche Validierungsmerkmale;
4. Plattform-/Revisionsbezug und erforderliche Profile;
5. erforderliche Parameter (z. B. Endianness, Bank, Codec, Dictionary, Geometrie);
6. unterstützte Operationen: inspect, identify, decode, validate, encode, rebuild;
7. Eingabe-/Ausgabegrenzen, Größenlimits und Ressourcenbedarf;
8. unbekannte Felder und Verhalten bei unvollständiger Evidenz;
9. Schreib-/Seiteneffektklasse und notwendige Berechtigungen;
10. Testvektoren, Referenzquellen, bekannte Grenzfälle und Round-trip-Status;
11. Lizenz, Herkunft und externe Abhängigkeiten;
12. Schema-/API-Kompatibilität und Migrationshinweise.

Ein Adapter darf eine Datei nicht allein aufgrund einer Dateiendung als sicher erkannt oder editierbar einstufen.

## 5. Kompressionsspezifikation

Kompression ist als eigenständige Transformation zwischen Eingabe- und Ausgabe-Artefakten zu behandeln. Das Profil muss unterscheiden:

- Algorithmusfamilie und konkrete Variante;
- Stream-, Block- oder Chunk-Struktur;
- Header, Magic, Flags und Version;
- erwartete Dekompressionslänge und tatsächliche Ausgabelänge;
- Dictionary-/Fenstergröße und Initialzustand;
- Alignment, Padding, Endianness und Bit-/Byte-Reihenfolge;
- Blockgrenzen, Resetpunkte und Checksumme;
- Terminierung, Endmarker und Verhalten bei abgeschnittenen Daten;
- Pointer-/Offsettabellen und Relokationsfolgen;
- Kompressionsparameter und deterministische Encoderoptionen.

Ein Dekompressor muss harte Obergrenzen für Eingabe, Ausgabe, Laufzeit und Speicherverbrauch besitzen. Dekompressionsbomben und rekursive Container sind sicher zu begrenzen. Fehlerhafte Eingaben dürfen keine Teilartefakte als gültiges Ergebnis veröffentlichen.

Re-Kompression muss nicht zwingend dieselben Bytes erzeugen, wenn der Encoder nicht kanonisch ist. In diesem Fall sind semantische Gleichheit, erwartete Länge, Dekompressionsergebnis und bekannte Byteabweichungen zu dokumentieren. Byteidentischer Round-trip bleibt Pflicht, wenn das Format dies deterministisch erlaubt.

## 6. Patch- und Änderungsregeln

- Patches beziehen sich auf eine exakt identifizierte Basisrevision.
- Patchprüfung erfolgt vor Anwendung.
- Standardziel ist eine neue Arbeitskopie, niemals die Quelle.
- Teilanwendung und Fuzzy-Matching sind standardmäßig deaktiviert.
- Jede angewendete Operation wird als ChangeSet protokolliert.
- Das resultierende Artefakt erhält Hash, Provenienz und Validierungsstatus.
- Ein Patch darf nicht stillschweigend Containerheader, Checksummen oder Signaturen umgehen.

## 7. Formatstatus und Kompatibilitätsmatrix

Jeder Format-/Adaptereintrag verwendet getrennte Statusfelder:
- recherchiert;
- Spezifikation ausreichend;
- synthetische Testvektoren vorhanden;
- legal nutzbare Referenzdaten vorhanden;
- Parser getestet;
- Decoder getestet;
- Encoder getestet;
- Round-trip getestet;
- revisions-/plattformbezogen abgenommen;
- eingeschränkt oder read-only.

„Erkannt“ bedeutet nicht „dekodiert“; „dekodiert“ bedeutet nicht „editierbar“; „editierbar“ bedeutet nicht „verlustfrei exportierbar“.

## 8. Sicherheitsanforderungen

- Importierte Inhalte werden nie ausgeführt.
- Parser laufen mit begrenzten Ressourcen und möglichst geringer Berechtigung.
- Archive dürfen keine Pfad-Traversal-, Symlink- oder Überschreibungsangriffe auslösen.
- Parserfehler und Fuzzing-Abstürze dürfen Projekt- oder Originaldaten nicht verändern.
- Unbekannte und nur teilweise verstandene Formate bleiben read-only.
- Externe Encoder/Tools werden über kontrollierte Adapter mit festgelegten Argumenten und Dateipfaden gestartet.
- Netzwerkzugriff ist nicht Voraussetzung für lokale Formatverarbeitung.

## 9. Abnahmekriterien

Ein Format gilt erst als unterstützt, wenn:
1. Identifikationsregeln und Mehrdeutigkeitsfälle spezifiziert sind;
2. synthetische Positiv-/Negativ-/Grenztestvektoren vorliegen;
3. Parsergrenzen und Ressourcenlimits geprüft sind;
4. alle deklarierten Operationen einzeln getestet sind;
5. Round-trip- oder semantischer Gleichheitsnachweis vorliegt;
6. Originalschutz und Fehlerabbruch nachgewiesen sind;
7. Version, Plattform, Parameter und bekannte Einschränkungen dokumentiert sind.

Die konkrete Auswahl der P0/P1-Formate ist vor Implementierungsfreigabe in der Anforderungs- und Roadmapplanung zu bestätigen.
