# Abnahmekriterien

## 1. Zweck

Dieses Dokument definiert überprüfbare Kriterien, anhand derer die spätere RHE-Implementierung bewertet werden kann. Die Kriterien sind Soll-Anforderungen; sie besagen nicht, dass Funktionen bereits existieren oder getestet wurden.

Jeder Testfall muss Eingabedaten, Vorbedingungen, Schritte, erwartetes Ergebnis, tatsächliches Ergebnis, Software-/Adapterversion und Status dokumentieren. Referenzdaten müssen eindeutig identifiziert und rechtlich nutzbar sein.

## 2. Projekt- und Dateiintegrität

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-001 | Projekt anlegen und öffnen | Projekt kann auf Windows, Linux und macOS erstellt, geschlossen und wieder geöffnet werden; Metadaten bleiben erhalten. |
| AC-002 | Originalschutz | Importierte Originaldatei bleibt byteidentisch, auch nach Änderungen und Exporten in Arbeitskopien. |
| AC-003 | Prüfsummen | Import- und Exportprüfsummen werden reproduzierbar berechnet und angezeigt. |
| AC-004 | Trennung der Artefakte | Original, Arbeitskopie, Änderungssatz und Export sind eindeutig unterscheidbar und verknüpft. |
| AC-005 | Wiederaufnahme | Nach Programmneustart sind Projektstatus, Notizen, Artefakte und letzte Arbeitsstände nachvollziehbar verfügbar. |
| AC-006 | Beschädigte Eingabe | Fehlerhafte oder abgeschnittene Dateien führen zu verständlichen Fehlern, nicht zu stiller Datenkorruption. |

## 3. Editor-Grundfunktionen

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-010 | Hex-Anzeige | Bekannte Testdatei wird bytegenau mit korrekten Offsets dargestellt. |
| AC-011 | Suche | Byte- und Textsuche liefert für Referenzdaten exakt erwartete Trefferpositionen. |
| AC-012 | Diff | Änderungen zwischen zwei Testständen werden vollständig und korrekt erkannt. |
| AC-013 | Undo/Redo | Jede unterstützte Änderung lässt sich reproduzierbar zurücknehmen und wiederherstellen. |
| AC-014 | Konflikte | Überlappende Änderungen werden erkannt; kein stilles Überschreiben. |
| AC-015 | Adressabbildung | Testfälle für lineare und bankabhängige Abbildungen liefern korrekte Ergebnisse; mehrdeutige Abbildungen werden gekennzeichnet. |
| AC-016 | Schreibgrenzen | Änderungen außerhalb des deklarierten Bereichs werden verhindert. |
| AC-017 | Export | Export erzeugt ein getrenntes Artefakt und dokumentiert Quelle, Parameter und Prüfsummen. |

## 4. Grafik, Text, Map und Audio

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-020 | Grafikdekodierung | Referenzdaten werden mit dokumentiertem Layout, Tilegröße und Palette erwartungsgemäß dargestellt. |
| AC-021 | Grafik-Round-trip | Verlustfrei unterstützte, unveränderte Grafikdaten ergeben nach Import/Export identische Bytes. |
| AC-022 | Grafikgrenzen | Ungültige Tile-, Palette- und Attributreferenzen werden vor Export erkannt. |
| AC-023 | Textdekodierung | Zeichensatz, Steuerzeichen und Terminatoren entsprechen den Referenzdaten. |
| AC-024 | Pointervalidierung | Ungültige oder außerhalb des Bereichs liegende Pointer werden erkannt und nicht exportiert. |
| AC-025 | Textkapazität | Überschreitungen von Block-/Puffergrenzen werden vor Export gemeldet. |
| AC-026 | Map-Konsistenz | Ungültige Tile-, Objekt-, Layer- und Kollisionsreferenzen werden erkannt. |
| AC-027 | Audioformat | Unterstützte Samples/Sequenzen werden anhand definierter Testdaten korrekt dekodiert. |
| AC-028 | Audio-Grenzen | Loop-, Sample-, Bank- und Sequenzgrenzen werden validiert. |

## 5. Code, Kompression, Container und Patches

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-030 | Disassembly | Testvektoren einer deklarierten CPU-/ISA-Variante werden korrekt dekodiert. |
| AC-031 | Adresskontext | Datei-Offset und CPU-/Laufzeitadresse werden nicht verwechselt. |
| AC-032 | Kompression | Jeder unterstützte Algorithmus besteht festgelegte Testvektoren und Dekompressions-/Round-trip-Prüfungen. |
| AC-033 | Unbekannte Kompression | Unbekannte oder mehrdeutige Daten werden nicht automatisch verändert. |
| AC-034 | Containerintegrität | Dateisystem-/Image-Struktur besteht Konsistenzprüfungen vor Export. |
| AC-035 | Patch-Basisprüfung | Falsche Basisversion oder Prüfsumme führt standardmäßig zum Abbruch ohne Veränderung. |
| AC-036 | Patch-Ergebnis | Patch-Anwendung auf korrekter Basis erzeugt den erwarteten Zielhash. |
| AC-037 | Teilpatch | Konflikt/Teilanwendung wird sichtbar und erfordert ausdrückliche Entscheidung. |

## 6. MAME und Arcade-ROM-Sets

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-040 | Set-Metadaten | MAME-Metadaten und ROM-Set-Struktur werden entsprechend der verwendeten MAME-Version eingelesen. |
| AC-041 | Parent/Clone | Parent-/Clone-Beziehungen werden korrekt angezeigt und geerbte ROMs berücksichtigt. |
| AC-042 | BIOS/Devices | Fehlende BIOS- und Geräteabhängigkeiten werden korrekt ausgewiesen. |
| AC-043 | Set-Modi | Split-, Merged- und Non-Merged-Strukturen werden unterschieden und nicht verwechselt. |
| AC-044 | CHD | CHD-Dateien werden dem korrekten Set/Datenträger zugeordnet; Prüfinformationen werden angezeigt, soweit verfügbar. |
| AC-045 | ROM-Integrität | Fehlende, zusätzliche, falsch benannte oder fehlerhafte ROM-Dateien werden anhand der passenden Metadaten erkannt. |
| AC-046 | Nichtdestruktivität | Set-Analyse und Validierung verändern keine Quelldateien oder Set-Strukturen. |
| AC-047 | Debugger-Fähigkeiten | Der Adapter weist tatsächlich verfügbare Debuggerfunktionen einzeln aus; nicht unterstützte Funktionen werden nicht simuliert. |
| AC-048 | Laufzeitbezug | Breakpoints, Speicher und Register werden – sofern vom konkreten MAME-Build unterstützt – mit System/Instanz und Zeitpunkt protokolliert. |

## 7. Plattform- und Emulatorintegration

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-050 | Plattformprofil | Profil enthält bekannte CPU-, Adress-, Medien- und Hardwareinformationen; unbekannte Werte bleiben als unbekannt markiert. |
| AC-051 | Fähigkeitsstatus | Jede Plattformfunktion hat einen dokumentierten Status und Testnachweis. |
| AC-052 | Adaptergrenzen | Adapter deklariert Plattform-/Revisionsumfang, Operationen, Abhängigkeiten und Grenzen. |
| AC-053 | Emulatorsteuerung | Start/Stop/Reset/Pause funktionieren für unterstützte Adapter oder werden als nicht unterstützt ausgewiesen. |
| AC-054 | Debugger | Register, Speicher, Break-/Watchpoints und Trace werden einzeln gegen Adapterfähigkeiten getestet. |
| AC-055 | Reproduzierbarkeit | Testumgebung, Emulatorversion, Profil, ROM-Identität und Startzustand sind dokumentiert. |

## 8. Sicherheit und Erweiterbarkeit

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-060 | Importverhalten | Importierte Dateien und Skripte werden nicht automatisch ausgeführt. |
| AC-061 | Unbekannte Formate | Unbekannte Formate sind standardmäßig read-only und werden nicht automatisch verändert. |
| AC-062 | Plugin-Rechte | Plugin erhält nur ausdrücklich erteilte Fähigkeiten; verweigerte Rechte blockieren die Operation. |
| AC-063 | Plugin-Isolation | Fehler/Absturz eines Plugins dürfen Quelldaten nicht beschädigen oder Kernzustand unkontrolliert verändern. |
| AC-064 | Protokollierung | Agenten-/Plugin-Aktionen und schreibende Operationen sind mit Zeitpunkt, Ziel und Ergebnis nachvollziehbar. |
| AC-065 | KI-Abschaltung | Bei deaktivierter KI bleiben alle Kernfunktionen bedienbar; keine versteckte Netzwerkverbindung wird aufgebaut. |
| AC-066 | Externe KI | Externe KI-/Cloudverbindung erfordert ausdrückliche Aktivierung und zeigt Datenübermittlung transparent an. |

## 9. Plattformübergreifende Qualität

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-070 | Betriebssysteme | Unterstützte Kernworkflows werden auf Windows, Linux und macOS getestet. |
| AC-071 | UI-Stabilität | Lange Datei-/Analyseoperationen blockieren die Oberfläche nicht unkontrolliert. |
| AC-072 | Fehlerbehandlung | Fehler enthalten betroffene Datei/Region, Ursache und sichere Handlungsmöglichkeit. |
| AC-073 | Abbruch | Abbruch langer Vorgänge hinterlässt keine teilweise überschriebenen Originale. |
| AC-074 | Dokumentation | Unterstützungsstatus, Einschränkungen und Testnachweise sind für Nutzer auffindbar. |

## 10. Abnahmeregeln

- Eine Funktion gilt nur für die konkret getestete Plattform-/Format-/Revisionskombination als unterstützt.
- Ein bestandener Test auf einer Plattform ist kein Beleg für andere Plattformen.
- Ein Test muss reproduzierbar sein und darf keine proprietären, nicht bereitstellbaren Daten voraussetzen, sofern kein entsprechender rechtlicher/organisatorischer Testzugang dokumentiert ist.
- Sicherheits- und Originalschutzkriterien sind Pflichtkriterien; sie können nicht durch Komfort oder Funktionsumfang kompensiert werden.
- Offene oder nicht getestete Kriterien werden als solche ausgewiesen und nicht als bestanden dargestellt.
- Die Abnahme des Gesamtprodukts erfordert eine vom Projektinhaber bestätigte Auswahl der Release-Kriterien und Plattformabdeckung.


## 11. Erweiterte Architektur-, Hardware- und Agentenabnahme

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-080 | Grafikprofil | Grafikkomponenten, Register, Speicher, Tile-/Pixel-Layout, Palette und Timing sind profil- und revisionsbezogen dokumentiert oder als unbekannt markiert. |
| AC-081 | Audio-Profil | Audiochips, Register, Kanäle, Sample-/Sequenzformate, Speicher und Synchronisation sind nachvollziehbar beschrieben. |
| AC-082 | Bus-/Mappingmodell | Lineare, gespiegelte, bankgeschaltete und zustandsabhängige Adressabbildungen werden korrekt und mehrdeutigkeitsbewusst dargestellt. |
| AC-083 | Laufzeittrennung | Emulator-Laufzeitbeobachtungen werden nicht als statische ROM-Daten gespeichert oder exportiert. |
| AC-084 | Plattformkatalog | Katalogeinträge unterscheiden klar zwischen gelistet, spezifiziert, implementiert und getestet. |
| AC-085 | Domänenmodell | Module verwenden stabile Objektidentitäten, Provenienz und versionierte Schemas. |
| AC-086 | ChangeSet-Atomarität | Bei Konflikt oder Validierungsfehler wird kein Teil einer Änderung unbemerkt angewandt. |
| AC-087 | Modulvertrag | Jedes Modul deklariert Fähigkeiten, Vorbedingungen, Ein-/Ausgaben, Seiteneffekte, Rechte und Testnachweise. |
| AC-088 | Checkpoint-Wiederaufnahme | Ein anderer Agent kann einen Checkpoint prüfen, den realen Zustand abgleichen und sicher fortsetzen. |
| AC-089 | Modellwechsel | Eine Aufgabe kann ohne Chatverlauf und ohne proprietäre Reasoning-Daten von einem anderen Modelladapter übernommen werden. |
| AC-090 | Freigabeablauf | Abgelaufene oder scope-fremde Freigaben werden bei Wiederaufnahme nicht weiterverwendet. |
| AC-091 | Buildmatrix | Saubere Builds für Windows, Linux und macOS sind mit dokumentierten Toolchains reproduzierbar. |
| AC-092 | Testdatenrechte | Jede öffentliche Referenz-/Testdatei besitzt dokumentierte Herkunft und rechtliche Nutzbarkeit. |
| AC-093 | Sicherheitsprüfung | Pfadgrenzen, Originalschutz, Pluginrechte, Geheimnisschutz und Netzwerkopt-in bestehen automatisierte Tests. |
| AC-094 | Release-Nachweis | Releaseartefakte sind zu Commit, Version, Testresultaten und Abhängigkeitsinventar zurückverfolgbar. |

| AC-095 | Referenzprofil-Vollständigkeit | Jeder der zehn Referenzfälle besitzt konkrete Modell-/Boardrevision, Komponenten, Speicher-/Adressräume, Medien, Schutzmerkmale, Quellenstand und offene Punkte; nicht bekannte Werte sind ausdrücklich markiert. |
| AC-096 | Referenzprofil-Tests | Jedes Referenzprofil besitzt synthetische Positiv-, Negativ-, Grenz- und Mehrdeutigkeitstests; rechtlich nutzbare Echtdaten sind separat belegt. |
| AC-097 | Modulvertragsabdeckung | Jedes Werkzeugmodul aus D06/D12 besitzt einen Modulvertrag mit Eingaben, Ausgaben, Fähigkeiten, Invarianten, Fehlern, Berechtigungen und Validierung. |
| AC-098 | Modulübergreifende Abläufe | Die in D28 definierten Editor-/Emulator-/Patch-Workflows bestehen Integrationstests mit nachvollziehbarer Provenienz und unveränderten Originalen. |


## 12. Format-, Kompressions- und Evidenzabnahme

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-099 | Formatadapter-Vertrag | Jeder Formatadapter deklariert Formatvariante, Erkennung, Parameter, Operationen, Grenzen, Rechte, Fehler, Versionen und Testvektoren gemäß D29. |
| AC-100 | Kompressionssicherheit | Dekompression besitzt überprüfte Größen-/Zeit-/Speicherlimits; fehlerhafte oder übergroße Streams erzeugen kein gültiges Teilartefakt und verändern keine Quelle. |
| AC-101 | Format-Round-trip | Jeder als verlustfrei deklarierte Encoder besteht Byte-Round-trip-Tests; nicht kanonische Encoder weisen semantische Gleichheit und Abweichungen nach. |
| AC-102 | Evidenzrückverfolgbarkeit | Jede kritische technische Behauptung ist über Claim-ID, Geltungsbereich, Quellenfundstelle und Evidenzstatus nachvollziehbar. |
| AC-103 | Testdatenherkunft | Jeder Testdatensatz besitzt Datenklasse, SHA-256, Herkunft, Rechtehinweis, Plattform-/Formatbezug und Speicherortpolicy; unklare Rechte verhindern Veröffentlichung. |
| AC-104 | Parser-Robustheit | Positiv-, Negativ-, Grenz-, Trunkierungs-, Überlauf- und Mehrdeutigkeitstests sowie geeignete Fuzz-/Property-Tests sind für Parserrisiken dokumentiert. |
| AC-105 | Quellstand-Pinning | Kritische Quellcode-/Werkzeugreferenzen sind mit Release-/Commit-/Versionskennung gepinnt; bewegliche Branches gelten nicht als abschließender Beleg. |


## 13. MAME-Quellcode- und komplexe Hardwareabnahme

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-106 | MAME-Treiber-Provenienz | Jede aus MAME abgeleitete Plattform-/Set-/Adress-/ROM-Regionsaussage referenziert Treiberpfad, Release/Commit, Symbol/Fundstelle und Geltungsbereich; Emulationsannahmen werden nicht als ungeprüfte Hardwarefakten ausgegeben. |
| AC-107 | Multi-CPU-/Buskontext | Profile mit mehreren CPUs, Geräten oder Bussen können Register, Speicher, DMA und Debugbeobachtungen eindeutig Instanz und Adressraum zuordnen; Aliase und Mehrdeutigkeiten werden explizit dargestellt. |
| AC-108 | ROM-Regionsrekonstruktion | ROM-Regionen mit Interleave, Continue, Reload, Swap oder sonstigen Ladeoperationen lassen sich deterministisch rekonstruieren und gegen definierte synthetische Fixtures prüfen. |\n| AC-109 | MAME-Quelllandkarten-Vollständigkeit | Für jeden priorisierten MAME-Referenzfall sind alle relevanten Treiber- und abhängigen Gerätequellen mit gepinntem Commit, Pfad, Blob-SHA, Symbol/Fundstelle, Geltungsbereich und dokumentierten Emulationsgrenzen erfasst; offene Quellenlücken bleiben sichtbar. |


## 14. Plattformprofil- und Archivdatenabnahme

| ID | Kriterium | Abnahmebedingung |
|---|---|---|
| AC-110 | TOSEC-DAT-Integration | Lokale TOSEC-DAT-Stände können versioniert importiert, validiert und verglichen werden; jeder Treffer ist auf DAT-Version, Eintrag, Größe und verfügbare Prüfsummen zurückführbar. |
| AC-111 | TOSEC-Evidenzgrenze | TOSEC-Treffer werden ausschließlich als Archiv-/Software-/Firmwareidentifikation verwendet und nicht ohne unabhängige Evidenz als Hardware-, Authentizitäts- oder Lizenznachweis ausgegeben. |
| AC-112 | Referenzumfang | Die erste Referenzserie besteht exakt aus NES, SNES, Mega Drive, Game Boy, Saturn, CPS-2, CPS-3, Neo Geo MVS, NAOMI und PlayStation 1; Heim-/Retrocomputer sind als spätere Erweiterung gekennzeichnet. |
| AC-113 | Referenzidentität | Jedes Referenzprofil dokumentiert Modell, Boardrevision, Region und BIOS-/Firmwareidentität oder kennzeichnet den jeweiligen Wert mit Begründung als unbekannt/nicht anwendbar. |
| AC-114 | Referenzquellenabgleich | Kritische Hardwareclaims eines Referenzprofils werden zwischen gepinntem MAME-Stand, geeigneten Primärquellen und unabhängiger Analyse abgeglichen; TOSEC wird nur für passende Archiv-/Softwareidentitätsfragen herangezogen. |
