# Architekturkonzept

## Technische Grundrichtung
Die vorgegebene technische Richtung lautet:
- **C++20:** Kern-Engine und performancekritische Komponenten.
- **Qt 6:** plattformübergreifende IDE-Oberfläche und UI-Komponenten.
- **CMake:** Build- und Projektkonfiguration.
- **Zielbetriebssysteme:** Windows, Linux und macOS.

Konkrete Qt-Module, Bibliotheken, Compiler-Mindestversionen und Paketierungswege müssen in späteren Architekturentscheidungen präzisiert werden. Die Grundrichtung ist keine Aufforderung, bereits jetzt Anwendungscode zu erstellen.

## Architekturziele
Modularität, Plattformneutralität, Offline-Betrieb, Erweiterbarkeit, Sicherheit und nachvollziehbare Datenflüsse. Das Kernsystem darf weder von einem KI-Anbieter noch von einer Cloud oder einem einzelnen Emulator abhängig sein.

## Vorgeschlagene logische Schichten
1. **IDE und UI:** Qt-basierte Hauptanwendung, Projektbrowser, Editorbereiche, Docking/Layouts, Werkzeugfenster und Einstellungen.
2. **Core Engine:** Projektmodell, Artefaktverwaltung, Dateizugriff, Formaterkennung, Aufgaben, Versionen und Sicherheitsrichtlinien.
3. **Editor-Framework:** gemeinsame Dokument-/Datenmodelle, Ansichten, Undo/Redo, Transaktionen, Diff und Speichern/Export.
4. **Plattform- und Formatdienste:** CPU-/Adressraumprofile, ROM-Layouts, Dateisysteme, Kompression, Zeichensätze und Assetformate.
5. **Analyse und Debugging:** Hex-/Binäranalyse, Disassembly, Symbolik, Emulatorsteuerung, Traces und Testausführung.
6. **Integrations- und Plugin-Schicht:** Emulator-, Debugger-, Disassembler-, Patch-, Import/Export- und Editor-Erweiterungen.
7. **Optionale KI-Schicht:** lokale oder externe Modelladapter, Agentenorchestrierung, Kontext und Ergebnisprüfung; vollständig abschaltbar.
8. **Persistenz:** Projektmetadaten, Einstellungen, Notizen, Symbole, Patches, Logs, Testresultate und Wissensdaten.

## Editor-Architektur
Editoren sollen gemeinsame Infrastruktur nutzen, aber spezialisierte Datenmodelle besitzen. Ein Editor muss Format, Plattform, Adress-/Offsetbezug, Validierungsregeln, Änderungsmodell und Exportverhalten deklarieren. Nicht unterstützte oder unbekannte Strukturen werden nicht als editierbar ausgegeben.

## Plattformprofile
Ein Profil beschreibt Systemfamilie und Hardwarevariante, CPU(s), Endianness, Adressräume, Speicher-/ROM-Layout, Dateiformate, relevante Grafik-/Audio-Komponenten, Emulator-/Debugger-Fähigkeiten und Einschränkungen. Profile sollen gemeinsame Eigenschaften vererben können.

## Emulator- und Debugger-Adapter
Ein einheitlicher Adaptervertrag bildet gemeinsame Konzepte wie Start/Stop, Reset, Pause, Register, Speicherzugriff, Break-/Watchpoints, Disassembly, Trace und Screenshot ab. Adapter melden explizit, welche Fähigkeiten tatsächlich unterstützt werden. MAME ist ein priorisierter Arcade-Adapter, nicht die einzige mögliche Emulatorintegration.

## Plugin-Modell
Plugins deklarieren Fähigkeiten, Plattformen, Dateitypen, Abhängigkeiten, Versionen und Berechtigungen. Die Architektur muss Plugins isolieren und Rechte minimieren; siehe [Plugin-System](10-plugin-system.md).

## KI als optionale Schicht
Ohne KI muss die IDE vollständig benutzbar bleiben. KI darf keine zwingende Abhängigkeit im Start-, Projekt-, Editor-, Build- oder Testpfad sein. Netzwerkzugriff externer Modelle ist standardmäßig deaktiviert und muss bewusst aktiviert werden.

## Daten- und Sicherheitsmodell
Originalmaterial, Arbeitskopien, generierte Artefakte und temporäre Emulatorzustände werden getrennt verwaltet. Schreibvorgänge erfolgen kontrolliert und nachvollziehbar. Eingehende Dateien werden niemals automatisch ausgeführt.

## Noch zu präzisieren
Konkrete Bibliotheken, Datenbank, Plugin-IPC, Qt-Module, Paketierung, Signierung und Lizenz werden anhand dokumentierter Kriterien bewertet.
