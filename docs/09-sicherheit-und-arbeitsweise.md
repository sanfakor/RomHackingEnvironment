# Sicherheit und Arbeitsweise

## 1. Nicht-destruktive Grundhaltung
Das Originalmaterial ist die Referenz und wird standardmäßig nicht verändert. Jede Bearbeitung erfolgt an einer Arbeitskopie oder in einem transaktionalen Änderungsbereich. Die Anwendung muss klar unterscheiden zwischen Original, Arbeitsstand, temporären Dateien und exportiertem Ergebnis.

## 2. Schutz von Originaldateien
- Originaldateien standardmäßig schreibgeschützt behandeln.
- Vor Analyse und Import Prüfsummen erfassen.
- Änderungen ausschließlich in einem ausgewiesenen Arbeitsbereich speichern.
- Vor Export Integrität, Ziel und erwartete Auswirkungen anzeigen.
- Kein stillschweigendes Überschreiben oder automatisches Umbenennen.
- Wiederherstellung und Rücknahme von Änderungen ermöglichen.

## 3. Unbekannte Formate
Unbekannte oder nicht ausreichend verstandene Formate dürfen automatisch erkannt, untersucht und als unbekannt markiert werden. Sie dürfen nicht automatisch verändert, neu gepackt oder überschrieben werden. Ein Editor muss seine Formatkenntnis und Grenzen offenlegen.

## 4. Importierte Dateien und automatische Ausführung
- Importierte ROMs, Archive, Skripte, Plugins und sonstige Dateien werden niemals ungefragt ausgeführt.
- Vorschau und Metadatenanalyse sind von aktiver Ausführung getrennt.
- Skripte und Makros benötigen eine bewusste Nutzeraktion und eine passende Berechtigung.
- Archive und Container werden gegen Pfadmanipulation, unerwartete Dateigrößen und ähnliche Importangriffe geprüft.
- Externe Werkzeuge werden mit begrenzten Rechten und kontrollierten Eingaben gestartet.

## 5. Plugin- und Skriptsicherheit
Plugins erhalten standardmäßig keine uneingeschränkten Datei-, Netzwerk- oder Prozessrechte. Berechtigungen werden nach dem Least-Privilege-Prinzip vergeben. Nicht vertrauenswürdige Erweiterungen sollen in separaten Prozessen oder einer vergleichbaren Isolation laufen. Installieren bedeutet nicht automatisch aktivieren oder ausführen.

## 6. Netzwerk und KI
- Kernfunktionen benötigen keinen Netzwerkzugriff.
- Externe KI- und Netzwerkdienste sind standardmäßig deaktiviert.
- Der Nutzer aktiviert externe Verbindungen bewusst und kann sie wieder abschalten.
- Zugangsdaten werden sicher gespeichert und nicht in Logs, Projektmetadaten oder Konfigurationsdateien im Klartext abgelegt.
- Datenübertragung an externe Dienste muss transparent sein.

## 7. Agenten und Automatisierung
Agenten erhalten aufgabenbezogene Berechtigungen und einen begrenzten Arbeitsbereich. Dateiänderungen, Werkzeugaufrufe und externe Aktionen werden protokolliert. Hochriskante oder irreversible Aktionen benötigen eine gesonderte Freigabe. Automatisierte Abläufe müssen abbrechbar sein und einen definierten Fehlerzustand hinterlassen.

## 8. Abnahmekriterien
- Originaldateien bleiben bei Standardabläufen unverändert.
- Unbekannte Formate werden nicht automatisch verändert.
- Importierte Dateien werden nicht ungefragt ausgeführt.
- Plugins und Skripte besitzen begrenzte Rechte.
- Externe KI/Netzwerkverbindungen sind Opt-in.
- Änderungen sind nachvollziehbar, prüfbar und soweit möglich rücknehmbar.
