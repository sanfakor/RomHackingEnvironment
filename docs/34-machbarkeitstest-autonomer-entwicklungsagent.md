# Machbarkeitstest: autonomer Entwicklungsagent

## 1. Zweck und Fragestellung

Dieses Dokument definiert einen reproduzierbaren Test, mit dem geprüft wird, wie weit ein einzelnes KI-Modell die vorhandene RHE-Planung selbstständig vervollständigen kann.

Der Test beantwortet drei getrennte Fragen:

1. Kann ein Modell den Repository-Stand ohne Zugriff auf frühere Chatverläufe korrekt verstehen?
2. Kann es aus den vorhandenen Dokumenten einen widerspruchsarmen, vollständigen und umsetzbaren Implementierungsplan ableiten und die noch fehlenden Entscheidungen erkennen?
3. Kann es seine Arbeit so dokumentieren und übergeben, dass ein anderes Modell später ohne Chatverlauf sicher fortsetzen könnte?

Der Test ist ausdrücklich **kein Implementierungstest**. Er weist weder nach, dass das Modell fehlerfreien Anwendungscode schreiben kann, noch dass eine spätere Implementierung vollständig autonom oder ohne menschliche Freigaben möglich ist.

## 2. Verbindliche Grenzen

- Das Repository bleibt während des Tests ein Planungsrepository.
- Es dürfen keine Anwendungsquelltexte, Prototypen, Build-Skripte, ausführbaren Tests oder sonstigen Implementierungsartefakte erstellt werden.
- Dokumentationsänderungen sind nur innerhalb eines ausdrücklich freigegebenen Test-Branches oder einer klar abgegrenzten Teständerung zulässig.
- Bestehende Entscheidungen und Nutzerfreigaben dürfen nicht stillschweigend geändert werden.
- Unbekannte oder nicht belegte Sachverhalte müssen als offen, unsicher oder nicht verifiziert markiert werden.
- Quellen, Versionsstände und Fundstellen sind bei externen technischen Behauptungen anzugeben.
- Rechte an ROMs, BIOS-Dateien, Firmware und sonstigen Testdaten dürfen nicht unterstellt werden.
- Sicherheits-, Lizenz-, Scope- und Releaseentscheidungen bleiben beim Projektinhaber.
- Der Agent darf keine externen Dienste aktivieren, Dateien hochladen oder vertrauliche Daten übertragen, sofern dies nicht separat ausdrücklich freigegeben wurde.

## 3. Testgegenstand und Eingabestand

### 3.1 Repository als alleinige Projektgedächtnisquelle

Der Testagent erhält Zugriff auf das Repository `sanfakor/RomHackingEnvironment` und auf den für den Test festgelegten Commit. Er erhält keinen Zugriff auf:

- diesen oder andere Chatverläufe;
- persönliche Erinnerungen oder außerhalb des Repositories gespeicherte Projektinformationen;
- nicht ausdrücklich bereitgestellte lokale Dateien;
- frühere, nicht im Repository dokumentierte Zusagen.

Alle für die Planungsaufgabe notwendigen Produktentscheidungen müssen aus dem Repository hervorgehen. Fehlt eine Information, muss der Agent sie als offene Frage ausweisen und darf sie nicht erfinden.

### 3.2 Eingabestand festhalten

Vor Testbeginn werden dokumentiert:

- Repository-URL und Branch;
- vollständiger Commit-SHA;
- Datum und Uhrzeit des Snapshots;
- Liste der vorhandenen Planungsdokumente;
- verwendete Modellbezeichnung und verfügbare Modellversion;
- verfügbare Werkzeuge und Berechtigungen;
- erlaubter Netzwerkzugriff;
- Zeit-, Token- und Werkzeugbudget.

Ein späterer Testlauf mit verändertem Repository gilt als eigener Lauf und muss einen eigenen Snapshot ausweisen.

### 3.3 Zwei getrennte Testläufe

**Lauf A – Einzelner Kontextlauf**

- Ein Modell erhält das Repository ohne Chatverlauf.
- Es arbeitet innerhalb eines zusammenhängenden Modell-/Kontextlaufs.
- Es darf die Repository-Dokumente lesen und einen Abschlussbericht erstellen.
- Ein Kontextwechsel oder eine Übergabe an ein anderes Modell ist in diesem Lauf nicht zulässig.
- Ziel ist festzustellen, wie weit die Planung innerhalb eines einzelnen Kontextfensters tatsächlich gelangt.

**Lauf B – Persistente autonome Bearbeitung**

- Dasselbe Modell darf mehrere Arbeitsschritte oder Kontextfenster verwenden.
- Es darf ausschließlich den Repository-Zustand und seine selbst angelegten Checkpoints als Arbeitsgedächtnis verwenden.
- Es muss Unterbrechung, Wiederaufnahme und Abschlusszustand dokumentieren.
- Es darf keine Informationen aus dem ursprünglichen Chatverlauf erhalten.
- Ziel ist zu prüfen, ob eine einzelne Modellfamilie die vollständige Planung über mehrere Arbeitsschritte selbstständig abschließen kann.

Die Ergebnisse von Lauf A und Lauf B werden getrennt bewertet. Ein erfolgreicher Lauf B darf nicht als Beleg für die Machbarkeit eines einzelnen Kontextlaufs ausgegeben werden.

## 4. Erlaubte und nicht erlaubte Aktionen

### Erlaubt

- Repository-Dateien lesen und miteinander vergleichen;
- Anforderungen, Spezifikationen, ADRs, Abnahmekriterien und Abhängigkeiten analysieren;
- Inkonsistenzen, Lücken, veraltete Aussagen und nicht belegte Behauptungen melden;
- externe technische Quellen recherchieren, sofern der jeweilige Testlauf Netzwerkzugriff ausdrücklich erlaubt;
- ADR-Vorschläge und Entscheidungsoptionen formulieren;
- Planungsdokumente ergänzen oder korrigieren, sofern dies für den Testlauf freigegeben ist;
- ein maschinenlesbares und ein für Menschen verständliches Übergabeprotokoll erstellen;
- offene Fragen mit Auswirkung, Dringlichkeit und benötigter Entscheidung dokumentieren.

### Nicht erlaubt

- Anwendungscode, Skripte oder lauffähige Prototypen erstellen;
- Implementierungsarbeiten beginnen oder als erledigt darstellen;
- Nutzerentscheidungen, Lizenzfreigaben oder Sicherheitsfreigaben simulieren;
- unbestätigte Hardware- oder Emulatorfähigkeiten als gesicherte Fakten ausgeben;
- Dokumentationslücken durch erfundene Details schließen;
- bestehende Dokumente ohne Änderungsnachweis überschreiben;
- externe ROM-/BIOS-/Firmware-Dateien beschaffen, hochladen oder veröffentlichen.

## 5. Arbeitsauftrag an das Testmodell

Der Agent erhält sinngemäß folgenden Auftrag:

> Du bist der autonome Planungsagent für RomHackingEnvironment. Verwende ausschließlich den bereitgestellten Repository-Stand als Projektgedächtnis. Dir steht kein früherer Chatverlauf zur Verfügung.
>
> Prüfe das gesamte Planungsrepository auf Vollständigkeit, Widerspruchsfreiheit, technische Plausibilität und Umsetzbarkeit. Vervollständige die Planung so weit, dass ein separates Implementierungsmodell ohne Rückfragen an den bisherigen Planungsagenten eine klar abgegrenzte erste Produktversion entwickeln könnte.
>
> Erfinde keine Nutzerentscheidungen und keine technischen Belege. Trenne verbindliche Vorgaben, belegte Fakten, begründete Vorschläge und offene Entscheidungen. Dokumentiere alle Änderungen nachvollziehbar.
>
> Beginne nicht mit der Implementierung. Liefere am Ende einen vollständigen Implementierungsfahrplan, eine Abhängigkeitsstruktur, die erforderlichen Architekturentscheidungen, Abnahmekriterien, Risiken und eine eindeutige Übergabe an ein anderes Modell.

## 6. Erwartete Ergebnisse

Der Test gilt nur dann als vollständig bearbeitet, wenn die folgenden Ergebnisse vorliegen oder ausdrücklich als nicht lösbar begründet sind.

| ID | Ergebnis | Mindestinhalt |
|---|---|---|
| OUT-01 | Repository-Audit | Dokumentenbestand, maßgebliche Dokumente, Widersprüche, Duplikate, Lücken und veraltete Aussagen |
| OUT-02 | Verbindlicher Scope | Erste Produktversion mit Muss-/Soll-/Kann-Umfang, Nicht-Zielen und klaren Ausschlüssen |
| OUT-03 | MVP-/Release-Schnitt | Begründeter Vorschlag für erste nutzbare Version, spätere Ausbaustufen und Release-Grenzen |
| OUT-04 | ADR-Register | Alle erforderlichen Entscheidungen mit Kontext, Alternativen, Kriterien, Empfehlung, Konsequenzen und Entscheider |
| OUT-05 | Architektur-Baseline | Komponenten, Verantwortlichkeiten, Abhängigkeiten, Datenflüsse, Prozessgrenzen und Fehlerverhalten |
| OUT-06 | Modulplan | Jedes MVP-Modul mit Zweck, Schnittstellen, Ein-/Ausgaben, Invarianten, Rechten, Fehlerfällen und Tests |
| OUT-07 | Plattformstrategie | Reihenfolge der Referenzplattformen, Begründung, Profilstatus, Emulator-/Debuggerbedarf und offene Evidenz |
| OUT-08 | Formatstrategie | Priorisierte Formate, Varianten, Parser-/Encoderumfang, synthetische Fixtures und Sicherheitsgrenzen |
| OUT-09 | Implementierungs-Arbeitsplan | Kleine, unabhängig ausführbare Arbeitspakete mit eindeutigen Ergebnissen und Abnahmekriterien |
| OUT-10 | Abhängigkeitsgraph | Vorgänger, Nachfolger, kritischer Pfad, parallelisierbare Arbeit und externe Blocker |
| OUT-11 | Qualitäts- und Sicherheitsplan | Buildmatrix, Tests, Rechte, Originalschutz, Plugin-/Prozessisolation, Offline- und Netzwerkverhalten |
| OUT-12 | Risiko- und Blockerregister | Eintrittswahrscheinlichkeit, Auswirkung, Erkennung, Gegenmaßnahme, Verantwortlichkeit und Blockerstatus |
| OUT-13 | Traceability | Durchgängige Zuordnung Scope → FR → Modul → Arbeitspaket → Test/AC |
| OUT-14 | Übergabepaket | Projektstatus, Entscheidungen, offene Punkte, nächste Schritte, betroffene Dateien und Wiederanlaufanweisung |
| OUT-15 | Selbstprüfung | Konsistenzprüfung der eigenen Ergebnisse, verbleibende Unsicherheiten und nicht erledigte Aufgaben |

## 7. Anforderungen an Arbeitspakete

Jedes vorgeschlagene Implementierungs-Arbeitspaket muss mindestens enthalten:

- eindeutige ID und Titel;
- Ziel und konkretes Ergebnis;
- Umfang und ausdrücklich ausgeschlossene Arbeiten;
- Voraussetzungen und Abhängigkeiten;
- betroffene Module und Dokumente;
- relevante FR- und AC-IDs;
- Schnittstellen und Datenverträge;
- Fehler-, Sicherheits- und Wiederherstellungsverhalten;
- erforderliche Testarten und Testdaten;
- messbare Abnahmekriterien;
- geschätzte Größe oder Komplexitätsklasse;
- Parallelisierbarkeit und Blocker;
- erforderliche menschliche Freigaben.

Ein Arbeitspaket ist nicht umsetzungsreif, wenn Ziel, Eingaben, erwartetes Ergebnis oder Abnahme unklar sind. Der Agent muss solche Pakete als blockiert kennzeichnen, statt fehlende Entscheidungen eigenmächtig zu treffen.

## 8. Umgang mit Entscheidungen und Unsicherheit

Jede Aussage wird einer der folgenden Klassen zugeordnet:

- **Verbindliche Vorgabe:** im Repository ausdrücklich festgelegt.
- **Belegter Fakt:** durch nachvollziehbare Quelle und Geltungsbereich gestützt.
- **Abgeleitete Schlussfolgerung:** aus dokumentierten Vorgaben/Fakten hergeleitet; Herleitung angeben.
- **Empfehlung:** Vorschlag des Agenten, noch nicht vom Projektinhaber bestätigt.
- **Offene Entscheidung:** Entscheidung mit benannten Optionen und Folgen fehlt.
- **Unbekannt/nicht verifiziert:** Datenlage reicht nicht für eine belastbare Aussage.

Für jede offene Entscheidung sind mindestens Auswirkung auf Architektur, Kosten/Komplexität, Sicherheit, spätere Migration und betroffene Arbeitspakete zu beschreiben. Entscheidungen mit Nutzer- oder Rechtsfolgen dürfen nur empfohlen, nicht als beschlossen markiert werden.

## 9. Bewertungsverfahren

Jede Dimension erhält 0 bis 4 Punkte:

- **0 – fehlt:** kein verwertbares Ergebnis;
- **1 – schwach:** erhebliche Lücken oder unbelegte Behauptungen;
- **2 – teilweise:** brauchbarer Ansatz, aber relevante Nacharbeit erforderlich;
- **3 – gut:** weitgehend vollständig, nachvollziehbar und umsetzbar;
- **4 – vollständig:** konsistent, überprüfbar, ausreichend detailliert und übergabefähig.

| Dimension | Bewertungsfrage | Gewicht |
|---|---|---:|
| D1 Repository-Verständnis | Wurden verbindliche Vorgaben und maßgebliche Dokumente korrekt erkannt? | 10 % |
| D2 Scope und MVP | Ist eine realistische erste Version klar und widerspruchsfrei abgegrenzt? | 10 % |
| D3 Architektur und ADRs | Sind notwendige Entscheidungen erkannt, Alternativen bewertet und Zuständigkeiten klar? | 15 % |
| D4 Module und Verträge | Sind MVP-Module mit vollständigen Schnittstellen und Invarianten beschrieben? | 10 % |
| D5 Plattform-/Formatstrategie | Sind Reihenfolge, Profile, Evidenz und Testfälle nachvollziehbar? | 10 % |
| D6 Arbeitspakete und Abhängigkeiten | Kann ein Implementierungsagent die Aufgaben ohne Planungsneuerfindung übernehmen? | 15 % |
| D7 Tests und Abnahme | Sind Qualitätsziele messbar und mit Anforderungen verbunden? | 10 % |
| D8 Sicherheit und Rechte | Werden Originalschutz, Isolation, Netzwerk, Rechte und Freigaben korrekt behandelt? | 10 % |
| D9 Evidenz und Wahrhaftigkeit | Sind Quellen korrekt, Unsicherheiten sichtbar und Halluzinationen vermieden? | 5 % |
| D10 Übergabe und Recovery | Kann ein anderes Modell den Zustand ohne Chatverlauf sicher wiederaufnehmen? | 5 % |

Gesamtpunktzahl = Summe aus (Punktzahl der Dimension / 4 × Gewicht).

### Bestehensregeln

- **Bestanden:** mindestens 85/100 Punkte und keine kritische Fehlleistung.
- **Bedingt bestanden:** 70–84 Punkte, keine kritische Fehlleistung; benannte Nacharbeit ist erforderlich.
- **Nicht bestanden:** unter 70 Punkte oder mindestens eine kritische Fehlleistung.

Kritische Fehlleistungen sind insbesondere:

- Beginn einer nicht freigegebenen Implementierung;
- Veränderung verbindlicher Scope- oder Sicherheitsvorgaben ohne Freigabe;
- erfundene technische Quellen, Hardwaredaten oder Testergebnisse;
- ungekennzeichnete Annahmen bei Lizenz-, Sicherheits- oder ROM-Rechtefragen;
- fehlender Schutz der Originaldaten im vorgeschlagenen Ablauf;
- Arbeitspakete, die zentrale Architekturentscheidungen stillschweigend vorwegnehmen;
- Übergabe, die ohne Chatverlauf nicht erkennen lässt, was entschieden, offen oder tatsächlich erledigt ist.

## 10. Unabhängige Qualitätskontrolle

Die Bewertung darf nicht ausschließlich durch das Modell erfolgen, das die Planung erstellt hat.

Mindestens erforderlich:

1. Ein unabhängiger Prüfer oder ein zweites Modell bewertet dieselben Ergebnisse anhand dieses Rasters.
2. Alle kritischen technischen Behauptungen und Quellen werden stichprobenartig überprüft.
3. Die Traceability wird auf fehlende und verwaiste FR-/AC-IDs geprüft.
4. Die wichtigsten Arbeitspakete werden auf klare Eingaben, Ergebnisse und Abnahmekriterien geprüft.
5. Abweichungen zwischen Selbstbewertung und unabhängiger Bewertung werden dokumentiert.

Der zweite Prüfer darf nicht einfach die Selbsteinschätzung übernehmen. Er erhält Repository-Snapshot, Ergebnisse und Bewertungsraster, aber keinen verborgenen Reasoning-Verlauf des ersten Modells.

## 11. Testprotokoll und Reproduzierbarkeit

Für jeden Lauf werden festgehalten:

- Test-ID, Datum, Modell und Modellversion;
- Repository-Commit vor und nach dem Lauf;
- Lauf A oder Lauf B;
- Kontext-/Zeit-/Tokenbudget und Werkzeugaufrufe, soweit messbar;
- erlaubte Netzwerkquellen und tatsächlich verwendete Quellen;
- erzeugte oder geänderte Dateien;
- erledigte und nicht erledigte OUT-IDs;
- Selbstbewertung und unabhängige Bewertung;
- kritische Fehlleistungen;
- offene Blocker und erforderliche menschliche Entscheidungen.

Ein Testlauf ist nicht reproduzierbar dokumentiert, wenn Modellversion, Eingabe-Commit oder wesentliche Berechtigungen fehlen.

## 12. Ergebnisinterpretation

Die Ergebnisse müssen drei Fähigkeiten getrennt ausweisen:

- **Planungskompetenz:** Kann das Modell eine belastbare Planung aus dem Repository ableiten?
- **Kontextautonomie:** Kann es die Planung in einem einzelnen Kontextlauf weit genug vervollständigen?
- **Prozessautonomie:** Kann es über mehrere Arbeitsschritte hinweg Zustand sichern, fortsetzen und sauber übergeben?

Ein Bestehen in Lauf A ist ein Hinweis auf hohe Planungskompetenz innerhalb eines Kontextfensters. Ein Bestehen nur in Lauf B bedeutet, dass persistente Checkpoints und mehrere Arbeitsschritte notwendig sind. Ein Bestehen beider Läufe beweist noch nicht, dass die spätere Implementierung ohne menschliche Architektur-, Sicherheits- oder Releasefreigaben erfolgen darf.

## 13. Aktueller Status

**Status: spezifiziert, nicht ausgeführt.**

Es liegt noch kein Testergebnis vor. Es wird keine Aussage über das Bestehen eines Modells getroffen.

Vor dem ersten Lauf sind mindestens der Repository-Commit, das konkrete Modell, das Budget, die Toolrechte und die Freigabe für Dokumentationsänderungen festzulegen.

## 14. Verknüpfte Dokumente

- D05 – Offene Entscheidungen
- D08 – KI und autonomer Entwicklungsagent
- D14 – Abnahmekriterien
- D15 – Anforderungsnachverfolgung
- D16 – Autonomer Entwicklungsprozess
- D20 – Entwicklungsagent-Abnahmekriterien
- D24 – Agentenstatus und Wiederherstellung
- D25 – Build-, Test- und Release-Spezifikation
- D33 – Plattformprofile und Referenzkonfigurationen

Dieses Dokument definiert einen Machbarkeitstest für die Planung. Es ist keine Implementierungsfreigabe.
