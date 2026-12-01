# Emulator- und Debugger-Integrationen

## 1. Ziel

Die RHE soll verschiedene Emulatoren und Debugger integrieren, ohne von einem einzelnen Produkt abhängig zu sein. MAME ist für Arcade-Systeme eine priorisierte Integration. Weitere Emulatoren werden je Plattformfamilie anhand ihrer tatsächlichen Fähigkeiten angebunden.

## 2. Adapterklassen

- Emulatorsteuerungsadapter;
- Debuggeradapter;
- Speicher-/Registeradapter;
- Trace- und Ereignisadapter;
- Snapshot-/Save-State-Adapter;
- Screenshot-/Audio-/Video-Capture-Adapter;
- Medien-/ROM-Set-Adapter;
- Skript-/Plugin-Adapter.

Ein Produkt kann mehrere Adapterklassen bereitstellen. Fähigkeiten müssen einzeln deklariert und getestet werden.

## 3. Einheitlicher Adaptervertrag

Jeder Adapter muss angeben:
- eindeutige ID, Version und kompatible RHE-API-Version;
- Emulatorname, Version und Buildvariante;
- unterstützte Plattformprofile und Revisionen;
- Startparameter und erforderliche externe Dateien;
- unterstützte Steuerungs- und Debuggerfähigkeiten;
- CPU-Instanzen und Adressräume;
- bekannte Einschränkungen und nicht unterstützte Funktionen;
- benötigte Rechte und externe Prozesse;
- Verbindungs-/Fehlerzustände;
- Testvektoren und Abnahmestatus.

## 4. Fähigkeitsmodell

Mindestens folgende Fähigkeiten werden unabhängig gemeldet:
- Emulator installieren/finden und Version feststellen;
- System/Spiel starten und beenden;
- Pause, Fortsetzen und Reset;
- Medienstatus und geladene ROM-Identität;
- Screenshots und Audio-/Videoaufzeichnung;
- Save-State erstellen/laden, sofern unterstützt;
- CPU-Instanzen und Register lesen;
- Speicherbereiche lesen und – gesondert berechtigt – schreiben;
- Breakpoints und Watchpoints;
- Einzelschritt und Step-over;
- Disassembly;
- Traces und Ereignisprotokolle;
- Symbol-/Label-Integration;
- Skripting und Plugin-Laufzeit;
- Debuggerkonsole oder Remote-Protokoll;
- deterministische Ausführung oder reproduzierbare Zustände.

Capabilities dürfen zur Laufzeit eingeschränkt sein, etwa durch Buildoptionen, Debugger-Modus oder ausgewähltes System. Adapter müssen den aktuellen Zustand melden.

## 5. MAME-spezifische Anforderungen

- MAME-Version und Buildvariante feststellen.
- Maschinenname, Parent-/Clone-Kontext und geladene Medien dokumentieren.
- ROM-/BIOS-/Device-/CHD-Abhängigkeiten mit der ROM-Verwaltung verknüpfen.
- Debugger-Konsole und dokumentierte Debuggerfunktionen kontrolliert anbinden.
- Lua-Scripting und MAME-Plugins nur mit expliziter Aktivierung und begrenzten Rechten nutzen.
- Mehrere CPU- und Sound-CPU-Kontexte unterstützen, soweit MAME sie bereitstellt.
- Register, Speicher, Break-/Watchpoints, Disassembly und Traces capability-basiert abbilden.
- Versionen und Unterschiede in Befehlen/Features berücksichtigen.
- Vorhandene ROM-Verzeichnisse ausschließlich lesend analysieren; Laufzeit- und Debuggeränderungen betreffen nur die Emulatorinstanz.

## 6. Emulatorauswahl und Integrationsbewertung

Für jede Plattformfamilie werden Kandidaten anhand folgender Kriterien bewertet:
- Plattform- und Revisionsabdeckung;
- Debuggerumfang und Automatisierbarkeit;
- Schnittstellenstabilität und Dokumentation;
- Genauigkeit und Reproduzierbarkeit;
- Betriebssystemunterstützung;
- Lizenz und Weitergabebedingungen;
- Offlinefähigkeit;
- Wartungsaktivität und Verfügbarkeit von Testfällen.

Die Auswahl wird als dokumentierte Integrationsentscheidung geführt. Es wird nicht angenommen, dass ein Emulator alle Varianten einer Plattform korrekt unterstützt.

## 7. Laufzeit- und Debuggingsitzung

Eine Sitzung speichert:
- Plattformprofil und Revision;
- Emulator/Debugger und exakte Version;
- Startparameter und Konfiguration;
- Identität/Prüfsummen der geladenen Medien;
- CPU-/Adresskontext;
- Breakpoints, Watchpoints, Symbole und Traceeinstellungen;
- Zeitstempel und relevante Ereignisse;
- Screenshots, Logs und erzeugte Artefakte.

Eine wiederhergestellte Sitzung muss prüfen, ob Emulator, Medien und Version noch übereinstimmen. Bei Abweichungen wird nicht stillschweigend ein anderer Zustand behauptet.

## 8. Sicherheit

- Externe Prozesse werden mit kontrollierten Argumenten gestartet.
- Emulatoren erhalten nur benötigte Pfade und Rechte.
- ROM-Verzeichnisse werden standardmäßig read-only eingebunden.
- Skripte und Plugins sind deaktiviert, bis sie ausdrücklich aktiviert werden.
- Laufzeit-Schreibzugriff benötigt separate Berechtigung und Protokollierung.
- Netzwerkzugriff ist standardmäßig nicht erforderlich.

## 9. Abnahmekriterien

Ein Adapter wird nur für die nachgewiesenen Fähigkeiten freigegeben. Tests müssen Emulatorversion, Build, Plattformrevision, Medienidentität und konkrete Fähigkeit dokumentieren. Nicht verfügbare Funktionen werden als nicht unterstützt ausgewiesen und nicht durch UI-Platzhalter als funktionsfähig dargestellt.
