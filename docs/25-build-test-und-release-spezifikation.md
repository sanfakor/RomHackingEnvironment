# Build-, Test- und Release-Spezifikation

## 1. Zweck
Definiert Qualitäts- und Lieferanforderungen für die spätere Umsetzung. C++20, Qt 6, CMake sowie Windows/Linux/macOS sind gesetzt; genaue Toolchainversionen und Bibliotheken folgen ADRs.

## 2. Build-Matrix
Für jede Kombination dokumentieren: Betriebssystem/Architektur, Compiler/Version, CMake/Generator, Qt-Version/Module, SDKs/Bibliotheken, Debug/Release-Konfiguration, optionale Komponenten, Paketierungs-/Signierungswerkzeuge. Saubere Release-Builds auf allen Zielsystemen sind regelmäßig nachzuweisen. CI-Lücken werden offen dokumentiert.

## 3. Build-Anforderungen
Reproduzierbare Konfiguration; getrennte Quell-/Buildverzeichnisse; keine unkontrollierten Downloads im Offline-Build; nachvollziehbare Abhängigkeitsversionen; konsistente Warnungsbehandlung; Debugsymbole; Commit-/Versionsbezug der Artefakte; sauberer Neu- und inkrementeller Build.

## 4. Testpyramide
- Statische Prüfungen: Formatierung, Warnungen, statische Analyse, Lizenz-/Abhängigkeitsprüfung, Geheimnissuche.
- Unit-Tests: Offset-/Mappinglogik, Parser, Prüfsummen, ChangeSets, Patches, Rechte, Schema und Zustandsübergänge.
- Komponenten-/Vertragstests: Modul-APIs, Format-, Plugin- und Emulatoradapter.
- Integrationstests: Projekt–Artefakt–Editor–Adapter–Patch–Emulator–Persistenz.
- System-/UI-Tests: Start, Projekte, große Dateien, Layout, Tastaturbedienung, Wiederherstellung.
- Hardware-/Emulatortests: konkrete Profile, Revisionen, Versionen und rechtlich nutzbare Testdaten.

## 5. Referenzdaten
Nur selbst erstellte, ausdrücklich freigegebene, gemeinfreie oder anderweitig rechtlich nutzbare Test-ROMs/Medien in öffentlichen CI-Artefakten. Synthetische Testdateien decken Grenzfälle, kaputte Header, abgeschnittene Daten, große Dateien und Mehrdeutigkeit ab. Jede Referenzdatei führt Prüfsumme, Herkunft, Lizenzstatus und Zweck. Keine privaten Nutzer-ROM-Sammlungen in Tests.

## 6. Sicherheitstests
Original bleibt unverändert; Export ändert nur Zielbereiche; ungültige Eingaben brechen sicher ab; Parserlimits verhindern Überlauf/Endlosschleifen/Speichererschöpfung; Pfad-/Symlink-Ausbruch wird verhindert; Plugins erhalten minimale Rechte; Logs enthalten keine Geheimnisse; Migrationen/Backups sind geprüft; Netzwerk bleibt ohne Opt-in aus.

## 7. Performance und Robustheit
Benchmarks für repräsentative Größen; blockweises Lesen großer ROM-/Disk-/CHD-Dateien; Streaming und Speicherlimits; Abbruch/Fortschritt; keine UI-Blockade durch Jobs; definierte Zeit-/Speicherlimits für Plugins/Agenten; Lasttests mit großen Projekten und vielen Annotationen. Konkrete Zahlen werden anhand Messungen als Zielwerte beschlossen.

## 8. Release
Benötigt Versionsfreigabe, Änderungsübersicht, grüne Pflicht-CI oder dokumentierte Ausnahme, Sicherheits-/Lizenzprüfung, bekannte Fehler, SBOM/Abhängigkeitsinventar, Paketprüfung je OS, Signatur/Prüfsummen soweit eingerichtet und Commit-Rückverfolgbarkeit. Veröffentlichung, Releases und geschützte Tags erfordern explizite Freigabe.

## 9. Migration und Update
Projektformate und Migrationen sind versioniert. Updates migrieren nicht ohne Backup. Rückwärts-/Vorwärtskompatibilität und Downgradegrenzen werden dokumentiert. Abbruch hinterlässt konsistenten Zustand; Wiederherstellung wird getestet.

## 10. Abnahme
Saubere Builds, Teststufen, legale Testdaten, Sicherheitsprüfungen, Release-Nachweise und sichere Migration müssen reproduzierbar nachgewiesen sein.
