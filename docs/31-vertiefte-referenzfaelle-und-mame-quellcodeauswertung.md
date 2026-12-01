# Vertiefte Referenzfälle und MAME-Quellcodeauswertung

## 1. Zweck und Status

Dieses Dokument ergänzt D27 (technische Referenzprofile), D22 (Plattformkatalog), D26 (Werkzeugbewertung) und D30 (Evidenzregister). Es hält konkrete, aus öffentlich zugänglichen technischen Quellen und dem MAME-Quellcode abgeleitete Planungsbefunde fest.

MAME-Quellcode beschreibt die jeweilige Emulation und deren aktuelle Implementierungsannahmen. Er ist eine sehr wertvolle technische Referenz, aber nicht automatisch ein vollständiger oder fehlerfreier Beweis für jede Hardwarerevision. Jede Aussage muss an einen konkreten Quellstand gebunden werden. Die hier verlinkten GitHub-Branch-URLs sind Rechercheanker; vor Implementierungsfreigabe sind Release/Commit und Fundstellen zu pinnen.

## 2. Verbindliche Auswertungsmethode für MAME-Treiber

Ein Plattformprofil darf nicht nur aus ROM-Namen oder einer kurzen Hardwarebeschreibung abgeleitet werden. Für jeden ausgewählten Treiber sind mindestens diese Bereiche systematisch auszuwerten:

1. Treiberidentität: Quellpfad, Commit/Release, zuständige Maintainer, Maschinen-/Treiberklasse.
2. Maschinenkonfiguration: CPU-Instanzen, Typen, Taktraten, Address-Space-Zuordnung, Interrupts, Audio-/Grafikgeräte, Eingabe- und I/O-Geräte.
3. Adressräume: CPU- und Geräteadressmaps, Read/Write-Handler, Spiegelungen, Bankwechsel, Registerbereiche, Zugriffsmasken, Seiteneffekte.
4. ROM-Definitionen: ROM_START, ROM_REGION, ROM_LOAD, ROM_CONTINUE, ROM_RELOAD, REGION/ENDIAN-Konventionen, Ladeflags, CRC/SHA1, BAD_DUMP/NO_DUMP.
5. Setbeziehungen: Parent-/Clone, BIOS_ROOT, DEVICE, Software-Listen, gemeinsame ROMs, regionale und revisionsbezogene Varianten.
6. Nicht-ROM-Medien: DISK_REGION, DISK_IMAGE, CHD, CD-/GD-ROM- und sonstige Datenträgerdefinitionen.
7. Initialisierung und Schutz: init-/decrypt-/opcode-Maps, Schlüssel-/EEPROM-/NVRAM-Verhalten, Batterie-/Security-Cart-Abhängigkeit.
8. Laufzeitmodell: Timers, DMA, Interrupts, Scheduler, Video-/Audio-Callbacks, Save-State-Zustand und bekannte TODOs.
9. Abweichungen: MAME-Notizen zu unvollständiger Emulation, Hacks, Workarounds, Timingproblemen und nicht emulierter Hardware.
10. Testableitung: synthetische Fixtures und zulässige Referenzdaten, die die aus dem Treiber abgeleiteten Annahmen gezielt prüfen.

### 2.1 Was aus MAME extrahiert werden darf – und was nicht

| MAME-Quellelement | Belastbare Ableitung | Nicht ohne Gegenprüfung ableiten |
|---|---|---|
| ROM_REGION / ROM_LOAD | Logische Region, Dateizuordnung, Offset, Länge, Prüfsummen, Ladeflags | Physische Chipposition oder vollständige Leiterplattenverdrahtung |
| address_map | Von MAME modellierter CPU-/Geräteadressraum und Handler-Zuordnung | Vollständige reale Bus-/Timingsemantik |
| machine_config | Emulierte Geräteinstanzen und Verbindungen | Dass jede reale Revision dieselbe Bestückung besitzt |
| CPU/device clock | Von MAME angenommene Taktparameter | Universelle Taktfrequenz für alle Boardrevisionen |
| init/decrypt/opcode map | Emulationsseitige Transformation und getrennte Opcode-/Datenansicht | Rechtmäßigkeit, Vollständigkeit oder universelle Gültigkeit einer Entschlüsselungsmethode |
| TODO/comments | Bekannte Lücken und Hypothesen im Treiber | Gesicherte Hardwarefakten |
| ROM hash | Identität der in MAME referenzierten Datei | Nutzungsrecht oder Herkunft der Datei |

## 3. SNES – Mapping als eigenständige Profilvariante

Die SNES-Referenz darf nicht als ein einziges lineares ROM-Layout modelliert werden. D27 nennt LoROM, HiROM und ExHiROM bereits als getrennte Profile. Die SNESdev-Dokumentation beschreibt die unterschiedlichen Bankabbildungen, RAM-/I/O-Mirrors und Headerpositionen.

### 3.1 Abbildungsebenen
- CPU-Adressraum: 24-Bit-Adresse mit Bank und Offset; CPU-interne RAM-/I/O-Bereiche und Cartridgebereiche sind getrennt zu behandeln.
- Cartridge-ROM-Sicht: LoROM nutzt üblicherweise 32-KiB-Bankfenster; HiROM bildet 64-KiB-Bänke ab; ExHiROM erweitert die Abbildung über den üblichen 4-MiB-HiROM-Bereich hinaus.
- Header: Headerposition im ROM-Image hängt vom Mapping ab. Headerwerte allein sind keine hinreichende Validierung.
- Erweiterungshardware: SRAM, DSP-/SA-1-/Super-FX- und andere Co-Prozessoren sind separate Cartridge-Hardwareprofile und nicht bloß ein Flag im generischen ROM-Header.
- Grafik-/Audio-Räume: PPU-Adressräume, VRAM, CGRAM, OAM und SPC700-/Audio-RAM dürfen nicht als ein gemeinsamer CPU-Speicherraum behandelt werden.

### 3.2 Spezifikationsfolgen für RHE
- Mappingadapter muss CPU-Adresse zu physischem Cartridgeoffset und Gegenrichtung unterstützen; nicht eindeutige oder ungemappte Adressen als solche melden.
- Mappingparameter müssen mindestens Mappingmodus, ROM-Größe, RAM-Größe, Erweiterungschip und Header-/Boardvariante enthalten.
- CPU-Adressraum, PPU-Adressraum und Audio-Subsystem erhalten getrennte AddressSpace-IDs.
- DMA-Register und DMA-Transfers sind als Hardware-/Laufzeitobjekte zu modellieren; statische ROM-Offsets dürfen nicht als DMA-Zieladresse ausgegeben werden.
- Tests müssen Bankgrenzen, Mirrorbereiche, Headerpositionen und ungültige Header-/Dateilängenkombinationen umfassen.

Quellenanker: https://snes.nesdev.org/wiki/HiROM ; https://snes.nesdev.org/wiki/SNESdev_Wiki

## 4. Sega Saturn – Multi-Bus- und Multi-Prozessorprofil

Saturn muss als Multi-CPU-/Multi-Bus-System modelliert werden. Die MAME-Implementierung enthält getrennte VDP1-/VDP2-Subsysteme und dokumentiert selbst noch offene Timing-/Interruptdetails. Eine weitere technische Dokumentationssammlung verweist auf offizielle Sega-Handbücher für SH-2, VDP1, VDP2, SCU, SCSP und CD-Block.

### 4.1 Zu modellierende Komponenten
- Zwei SH-2-CPU-Instanzen mit jeweils eigenem Register-/Laufzeitkontext.
- SCU mit DMA-Kanälen, DSP-/Interrupt- und Bussteuerungsfunktionen.
- VDP1 für Sprite-/Polygon-/Framebufferarbeit und VDP2 für Hintergrund-/Layer-/Compositingfunktionen als getrennte Geräte.
- SCSP mit eigenem Sound-RAM, DSP-/PCM-/FM-Funktionen und Sound-CPU-Kontext.
- SMPC, Backup-RAM, CD-Block und zugehörige Subsysteme.
- Getrennte CPU-, A-Bus-, B-Bus- und SCU-Zugriffspfade; konkrete Adressräume und Spiegelungen revisionsgebunden dokumentieren.

### 4.2 Spezifikationsfolgen für RHE
- Ein Emulator-Debuggeradapter muss mehrere CPU-Instanzen adressieren können; CPU 0 darf nicht implizit die gesamte Maschine repräsentieren.
- Speicherobjekte müssen Bus-/Gerätezugehörigkeit, CPU-Sicht, Cache-/Alias-Sicht und physische Identität unterscheiden.
- DMA-Transferbeobachtungen benötigen Quelle, Ziel, Länge, Kanal, Trigger, Zeit-/Framebezug und Status.
- VDP1-VRAM/Framebuffer und VDP2-VRAM/CRAM/Register sind getrennte Ressourcen.
- SCSP-Sound-RAM und Register sind nicht mit dem Haupt-RAM zusammenzufassen.
- Timing- und Interruptverhalten ist als emulations-/revisionsabhängig zu kennzeichnen, solange nicht vollständig gegen offizielle Manuals und reale Hardware gegengeprüft.

Quellenanker: MAME Saturn driver https://github.com/mamedev/mame/blob/master/src/mame/sega/saturn.cpp ; Saturn engineering documentation archive https://github.com/luckyseoul/saturn-docs

## 5. CPS-3 – Sicherheits- und Medienkette

Der aktuelle MAME-CPS-3-Treiber ist besonders wertvoll, weil er nicht nur ROM-Regionen beschreibt, sondern auch SIMM-Konfigurationen, Flash-/GFX-Zugriffe, EEPROM, SH-2-Adressbereiche, CD-Images und Security-Cartridge-bezogene Informationen dokumentiert.

### 5.1 Im MAME-Treiber sichtbare Modellbereiche
- SH-2-basierte Haupt-CPU-Konfiguration.
- Getrennte BIOS-Region und Spiel-/Flash-Speicherbereiche.
- SIMM-abhängige Maschinenkonfigurationen, die sich je Spiel unterscheiden.
- CD-ROM-Datenträgerdefinitionen über DISK_REGION/DISK_IMAGE_READONLY.
- EEPROM-/NVRAM-Zustand und Registerbereiche.
- Decrypted opcode-/Datenansichten sowie besondere SH-2-Cache-RAM-Abbildung.
- Grafik-/DMA-/Sprite-/Palette-Zustände und Timer-/Interruptpfade.
- Security-Cartridge- und Batterieabhängigkeiten, die im Treiberkommentar und in den Hardwarehinweisen beschrieben werden.

### 5.2 Konsequenzen für RHE
- CPS-3 ist ein eigener Board-/Security-/Medienprofiltyp und darf nicht als CPS mit SH-2 generisch abgehandelt werden.
- BIOS, CD-Image, SIMM-Inhalt, Security-Cartridge, EEPROM und NVRAM sind getrennte Artefakte mit eigener Identität/Provenienz.
- Physische Flash-/SIMM-Sicht und emulierte/dekodierte Laufzeitsicht müssen als unterschiedliche Artefakte geführt werden.
- Opcode- und Datensicht können unterschiedliche Transformationsregeln besitzen; Disassembler muss angeben, welche Sicht dekodiert wird.
- SIMM-Bestückung ist pro Spiel-/Boardkonfiguration festzuhalten; keine feste universelle SIMM-Annahme.
- Security-/Entschlüsselungsfunktionen bleiben streng read-only auf Originalen und benötigen gesonderte Rechts-/Sicherheitsprüfung vor Implementierung.
- MAME-Treiber-Adressmap, Regiondefinitionen und Init-Pfade werden in einem späteren Claim-Register mit Commit und genauen Zeilenbereichen festgehalten.

Quelle: https://github.com/mamedev/mame/blob/master/src/mame/capcom/cps3.cpp

## 6. CPS-2 – getrennte Original-, Opcode- und Datenansichten

Der MAME-CPS-2-Treiber ist als Primäranker für Setvarianten, ROM-Regionen und Emulationskonfigurationen vorgesehen. Die endgültige Hardwarebeschreibung muss die Board-/Region-/Revisionsunterschiede separat berücksichtigen.

RHE muss mindestens unterscheiden:
- physisches/originales ROM-Artefakt;
- MAME-logische ROM-Region und daraus zusammengesetztes Programmbild;
- entschlüsselte Opcodeansicht, falls für das konkrete Profil relevant;
- Datenzugriffssicht;
- Schlüssel-/Battery-/B-Board-Konfiguration und Region;
- EEPROM-/NVRAM- und BIOS-/Geräteabhängigkeiten.

Kein Analyse- oder Entschlüsselungsschritt darf das Originalartefakt überschreiben. Ein abgeleitetes Image muss auf Quelle, Algorithmus-/Profilversion, Parameter und Hash zurückführbar sein.

Quelle: https://github.com/mamedev/mame/blob/master/src/mame/capcom/cps2.cpp

## 7. Neo Geo MVS – getrennte CPU- und ROM-Ressourcen

Die Neo-Geo-Referenz muss MVS und AES als verwandte, aber getrennte Systemkonfigurationen behandeln. Der MAME-Treiber ist für konkrete ROM-Regionen und Setbeziehungen maßgeblich; Hardwaredokumentationen und Schaltpläne sind für physische Boards ergänzend.

Zu trennende Funktionsbereiche:
- 68000-Haupt-CPU und Z80-Sound-CPU;
- P-/M-/S-/C-/V-ROM- und BIOS-Ressourcen nach MAME-Regionsdefinition;
- Work-RAM, Video-RAM, Palette, Sprite-/Fast-VRAM und Sound-RAM;
- YM2610-Soundpfad, Sample-/ADPCM-Ressourcen und Sound-CPU;
- MVS-Slot-/BIOS-/Boardidentität und AES-Konfiguration;
- Parent-/Clone- und BIOS-Abhängigkeiten des jeweiligen MAME-Sets.

RHE darf keine feste Interpretation von P/S/C/V-Regionen ohne konkrete MAME-Treiberrevision und Spiel-/Boardkonfiguration annehmen.

Quellenanker: https://github.com/mamedev/mame/tree/master/src/mame/snk ; https://github.com/Neo-Geo-Hardwares

## 8. Sega NAOMI – Plattformfamilie und Medienvarianten

NAOMI ist mit Dreamcast verwandt, aber als Arcade-Plattform mit eigenen Mainboard-, I/O-, Medien- und Erweiterungskonfigurationen zu modellieren. Die Profilidentität muss mindestens Mainboardrevision, BIOS, ROM-Cartridge oder GD-ROM/DIMM-Konfiguration, I/O-Board und Netzwerk-/Peripheriekomponenten enthalten.

MAME-Quellcode ist für die emulierten Maschinenkonfigurationen, ROM-/Diskregionen, BIOS- und Spielvarianten maßgeblich. Hardware-Readmes und Boardfotos sind ergänzende Quellen für Bestückung und physische Komponenten, jedoch nicht ausreichend für vollständige Register-/Busdetails.

RHE muss getrennt behandeln:
- SH-4-Haupt-CPU und PowerVR2-Grafiksubsystem;
- Haupt-RAM, Video-/Grafikspeicher und Audio-/Sound-Ressourcen;
- ROM-Cartridge-Variante gegenüber GD-ROM-/DIMM-System;
- BIOS-/Flash-/EEPROM- und I/O-Board-Abhängigkeiten;
- Maple-/JVS-/Arcade-I/O und Netzwerkkomponenten;
- MAME-Set- und Disk-Image-Identität.

Die exakten Adressräume, Register und DMA-Pfade bleiben offen, bis ein aktueller MAME-Treiberstand und belastbare Hardwareunterlagen gemeinsam ausgewertet sind. Frühere MAME-Forks sind nur historische Recherchequellen und dürfen nicht als aktueller MAME-Stand zitiert werden.

Quellenanker: https://github.com/mamedev/mame/tree/master/src/mame/sega ; historischer Hardware-Readme-Anker: https://github.com/mamedev/historic-mame/blob/master/src/mame/drivers/naomi.c

## 9. Konsequenzen für die Datenmodelle

Die folgenden Modellfelder müssen in D23/D28 als Pflicht- oder optionale Erweiterungen berücksichtigt werden:

| Objekt | Ergänzende Felder |
|---|---|
| PlatformProfile | Board-/Modellrevision, Region, BIOS-/Firmware-ID, MAME machine/driver ID, Quellrevision |
| AddressSpace | CPU-/Geräteinstanz, Bus, Adressbreite, Endianness, Alias-/Cache-Sicht, Zugriffsmaske |
| AddressMapping | Mappingmodus, Bankzustand, Registerabhängigkeit, Mirrorregel, Gültigkeitsbereich, Rückabbildbarkeit |
| HardwareDevice | Instanz-ID, Busanschluss, Registerräume, DMA-/Interruptfähigkeiten, Timingstatus |
| RomRegion | MAME-Regionname, Bus-/CPU-Bezug, Byteordnung, Ladeoperationen, Hash-/Provenienz |
| MediaSet | BIOS-/Device-/Parent-/Clone-/CHD-/CD-Abhängigkeiten und Setdefinition-Version |
| DerivedArtifact | Quellartefakte, Transformation, Parameter, Schlüsselreferenz (nie Klartextschlüssel), Tool-/Profilversion, Hash |
| DebugObservation | Emulatorbuild, Session, CPU-/Device-Instanz, Frame/Zeit, Adressraum, Mappingzustand |

## 10. Offene Forschungsaufgaben

1. Für alle zehn D27-Referenzprofile konkrete Board-/Modellrevisionen und Regionen festlegen.
2. Aktuellen MAME-Commit ermitteln und für CPS-2, CPS-3, NAOMI, Neo Geo und Saturn pinnen.
3. MAME-Adressmaps, machine_config, ROM- und Disk-Regionen sowie Init-/Decrypt-Pfade in atomare Claim-IDs überführen.
4. Für SNES, Saturn, CPS-3 und NAOMI offizielle bzw. starke technische Primärquellen gegen MAME abgleichen.
5. Für CPS-2/CPS-3 Schutz- und Entschlüsselungsdetails unabhängige Hardware-/Dokumentationsbelege ergänzen.
6. Die genaue aktuelle NAOMI-Treiberdatei im MAME-Quellbaum identifizieren und nicht auf historische Forks zurückgreifen.
7. Synthetische Testvektoren für Bankmapping, CPU-/Bus-Aliase, ROM_REGION-Ladeoperationen, CD-/CHD-Identität und SIMM-Konfiguration spezifizieren.
8. D23/D28/D30 und AC-095/096 aktualisieren, sobald die konkreten Profile und Claims abgeschlossen sind.

## 11. Quellen- und Revisionshinweis

Die Rechercheanker in diesem Dokument wurden am 2026-12-01 geprüft. Webdarstellungen und Branch-URLs können sich ändern. Vor verbindlicher Umsetzung müssen alle MAME-Quellen auf einen konkreten Commit oder Release gepinnt und die relevanten Codebereiche mit exakten Zeilen-/Symbolangaben im D30-Evidenzregister erfasst werden.
