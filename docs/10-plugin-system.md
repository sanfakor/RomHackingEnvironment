# Plugin- und Erweiterungssystem

## Ziel
Die RHE soll durch Plattformprofile, Editoren, Dateiformatmodule, Emulatoradapter, Debuggeradapter, Analysewerkzeuge und Import-/Exportmodule erweiterbar sein. Erweiterungen sollen die Kernanwendung nicht unnötig koppeln oder destabilisieren.

## Erweiterungskategorien
- Plattform- und Hardwareprofile
- ROM-, Container- und Dateisystemformate
- Grafik-, Tile-, Map-, Text- und Audioeditoren
- Kompressions- und Dekompressionsverfahren
- CPU-Architekturen, Disassembler und Decompiler
- Emulatoren und Debugger
- Patchformate
- Asset-, Script-, Cheat- und Memory-Werkzeuge
- optionale KI-Modell- und Agentenadapter

## Plugin-Manifest
Jede Erweiterung soll mindestens deklarieren:
- eindeutige ID, Name, Version und Hersteller/Projekt
- unterstützte RHE-Versionen und Plattformen
- bereitgestellte Fähigkeiten und Dateitypen
- externe Abhängigkeiten und benötigte Werkzeuge
- benötigte Berechtigungen
- Datenformate und Schnittstellenversionen
- Lizenz und Herkunft
- optionale Signatur- und Integritätsinformationen

## Schnittstellenprinzipien
- versionierte und dokumentierte APIs
- klare Trennung zwischen Core und Erweiterung
- Capability-Erkennung statt Annahmen über Funktionen
- definierte Fehler- und Abbruchzustände
- keine direkte Manipulation interner Core-Daten ohne API
- Erweiterungen sollen testbar und möglichst unabhängig aktualisierbar sein

## Isolation und Berechtigungen
Plugins erhalten nur die notwendigen Rechte. Datei-, Prozess- und Netzwerkzugriff sind getrennte Berechtigungsbereiche. Nicht vertrauenswürdige Erweiterungen sollen isoliert laufen. Ein Plugin darf nicht allein durch Installation automatisch aktiv werden. Nutzer müssen Erweiterungen aktivieren, deaktivieren und entfernen können.

## Offene technische Fragen
Noch zu entscheiden sind Plugin-IPC, In-Process- versus Out-of-Process-Ausführung, Manifestformat, Signaturprüfung, API-Kompatibilität, Sandboxing und Paketverteilung. Die Sicherheitsanforderungen in [Sicherheit und Arbeitsweise](09-sicherheit-und-arbeitsweise.md) sind dabei verbindlich.
