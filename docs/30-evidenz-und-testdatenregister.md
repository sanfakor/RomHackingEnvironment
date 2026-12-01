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
