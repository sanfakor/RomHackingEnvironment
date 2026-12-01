# Plattformprofile und Referenzkonfigurationen

## 1. Zweck, Status und Vorrang

Dieses Dokument legt die verbindliche Auswahl der zehn Referenzplattformen für den ersten RHE-Planungsentwurf fest und definiert, wie daraus konkrete, reproduzierbare Hardwareprofile entstehen.

Die Auswahl ist bestätigt. Die exakten Modell-/Boardrevisionen, Regionen und BIOS-/Firmwarestände sind dagegen erst dann verbindlich, wenn sie anhand geeigneter Quellen geprüft und in den jeweiligen Profilabschnitten mit Evidenz belegt wurden. Wo diese Prüfung noch fehlt, steht ausdrücklich „offen“ oder „Kandidat“; es dürfen keine plausibel klingenden Revisionsnummern oder Firmwarestände erfunden werden.

D33 ist für die Auswahl der ersten zehn Referenzfälle maßgeblich. Frühere technische Studienprofile in D27 bleiben als Recherchematerial erhalten, sind aber nicht länger die verbindliche Auswahlbasis.

**Erster Planungsumfang:** Videospielkonsolen, Handhelds und Arcade-Systeme. Heim-/Retrocomputer werden zurückgestellt und können später ergänzt werden. Die Architektur bleibt erweiterbar.

## 2. Verbindliche Auswahl der zehn Referenzfälle

| Nr. | Profil-ID | Plattform | Repräsentant / Kandidat für die konkrete Referenz | Technischer Schwerpunkt |
|---:|---|---|---|---|
| 1 | RHE-REF-NES | Nintendo NES/Famicom | NTSC-NES-Konsole und klar identifizierte CPU-/PPU-/Boardrevision; genaue Revision offen | Cartridge, Mapper, CPU-/PPU-getrennte Adressräume |
| 2 | RHE-REF-SNES | Nintendo SNES/Super Famicom | SHVC-/SNS-Modellfamilie; konkretes Board und Region offen | LoROM/HiROM, PPU, DMA, Co-Prozessor-Cartridges |
| 3 | RHE-REF-MD | Sega Mega Drive/Genesis | Model 1 als bevorzugter Startkandidat; konkrete VA-/PCB-Revision und Region offen | 68000/Z80, VDP, Cartridge-Banking |
| 4 | RHE-REF-GB | Nintendo Game Boy | Original-Game-Boy DMG; konkrete DMG-CPU-/PCB-Revision offen | Handheld, MBC-Mapper, Save-RAM |
| 5 | RHE-REF-SATURN | Sega Saturn | Saturn-Modell mit eindeutig dokumentierter Boardrevision; japanische NTSC-Ausführung als Recherchekandidat | Dual-SH-2, VDP1/VDP2, SCU, SCSP, CD-ROM |
| 6 | RHE-REF-CPS2 | Capcom CPS-2 | getrennte A- und B-Board-Identität, Spiel-/Region-/Key-Variante offen | Arcade, Program-/Opcode-Ansichten, Verschlüsselung |
| 7 | RHE-REF-CPS3 | Capcom CPS-3 | konkretes Mainboard, Security Cartridge, SIMM-Bestückung und CD-Variante offen | SH-2, SIMM, CD-ROM, Security-/Initialisierungszustand |
| 8 | RHE-REF-NEOGEO-MVS | SNK Neo Geo MVS | ein konkretes MVS-Mainboard als Startreferenz; MV-1FZ nur Kandidat bis zur Quellenprüfung | 68000/Z80, BIOS, P-/M-/S-/C-/V-Daten, Arcade-Sets |
| 9 | RHE-REF-NAOMI | Sega NAOMI | NAOMI 1 als Startfamilie; ROM-Board- und GD-ROM/DIMM-Konfiguration getrennt | SH-4, PowerVR, AICA, ROM-Board/GD-ROM |
| 10 | RHE-REF-PS1 | Sony PlayStation | ursprüngliche PlayStation; SCPH-Modell, Boardrevision und Region offen | MIPS R3000A, GPU, SPU, CD-ROM, BIOS |

Die zehn Plattformfamilien sind als Auswahl bestätigt. Die genannten konkreten Modellnamen sind Recherchekandidaten, keine bereits verifizierten Hardwarefestlegungen. Ein Profil kann mehrere Konfigurationsvarianten enthalten, aber jede Variante benötigt eine eigene eindeutige Identität.

## 3. Pflichtschema eines vollständigen Referenzprofils

Jedes Profil muss mindestens folgende Felder enthalten:

### 3.1 Identität
- kanonische Profil-ID;
- Hersteller und Plattformfamilie;
- Marketingmodell und interne Modellkennung;
- PCB-/Mainboard-/A-/B-Board-Nummer und Revision;
- regionale Ausführung und Video-/Netzstandard;
- Produktions-/Datumskennungen, sofern relevant;
- Modifikationen und nicht originale Komponenten;
- Abgrenzung zu verwandten Modellen und Revisionen.

### 3.2 Firmware und Bootkette
- BIOS-/IPL-/Boot-ROM-/Firmware-Bezeichnung;
- Version, Revision, Region und Hardwarebindung;
- Größe, Format und dokumentierte Prüfsummen;
- Quelle und rechtlicher Status des Referenzdatensatzes;
- Bootreihenfolge und Abhängigkeiten;
- Unterschiede zwischen physischem ROM, ausgelesenem Dump und Emulatorabbild;
- unbekannte oder nicht öffentlich belegte Felder ausdrücklich markieren.

Nicht jedes System besitzt ein separat identifizierbares BIOS. In diesem Fall ist „nicht vorhanden“, „integriert“ oder „für diese Konfiguration nicht zutreffend“ mit Begründung zu verwenden.

### 3.3 Hardware
- CPU-/Co-Prozessor-Chipbezeichnungen und Revisionen;
- Takt-/Timingangaben samt Quelle und regionaler Abhängigkeit;
- Busse, Adressräume und Endianness;
- RAM-/ROM-/VRAM-/SRAM-/NVRAM-Bereiche;
- Grafik- und Audiochips, Registerbereiche und DMA;
- Schutz-/Security-Komponenten und Schlüsselabhängigkeiten;
- externe Controller, Laufwerke, I/O- und Erweiterungsgeräte.

### 3.4 Medien und Softwareidentität
- Cartridge-, ROM-Board-, CD-/GD-ROM- oder sonstiges Medienmodell;
- Dateisystem-, Track-, Sektor- und Containerstruktur;
- MAME-System-/Set-/BIOS-Beziehungen, sofern Arcade;
- TOSEC-Katalogidentität und DAT-Version, sofern ein passender Eintrag existiert;
- Prüfsummen der konkreten Referenzdateien;
- Unterschiede zwischen Originalmedium, Dump, Container und extrahierten Teildateien.

### 3.5 Werkzeuge und Tests
- MAME-Version/Commit und relevanter Treiberpfad;
- weitere Emulatoren und Debugger mit Version;
- unterstützte Debuggerfunktionen und bekannte Lücken;
- synthetische Fixtures und rechtlich nutzbare Referenzdaten;
- erwartete Ergebnisse, negative Fälle und Grenzfälle;
- offene Fragen und Nichtziele.

## 4. Identitäts- und Variantenregeln

1. Modell, Boardrevision, Region und Firmwarestand bilden gemeinsam eine konkrete Referenzkonfiguration.
2. Zwei Revisionen werden nicht zusammengeführt, nur weil sie denselben Marketingnamen tragen.
3. Regionale Varianten sind getrennte Konfigurationen, wenn CPU-Takt, Video-/Audio-Timing, BIOS, ROM-Inhalt oder Hardwarebestückung abweichen.
4. Bei Arcade-Systemen sind Mainboard, ROM-/Security-Board, Spielrevision, BIOS, SIMM-/DIMM-Bestückung und optisches Medium als getrennte, verknüpfte Identitäten zu führen.
5. Ein MAME-Maschinenname oder ROM-Set ist keine physische Boardidentität.
6. Ein TOSEC-Eintrag ist keine Hardwareidentität. Er kann Software-/Firmwarevarianten identifizieren und mit einer Profilkonfiguration verknüpft werden, wenn weitere Evidenz diese Zuordnung trägt.
7. BIOS-/Firmware-Prüfsummen werden nur aus einer dokumentierten Quelle übernommen oder selbst reproduzierbar berechnet. Hashes sind keine Lizenz.
8. Unbekannte Revisionen oder widersprüchliche Angaben bleiben offene Claims; keine stillschweigende Auswahl.

## 5. Quellenstrategie und TOSEC-Nutzung

Die Quellenrollen sind in D30 festgelegt. Für jedes Profil ist eine Kombination aus folgenden Evidenzarten anzustreben:

- Herstellerhandbücher, Service Manuals, Datenblätter und offizielle Entwicklerunterlagen für elektrische und funktionale Hardwareeigenschaften;
- gepinnter MAME-Quellcode für das konkret modellierte Emulationsverhalten, ROM-Definitionen, Setbeziehungen und Gerätezuordnung;
- TOSEC-DAT-Dateien und TOSEC-Kataloge für Software-/Firmwareidentifikation, Varianten, Benennungen und Hashabgleich;
- unabhängige technische Analysen, dokumentierte Messungen und Reverse-Engineering-Arbeiten zur Gegenprüfung.

TOSEC ist eine vorgesehene Archiv- und Identifikationsquelle, aber kein alleiniger Hardwarebeleg. DAT-Version, Dateiname, Größe und alle vorhandenen Prüfsummen müssen protokolliert werden. Lokale Dateien werden nur identifiziert/geprüft; die Integration setzt keinen Download oder Austausch urheberrechtlich geschützter ROMs oder BIOS-Dateien voraus. D30 definiert die vollständigen Regeln und Abnahmekriterien für die spätere TOSEC-DAT-Integration.

## 6. Profilstatus und Freigabe

Jedes der zehn Profile führt einen Status:
- **Ausgewählt:** Plattform ist Teil der ersten Referenzserie.
- **Kandidat:** konkretes Modell/Board wurde zur Recherche vorgeschlagen.
- **Identität belegt:** Modell, Revision und Region sind durch Quellen hinreichend bestimmt.
- **Firmware belegt:** vorhandene Firmware-/BIOS-Identität ist nachvollziehbar.
- **Hardwareprofil geprüft:** zentrale CPU-, Speicher-, Grafik-, Audio- und Medienaussagen sind quellengeprüft.
- **Gegenprüfung abgeschlossen:** kritische Claims wurden unabhängig gegengeprüft.
- **Testprofil bereit:** synthetische Fixtures und rechtlich zulässige Referenzdatenstrategie sind spezifiziert.

„Ausgewählt“ bedeutet nicht „hardwareseitig vollständig erforscht“ oder „in RHE unterstützt“.

## 7. Plattformbezogene offene Rechercheaufträge

| Profil | Konkrete Identität zu verifizieren | Besondere Prüfaufträge |
|---|---|---|
| NES | NTSC/PAL-Modell, Board-/CPU-/PPU-Revision und Referenz-Cartridge | Mapper/Submapper, CPU-/PPU-Timing, RAM-Varianten |
| SNES | SHVC-/SNS-Modell, Boardrevision, Region, CPU-/PPU-Revision | LoROM/HiROM, Erweiterungschips, CIC/Region, DSP-/SA-1-/Super-FX-Fälle als getrennte Profile |
| Mega Drive | Model 1/2, VA-/PCB-Revision, Region, VDP-/YM2612-/68000-Revision | PAL/NTSC-Timing, TMSS, Cartridge-Banking, Revisionen |
| Game Boy | DMG-Modell, PCB-/CPU-Revision und Region/Markt | MBC-Varianten, RAM-/RTC, Boot-ROM-Identität und rechtliche Behandlung |
| Saturn | Modellnummer, VA-/PCB-Revision, Region, BIOS-Version | SH-2-/SCU-/VDP-/SCSP-Revisionen, CD-Mechanik und Boot-/Regionverhalten |
| CPS-2 | A-/B-Board-Revision, Region, Spielrevision, Key-/Battery-Status | Verschlüsselung, Opcode-/Datenansichten, QSound und ROM-Board-Zuordnung |
| CPS-3 | Mainboardrevision, Security Cartridge, SIMM-Bestückung, CD-Variante, Spielrevision | Boot-/Initialisierungskette, SIMM-Zuordnung, CD-Tracksemantik, Security-Zustand |
| Neo Geo MVS | konkrete MV-Boardrevision, Slotzahl, BIOS-Revision/Region, Spiel-/ROM-Boardrevision | MVS-/AES-Abgrenzung, BIOS-Modi, P-/M-/S-/C-/V-Regionen und Decryptpfade |
| NAOMI | NAOMI-Revision, ROM-Board oder GD-ROM, DIMM-/BIOS-/Security-Version | GD-ROM-/DIMM-Lebenszyklus, Boardvarianten, EEPROM und I/O-Konfiguration |
| PlayStation 1 | SCPH-Modell, PU-/PM-/PCA-Boardrevision, Region, BIOS-Version | CD-ROM-Regionen, BIOS-Varianten, GPU-/SPU-Revisionen und Debuggerzugriff |

## 8. Abnahmekriterien für D33

D33 ist als vollständige Referenzspezifikation erst abgeschlossen, wenn:
- alle zehn ausgewählten Plattformen jeweils ein eindeutiges Profil besitzen;
- konkrete Modell-/Boardrevision und Region pro Startkonfiguration belegt oder begründet als nicht bestimmbar markiert sind;
- BIOS-/Firmwarestand, Nichtvorhandensein oder offene Identität dokumentiert ist;
- zentrale Hardwareclaims genaue Quellen und Fundstellen besitzen;
- MAME-Quellstand und Emulatorversionen gepinnt sind;
- TOSEC-DAT-Stand und Katalogtreffer dort erfasst sind, wo sie existieren;
- mindestens eine geeignete unabhängige Gegenprüfung für kritische Hardwareclaims vorliegt;
- Testdatenrechte und Hashes dokumentiert sind;
- synthetische Testfälle pro Profil definiert sind;
- D14 (Abnahmekriterien), D15 (Traceability) und D30 (Evidenzregister) konsistent nachgeführt wurden.

## 9. Verknüpfte Dokumente

- D01 – Umfang und Plattformabdeckung
- D17 – Plattformfamilien-Katalog
- D22 – Plattform-Referenzkatalog
- D27 – technische Studienprofile (historische Baseline; Auswahl durch D33 übersteuert)
- D30 – Evidenz- und Testdatenregister
- D31 – vertiefte Referenzfälle und MAME-Quellcodeauswertung
- D32 – gepinnte MAME-Quelllandkarte

D33 beschreibt die Referenzauswahl und die Spezifikation. Es ist keine Implementierungsfreigabe.
