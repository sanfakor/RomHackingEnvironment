# Autonomer Entwicklungsprozess

## 1. Zweck und Verbindlichkeit

Dieses Dokument definiert, wie ein späterer KI-Entwicklungsagent die RHE möglichst selbstständig und unabhängig vom verwendeten Modell implementieren können soll. Es ist eine normative Produktspezifikation für den Entwicklungsprozess, kein Programmcode und keine Freigabe zur Implementierung.

Das Ziel ist, dass der Projektinhaber nicht jeden Programmierschritt begleiten muss. Der Agent soll Aufgaben aus einer freigegebenen Spezifikation übernehmen, selbstständig planen, Änderungen erstellen, Builds und Tests ausführen, Fehler beheben und einen nachweisbaren Abschluss liefern.

## 2. Autonomieziele

Der Agent soll innerhalb des freigegebenen Entwicklungsbereichs autonom:
- Anforderungen und Abhängigkeiten analysieren;
- Aufgaben in kleine, überprüfbare Arbeitspakete zerlegen;
- vorhandene Architektur und Konventionen untersuchen;
- Implementierungsentscheidungen innerhalb dokumentierter Leitplanken treffen;
- Code, Tests und technische Dokumentation ändern;
- Builds, statische Prüfungen und Tests ausführen;
- Fehlerursachen ermitteln und Korrekturen iterativ vornehmen;
- Regressionen erkennen und verhindern;
- Änderungen sichern und einen reproduzierbaren Bericht erstellen;
- nach Unterbrechung oder Modellwechsel exakt fortsetzen.

Der Agent darf nicht:
- Produktanforderungen eigenmächtig entfernen oder abschwächen;
- Sicherheits- oder Originalschutzregeln umgehen;
- nicht freigegebene externe Dienste oder kostenpflichtige Ressourcen aktivieren;
- Zugangsdaten suchen, ausgeben oder in Projektartefakte schreiben;
- geschützte Branches, Releases oder externe Veröffentlichungen ohne Freigabe verändern;
- Tests als bestanden melden, wenn sie nicht ausgeführt oder nicht erfolgreich waren.

## 3. Modellunabhängigkeit

Die Aufgabensteuerung muss von der konkreten KI getrennt sein.

### 3.1 Externe, dauerhafte Wahrheitsquelle

Der Agent erhält Informationen aus versionierten Projektartefakten:
- Anforderungen und Spezifikationen;
- Architekturentscheidungen (ADRs);
- Aufgaben- und Abhängigkeitsregister;
- Schnittstellen- und Datenverträge;
- Testdefinitionen und Testresultate;
- dokumentierte Entscheidungen und offene Fragen;
- Repository- und Branchzustand;
- Änderungs- und Ausführungsprotokolle.

Der Chatverlauf ist keine notwendige Informationsquelle und darf nicht die einzige Speicherung einer Entscheidung sein.

### 3.2 Austauschbares Modell

Ein Modelladapter muss mindestens unterstützen:
- Aufgabenbeschreibung und Kontextübergabe;
- strukturierte Werkzeugaufrufe oder gleichwertige kontrollierte Aktionen;
- Rückgabe von Status, Ergebnissen und offenen Punkten;
- Abbruch und Fortsetzung;
- Erfassung von Modellkennung und Adapterversion im Laufprotokoll.

Spezifische Funktionen eines Modells dürfen optional genutzt werden, sofern ein gleichwertiger Fallback existiert und die Aufgabensteuerung nicht davon abhängt.

### 3.3 Kontextbudget und Modellwechsel

Vor Erreichen eines Kontextlimits oder bei drohendem Abbruch muss der Agent einen Übergabepunkt erzeugen. Dieser enthält mindestens:
- Aufgabe und Ziel;
- referenzierte Anforderungen/ADRs;
- erledigte Teilschritte;
- geänderte Dateien und Änderungsübersicht;
- ausgeführte Befehle und tatsächliche Resultate;
- fehlgeschlagene oder übersprungene Tests;
- aktuelle Risiken und offene Fragen;
- nächsten konkreten Schritt;
- Zustand des Arbeitsbaums und verwendeten Branch.

Ein anderes Modell muss die Arbeit ohne Rückfrage zum bisherigen Chatverlauf fortsetzen können. Es prüft zuerst den realen Repositoryzustand und vergleicht ihn mit dem Übergabedokument.

## 4. Aufgabenvertrag

Jedes Arbeitspaket muss maschinenlesbar und menschenlesbar mindestens enthalten:

| Feld | Bedeutung |
|---|---|
| Task-ID | dauerhaft eindeutige Kennung |
| Titel und Ziel | präzises erwartetes Ergebnis |
| Status | geplant, bereit, in Arbeit, blockiert, in Prüfung, abgeschlossen, verworfen |
| Anforderungs-IDs | zu erfüllende FR- und Qualitätsanforderungen |
| Spezifikationsquellen | Dokumente, Abschnitte und ADRs |
| Voraussetzungen | erforderliche Module, Werkzeuge und Daten |
| Eingaben | Dateien, Konfigurationen und Testdaten |
| Ausgaben | erwartete Dateien, APIs, Tests oder Dokumentation |
| Akzeptanzkriterien | konkrete überprüfbare Bedingungen |
| Teststrategie | Testarten, Befehle und erwartete Ergebnisse |
| Berechtigungen | zulässige Pfade, Prozesse, Netzwerk- und Schreibrechte |
| Risikoklasse | niedrig, mittel, hoch, kritisch |
| Abhängigkeiten | Vorgänger-Tasks und blockierende Entscheidungen |
| Abschlussnachweis | Commits/Änderungen, Testprotokoll und Ergebnisbericht |

Eine Aufgabe ohne prüfbares Ergebnis darf nicht als umsetzungsbereit markiert werden.

## 5. Agenten-Arbeitszyklus

1. **Aufnehmen:** Aufgabe, Spezifikationen, ADRs und Abhängigkeiten laden.
2. **Prüfen:** Repositoryzustand, Branch, Arbeitsbaum und vorhandene Implementierung untersuchen.
3. **Planen:** kleine Schritte mit erwarteten Ergebnissen und Tests festlegen.
4. **Freigabegrenze prüfen:** sicherstellen, dass Aufgabe und benötigte Rechte bereits freigegeben sind.
5. **Ausführen:** Änderungen ausschließlich im erlaubten Arbeitsbereich durchführen.
6. **Prüfen:** passende Unit-, Integrations-, System-, Sicherheits- und Regressionstests ausführen.
7. **Korrigieren:** Fehler analysieren und begrenzt iterieren.
8. **Dokumentieren:** APIs, Konfiguration, Nutzerverhalten und Entscheidungen aktualisieren.
9. **Sichern:** Änderungen in einem isolierten Branch/Arbeitsbereich nachvollziehbar sichern.
10. **Berichten:** Akzeptanzkriterien mit tatsächlichen Nachweisen bewerten.
11. **Fortsetzen:** nächste freigegebene Aufgabe wählen oder sauber blockieren.

## 6. Entscheidungsbefugnisse

### Klasse A – autonome Routineentscheidungen
Der Agent darf ohne Rückfrage entscheiden, wenn:
- Entscheidung innerhalb der Spezifikation liegt;
- keine Sicherheitsgrenze verändert wird;
- keine neue externe Abhängigkeit mit ungeklärter Lizenz eingeführt wird;
- Entscheidung reversibel und testbar ist.

Beispiele: interne Klassennamen, lokale Refaktorierung, zusätzliche Unit-Tests, Fehlerkorrektur innerhalb eines spezifizierten Verhaltens.

### Klasse B – dokumentationspflichtige Architekturentscheidungen
Der Agent darf einen Vorschlag ausarbeiten und nach vorher festgelegten Kriterien entscheiden, wenn die Spezifikation dies ausdrücklich delegiert. Die Entscheidung wird als ADR oder Entscheidungsprotokoll festgehalten. Bei mehreren gleichwertigen, langfristig wirksamen Alternativen muss die Aufgabe eine Standardregel oder Eskalationsregel vorgeben.

### Klasse C – Freigabe erforderlich
Ohne ausdrückliche Freigabe nicht zulässig:
- Änderung von Produktzielen oder verbindlichen Anforderungen;
- Änderung der festgelegten technischen Grundrichtung C++20/Qt 6/CMake;
- neue kostenpflichtige Dienste oder externe Datenübertragung;
- Lizenzwechsel oder Einführung rechtlich ungeklärter Abhängigkeiten;
- Erweiterung von Netzwerk-, Datei-, Prozess- oder Sicherheitsrechten;
- irreversible Datenmigrationen;
- Veröffentlichung, Release, Signierung oder Änderung geschützter Branches;
- Zugriff auf reale ROM-Sammlungen außerhalb eines ausdrücklich freigegebenen Testbereichs.

## 7. Fehler- und Wiederherstellungsverhalten

- Jeder Task besitzt definierte Abbruch- und Wiederaufnahmezustände.
- Ein Fehler darf keine unvollständige Änderung als erfolgreich markieren.
- Vor riskanten Änderungen wird ein wiederherstellbarer Zustand gesichert.
- Fehlgeschlagene Tests werden mit Ausgabe, Umgebung und Reproduktionsschritten gespeichert.
- Der Agent darf begrenzt wiederholen; wiederholte identische Fehler führen zur Ursachenanalyse statt Endlosschleife.
- Bei fehlenden Werkzeugen oder Abhängigkeiten dokumentiert er eine konkrete Blockade und mögliche zulässige Alternativen.
- Nach Modell-/Prozessabsturz wird zuerst der tatsächliche Zustand geprüft; ungesicherte Annahmen aus einem alten Kontext gelten nicht als Fakten.

## 8. Iterations- und Eskalationsregeln

Der Agent soll nicht bei jedem kleinen Problem den Nutzer fragen. Er soll zuerst:
1. vorhandene Spezifikation und ADRs prüfen;
2. Repositorykonventionen untersuchen;
3. vorhandene Tests und Beispiele auswerten;
4. sichere, reversible Alternativen bewerten;
5. die kleinste regelkonforme Lösung wählen.

Eine Eskalation ist erforderlich, wenn eine Entscheidung Klasse C betrifft, Anforderungen widersprüchlich sind, ein Sicherheitsrisiko nicht begrenzt werden kann oder die Aufgabe ohne fehlende Information nicht korrekt abgeschlossen werden kann.

Eine Eskalation enthält genau:
- die konkrete Blockade;
- betroffene Anforderung;
- geprüfte Alternativen;
- Risiken und Auswirkungen;
- eine begründete Empfehlung;
- die eine benötigte Entscheidung.

## 9. Qualitätsgates

Ein Task ist nur abgeschlossen, wenn:
- alle zugeordneten Akzeptanzkriterien erfüllt sind;
- relevante Tests tatsächlich ausgeführt und bestanden wurden;
- keine unbeabsichtigten Änderungen außerhalb des Auftrags bestehen;
- Dokumentation und Schnittstellenverträge aktuell sind;
- Sicherheits- und Lizenzprüfungen durchgeführt wurden, soweit relevant;
- Ergebnis und bekannte Einschränkungen protokolliert sind.

„Kompiliert“ ist nicht gleich „fertig“. Ein Modul benötigt zusätzlich Tests, Fehlerbehandlung, Integration und dokumentierte Grenzen.

## 10. Projektweite Orchestrierung

Die Aufgabensteuerung soll:
- einen Abhängigkeitsgraphen verwalten;
- unabhängige Aufgaben parallelisieren, wenn Datei-/Schnittstellenkonflikte ausgeschlossen sind;
- gemeinsame Schnittstellen vor paralleler Implementierung stabilisieren;
- Integrationsaufgaben und Regressionstests automatisch einplanen;
- Ressourcen- und Modellkontingente überwachen;
- Aufgaben bei Modellwechsel neu zuweisen;
- blockierte Aufgaben von unabhängigen Aufgaben entkoppeln;
- Fortschritt anhand erledigter Akzeptanzkriterien statt geschätzter Prozentwerte berechnen.

Parallel arbeitende Agenten benötigen getrennte Arbeitsbereiche und eine definierte Integrationsstrategie.

## 11. Sicherheits- und Rechtebegrenzung

Der Entwicklungsagent arbeitet in einem dedizierten Entwicklungsbereich mit:
- expliziter Pfad-Allowlist;
- getrennten Lese-, Schreib- und Ausführungsrechten;
- isolierten Build-/Testverzeichnissen;
- kontrolliertem Prozessstart;
- standardmäßig deaktiviertem Netzwerkzugriff;
- sicherem Credential-Handling;
- Protokollierung aller schreibenden Aktionen;
- Möglichkeit zum Abbruch und zur Wiederherstellung.

Der Agent darf diese Grenzen nicht selbst erweitern. Rechteänderungen erfordern einen gesonderten Freigabeprozess.

## 12. Ergebnisbericht

Jede abgeschlossene Aufgabe liefert:
- Task-ID und Ziel;
- umgesetzte Anforderungen;
- geänderte Dateien und kurze Änderungsbeschreibung;
- Architekturentscheidungen;
- ausgeführte Tests mit tatsächlichem Ergebnis;
- nicht ausgeführte Tests mit Begründung;
- Sicherheits-/Lizenzhinweise;
- bekannte Einschränkungen;
- Commit/Branch bzw. reproduzierbaren Arbeitsstand;
- nächste empfohlene Aufgabe.

## 13. Abnahmekriterien

Der autonome Entwicklungsprozess wird anhand von [20 – Entwicklungsagent-Abnahmekriterien](20-entwicklungsagent-abnahmekriterien.md) geprüft.
