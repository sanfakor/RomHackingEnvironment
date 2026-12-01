# KI und autonomer Entwicklungsagent

## 1. Grundsatz: KI ist optional
Die RHE ist in erster Linie eine eigenständige ROM-Hacking-IDE. Sämtliche Kernfunktionen müssen ohne KI, Cloud und Internetverbindung nutzbar sein. KI ist eine optionale Assistenz- und Automatisierungsschicht und darf kein Pflichtbestandteil der Architektur sein.

## 2. Optionale KI in der IDE
Wenn der Anwender KI aktiviert, kann sie unter anderem:
- ROM-Strukturen und Analyseergebnisse erklären
- Hypothesen und Untersuchungspläne erstellen
- Disassembly, Traces und Debugger-Ausgaben interpretieren
- passende Werkzeuge und nächste Analyseschritte vorschlagen
- unterstützte Routineaufgaben vorbereiten
- Projektwissen und technische Berichte strukturieren

KI-Ergebnisse sind Vorschläge, keine automatisch bestätigten Fakten. Belege, Unsicherheiten und verwendete Werkzeuge sollen sichtbar bleiben.

## 3. Lokale und externe Modelle
- Lokale Modelle sollen ohne Internetverbindung nutzbar sein können.
- Externe KI-Dienste sind optional und standardmäßig nicht erforderlich.
- Eine externe Verbindung darf erst nach ausdrücklicher Aktivierung und Konfiguration verwendet werden.
- Zugangsdaten gehören in einen sicheren Credential-Speicher, niemals in Projektdateien oder Logs.
- Modellanbieter müssen über austauschbare Adapter angebunden werden können.
- Die IDE muss bei fehlendem Modell oder erschöpftem Kontingent normal weiter funktionieren.

## 4. ROM-Hacking-Agenten
Optionale Agenten können bei Analyse, Debugging, Patch-Entwicklung, Tests und Dokumentation unterstützen. Werkzeugrechte werden nach Aufgabe begrenzt. Alle Aktionen und Ergebnisse sind protokolliert und auf das jeweilige Projekt bezogen.

## 5. Separater autonomer Entwicklungsagent für die RHE
Zusätzlich ist ein Agent für die Entwicklung der RHE selbst vorgesehen. Er ist vom ROM-Hacking-Agenten im normalen Produktbetrieb zu trennen.

Geplante Fähigkeiten:
- Aufgaben aus freigegebenen Spezifikationen ableiten
- Änderungen im Entwicklungsrepository planen und durchführen
- CMake-Konfiguration und Builds ausführen
- Unit-, Integrations- und Regressionstests starten
- Build- und Testfehler analysieren
- Fehlerbehebungen vorschlagen und im isolierten Entwicklungsbereich durchführen
- Dokumentation und Änderungsprotokolle aktualisieren
- Ergebnisse und offene Probleme berichten

## 6. Kontrollierter Autonomiegrad
Der Entwicklungsagent darf innerhalb einer isolierten Arbeitsumgebung autonom iterieren. Er darf keine Original-ROM-Sammlungen verändern, keine fremden Zugangsdaten auslesen und keine ungeprüften Plugins oder Programme außerhalb des freigegebenen Entwicklungsbereichs ausführen. Veröffentlichungen, Releases, Änderungen an geschützten Branches und andere irreversible externe Aktionen benötigen eine definierte Freigabe.

## 7. Offline- und Ausfallverhalten
Fehlende KI, Netzwerkzugang oder Modellkontingente dürfen keine Kernfunktion blockieren. Agentenaufgaben müssen pausierbar sein; Zwischenergebnisse, Logs und offene Arbeit müssen erhalten bleiben.

## 8. Modellunabhängiger Entwicklungsvertrag

Der Entwicklungsagent darf nicht von einem bestimmten Modellanbieter, einer bestimmten Modellfamilie oder einem einzelnen Chatverlauf abhängen. Die Orchestrierung stellt ihm versionierte Aufgaben, Spezifikationen, Repository-Zustand, Schnittstellenverträge, Testbefehle und Abnahmekriterien bereit.

Verbindliche Grundsätze:
- **Modellwechsel:** Aufgabenstatus, Entscheidungen, geänderte Dateien, Testergebnisse und nächste Schritte werden außerhalb des Modellkontexts dauerhaft gespeichert.
- **Kontextübergabe:** Ein neues Modell muss eine Aufgabe allein anhand des Aufgabenpakets und des dokumentierten Projektzustands fortsetzen können.
- **Werkzeugneutralität:** Modelle erhalten Werkzeuge über einen dokumentierten, austauschbaren Werkzeugvertrag; keine Modellanbieter-spezifische Funktion darf eine Kernfähigkeit voraussetzen.
- **Belegpflicht:** Aussagen über Build, Tests, Dateien oder Repository-Zustand müssen auf tatsächlich ausgeführte Werkzeuge und deren Ergebnisse zurückgehen.
- **Begrenzte Autonomie:** Der Agent darf innerhalb freigegebener Aufgaben eigenständig planen, implementieren, testen und korrigieren. Er darf Anforderungen nicht stillschweigend ändern.
- **Keine Scheinerfolge:** Fehlende Testumgebung, nicht verfügbare Abhängigkeiten oder übersprungene Tests müssen als Blockade bzw. Einschränkung ausgewiesen werden.
- **Fortsetzbare Arbeit:** Jeder sinnvolle Zwischenstand wird mit Status, Änderungen, offenen Punkten und nächstem Schritt persistiert.

Die konkrete Ausführungssteuerung, Aufgabenstruktur, Entscheidungsklassen, Fehlerbehandlung und Übergabe sind in [16 – Autonomer Entwicklungsprozess](16-autonomer-entwicklungsprozess.md) verbindlich spezifiziert.

## 9. Abnahmekriterien
- Die IDE startet und arbeitet vollständig ohne KI.
- Externe KI ist nicht aktiv, solange der Nutzer sie nicht konfiguriert und aktiviert hat.
- Lokale KI kann ohne Cloud genutzt werden, sofern ein passendes Modell installiert ist.
- Agentenaktionen sind nachvollziehbar.
- Der Entwicklungsagent arbeitet in einem getrennten, begrenzten Arbeitsbereich.
