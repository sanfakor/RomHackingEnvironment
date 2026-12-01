# Architekturkonzept

## Architekturziele
Die Architektur soll plattformneutral, modular, lokal betreibbar, erweiterbar und überprüfbar sein. Sie muss unterschiedliche CPU-Architekturen, ROM-Formate, Emulatoren und Debugger berücksichtigen. Die folgenden Bausteine sind logische Schichten, keine Festlegung auf konkrete Technologien.

## Vorgeschlagene Schichten
1. **Bedienung:** CLI/TUI als effizienter, skriptbarer Einstieg; GUI als mögliche parallele oder spätere Oberfläche.
2. **Projektkern:** Projekt- und Sitzungsverwaltung, Aufgaben, Artefakte, Versionen, Metadaten und Sicherheitsrichtlinien.
3. **Analyse und Ausführung:** Binäranalyse, Vergleich, Disassembly, Debugging, Laufzeitbeobachtung, Patch-Verarbeitung und Tests.
4. **Integrationen:** Emulator-, Debugger-, Disassembler-, Reverse-Engineering-, Skript- und Import/Export-Adapter.
5. **KI-Orchestrierung:** Aufgabenzerlegung, Priorisierung, spezialisierte Agenten, Werkzeugauswahl, Ergebnisprüfung und Berichte.
6. **Wissen und Persistenz:** Projektgedächtnis, zentrales Plattformwissen, Indizierung, Protokolle und Provenienz.

## Plattformprofile
Ein Profil beschreibt mindestens Systemfamilie und Hardwarevariante, CPU(s), Endianness, Adressräume, ROM-/Speicherlayout, Dateiformate, relevante Grafik-/Audio-Komponenten, Emulator-/Debugger-Fähigkeiten sowie bekannte Einschränkungen und Referenzquellen. Profile sollen gemeinsame Eigenschaften vererben können.

## Erweiterungsmodell
Erweiterungen deklarieren unterstützte Plattformen, benötigte Werkzeuge und Versionen, bereitgestellte Fähigkeiten, Ein-/Ausgabeformate, Berechtigungen und Kompatibilität. Installation allein darf keine uneingeschränkten Datei- oder Prozessrechte verleihen.

## Wissens- und Kontexttrennung
- **Projektwissen:** konkrete Erkenntnisse und vertrauliche Daten eines Projekts.
- **Plattformwissen:** wiederverwendbare Informationen zu Hardware, Formaten und Werkzeugen.
- **Laufzeitkontext:** flüchtiger Zustand einer konkreten Emulator-/Debugger-Sitzung.

Flüchtige Zustände dürfen nicht als dauerhaft gesicherte Fakten ausgegeben werden.

## Sicherheit
Originalmaterial wird schreibgeschützt behandelt. Werkzeuge erhalten nur notwendige Rechte. Netzwerkzugriffe sind konfigurierbar und begrenzt. Agentenaktionen werden protokolliert. Riskante oder irreversible Aktionen benötigen zusätzliche Schutzmaßnahmen.

## Technologieoffenheit
Programmiersprache, UI-Framework, Datenbank, IPC, Plugin-Protokoll und KI-Framework bleiben offen, bis sie anhand dokumentierter Kriterien bewertet und in Architekturentscheidungen festgehalten wurden.
