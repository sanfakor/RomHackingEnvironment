# Plattform- und Kompatibilitätsmatrix

## Zweck und Grundsatz

Die RHE hat den universellen Zielumfang: alle Videospielkonsolen, Handhelds, Retrocomputer und Arcade-Systeme, einschließlich Neo Geo, CPS-1/CPS-2/CPS-3, Sega NAOMI und weiterer Hersteller/Systeme. Die Matrix dient dazu, den tatsächlichen Unterstützungsstand pro Plattform, Revision, Medium und Funktion transparent zu dokumentieren.

„Universell“ bedeutet ein erweiterbares System aus Profilen und Adaptern – nicht die unbelegte Behauptung, jedes Format werde automatisch erkannt oder vollständig bearbeitet.

## Plattformfamilien

| Familie | Beispiele (nicht abschließend) | Typische Besonderheiten |
|---|---|---|
| 8-Bit-Konsolen | Atari, Nintendo, Sega, NEC, SNK | Mapper/Banking, kleine Adressräume, Tile-/Sprite-Grafik |
| 16-Bit-Konsolen | Nintendo, Sega, NEC, SNK und weitere | mehrere Grafikmodi, Banksysteme, Spezialchips |
| 32-/64-Bit-Konsolen | Sony, Nintendo, Sega, Microsoft und weitere | mehrere Prozessoren, komplexe Speicherlayouts, optische Medien |
| Handhelds | Nintendo, Sega, Sony und weitere | kompakte Medien, spezielle Grafik-/Audiohardware |
| Retrocomputer | 8-/16-/32-Bit-Heimcomputer | Disketten, Dateisysteme, Speicherbereiche, Peripherie |
| Arcade | Neo Geo, CPS-1/CPS-2/CPS-3, NAOMI, Taito, Namco, Konami und weitere | ROM-Sets, BIOS, Parent/Clone, CHD, Multi-CPU |
| Proprietäre Systeme | kundenspezifische und schwer dokumentierte Hardware | Profile, manuelle Zuordnung, begrenzte Supportstufen |

Die Beispiele sind keine abschließende Whitelist. Neue Systeme und Revisionen müssen ohne Änderung des grundlegenden Projektmodells beschreibbar sein.

## Plattformprofil – Pflichtfelder

Ein Plattformprofil soll, soweit bekannt, mindestens enthalten:

- eindeutige Profil-ID, Anzeigename, Hersteller/Systemfamilie;
- Hardwaregeneration, Modell, Revision und regionale Varianten;
- CPU-/ISA-Angaben, Betriebsmodi und relevante Co-Prozessoren;
- Endianness und Bit-/Byte-Anordnung;
- logische, physische und dateibasierte Adressräume samt Mapping-Regeln;
- ROM-/RAM-Bereiche, Banking, Mapper und Spezialchips;
- Medien- und Containerarten, Dateisysteme und Image-Geometrien;
- Grafik-, Tile-, Sprite-, Paletten- und Map-Eigenschaften;
- Audiohardware, Soundchips und typische Datencontainer;
- Kompressions- und Verschlüsselungshinweise, sofern dokumentiert;
- verfügbare Emulatoren, Debugger und deren Versions-/Schnittstellenanforderungen;
- bekannte Tools, Adapter, Test-ROMs und Referenzdaten;
- Quellen, Vertrauensgrad, offene Fragen und bekannte Einschränkungen.

Unbekannte Werte werden als unbekannt geführt, nicht geraten.

## Fähigkeitsstufen

Die Fähigkeiten werden unabhängig voneinander bewertet:

- Identifikation und Metadaten
- ROM-/Medienimport und Integritätsprüfung
- Hex-/Binäranalyse
- Grafik-/Tile-/Map-Ansicht
- Text- und Audioanalyse
- Kompressionsunterstützung
- Dateisystem-/Containerunterstützung
- Codeanalyse und Disassembly
- Emulatorstart und Steuerung
- Debugger: Register, Speicher, Break-/Watchpoints, Trace
- Patch-Workflow
- reproduzierbare Tests und Vergleich
- KI-Adapter, sofern ausdrücklich aktiviert

Statuswerte je Fähigkeit:

- **Geplant:** im Zielumfang, noch nicht untersucht oder umgesetzt.
- **In Analyse:** Machbarkeit und Quellen werden geprüft.
- **Teilweise:** nur bestimmte Revisionen, Formate oder Funktionen unterstützt.
- **Unterstützt:** definierter Umfang ist reproduzierbar getestet.
- **Eingeschränkt:** nutzbar, aber mit expliziten Grenzen.
- **Nicht unterstützt:** derzeit keine Funktion vorhanden.

## Adapter- und Formatdeklaration

Jeder Plattform-/Formatadapter muss deklarieren:
- unterstützte Profil-IDs und Revisionen;
- unterstützte Eingabeformate und Varianten;
- angebotene Operationen (erkennen, lesen, analysieren, ändern, exportieren);
- erforderliche Parameter und Annahmen;
- Adress-/Offsetabbildungen;
- bekannte Fehler- und Grenzfälle;
- Abhängigkeiten und Versionen;
- Sicherheitsrechte und Schreibbereiche;
- Testvektoren, Referenzdateien und Testergebnisse.

Ein Adapter darf nur die Fähigkeiten anfordern, die er für seine Aufgabe benötigt. Schreibrechte müssen separat von Leserechten erteilt werden.

## Nachweispflicht

Jede Einstufung „Unterstützt“ benötigt:
1. reproduzierbare Testdateien oder eindeutig identifizierte Referenzmedien;
2. dokumentierte Systemrevision und Eingangsparameter;
3. erwartete und tatsächlich erhaltene Ergebnisse;
4. Werkzeug-/Adapterversion und Testumgebung;
5. bekannte Einschränkungen und Fehlerfälle;
6. Integritäts- oder Round-trip-Nachweis, wo anwendbar.

Vermutete Kompatibilität, bloßes Öffnen einer Datei oder ein erfolgreicher Einzelversuch reichen nicht als vollständiger Unterstützungsnachweis.

## Plattformmatrix als Planungsartefakt

Die spätere Matrix wird pro Plattformprofil und Fähigkeit geführt. Sie soll Filter nach Systemfamilie, Hersteller, Generation, Revision, Medium und Fähigkeitsstufe erlauben. Die initiale Plattformauswahl dient der repräsentativen Abdeckung unterschiedlicher technischer Eigenschaften; sie darf nicht als Ausschluss anderer Plattformen verstanden werden.

## Priorisierung

Die Reihenfolge richtet sich nach Repräsentativität der Hardware, Verfügbarkeit belastbarer Testdaten, Werkzeug-/Emulatorzugang, Nutzerbedarf und technischem Aufwand. Der universelle Zielumfang bleibt verbindlich.
