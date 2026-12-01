# Evidenz- und Testdatenregister

## 1. Zweck

Dieses Dokument definiert, wie technische Aussagen über Plattformen, Formate, Emulatoren und Werkzeuge belegt und wie Testdaten verwaltet werden. Ziel ist eine nachvollziehbare Spezifikation, die ein späterer modellunabhängiger Entwicklungsagent ohne Chatverlauf verwenden kann.

Ein Katalogeintrag oder eine plausible technische Beschreibung ist kein Nachweis. Jede für Implementierung, Supportstatus oder Sicherheitsentscheidung relevante Aussage muss auf eine konkrete Evidenz zurückführbar sein.

## 2. Evidenzklassen

| Klasse | Quelle | Gewichtung und Verwendung |
|---|---|---|
| E1 | Hersteller-/Entwicklerhandbuch, Datenblatt, offizielle Spezifikation, Quellcode des zuständigen Projekts | Primärbeleg; bevorzugte Grundlage |
| E2 | Technische Dokumentation eines gepflegten Emulator-/Toolprojekts, reproduzierbarer Test-ROM-/Testvektor | Starker technischer Beleg; Versionsbindung erforderlich |
| E3 | Fachbuch, zeitgenössische Entwicklerunterlagen, dokumentierte Hardwareanalyse | Ergänzender Beleg; Herkunft und Edition angeben |
| E4 | Community-Wiki, Reverse-Engineering-Notizen, Sammlerseite, Forum | Recherchehinweis; kritische Details möglichst unabhängig gegenprüfen |
| E5 | Unbestätigte Behauptung, Forenvermutung, KI-generierte Zusammenfassung ohne Primärquelle | Keine ausreichende Grundlage für eine verbindliche Spezifikation |

Eine höhere Evidenzklasse ist nicht automatisch fehlerfrei. Widersprüche, Errata, Emulationslücken und abweichende Revisionen sind ausdrücklich zu dokumentieren.

## 3. Quellenregister – Pflichtfelder

Jeder Eintrag enthält:
- Evidence-ID;
- Titel und Quellentyp;
- Herausgeber/Autor;
- stabile URL oder archivierte Referenz;
- Versions-, Commit-, Dokument- oder Revisionskennung;
- Abrufdatum;
- betroffene Plattform-/Format-/Werkzeug-ID;
- relevante Kapitel, Seiten, Symbole, Quellpfade oder Zeilenbereiche;
- konkrete daraus abgeleitete Aussagen;
- Evidenzklasse E1–E5;
- bekannte Einschränkungen/Errata;
- Gegenquelle oder unabhängige Bestätigung;
- Status: offen, geprüft, widersprüchlich, veraltet, ersetzt.

Für Quellcode müssen Repository, Commit-ID und konkreter Dateipfad erfasst werden. Verweise auf einen beweglichen Branch wie main/master sind nur Rechercheverweise und dürfen nicht als dauerhaft gepinnte Implementierungsgrundlage gelten.

## 4. Aussage-zu-Evidenz-Verknüpfung

Jede technische Aussage erhält eine Claim-ID und:
- präzise, atomare Aussage;
- Geltungsbereich (Plattform, Modell, Board, Revision, Region, Firmware, Toolversion);
- Quelle(n) und genaue Fundstelle;
- Evidenzklasse;
- Vertrauens-/Prüfstatus;
- Gegenbelege und offene Fragen;
- betroffene Anforderungen, Profile und Tests.

Eine Aussage darf nicht über den belegten Geltungsbereich hinaus verallgemeinert werden. Ein einzelner MAME-Treiberstand belegt zunächst nur das Verhalten dieses Treiberstands, nicht zwingend die vollständige reale Hardware.

## 5. Testdatenklassen und Rechte

| Klasse | Inhalt | Verteilung / Verwendung |
|---|---|---|
| T0 | Selbst erzeugte synthetische Fixtures und kleine Testvektoren | Bevorzugt öffentlich versionierbar, sofern keine fremden Inhalte übernommen werden |
| T1 | Frei lizenzierte oder gemeinfreie Testdaten mit dokumentierter Lizenz | Nach Lizenzbedingungen verwendbar |
| T2 | Vom Rechteinhaber ausdrücklich freigegebene Testdaten | Nur im Umfang der Freigabe |
| T3 | Nutzerseitig bereitgestellte eigene Dumps/Dateien | Lokal im Nutzerprojekt; keine öffentliche Weitergabe ohne Rechteklärung |
| T4 | Kommerzielle ROMs, BIOS, Firmware, Schlüssel, proprietäre Medien | Nicht im öffentlichen Repository verteilen; nur mit geklärter Rechtsgrundlage lokal testen |
| T5 | Unbekannte Herkunft oder unklare Lizenz | Nicht in öffentliche Tests/Artefakte übernehmen |

Prüfsummen sind keine Lizenz. Ein Hash beweist Identität, nicht Nutzungsrecht.

## 6. Synthetische Fixture-Anforderungen

Jede wichtige Datenstruktur soll durch kleine, gezielt konstruierte Fixtures abgedeckt werden:
- gültige Minimaldatei;
- gültige Datei mit optionalen Feldern/Erweiterungen;
- ungültige Magic/Version;
- abgeschnittene Datei an jeder kritischen Grenze;
- übergroße Größenfelder und Integer-Überläufe;
- inkonsistente Header-/Payloadlängen;
- überlappende Pointer-/Segmentbereiche;
- unbekannte Flags und reservierte Bits;
- Grenzwerte für Banking, Alignment, Track-/Sektorgrenzen;
- beschädigte Prüfsummen und fehlerhafte Kompressionsstreams;
- mehrdeutige oder widersprüchliche Identifikationsmerkmale.

Fixtures müssen erwartete Parserentscheidungen, Fehlerklasse und betroffene Bytepositionen dokumentieren. Wo sinnvoll, werden Property-based- und Fuzz-Tests ergänzt.

## 7. Referenzdatenmanifest

Jeder externe oder lokale Referenzdatensatz erhält ein Manifest mit:
- Fixture-/Dataset-ID;
- Datenklasse T0–T5;
- Dateiname und Größe;
- SHA-256;
- Quelle und Rechtehinweis;
- Plattform-/Format-/Revisionsbezug;
- benötigtem BIOS/Firmware-/Emulatorstand;
- erwarteten Testergebnissen;
- Speicherortstrategie (öffentlich, CI-Secret/geschützter Runner, lokal);
- Regeln für Aufbewahrung, Zugriff und Löschung.

Kommerzielle ROMs oder BIOS-Dateien dürfen weder versehentlich in Git, CI-Artefakte, Logs noch in Crash-Dumps gelangen. CI muss vor Veröffentlichung auf verbotene Testinhalte und sensible Artefakte prüfen.

## 8. Emulator- und Hardwaregegenprüfung

Wenn eine Aussage reale Hardware betrifft:
1. Hardwaremodell, Boardrevision und Region festhalten;
2. BIOS/Firmwarestand und Modifikationen erfassen;
3. Mess-/Testaufbau und verwendete Software dokumentieren;
4. erwartetes und tatsächliches Verhalten getrennt erfassen;
5. Emulatorabweichungen als eigene Beobachtung festhalten;
6. Rohmessungen/Logs mit Provenienz und Hash archivieren, soweit rechtlich zulässig.

Emulatorverhalten ist kein automatischer Beweis für Hardwareverhalten. Umgekehrt ist eine Abweichung nicht ohne Analyse ein Emulatorfehler; sie kann auch auf falsche Testbedingungen oder unbekannte Revisionen zurückgehen.

## 9. Widerspruchs- und Veraltungsmanagement

- Widersprüchliche Quellen erzeugen einen offenen Claim, keine stille Auswahl.
- Höher priorisierte Evidenz wird begründet bevorzugt; Gegenbelege bleiben verlinkt.
- Veraltete Quellen werden nicht gelöscht, sondern als ersetzt/veraltet markiert.
- Änderungen an Profilen müssen betroffene Claims, Tests und Traceability-Einträge aktualisieren.
- Kritische Behauptungen zu Entschlüsselung, Schutz, Buszugriff oder Schreiboperationen benötigen unabhängige Gegenprüfung.

## 10. Mindestanforderungen pro Referenzprofil

Vor Freigabe eines Referenzprofils zur Implementierungsplanung müssen vorhanden sein:
- konkrete System-/Board-/Modellrevision;
- Region und BIOS-/Firmwareidentität, soweit vorhanden;
- CPU-/Hardware-/Speicher-/Medienprofil mit offenen Feldern;
- mindestens eine Primär- oder starke technische Quelle für zentrale Aussagen;
- mindestens eine Gegenprüfung für kritische Mapping-/Schutzdetails;
- synthetische Fixtures für zentrale Parser- und Mappingfälle;
- rechtlich zulässige Referenzdatenstrategie;
- Emulator-/Debugger-Version und dokumentierte Fähigkeiten;
- bekannte Abweichungen, Unklarheiten und Nichtziele.

## 11. Abnahmekriterien

- Jede kritische technische Aussage ist auf eine Claim-ID und Fundstelle zurückführbar.
- Keine Supportstufe „Unterstützt“ ohne reproduzierbare Testdaten und Nachweis.
- Jede Testdatei hat Hash, Herkunft und Rechteklasse.
- Unklare Rechte verhindern öffentliche Verteilung.
- Bewegliche Quellcode-Branches gelten nicht als gepinnte Referenz.
- Hardware- und Emulatorbeobachtungen werden getrennt geführt.
- Änderungen an Quellen oder Revisionen lösen eine gezielte Neubewertung aus.

## 12. Initiale Rechercheanker

Die folgenden Quellen sind Startpunkte, keine vollständigen oder dauerhaft gepinnten Belege:
- NES 2.0: https://www.nesdev.org/wiki/NES_2.0
- NES 2.0 Submappers: https://www.nesdev.org/wiki/NES_2.0_submappers
- Atari Lynx Hardware Reference: https://github.com/asterick/atari-lynx-hardware-reference
- Atari Lynx Memory Map: https://www.monlynx.de/lynx/hardware.html
- MAME CPS-2 driver: https://github.com/mamedev/mame/blob/master/src/mame/capcom/cps2.cpp
- MAME CPS-3 driver: https://github.com/mamedev/mame/blob/master/src/mame/capcom/cps3.cpp
- MAME Sega Saturn driver: https://github.com/mamedev/mame/blob/master/src/mame/sega/saturn.cpp

Für die nächste Recherche sind die Quellenstände zu pinnen und weitere belastbare Dokumentation für SNES, PC Engine, C64, Neo Geo und NAOMI aufzunehmen.


## 13. Gepinnte MAME-Evidenz – Snapshot 2026-12-01

### 13.1 Gemeinsamer Quellstand

| Evidence-ID | Quelle | Version / Commit | Evidenzklasse | Geltungsbereich |
|---|---|---|---|---|
| E-MAME-20261201 | `mamedev/mame`, Commit `415a979d03e3f08b6af54af5203746f5d0385538` | Entwicklungszweig-Snapshot vom 2026-12-01; kein offizieller Release | E1 für das dokumentierte MAME-Verhalten; nicht alleiniger Hardwarebeleg | Ausschließlich die jeweils referenzierten Dateien/Symbole dieses Commits |

Die Commit-ID und Dateifundstellen sind in D32 vollständig verlinkt. Die nachfolgenden Aussagen beschreiben ausschließlich, was der MAME-Quellstand modelliert. Sie behaupten nicht, dass die emulierte Semantik jede reale Boardrevision vollständig oder fehlerfrei abbildet.

### 13.2 Einzelne Claims

| Claim-ID | Atomare Aussage | Fundstelle | Status / Grenze |
|---|---|---|---|
| CLM-MAME-CPS2-001 | Der CPS-2-Treiber bindet für die Haupt-CPU eine Programm-Adressmap und eine separate Opcode-Adressmap ein. | `src/mame/capcom/cps2.cpp`, `cps2`, Zeilen 1737–1744; Blob `c17ef59b2cd12dcc86d3daa1070981ce6970182d` | Für diesen MAME-Commit geprüft; reale Hardware-/Keydetails separat zu belegen |
| CLM-MAME-CPS3-001 | Der CPS-3-Treiber definiert getrennte SIMM-Konfigurationsvarianten und bindet Programm- und Opcode-Maps an die Haupt-CPU. | `src/mame/capcom/cps3.cpp`, Zeilen 2431–2477; Blob `158bdb3687478be485716da5c96df72a1cb76f07` | Für diesen MAME-Commit geprüft; tatsächliche SIMM-Bestückung revisionsbezogen |
| CLM-MAME-CPS3-002 | Das MAME-Set `redearth` definiert eine CD-ROM-Diskregion zusätzlich zu einer BIOS-ROM-Region. | `src/mame/capcom/cps3.cpp`, Zeilen 2581–2586; Blob `158bdb3687478be485716da5c96df72a1cb76f07` | Gilt für dieses Set im gepinnten Treiber; keine Aussage über alle CPS-3-Spiele |
| CLM-MAME-NAOMI-001 | Der NAOMI-Haupttreiber besitzt eine eigene Adressmap und separate Maschinenkonfigurationen für NAOMI-, GD-ROM- und mehrere ROM-Boardvarianten. | `src/mame/sega/naomi.cpp`, Zeilen 1291, 3026–3109; Blob `3a047a11d84ab5258458ee1ee42a62d7f64f3c4f` | Für diesen MAME-Commit geprüft; Boardidentität und Hardwarerevision müssen zusätzlich festgelegt werden |
| CLM-MAME-NAOMI-002 | Das GD-ROM-Board besitzt separate SH-4-, I/O- und PCI-Adressmaps; der Treiber führt außerdem DIMM-/BIOS-/EEPROM-Regionen. | `src/mame/sega/naomigd.cpp`, Zeilen 523–549 und 1124–1174; Blob `5ba9d45a81232936622da2ff5a99fd91b1c42d74` | Für diesen MAME-Commit geprüft; nicht als vollständiger physischer Schaltplan interpretieren |
| CLM-MAME-SATURN-001 | Die Saturn-SCU implementiert eigene DMA-Maps und eine separate Registermap. | `src/mame/sega/saturn_scu.cpp`, Zeilen 70–206; Blob `78d3c3faa941400a97e26498b5cefae99ef234b2` | Für diesen MAME-Commit geprüft; Timing-/Bussemantik benötigt Hardwaregegenprüfung |
| CLM-MAME-SATURN-002 | Der Saturn-Treiber dokumentiert offene Emulationspunkte, unter anderem zu VDP-/Timing-/Interruptverhalten. | `src/mame/sega/saturn.cpp`, Kopfbereich Zeilen 8–100; Blob `c558528d62ab91b7647fc056e0cd45e4998b0455` | TODO-Kommentare sind Hinweise auf Grenzen, keine vollständige Liste aller Fehler |
| CLM-MAME-NEOGEO-001 | Der Neo-Geo-Treiber unterscheidet MVS-/Arcade- und AES-Adressmaps sowie separate Audio-Adressmaps. | `src/mame/snk/neogeo.cpp`, Zeilen 1709–1795; Blob `72a8f9ee45159baae46d553fb24993f3489e0ab8` | Für diesen MAME-Commit geprüft; konkrete PCB-/BIOSrevisionen separat |
| CLM-MAME-NEOGEO-002 | Der Neo-Geo-Treiber definiert mehrere MVS-Maschinen-/Boardkonfigurationen. | `src/mame/snk/neogeo.cpp`, Zeilen 1986–2110; Blob `72a8f9ee45159baae46d553fb24993f3489e0ab8` | Für diesen MAME-Commit geprüft; nicht alle realen Boardrevisionen daraus ableiten |
| CLM-MAME-NEOPCB-001 | Der Neo-Geo-PCB-Treiber definiert getrennte ROM-Regionen unter anderem für Main-CPU, BIOS, Audio und Grafik. | `src/mame/snk/neopcb.cpp`, Zeilen 129–158; Blob `8e5bc7a9dc1dd374083bdef0e53705cde479aa9e` | Gilt für die referenzierten PCB-Sets; keine universelle Neo-Geo-Regiondefinition |

### 13.3 Claim-Regeln und Folgearbeit

- Diese Claims sind bewusst eng auf MAME-Verhalten begrenzt und erhalten keine weitergehende Hardwaregeltung ohne Gegenquelle.
- Für jeden Claim sind in der nächsten Recherchephase unabhängige Hardwarequellen, betroffene Referenzrevisionen und synthetische Tests zu ergänzen.
- Claims zu CPS-2-/CPS-3-Entschlüsselung, Schlüssel-/Batteriezustand, vollständigen NAOMI-DMA-Pfaden und Neo-Geo-P-/M-/S-/C-/V-Regionen bleiben offen.
- Ein Claim wird erst dann als hardwarebestätigt markiert, wenn die konkrete Revision und eine geeignete Gegenquelle dokumentiert sind.
- Änderungen am gepinnten MAME-Commit erzeugen eine neue Evidence-Version; bestehende Claims werden nicht stillschweigend auf einen neuen Branchstand umgehängt.


## 14. TOSEC als Archiv-, Identifikations- und Referenzquelle

### 14.1 Zweck und Abgrenzung

TOSEC (The Old School Emulation Center) wird als vorgesehene externe Datenquelle für die Identifikation und Katalogisierung historischer Spielsoftware, Firmware und zugehöriger Archivmaterialien berücksichtigt. TOSEC ergänzt MAME und technische Hardwarequellen, ersetzt diese aber nicht.

Offizieller Projekt-Einstieg: https://www.tosecdev.org/the-project/project-goals/30-about-tosec/the-project

TOSEC kann insbesondere genutzt werden für:
- DAT-Kataloge und standardisierte Software-/Firmware-Bezeichnungen;
- Abgleich von Dateinamen, Größen und Prüfsummen;
- Erkennung bekannter Releases, Revisionen, Regionen und Sprachvarianten;
- Hinweise auf BIOS-/Firmware-Abbilder und deren Katalogidentität;
- Auffinden bzw. Einordnen dokumentierter Handbücher und historischer Unterlagen, soweit entsprechende Bestände verfügbar sind.

TOSEC ist keine Garantie für Vollständigkeit, Authentizität oder technische Richtigkeit jedes Eintrags. Ein Katalogtreffer beweist weder die konkrete physische Boardrevision noch die Herkunft eines Dumps oder dessen Nutzungsrechte.

### 14.2 Quellenrollen

| Quelle | Verbindliche Rolle | Darf nicht allein daraus abgeleitet werden |
|---|---|---|
| MAME-Quellcode und Dokumentation | Dokumentation des emulierten Maschinen-, Geräte-, ROM- und Laufzeitmodells eines gepinnten Quellstands | Vollständige Übereinstimmung mit jeder realen Hardwarerevision |
| TOSEC-DAT und TOSEC-Kataloge | Software-/Firmwareidentifikation, Varianten- und Archivmetadaten, Hashabgleich | Physische Boardbestückung, elektrische Eigenschaften, BIOS-Funktion oder Hardwaretiming |
| Herstellerhandbücher, Datenblätter und offizielle technische Unterlagen | Primärbelege für spezifizierte Hardware- und Firmwareeigenschaften | Nicht dokumentierte Revisionen oder tatsächliches Verhalten außerhalb des Geltungsbereichs |
| Unabhängige technische Analysen und Messungen | Gegenprüfung, Reverse Engineering und praktische Beobachtungen | Allgemeingültigkeit ohne dokumentierte Revision und reproduzierbare Methode |

### 14.3 TOSEC-Datensatz und Provenienz

Bei jeder verwendeten TOSEC-DAT-Datei oder jedem Katalogeintrag sind mindestens festzuhalten:
- Quelle/Projekt und konkrete DAT-Datei;
- DAT-Version bzw. Veröffentlichungsstand und Abrufdatum;
- Plattform-/Systembezug;
- kanonischer Eintrag und vollständiger TOSEC-Name;
- im DAT angegebene Dateigröße und Prüfsummen (z. B. CRC32, MD5 oder SHA-1, sofern vorhanden);
- lokal berechnete starke Prüfsumme, bevorzugt SHA-256;
- Abgleichstatus und Abweichungen;
- Zuordnung zu einem RHE-Plattformprofil nur mit dokumentierter Begründung;
- Rechte-/Lizenzstatus separat vom Identifikationsstatus.

DAT-Dateien sind versionierte externe Metadaten. Änderungen an DAT-Ständen dürfen bestehende Identifikationen nicht stillschweigend überschreiben; Abweichungen werden als neue Beobachtung protokolliert.

### 14.4 Rechte, Inhalte und Betrieb

- RHE darf TOSEC-DAT-Dateien und zulässige Metadatenquellen einlesen, sofern deren jeweilige Nutzungsbedingungen eingehalten werden.
- Die Integration darf nicht voraussetzen, dass RHE ROMs, BIOS, Firmware oder geschützte Dokumente herunterlädt oder verteilt.
- Ein Katalogeintrag oder Hash ist kein Nachweis einer Lizenz oder Erlaubnis zur Nutzung/Weitergabe.
- Kommerzielle oder rechtlich ungeklärte Inhalte bleiben lokal und unterliegen den T3–T5-Regeln aus Abschnitt 5.
- Automatischer Download, Upload oder Austausch von ROM-/BIOS-Inhalten ist keine Voraussetzung der TOSEC-Integration und muss, falls später erwogen, gesondert rechtlich und sicherheitstechnisch bewertet werden.
- Netzwerkzugriff für DAT-Aktualisierung ist optional; die lokale Kernfunktion muss mit bereits importierten DAT-Dateien offline arbeiten können.

### 14.5 Geplantes RHE-Modul

Ein späteres Modul „Archiv- und Referenzdaten-Integration“ soll mindestens folgende Fähigkeiten spezifizieren:
1. TOSEC-DAT-Dateien lokal importieren, versionieren und validieren;
2. Archiveinträge anhand von Dateiname, Größe und verfügbaren Prüfsummen abgleichen;
3. erkannte Varianten, Regionen, Revisionen und Dubletten darstellen;
4. lokale Dateien unverändert prüfen und Ergebnisse als Metadaten speichern;
5. TOSEC-Identitäten mit MAME-Set-/ROM-Metadaten und RHE-Plattformprofilen verknüpfen, ohne die Quellsemantik zu vermischen;
6. Unsicherheiten und Konflikte anzeigen, statt automatische falsche Zuordnungen vorzunehmen;
7. Quellenstand, DAT-Version und Hash jedes Prüfergebnisses nachvollziehbar protokollieren.

### 14.6 Abnahmekriterien für die spätere Integration

- Mindestens zwei versionierte DAT-Stände können getrennt importiert und verglichen werden.
- Ein bekannter synthetischer oder rechtlich zulässiger Testdatensatz wird reproduzierbar erkannt.
- Falsche Größe, falscher Hash, fehlende Datei und mehrdeutige Treffer werden korrekt unterschieden.
- Ein TOSEC-Treffer wird nicht als Hardware- oder Lizenznachweis ausgegeben.
- Ein TOSEC-DAT-Import verändert keine ROM-/Firmwaredatei.
- Der Abgleich funktioniert offline mit lokal vorhandenen DAT-Dateien.
- Jede Zuordnung ist auf DAT-Datei, Version, Eintrag und Prüfergebnis zurückführbar.

### 14.7 Aktualitäts- und Verifikationshinweis

TOSEC-Kataloge und DAT-Dateien können sich ändern. Bei jeder konkreten Nutzung ist der tatsächlich bezogene Stand zu dokumentieren; ein einmal recherchierter Projekt- oder Releasehinweis ist keine dauerhafte Aktualitätsgarantie. Vor Implementierungsfreigabe sind die aktuelle Verfügbarkeit, Dateiformate, Nutzungsbedingungen und Pflegeaktivität der benötigten DAT-Sammlungen erneut zu prüfen.
