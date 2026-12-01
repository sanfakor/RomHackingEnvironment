# Gepinnte MAME-Quelllandkarte und Treiberbefunde

## 1. Zweck und Verbindlichkeit

Dieses Dokument ergänzt D26, D27, D30 und D31. Es bindet die erste vertiefte MAME-Treiberprüfung an einen konkreten, reproduzierbar referenzierbaren Quellstand und dokumentiert relevante Dateien, Blob-IDs, Symbole und Fundstellen.

**Geprüfter MAME-Stand:** `mamedev/mame`, Branch `master` zum Recherchezeitpunkt, Commit `415a979d03e3f08b6af54af5203746f5d0385538`, Commitdatum 2026-12-01. Der Commit ist ein Snapshot des Entwicklungszweigs, keine Aussage über einen offiziellen Release. Für spätere Implementierung ist entweder genau dieser Commit oder ein dann erneut geprüfter und freigegebener Commit zu verwenden.

Commit: https://github.com/mamedev/mame/commit/415a979d03e3f08b6af54af5203746f5d0385538

Alle nachfolgenden Quelllinks sind auf diesen Commit gepinnt. Zeilennummern beziehen sich auf genau diesen Stand. Blob-SHAs dienen zusätzlich der eindeutigen Dateikontrolle.

## 2. Gemeinsame Auswertungsregeln

1. Treiber- und Gerätecode getrennt erfassen: Haupttreiber, Board-/Slotgeräte, Grafik-/Audiochips, Mediengeräte und gemeinsame Komponenten.
2. Maschinenkonfiguration, CPU-/Geräteinstanzen und Adressräume getrennt dokumentieren.
3. ROM-Regionen und Ladeoperationen als MAME-logische Rekonstruktion verstehen, nicht als unmittelbaren Nachweis physischer Chippositionen.
4. Disk-/CHD-/GD-ROM-Definitionen separat von ROM-Dateien erfassen.
5. Init-, Decrypt-, Opcode- und Datenansichten als abgeleitete Artefakte mit Quellidentität und Transformation modellieren.
6. TODOs, Workarounds und unvollständige Emulation ausdrücklich als Einschränkungen übernehmen.
7. Keine Hardwarebehauptung allein aus einem Symbolnamen oder Kommentar ableiten; Gegenprüfung anhand Hardwarehandbüchern, Schaltplänen oder unabhängiger Dokumentation erforderlich.
8. Quellstand, Pfad, Blob-SHA, Symbol und Zeilenbereich gemeinsam in der Evidenzverwaltung führen.

## 3. Gepinnte Treiber- und Gerätequellen

| Plattform | Datei | Blob-SHA | Relevante Fundstellen |
|---|---|---|---|
| CPS-2 | `src/mame/capcom/cps2.cpp` | `c17ef59b2cd12dcc86d3daa1070981ce6970182d` | `cps2_base_map` 1273; `cps2_map` 1304; `decrypted_opcodes_map` 1316; `cps2` 1737; erstes Beispiel-ROM-Set ab 1819 |
| CPS-3 | `src/mame/capcom/cps3.cpp` | `158bdb3687478be485716da5c96df72a1cb76f07` | `cps3_map` 2123; `decrypted_opcodes_map` 2172; SIMM-Konfigurationen 2431–2472; `cps3` 2472; CD-Set `redearth` ab 2581 |
| NAOMI | `src/mame/sega/naomi.cpp` | `3a047a11d84ab5258458ee1ee42a62d7f64f3c4f` | `naomi_map` 1291; `naomi2_map` 1519; Basis-Maschinenkonfiguration 3026; Varianten `naomi`, `naomigd`, `naomim1/m2/m4` 3061–3109 |
| NAOMI Board | `src/mame/sega/naomibd.cpp` | `3dd0c7307b314694d09538a7f97f377e256c553a` | Board-Submap 63 |
| NAOMI G1 | `src/mame/sega/naomig1.cpp` | `4a43181d01922f72e19b526d00e99835b3c4719c` | G1-Adressmap 7; DMA-Einschränkung/TODO 164 |
| NAOMI GD-ROM | `src/mame/sega/naomigd.cpp` | `5ba9d45a81232936622da2ff5a99fd91b1c42d74` | GD-ROM-Geräte 420–447; Board-/SH-4-/PCI-Maps 523–549; GD-ROM-Board-Konfiguration 1069; BIOS/DIMM/EEPROM-Regionen ab 1124 |
| NAOMI M1 | `src/mame/sega/naomim1.cpp` | `fd4e26b88a4f93a8e9dcf31d1731563cca3a04c9` | Board-Submap 9 |
| NAOMI M2 | `src/mame/sega/naomim2.cpp` | `39f30bb47888c12f726dd4180166fc92c3af3f3d` | Geräte-/Maschinenkonfiguration 203 |
| NAOMI M4 | `src/mame/sega/naomim4.cpp` | `1e39a54879e0385a3dd6fee34ba167211153e64c` | Board-Submap 43 |
| NAOMI ROM | `src/mame/sega/naomirom.cpp` | `ddb8bcc4c7fe806e588b474d18c1199875f339ae` | separates ROM-Board-Modul; kleine Quelldatei, weitere Detailprüfung offen |
| Saturn | `src/mame/sega/saturn.cpp` | `c558528d62ab91b7647fc056e0cd45e4998b0455` | zentrale Saturn-/VDP-Implementierung; offene Punkte im Kopfbereich 8–100; VDP2-Map-/Renderpfade u. a. ab 6165 |
| Saturn SCU | `src/mame/sega/saturn_scu.cpp` | `78d3c3faa941400a97e26498b5cefae99ef234b2` | DMA-Maps 70–151; Registermap 154; Geräteaufbau 206 |
| Saturn VDP2 | `src/mame/sega/saturn_vdp2.cpp` | `ea853f3c7f7ba64d8ba86cbd414a6dbe81f63692` | Registermap 115 |
| Neo Geo | `src/mame/snk/neogeo.cpp` | `72a8f9ee45159baae46d553fb24993f3489e0ab8` | MVS-/Arcade-Maps 1709–1722; AES-Maps 1748–1758; Audio-Maps 1777–1795; Basis-/Arcade-Konfiguration 1921–2003; MVS-Boardvarianten ab 2013 |
| Neo Geo PCB | `src/mame/snk/neopcb.cpp` | `8e5bc7a9dc1dd374083bdef0e53705cde479aa9e` | PCB-Maschinenkonfiguration 78; ROM-/BIOS-/Audio-/Grafikregionen ab 129 |

## 4. Gepinnte Quelllinks

### CPS-2
- [CPS-2-Treiber, gepinnter Stand](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps2.cpp)
- [Adressmaps und Opcode-Sicht, Zeilen 1273–1321](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps2.cpp#L1273-L1321)
- [Maschinenkonfiguration und getrennte Opcode-Map, Zeilen 1737–1749](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps2.cpp#L1737-L1749)
- [ROM-Regionen am Beispiel 1944, ab Zeile 1819](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps2.cpp#L1819-L1830)

**Befund:** MAME führt für CPS-2 eine getrennte `AS_PROGRAM`- und `AS_OPCODES`-Abbildung. Das stützt die RHE-Anforderung, verschlüsselte Originaldaten, Datenansicht und abgeleitete Opcodeansicht als unterschiedliche, provenance-verknüpfte Artefakte zu behandeln. Die konkrete Entschlüsselungslogik, Schlüsselquelle, Batterie-/Boardzustand und Setvarianten müssen zusätzlich vollständig untersucht werden; dieser Eintrag behauptet keine vollständige CPS-2-Analyse.

### CPS-3
- [CPS-3-Treiber, gepinnter Stand](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps3.cpp)
- [CPU- und Opcode-Maps, Zeilen 2123–2175](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps3.cpp#L2123-L2175)
- [SIMM- und Maschinenkonfigurationen, Zeilen 2431–2477](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps3.cpp#L2431-L2477)
- [CD-/Disk-Setdefinition, Beispiel ab Zeile 2581](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/capcom/cps3.cpp#L2581-L2593)

**Befund:** Der Treiber modelliert SIMM-Konfigurationen explizit und führt für das Beispiel `redearth` neben BIOS-ROM eine CD-ROM-Diskregion. CPU-Programm- und Opcodeansicht sind getrennt. RHE benötigt daher eigenständige Identitäten für BIOS, CD-Medium, SIMM-/Flash-Daten, Security-/Schlüsselzustand und abgeleitete Codeansichten. Die MAME-Regionen dürfen nicht als vollständiger physischer PCB-Bestückungsplan interpretiert werden.

### Sega NAOMI
- [NAOMI-Haupttreiber, gepinnter Stand](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/naomi.cpp)
- [NAOMI-Adressmap, Zeile 1291](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/naomi.cpp#L1291)
- [NAOMI-Maschinenkonfigurationen, Zeilen 3026–3109](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/naomi.cpp#L3026-L3109)
- [GD-ROM-Board, SH-4-/PCI-Maps und DMA, Zeilen 523–549](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/naomigd.cpp#L523-L549)
- [GD-ROM-DIMM-/BIOS-/EEPROM-Regionen, Zeilen 1124–1174](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/naomigd.cpp#L1124-L1174)
- [G1-Board und DMA-Hinweis](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/naomig1.cpp#L7-L164)

**Befund:** NAOMI ist im aktuellen Quellbaum kein einzelnes Treiberfile. Haupttreiber und Boardvarianten sind verteilt. Die GD-ROM-Implementierung enthält eigene SH-4-, I/O-, PCI- und DMA-Maps sowie DIMM-/BIOS-/EEPROM-Daten. Die Maschinenkonfiguration unterscheidet ROM-Board- und GD-ROM-Varianten. RHE muss deshalb Medium, DIMM-Board, ROM-Boardtyp, BIOS, EEPROM/SPD und Spielidentität getrennt erfassen. Der G1-Code enthält einen offenen DMA-Hinweis, der als Emulationsgrenze zu dokumentieren ist.

### Sega Saturn
- [Saturn-Haupttreiber, gepinnter Stand](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/saturn.cpp)
- [SCU-DMA-Maps und Register, Zeilen 70–206](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/saturn_scu.cpp#L70-L206)
- [VDP2-Registermap](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/sega/saturn_vdp2.cpp#L115)

**Befund:** SCU-DMA ist in einer separaten Gerätequelle implementiert; VDP2 besitzt ebenfalls eine separate Registermap. Der Haupttreiber dokumentiert zahlreiche offene Punkte zu VDP1-/VDP2-Verhalten, Timing und Interrupts. Ein RHE-Saturnprofil darf deshalb nicht behaupten, dass alle Register-/Timingdetails durch MAME vollständig belegt sind. Die vollständige CPU-/Bus-/CD-/SCSP-Komponentenkarte ist noch weiter auszuwerten.

### Neo Geo
- [Neo-Geo-Haupttreiber, gepinnter Stand](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/snk/neogeo.cpp)
- [MVS-/Arcade- und AES-Adressmaps, Zeilen 1709–1777](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/snk/neogeo.cpp#L1709-L1777)
- [Basis-/MVS-Konfigurationen, Zeilen 1921–2110](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/snk/neogeo.cpp#L1921-L2110)
- [Neo-Geo-PCB-Treiber und ROM-Regionen](https://github.com/mamedev/mame/blob/415a979d03e3f08b6af54af5203746f5d0385538/src/mame/snk/neopcb.cpp#L78-L158)

**Befund:** MAME trennt MVS-/Arcade- und AES-Adressmaps sowie Audio-Maps und mehrere MVS-Konfigurationen. Der PCB-Treiber zeigt BIOS-, Audio-, Fixed- und Sprite-Regionen und unterschiedliche Ladeoperationen. RHE muss MVS/AES/PCB als getrennte Hardware-/Profilvarianten behandeln; P-, M-, S-, C- und V-Daten dürfen nicht nur anhand der Dateiendung oder eines generischen Neo-Geo-Layouts klassifiziert werden.

## 5. Konsequenzen für RHE-Datenmodell und Module

Die Quellenprüfung bestätigt bzw. präzisiert folgende Anforderungen an D23/D28:

- Quellcodebeleg: Repository, Commit, Pfad, Blob-SHA, Symbol, Zeilenbereich und Quelltyp.
- Plattform-/Boardprofil: eigenständige Revision und Varianten-ID; MAME-Maschinenkonfiguration und reale Hardwarerevision sind getrennte Evidenzobjekte.
- AddressSpace: CPU-/Geräteinstanz, Programm-/Opcode-/I/O-Raum, Buszugehörigkeit, Zugriffsart und Laufzeitkontext.
- ROM-Region: Region-ID, Größe, Endianness, Ladeoperationen, Offsets, Längen, Flags, Hashes und Quellmedium.
- Disk-/Mediaobjekt: Mediumstyp, Diskregion, Image-ID, Prüfsumme, Read-only-Eigenschaft und Set-/Boardbeziehung.
- DerivedArtifact: Eingangsartefakte, Transformation, Parameter, Werkzeug-/Quellversion, Ausgabedigest und Reproduzierbarkeit.
- Capability-/Limitationseintrag: nicht implementierte oder nur teilweise emulierte Funktionen, bekannte Workarounds und offene TODOs.

## 6. Noch offene Untersuchungen

| ID | Untersuchung | Status |
|---|---|---|
| MAME-SRC-001 | CPS-2: vollständige Set-/BIOS-/Key-/Decrypt-/Opcode-/Datenansicht über repräsentative Revisionen | Offen |
| MAME-SRC-002 | CPS-3: SIMM-Zuordnung, CD-Image-/Tracksemantik, Security-Cart und Schlüsselzustand | Offen |
| MAME-SRC-003 | NAOMI: ROM-Boardvarianten, GD-ROM/DIMM-Lebenszyklus, Medien- und Spielzuordnung, vollständige DMA-Pfade | Teilweise |
| MAME-SRC-004 | Saturn: alle CPU-/Bus-/SCU-/VDP-/SCSP-/CD-Gerätequellen und Adressräume | Offen |
| MAME-SRC-005 | Neo Geo: BIOS-Varianten, P/M/S/C/V-Regionen, Decrypt-/Bankingpfade und MVS-Boardrevisionen | Offen |
| MAME-SRC-006 | SNES: MAME-Treiber-/Core-Bezug für Mappingvarianten ergänzen und gegen SNESdev-/Hardwareunterlagen prüfen | Offen |
| MAME-SRC-007 | Für alle zehn D27-Referenzfälle Board-/Modellrevision, Region, BIOS/Firmware und legale synthetische Fixtures festlegen | Offen |
| MAME-SRC-008 | Relevante MAME-Claims in D30 als einzelne Claims mit Quellenfundstellen und Evidenzstatus eintragen | Offen |

## 7. Grenzen und Status

- Dies ist eine gepinnte erste Quelllandkarte, keine vollständige Auswertung aller genannten Treiber.
- Die Commit-ID ist ein Entwicklungszweig-Snapshot vom 2026-12-01, kein offizieller MAME-Release.
- Die Zeilenbereiche markieren Einstiegspunkte; die Implementierungsphase muss die vollständigen relevanten Funktionen, Makros, Includes und abhängigen Gerätequellen erneut lesen.
- MAME-Emulationsverhalten ist nicht automatisch ein verifizierter Hardwarefakt.
- Es wurden keine ROMs, BIOS-Dateien oder sonstigen urheberrechtlich geschützten Spieldaten in das RHE-Repository übernommen.
- Die RHE-Planung bleibt reine Spezifikationsarbeit; dieses Dokument ist keine Implementierungsfreigabe.
