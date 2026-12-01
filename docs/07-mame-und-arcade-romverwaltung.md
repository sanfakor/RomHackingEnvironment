# MAME und Arcade-ROM-Verwaltung

## Ziel
Die RHE soll Arcade-Projekte eng mit MAME verzahnen. MAME dient sowohl als Emulator-/Debugger-Integration als auch als wichtige Referenz für Arcade-Systeme, ROM-Zuordnungen und Set-Abhängigkeiten.

## 1. Set- und Systeminformationen
Die Umgebung soll MAME-Systemdefinitionen und verfügbare Metadaten einlesen können, um Spiele, Maschinen, ROM-Dateien, Geräte und Medien korrekt zuzuordnen. Systemnamen, Beschreibungen, Hersteller, Jahr, Parent-Beziehung und unterstützte Geräte sollen im Projekt sichtbar sein.

## 2. Parent-/Clone-Beziehungen
- Parent-Sets und Clone-Sets unterscheiden.
- Geerbte ROM-Dateien und set-spezifische Dateien korrekt auflösen.
- Abhängigkeiten transparent darstellen.
- Ein Clone darf nicht fälschlich als vollständig eigenständiges Set behandelt werden, wenn ROMs aus dem Parent benötigt werden.
- Verwendete Quelldateien und Herkunft jeder aufgelösten ROM-Datei protokollieren.

## 3. BIOS- und Geräteabhängigkeiten
- erforderliche BIOS-Sets erkennen
- Geräte- und Untergeräteabhängigkeiten erfassen
- fehlende Abhängigkeiten verständlich melden
- Abhängigkeiten nicht durch ungesicherte Annahmen ersetzen

## 4. Set-Varianten
Die Verwaltung muss die Unterschiede der üblichen MAME-Set-Strukturen berücksichtigen:
- **Split Sets:** gemeinsame ROMs liegen im Parent-Set, Clone-spezifische ROMs im Clone.
- **Merged Sets:** Parent- und Clone-ROMs sind gemeinsam in einem Archiv organisiert.
- **Non-Merged Sets:** jedes Set enthält die für sich benötigten ROM-Dateien, soweit MAME dies für die jeweilige Setstruktur vorsieht.

Die Anwendung soll vorhandene Set-Strukturen erkennen und darstellen. Eine Konvertierung zwischen Varianten darf nur als expliziter, überprüfbarer Vorgang in einen separaten Zielbestand erfolgen.

## 5. CHD-Medien
- CHD-Dateien als eigenständige Medienartefakte verwalten.
- Zugehörigkeit zu Spiel, Laufwerk oder Gerät anzeigen.
- Vorhandensein und Integrität anhand verfügbarer MAME-Metadaten prüfen.
- CHD-Dateien nicht wie gewöhnliche ZIP-ROM-Dateien behandeln.
- Große Dateien und externe Speicherorte effizient handhaben.

## 6. Integritätsprüfung
Für erkannte ROM-Dateien sollen erwartete Größe und Prüfsummen aus der passenden MAME-Definition verwendet werden, soweit verfügbar. Die Anwendung soll mindestens folgende Zustände unterscheiden:
- vorhanden und verifiziert
- vorhanden, aber Prüfsumme abweichend
- fehlt
- unerwartete zusätzliche Datei
- nicht eindeutig zuordenbar
- Prüfung nicht möglich

Die RHE darf eine Datei nicht allein aufgrund eines ähnlichen Namens als korrekt einstufen.

## 7. MAME-Integration und Debugging
Der MAME-Adapter soll – abhängig von der jeweiligen Version und Maschine – folgende Funktionen bereitstellen:
- Emulator starten, beenden, pausieren und zurücksetzen
- ausgewähltes System und geladene Medien anzeigen
- Debugger-Konsole und verfügbare Debugger-Befehle anbinden
- CPU-Register, Speicherbereiche und Disassembly untersuchen
- Breakpoints und Watchpoints verwalten
- Traces und relevante Laufzeitereignisse erfassen
- Lua-Scripting und MAME-Plugins kontrolliert nutzen
- Screenshots und Zustandsinformationen einem Projektlauf zuordnen

Der Adapter muss Capability-Erkennung verwenden. Nicht unterstützte Funktionen werden nicht simuliert oder als verfügbar ausgegeben.

## 8. Sicherheit und Originalschutz
Die RHE darf vorhandene MAME-ROM-Verzeichnisse nicht ungefragt reorganisieren, umbenennen, entpacken oder überschreiben. Set-Prüfungen erfolgen lesend. Set-Konvertierungen und Reparaturversuche schreiben ausschließlich in einen explizit ausgewählten Zielbestand und erzeugen vorher eine nachvollziehbare Vorschau.

## 9. Abnahmekriterien
- Parent-/Clone-Abhängigkeiten werden korrekt angezeigt.
- BIOS- und Geräteabhängigkeiten werden kenntlich gemacht.
- Split-, Merged- und Non-Merged-Strukturen werden unterschieden.
- CHDs werden als eigene Medienobjekte zugeordnet.
- Prüfsummen und Dateigrößen werden gegen passende MAME-Definitionen geprüft.
- Vorhandene ROM-Sammlungen bleiben bei Analyse und Verifikation unverändert.
