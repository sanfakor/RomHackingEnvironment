# Anforderungsnachverfolgung

## 1. Zweck

Dieses Dokument verknüpft die funktionalen Anforderungen (FR) mit den Spezifikationsbereichen und den späteren Abnahmekriterien. Damit lässt sich erkennen, ob Anforderungen beschrieben und wie sie überprüft werden sollen.

Die Zuordnung ist eine Planungsbaseline. Eine Zuordnung bedeutet nicht, dass die Funktion implementiert oder abgenommen wurde.

## 2. Dokumentkürzel

| Kürzel | Dokument |
|---|---|
| D00 | Projektauftrag |
| D01 | Umfang und Plattformen |
| D02 | Funktionale Anforderungen |
| D03 | Architekturkonzept |
| D06 | Editoren und Werkzeugmodule |
| D07 | MAME und Arcade-ROM-Verwaltung |
| D08 | KI und autonomer Entwicklungsagent |
| D09 | Sicherheit und Arbeitsweise |
| D10 | Plugin-System |
| D11 | Plattformmatrix |
| D12 | Detaillierte Editor-Spezifikationen |
| D13 | Prioritäten und Abhängigkeiten |
| D14 | Abnahmekriterien |
| D16 | Autonomer Entwicklungsprozess |
| D17 | Plattformfamilien-Katalog |
| D18 | CPU- und Hardwarearchitekturen |
| D19 | Emulator- und Debugger-Integrationen |
| D20 | Entwicklungsagent-Abnahmekriterien |
| D21 | Grafik-, Audio- und Speicherarchitekturen |
| D22 | Plattform-Referenzkatalog |
| D23 | Datenmodelle und Modulverträge |
| D24 | Agentenstatus und Wiederherstellung |
| D25 | Build-, Test- und Release-Spezifikation |
| D26 | Emulator- und Reverse-Engineering-Werkzeugbewertung |
| D27 | Technische Referenzprofile |
| D28 | Modulweise Daten- und Schnittstellenverträge |
| D29 | Format- und Kompressionskatalog |
| D30 | Evidenz- und Testdatenregister |
| D31 | Vertiefte Referenzfälle und MAME-Quellcodeauswertung |
| D32 | Gepinnte MAME-Quelllandkarte |
| D33 | Plattformprofile und Referenzkonfigurationen |

## 3. Funktionale Rückverfolgbarkeit

| Anforderungs-ID | Themenbereich | Spezifikationsdokumente | Abnahmekriterien |
|---|---|---|---|
| FR-001–005 | Projekte, Sitzungen, Artefakte | D00, D02, D03, D09, D14 | AC-001, AC-004, AC-005 |
| FR-010–014 | Import, Integrität, unbekannte Formate | D02, D09, D11, D12 | AC-002, AC-003, AC-006, AC-060, AC-061 |
| FR-020 | Hex-/Binäreditor | D02, D06, D12, D13 | AC-010–017 |
| FR-021 | Grafik-/Tile-Editor | D02, D06, D12, D13, D21, D27, D28 | AC-020–022, AC-080 |
| FR-022 | Map-/Level-Editor | D02, D06, D12, D13, D27, D28 | AC-026 |
| FR-023 | Texteditor | D02, D06, D12, D28 | AC-023–025 |
| FR-024 | Audio-Werkzeuge | D02, D06, D12, D21, D27, D28 | AC-027–028, AC-081 |
| FR-025 | Code/Disassembly | D02, D03, D06, D11, D12, D18, D27, D28 | AC-030–031 |
| FR-026 | Kompression | D02, D06, D12, D28, D29, D30 | AC-032–033, AC-099–105 |
| FR-027 | Dateisystem/Container | D02, D06, D12, D27, D28, D29, D30 | AC-034, AC-099–105 |
| FR-028 | Patch-Werkzeuge | D02, D06, D12, D23, D28, D29 | AC-035–037, AC-099, AC-101 |
| FR-029 | Asset/Script/Cheat/Memory | D02, D06, D08, D09, D10, D12 | AC-060, AC-062–064 |
| FR-030–034 | Analyse, Adressen, Profile | D02, D03, D11, D12, D17, D18, D21, D22, D23, D27, D28, D33 | AC-010–016, AC-030–033, AC-050–052, AC-082–087, AC-095–096, AC-113–114 |
| FR-040–045 | Emulatoren und Debugging | D02, D03, D07, D11, D19, D26, D27, D28, D31, D32, D33 | AC-047–048, AC-053–055, AC-106–107, AC-109, AC-114 |
| FR-050–056 | Arcade-ROM-Verwaltung | D02, D07, D11, D22, D27, D28, D31, D32 | AC-040–046, AC-106, AC-108–109 |
| FR-060–067 | Änderungen, Patches und Tests | D02, D06, D09, D12, D14, D23, D25 | AC-002, AC-004, AC-013–017, AC-035–037, AC-085–087, AC-091–094 |
| FR-070–075 | Optionale KI und Agenten | D02, D08, D09, D16, D20, D24 | AC-064–066, AC-088–090 |
| FR-080–084 | Erweiterbarkeit und Bedienung | D02, D03, D09, D10, D11 | AC-051–052, AC-062–064, AC-070–074 |

| Querschnitt | Hardware-/Speicherarchitektur | D03, D18, D21, D22, D23, D27 | AC-080–084, AC-095–096 |
| Querschnitt | Modellunabhängiger Entwicklungsagent | D16, D20, D24, D25 | AC-088–094 |
| Querschnitt | Modulweise Daten-/Schnittstellenverträge | D23, D28, D29 | AC-085–087, AC-097–101 |
| Querschnitt | Evidenz, Testdaten und Quellenpflege | D25, D27, D29, D30, D31, D32, D33 | AC-092, AC-096, AC-102–106, AC-109, AC-110–114 |

| Querschnitt | Plattformreferenzprofile und Archividentifikation | D17, D22, D30, D33 | AC-095–096, AC-102–105, AC-110–114 |

## 4. Qualitäts- und Sicherheitsanforderungen

Querschnittsanforderungen wie Originalschutz, Offline-Betrieb, Plattformübergreifbarkeit, Fehlerbehandlung und Plugin-Isolation sind zusätzlich in D09, D10 und D14 beschrieben. Sie gelten für alle betroffenen Module, auch wenn sie in der Tabelle nicht jeder einzelnen FR-Zeile wiederholt zugeordnet sind.

## 5. Abdeckungsregeln

- Jede neue FR erhält mindestens ein Spezifikationsdokument und mindestens ein überprüfbares Abnahmekriterium.
- Jedes Editor-/Adaptermodul muss auf die FR verweisen, die es erfüllt.
- Jedes Abnahmekriterium muss auf eine oder mehrere Anforderungen zurückführbar sein.
- Änderungen an Anforderungen müssen betroffene Spezifikationen und Tests aktualisieren.
- „Nicht anwendbar“ oder „nicht unterstützt“ ist zu begründen und darf nicht stillschweigend ausgelassen werden.
- Die Matrix wird bei jeder größeren Planungsänderung geprüft.

## 6. Statusmodell für die spätere Umsetzung

Für die spätere Projektverfolgung sind getrennte Statuswerte vorgesehen:

- **Nicht spezifiziert:** erforderliche Detailbeschreibung fehlt.
- **Spezifiziert:** erwartetes Verhalten ist beschrieben.
- **In Umsetzung:** Implementierung wurde ausdrücklich freigegeben und begonnen.
- **Implementiert:** Funktion liegt vor, ist aber noch nicht vollständig abgenommen.
- **Abgenommen:** zugehörige Kriterien sind mit Nachweis bestanden.
- **Eingeschränkt:** nur dokumentierter Teilumfang ist abgenommen.
- **Zurückgestellt:** Umsetzung wurde bewusst vertagt.

Der aktuelle Stand dieses Repositorys ist Planungsarbeit. Die Statuswerte „In Umsetzung“, „Implementiert“ und „Abgenommen“ dürfen nicht allein aufgrund vorhandener Spezifikationsdokumente gesetzt werden.
