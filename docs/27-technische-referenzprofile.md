# Technische Referenzprofile – technische Studienfälle und historische Baseline\n\n> **Geltungshinweis (2026-12-01):** Die verbindliche Auswahl der zehn Referenzplattformen für den ersten Planungsentwurf wurde nachträglich in [D33 – Plattformprofile und Referenzkonfigurationen](33-plattformprofile-und-referenzkonfigurationen.md) festgelegt. D33 hat Vorrang, falls die hier dokumentierten früheren Studienfälle (u. a. Atari Lynx, Commodore 64 und PC Engine) von der neuen Auswahl abweichen. Heim-/Retrocomputer sind nicht Teil des ersten Planungsumfangs. Die nachfolgenden technischen Studienprofile bleiben Recherchematerial und dürfen nicht als aktuelle Auswahl der zehn Abnahme-Referenzfälle interpretiert werden.\n\n# Technische Referenzprofile – zehn Plattformfälle

## 1. Zweck und Status
Dieses Dokument konkretisiert die zehn Referenzfälle aus D22. Es ist eine Spezifikationsbaseline, keine Implementierungs- oder Supportaussage. Hardwareangaben sind bewusst auf die jeweilige Quelle und den jeweiligen Revisionsumfang begrenzt. Wo verlässliche Details fehlen, steht „offen“ statt einer geratenen Angabe.

Jedes endgültige Profil muss zusätzlich eine konkrete Board-/Modellrevision, Region, BIOS-/Firmwarestand, Medienidentität, bekannte Modifikationen und die verwendete Quellenrevision festhalten. Arcade-Boards und Konsolenrevisionen dürfen nicht zu einem vermeintlich einheitlichen Profil zusammengezogen werden.

## 2. Gemeinsame Profilfelder
- Identität: kanonische Plattform-ID, Hersteller, Modell, Board/Revision, Region, Alias.
- Prozessoren: Chip/Variante, ISA/Modus, Takt nur mit Quellenbeleg, Registermodell, Resetvektoren, Co-Prozessoren.
- Busse: Adress-/Datenbreite, Endianness, Adressräume, Busmaster, DMA, Arbitration.
- Speicher: physische Speicher, ROM/RAM/VRAM/SRAM/NVRAM, Fenster, Mirrors, Bankregister, Schutz- und Seiteneffekte.
- Grafik: Chips, getrennte Speicher, Tile-/Sprite-/Framebuffermodelle, Paletten, Layer, Timing, DMA.
- Audio: Chips, Audio-CPU/DSP, Kanäle, Register, Sample-/Sequenzformate und Speicher.
- Medien: Cartridge-/ROM-Board-/Disk-/CD-/GD-ROM-Layout, Container, Tracks, Dateisystem, Firmware/BIOS.
- Schutz: Verschlüsselung, Schlüssel-/Batterieabhängigkeit, PAL-/ASIC-/Security-Cart, Regions-/Boardbindung.
- Laufzeit: Emulator-/Debuggerkandidaten, CPU-Instanzen, Speicherzugriff, Break-/Watchpoints, Trace.
- Evidenz: Quelle, Revision, Vertrauensstufe, Gegenprüfung, offene Fragen.
- Tests: synthetische Fixtures, legal nutzbare Referenzdaten, erwartete Ergebnisse und Prüfsummen.

## 3. Profil RHE-REF-NES – 8-Bit-Cartridge mit Mapper

**Repräsentant:** Nintendo Entertainment System/Famicom, konkrete Board-/Mapperrevision noch pro Testfall festzulegen.

- CPU: 6502-Familie; konkrete CPU-Variante und Timing unterscheiden sich nach Region/Systemrevision und müssen im Profil stehen.
- Grafik: PPU mit eigenem 14-Bit-Adressraum. Pattern Tables, Nametables, Attribute Tables, Palette-RAM und OAM sind getrennt zu modellieren.
- Cartridge: PRG-ROM/RAM und CHR-ROM/RAM; Mapper kann CPU- und PPU-Adressräume umschalten, Nametable-Mirroring und weitere Funktionen steuern.
- Medienformat: iNES und NES 2.0 sind Container-/Headerbeschreibungen, keine vollständige Beschreibung jedes elektrischen Cartridge-Boards. Mapper/Submapper und RAM-Größen müssen separat interpretiert werden.
- Profilrisiken: Header-Manipulation, unvollständige Mappererkennung, unterschiedliche Boardverdrahtung, zusätzliche Audiohardware.
- Mindestfähigkeiten: Headeranalyse; getrennte CPU-/PPU-Adressräume; PRG-/CHR-Banking; Nametable-/Palette-/OAM-Ansicht; Mapperregister-Annotation; ROM-Diff und sicherer Patch-Export.
- Testfälle: gültiger iNES-Header; NES 2.0 mit erweiterten Größenfeldern; Mapper mit PRG- und CHR-Banking; CHR-RAM statt CHR-ROM; vierseitiges Nametable-Mapping; ungültige/trunkierte Datei.
- Quelle: [NES 2.0 Format](https://www.nesdev.org/wiki/NES_2.0), [PPU memory map](https://www.nesdev.org/wiki/PPU_memory_map).

## 4. Profil RHE-REF-SNES – 16-Bit-Konsole mit mehreren Grafiklayern und DMA

**Repräsentant:** Super Nintendo Entertainment System/Super Famicom; LoROM/HiROM sind unterschiedliche Mappingprofile und dürfen nicht als ein einziges Layout behandelt werden.

- CPU: 65C816-Familie; nativer/emulierter Modus, 24-Bit-Adressraum und Bank-/Offsetmodell müssen im Disassembler sichtbar sein.
- Grafik: PPU-Subsystem mit mehreren Hintergrundmodi, OAM, CGRAM, VRAM und DMA-Zugriffen. CPU- und PPU-Speicher sind unterschiedliche Adressräume.
- Audio: SPC700-basierte Audio-Subsystemarchitektur mit eigenem Speicher und Kommunikation über CPU/APU-Ports; Sample-/Sequenzdaten sind nicht pauschal als PCM-Datei zu interpretieren.
- Medien: Cartridge-ROM mit unterschiedlichen Mappingvarianten, optionale Save-RAM- und Erweiterungs-/Co-Prozessorhardware; Headerwerte sind gegen tatsächliche Struktur zu validieren.
- Mindestfähigkeiten: LoROM-/HiROM-Profile; Bank-/Mirrorabbildung; PPU-Register-/VRAM-/CGRAM-/OAM-Modell; DMA-Register; APU-Kommunikation; Co-Prozessor-Kennzeichnung.
- Testfälle: synthetische LoROM- und HiROM-Images; Bankgrenzen; WRAM-Mirror; PPU-Registerbereich; DMA-Registerdekodierung; Cartridge mit zusätzlichem Co-Prozessor als explizit separates Profil.
- Offene Punkte: konkrete Referenzrevision und verlässliche öffentliche technische Primärquelle für jedes Detail; Erweiterungschips und Timingprofile.
- Quelle: [SNES development manual – technische Übersicht/Memory Map](https://course.ece.cmu.edu/~ece545/F11/reports/F10_SNES.pdf).

## 5. Profil RHE-REF-LYNX – Handheld mit Custom-Chips und überlagerten Registern

**Repräsentant:** Atari Lynx; Lynx I/II und Hardware-/Timingabweichungen als getrennte Revisionen erfassen.

- CPU: 65C02-Kern in Mikey; konkrete Opcodevariante und Takt-/Timingzustand sind Teil des Profils.
- Custom-Chips: Mikey bündelt CPU-nahe Funktionen, Timer, Audio, UART, Video-DMA und I/O; Suzy übernimmt unter anderem Sprite-Engine, Mathematik und Cartridgezugriff.
- Speicher: 64 KiB DRAM; oberer Adressbereich enthält Hardwareregister/ROM-Overlays. Mapping-Control kann Registerbereiche gegenüber RAM ein-/ausblenden. Andere Busmaster können denselben RAM anders sehen.
- Grafik: Display-DMA und Sprite-Engine greifen auf Speicherbereiche zu, die nicht mit der CPU-Sicht gleichgesetzt werden dürfen.
- Audio: Audiofunktionen sind in Mikey integriert; Register-/Timerbezug und tatsächliche Ausgabe müssen im Profil dokumentiert werden.
- Mindestfähigkeiten: überlagerte CPU-Sicht vs. physischer RAM; Registerdekodierung; CPU-Opcodeprofil; Sprite-/Display-DMA-Referenzen; Cartridgezugriff.
- Testfälle: RAM/Hardware-Overlay um FC00–FFFF; MAPCTL-Umschaltung; Vektoren; CPU- vs. DMA-Sicht auf denselben Speicher; Sprite-/Framebufferbereich; Timing-/Timerzustände.
- Quelle: [Atari Lynx hardware reference – system overview](https://github.com/asterick/atari-lynx-hardware-reference/blob/main/docs/01-system-overview.md), [Memory map reference](https://www.monlynx.de/lynx/hardware.html).

## 6. Profil RHE-REF-C64 – 8-Bit-Computer mit ROM/RAM/I/O-Überlagerungen

**Repräsentant:** Commodore 64; PAL/NTSC, Board- und Chiprevisionen getrennt führen.

- CPU: MOS 6510 mit integriertem I/O-Port zur Steuerung der Speicherbelegung.
- Speicher: 64-KiB-Adressraum mit RAM, BASIC-/KERNAL-ROM, Cartridgebereichen, I/O und VIC-II-Sicht; CPU-Portregister beeinflussen ROM-/I/O-Overlay.
- Grafik: VIC-II mit Bildschirm-/Charakter-/Sprite-Daten und eigenem Zugriff auf Speicher; VIC-Bank und CPU-Mapping können unterschiedliche Sichten erzeugen.
- Audio: SID-Registerbereich; SID-Chiprevisionen sind relevant und dürfen nicht ohne Kennzeichnung gleichgesetzt werden.
- Medien: Cartridge, Datasette, Diskettenlaufwerk und D64-/GCR-bezogene Strukturen; Diskettenabbild und Dateisystem-/Sektoransicht sind getrennte Ebenen.
- Mindestfähigkeiten: CPU-Port-gesteuertes Banking; I/O-Register; VIC-II-Bank-/Screen-/Sprite-Sicht; SID-Register; Diskettenimage- und Dateiebene.
- Testfälle: BASIC/KERNAL-ROM-Overlay; I/O sichtbar/ausgeblendet; VIC-II Zugriff auf RAM unter ROM; SID-Registerregion; synthetisches D64 mit Directory-/Sektorinkonsistenz.
- Quelle: [Commodore 64 Programmer's Reference Guide – memory map](https://www.commodore.ca/manuals/c64_programmers_reference/c64-programmers_reference_guide-05-basic_to_machine_language.pdf).

## 7. Profil RHE-REF-SATURN – Multi-CPU-Konsole mit mehreren Grafik- und Audioeinheiten

**Repräsentant:** Sega Saturn; Modell-/Boardrevisionen und Regionen getrennt dokumentieren.

- CPU: zwei SH-2-Prozessoren als zentrale Rechenkomponenten; zusätzlich subsystembezogene Prozessoren/Controller. CPU-Kontext und Buszugriff müssen pro Instanz erfasst werden.
- Grafik: VDP1 und VDP2 mit unterschiedlichen Rollen und zugeordneten Speicherbereichen; keine Vereinfachung zu einer einzelnen GPU-/Framebufferstruktur.
- Audio: SCSP mit eigenem Sound-RAM und 68EC000-Sound-CPU; Kanal-/DSP-/Mixerfunktionen sind als eigenes Subsystemprofil zu modellieren.
- Medien: CD-ROM, IPL/BIOS, Backup-RAM; Track-/Sektor-/Dateisystem-/Programmabbild sind getrennte Sichten.
- Mindestfähigkeiten: Multi-CPU-Session; getrennte CPU-/Buskontexte; VDP1-/VDP2-Speicher; SCSP-/Sound-CPU; CD-Track- und Dateiebene.
- Testfälle: zwei CPU-Instanzen; getrennte VDP-Speicherregionen; SCSP-Register-/RAM-Bereich; CD-Image mit mehreren Tracks; BIOS-/Regionidentität.
- Offene Punkte: vollständige Adressmap und Bus-/DMA-Zugriffsdetails gegen revisionsgenaue Primärdokumentation ergänzen.
- Quelle: [Sega Saturn Overview Manual – hardware configuration](https://www.infochunk.com/saturn/segahtml_en/hard/intr/hon/p02_10.htm).

## 8. Profil RHE-REF-PCE – PC Engine mit segmentierter Bankabbildung

**Repräsentant:** PC Engine/TurboGrafx-16; SuperGrafx als separates Profil, CD-ROM-Erweiterung als zusätzliche Systemkonfiguration.

- CPU: HuC6280, 65xx-abgeleitete Architektur mit eigenen Betriebs-/Mappingmerkmalen.
- Speicher: segmentierte/logische Adressierung; physische Adressen und Segment:Offset-Abbildung explizit modellieren. ROM, Work RAM und I/O liegen in unterschiedlichen Segmenten.
- Grafik: VDC und VCE als getrennte Komponenten/Registersätze.
- Audio: PSG-Register und Soundfunktionen als eigenes Subsystem.
- Medien: HuCard-ROM; CD-ROM-Erweiterung bringt zusätzliche Laufwerks-, BIOS- und Medienabhängigkeiten.
- Mindestfähigkeiten: segmentierte Mappingregeln; I/O-/VDC-/VCE-/PSG-Register; HuCard-Image; CD-Erweiterung als konfigurierbares Subsystem.
- Testfälle: ROM-Segmentgrenzen; gespiegeltes Work RAM; I/O-Registerregionen; synthetisches HuCard-Image; CD-Track-Metadaten getrennt vom BIOS.
- Quelle: [PC Engine memory map – pce-devel](https://github-wiki-see.page/m/pce-devel/huc/wiki/Memory-Map).

## 9. Profil RHE-REF-NEOGEO – Neo Geo MVS Arcade/Cartridge-System

**Repräsentant:** Neo Geo MVS; konkrete MV-Boardrevision, Slotanzahl und BIOSstand werden Teil der Maschinenidentität. AES ist verwandte, aber getrennte Konfiguration.

- CPU: Motorola 68000 Haupt-CPU und Z80-Sound-CPU; beide Kontexte und Adressräume separat.
- Grafik: tilebasierte Ebene und zoom-/verknüpfbare Sprite-Strips; Video-/Palette-/Fast-VRAM getrennt modellieren.
- Audio: YM2610-basiertes Soundsystem mit Z80 und Sample-/ADPCM-Ressourcen.
- Speicher/Medien: BIOS, Cartridge-ROM-Bereiche, Work-/Video-/Sound-/Backup-RAM; Slot-/Boardkonfiguration und ROM-Board-Zuordnung.
- Arcade-Setbeziehungen: Parent/Clone, BIOS, Slot-/Boardvariante, Geräteabhängigkeiten und MAME-Setidentität müssen getrennt von einzelnen ROM-Chips abgebildet werden.
- Mindestfähigkeiten: Multi-CPU; BIOS- und Cartridgezuordnung; ROM-Chip-/Regionlayout; Sprite-/Tile-Ressourcen; Sound-CPU-/Samplebezug; MAME-Setbeziehungen.
- Testfälle: synthetisches Setmanifest mit BIOS- und Cartridgekomponenten; 1-/Multi-Slot-Konfigurationsmodell; getrennte CPU-Adressräume; Sprite-/Tile-ROM-Regionen; fehlende BIOS-Abhängigkeit.
- Quelle: [System 16 Neo Geo MVS hardware profile](https://www.system16.com/hardware.php?gid=18355&id=869).

## 10. Profil RHE-REF-CPS2 – Arcade mit verschlüsseltem Programm und A/B-Board

**Repräsentant:** Capcom CPS-2; A-Board, B-Board, Region/Farbvariante, Spielrevision und Schlüssel-/Batteriestatus müssen explizit identifiziert werden.

- CPU: 68000-Haupt-CPU und Z80-Sound-CPU. Taktangaben variieren zwischen Quellen/Revisionen; endgültige Werte werden nur aus konkretem MAME-Treiberstand und Hardwarebeleg übernommen.
- Grafik: A-Board enthält zentrale Hardware; B-Board enthält spielbezogene ROMs und Custom-ICs. Grafikbereiche, Register, Objekt-/Tile-/Palette-Daten werden revisionsbezogen aus Treiber und Referenzdaten ermittelt.
- Audio: QSound-System und Sound-CPU; DSP und Sound-ROM-/Shared-RAM-Beziehungen gesondert dokumentieren.
- Schutz: verschlüsseltes Hauptprogramm; Schlüssel-/Batterieabhängigkeit und Opcode-/Datenunterscheidung sind eigene Eigenschaften. Originalverschlüsselte Daten und abgeleitete entschlüsselte Ansichten müssen als unterschiedliche Artefakte geführt werden.
- Medien/Board: ROM-Chips und Boardidentität; EEPROM und regionale/spielbezogene Konfigurationen.
- Mindestfähigkeiten: verschlüsselte Quelle unverändert sichern; reproduzierbare, klar parametrisierte Entschlüsselungsansicht; 68000-Disassembly auf passender Opcodeansicht; Z80-/QSound-Kontext; EEPROM-/Board-/Setbeziehungen.
- Testfälle: Original-ROM-Prüfsummen; synthetischer Testvektor für Cipher-Adapter; falscher Schlüssel; verschlüsselte vs. entschlüsselte Ansicht; B-Board-Variante; fehlende EEPROM-/BIOS-/Setabhängigkeit.
- Quelle: [Capcom CPS2 hardware information](https://datacrystal.tcrf.net/wiki/Capcom_Play_System_2/Hardware_information), [MAME CPS2 driver history/source reference](https://git.redump.net/mame/tree/src/mame/drivers/cps2.c?h=mame0283&id=436d2f757f0c32573ea41013e8b10ca07ed6fc08). Die sekundären Angaben sind gegen den jeweils festgelegten MAME-Quellstand zu verifizieren.

## 11. Profil RHE-REF-CPS3 – Arcade mit SH-2-Familie und Security-Cartridge/CD-Medium

**Repräsentant:** Capcom CPS-3; konkrete Board-, Security-Cartridge-, SIMM- und CD-Konfiguration zwingend festhalten.

- CPU: SH-2-Familie bzw. geschützte/angepasste CPU-Ausführung; exakte Revision, Takt und Entschlüsselungs-/Bootkette bleiben bis zur Gegenprüfung im festgelegten MAME-Treiber und verlässlichen Hardwarequellen offen.
- Grafik/Audio: konkrete Custom-Chips, Speicheraufteilung, Audiohardware und Registermap müssen im nächsten Forschungsdurchlauf aus Treiber und belastbaren Referenzen extrahiert werden. Keine ungeprüften CPS-2-Annahmen übertragen.
- Medien: CD-basierte Software-/Datenquelle und SIMM-/Flashspeicherzustand; Security-Cartridge und gespeicherter Spielzustand sind eigenständige Artefakte.
- Schutz: Schlüssel-/Security-Cartridge-Zuordnung und Initialisierungszustand als sicherheitsrelevante Profilfelder; kein automatisches Beschreiben oder Reinitialisieren realer Medien.
- Mindestfähigkeiten: Board-/Cartridge-/SIMM-/CD-Identität; Boot-/Ladezustand; SH-2-Disassemblyprofil; getrennte Quell-CD-/SIMM-/Laufzeitartefakte; MAME-Set- und Gerätebeziehungen.
- Testfälle: synthetisches Setmanifest; fehlende Security-Cartridge-Abhängigkeit; fehlende/inkonsistente CD-/SIMM-Komponenten; SH-2-Instruktionsdekodierung; keine Schreiboperation auf Originalmedien.
- Offene Punkte: exakte CPU-Revision und -Takt, vollständige Speicher-/Grafik-/Audio-Mappings, SIMM-Formate und revisionsspezifische Schutzlogik.
- Quelle für weitere Recherche: [MAME source tree](https://github.com/mamedev/mame). Ein belastbares technisches CPS-3-Primärprofil wird vor einer späteren Implementierungsfreigabe nachgetragen.

## 12. Profil RHE-REF-NAOMI – Arcade mit SH-4, PowerVR und GD-ROM/ROM-Board

**Repräsentant:** Sega NAOMI; NAOMI 1/2, ROM-Board/GD-ROM, BIOS, DIMM-/Security-Konfiguration und Erweiterungen getrennt führen.

- CPU: SH-4-Hauptprozessor; exaktes Modell-/Boardprofil und relevante CPU-Modi festhalten.
- Grafik: PowerVR2-basierte Grafikarchitektur; Grafik-RAM und DMA-/Renderingdaten nicht wie klassische Tile-ROMs behandeln.
- Audio: ARM7-basierte Yamaha AICA-Soundeinheit mit eigenem Sound-RAM und Sample-/ADPCM-Funktionen.
- Speicher/Medien: Haupt-RAM, Grafik-RAM, Sound-RAM; ROM-Board oder GD-ROM; BIOS, DIMM-/Security- und Netzwerk-/I/O-Komponenten je Konfiguration.
- Mindestfähigkeiten: SH-4-Disassembly; PowerVR-Ressourcen-/Speicheranalyse; AICA-Soundkontext; GD-ROM-Track-/Datenabbild; ROM-Board-/BIOS-/Security-Abhängigkeiten; MAME-Setbeziehungen.
- Testfälle: synthetisches ROM-Boardmanifest; GD-ROM-Image mit Trackstruktur; BIOS-/Regionzuordnung; getrennte RAM-Bereiche; fehlende Security-/DIMM-Abhängigkeit; NAOMI 1 vs. NAOMI 2 als getrennte Profile.
- Quelle: [Sega NAOMI hardware overview](https://www.sega-naomi.eu/hardware/). Angaben sind vor Festschreibung mit MAME-Treiber und revisionsspezifischen Referenzen gegenzuprüfen.

## 13. Plattformübergreifende Test- und Evidenzregeln
1. Jedes Profil hat mindestens einen synthetischen Testvektor, der ohne urheberrechtlich problematische ROMs öffentlich verteilt werden kann.
2. Echtdaten-Tests sind nur mit dokumentierter rechtlicher Grundlage und Prüfsumme zulässig.
3. Jede Mappingregel braucht Positiv-, Negativ-, Grenz- und Mehrdeutigkeitstest.
4. Jede CPU-Instanz hat eigene Register-/Adressraumtests.
5. Jede Grafik-/Audioansicht muss auf Rohdatenbereiche und Profilparameter zurückführbar sein.
6. Verschlüsselte/komprimierte/abgeleitete Daten bleiben getrennte Artefakte mit Provenienz.
7. Ein Emulatorstart gilt nicht als Nachweis für korrekte Dekodierung oder Debuggerzugriff.
8. Nicht vollständig verifizierte Details bleiben als offene Profilfelder markiert.

## 14. Quellenqualität und nächste Verifikation
Die genannten Quellen sind eine Startbasis mit unterschiedlicher Autorität: Entwickler-/Programmierhandbücher und Emulatorquellcode haben Vorrang vor Community-Wikis und Hardware-Sammlerseiten. Für jede konkrete Implementierungsentscheidung ist der Quellenstand zu pinnen (URL, Commit/Version, Abrufdatum, relevante Abschnitte) und möglichst mit einer zweiten unabhängigen Quelle oder realem Verhalten gegenzuprüfen.
