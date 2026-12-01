# Prioritäten und Abhängigkeiten

## 1. Zweck

Dieses Dokument legt eine vorläufige Planungsreihenfolge fest, ohne den universellen Produktumfang zu verkleinern. Die Einstufungen sind Planungsprioritäten, keine bereits erteilte Implementierungsfreigabe.

## 2. Prioritätsstufen

- **P0 – Produktfundament:** Ohne diese Grundlagen sind sichere Projekte und verlässliche Editorarbeit nicht möglich.
- **P1 – Erste durchgängige Arbeitsabläufe:** Häufige ROM-Hacking-Aufgaben sollen mit repräsentativen Plattformprofilen Ende-zu-Ende möglich sein.
- **P2 – Erweiterte Spezialwerkzeuge:** Komplexere Formate, tiefere Analyse und spezialisierte Editoren.
- **P3 – Ausbau und Automatisierung:** Breitere Plattformabdeckung, zusätzliche Adapter, optionale Agenten und Komfortfunktionen.

Alle Stufen bleiben Teil des angestrebten Produkts.

## 3. Vorgeschlagene Priorisierung

| Bereich | Priorität | Begründung / Ergebnis |
|---|---|---|
| Projekt-, Artefakt- und Sitzungsmodell | P0 | Grundlage für nachvollziehbare Arbeit |
| Originalschutz, Prüfsummen, Arbeitskopien | P0 | Sicherheits- und Integritätsbasis |
| Plattformprofil- und Adaptermodell | P0 | Verhindert hardcodierte Einzelsystemlogik |
| Hex-/Binäreditor und Diff | P0 | Universelle Grundlage für nahezu alle Formate |
| Such-, Markierungs- und Adressmodell | P0 | Gemeinsame Navigation und Analyse |
| Patch-Studio-Grundworkflow | P1 | Reproduzierbare Änderungen und Weitergabe |
| MAME-Set-Verwaltung | P1 | Zentrale Arcade-Anforderung |
| MAME-Debugger-Adapter | P1 | Primärer Arcade-Debugging-Workflow |
| Grafik-/Tile-/Paletteneditor | P1 | Kernworkflow klassischer 2D-Systeme |
| Text-/Zeichensatzeditor | P1 | Häufiger Übersetzungs- und ROM-Hacking-Workflow |
| Disassembly-/Symbolansicht | P1 | Codeverständnis und Debuggerverknüpfung |
| Emulatoradapter-Grundmodell | P1 | Gemeinsame Laufzeitintegration |
| Kompressionsadapter | P1/P2 | Abhängig von konkreten repräsentativen Formaten |
| Map-/Level-Editor | P2 | Benötigt stabile Grafik- und Strukturadapter |
| Dateisystem-/Containereditor | P2 | Stark format- und medienabhängig |
| Audioeditor | P2 | Erfordert spezifische Audioengine-/Soundchipprofile |
| Asset-Browser | P1/P2 | Basissuche früh, tiefe Assetgraphen später |
| Cheat-/Memory-Werkzeuge | P2 | Abhängig von Emulator- und Debuggerfähigkeiten |
| Script-Werkzeuge | P2 | Abhängig von Sicherheits- und Plugin-Laufzeitmodell |
| Optionales KI-System | P3 | Darf Kernfunktionen nicht blockieren |
| Autonomer Entwicklungsagent | P3 | Optionales Entwicklungswerkzeug, nicht Voraussetzung der IDE |
| Breite Spezialplattform-Abdeckung | fortlaufend | Ausbau anhand der Plattformmatrix und Testnachweise |

## 4. Abhängigkeitsmodell

Die Abhängigkeiten sind fachlich, nicht an konkrete Bibliotheken gebunden.

```text
Projekt-/Artefaktmodell
        |
Originalschutz + Integrität + Änderungssätze
        |
Plattformprofile + Format-/Adressadapter
        |
Hex/Bytes + Suche + Diff + Annotationen
        |
  +-----+-----------+------------+-------------+
  |                 |            |             |
Grafik/Tile       Text         Disassembly   Container
  |                 |            |             |
Map/Level         Pointer       Debugger      Dateisystem
                    |            |
                 Kompression  Emulatoradapter
  |
Asset-Verknüpfung

Patch-Studio verbindet Änderungssätze aus allen Editoren.
Tests/Validierung prüfen alle Exportpfade.
KI und Automatisierung bleiben optionale Querschnittsdienste.
```

## 5. Gemeinsame Voraussetzungen je Editorgruppe

| Editorgruppe | Zwingende Grundlagen | Spezifische Voraussetzung |
|---|---|---|
| Hex/Binär | Projektmodell, Dateiidentität, Integrität | Offsetmodell |
| Grafik/Tile | Binärmodell, Änderungssätze | Pixel-/Bitplane-/Paletteprofil |
| Map/Level | Grafikressourcen, Binärmodell | Map-/Objekt-/Kollisionsschema |
| Text | Binärmodell, Änderungssätze | Encoding, Terminator, Pointermodell |
| Audio | Binärmodell, Projektressourcen | Audioformat, Soundengine-/Chipprofil |
| Disassembly | Plattformprofil, Adressmodell | CPU-/ISA-Definition |
| Kompression | Datei-/Segmentmodell | Algorithmus und Testvektoren |
| Dateisystem/Container | Integrität, Arbeitskopien | Imagegeometrie und Dateisystemschema |
| Patch-Studio | Dateiidentität, Diff, Änderungssätze | Patchformat und Zielidentität |
| Asset-Browser | Projektmetadaten, Quellen | Assettypen und Referenzgraph |
| Script | Projektmodell, Rechteverwaltung | deklarierte Laufzeit und Sandbox |
| Cheat/Memory | Plattformprofil | Emulator-/Debuggeradapter |

## 6. Plattform-Auswahl für die frühe Spezifikations- und Testplanung

Die erste Referenzgruppe sollte unterschiedliche technische Eigenschaften abdecken, statt nur mehrere ähnliche Systeme zu wählen. Kandidaten werden anhand folgender Kriterien bewertet:

- unterschiedliche CPU-/ISA-Familien und Adressierungsmodelle;
- Bank Switching/Mapper und lineare Speicherabbildung;
- planare und gepackte Grafikformate;
- unterschiedliche Text-/Pointer-/Kompressionsverfahren;
- ROM-Cartridge, Disk-Image, optisches Medium und Arcade-ROM-Set;
- Single-CPU- und Multi-CPU-Systeme;
- verfügbare Emulator-/Debugger-Schnittstellen;
- belastbare, legal nutzbare Testdaten.

Neo Geo, CPS-Familien und Sega NAOMI bleiben ausdrücklich im Arcade-Zielumfang. Die genaue Reihenfolge und konkrete Referenzrevisionen müssen in der Plattformmatrix festgelegt werden.

## 7. Priorisierungskriterien

Eine spätere konkrete Umsetzungsauswahl wird anhand einer dokumentierten Bewertung getroffen:
1. Nutzerrelevanz und Häufigkeit des Workflows;
2. Wiederverwendbarkeit für andere Plattformen;
3. technische Machbarkeit und Qualität verfügbarer Spezifikationen;
4. Verfügbarkeit reproduzierbarer Testdaten;
5. Sicherheits- und Datenverlustrisiko;
6. Abhängigkeiten und Aufwand;
7. Wartbarkeit und Lizenzkompatibilität von Drittkomponenten.

Eine hohe Priorität darf nicht dazu führen, dass Sicherheits- oder Integritätsanforderungen ausgelassen werden.

## 8. Änderungsregeln

Prioritäten werden angepasst, wenn neue Anforderungen, belastbare Testdaten oder technische Erkenntnisse dies rechtfertigen. Änderungen müssen begründet werden. Der langfristige universelle Plattform- und Editorumfang bleibt davon unberührt.
