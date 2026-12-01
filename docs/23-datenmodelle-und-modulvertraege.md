# Gemeinsame Datenmodelle und Modulverträge

## 1. Ziel
Alle Module verwenden ein gemeinsames fachliches Vokabular. Konkrete C++-Typen, Datenbanktabellen und Serialisierungsbibliotheken werden später per ADR entschieden.

## 2. Identität und Herkunft
Persistente Objekte besitzen stabile ID, Typ, Schema-Version, Zeitstempel, Herkunft (Nutzer/Import/Analyse/Adapter/Agent/Migration), Projektbezug, Status und Auditverweise. Dateiname und Pfad sind Metadaten, keine Identität.

## 3. Zentrale Domänenobjekte
| Objekt | Zweck |
|---|---|
| Project | Arbeitsbereich, Konfiguration, Artefakte, Profile, Aufgaben |
| SourceArtifact | unveränderliche Quelldatei/Medium, Prüfsummen, Importherkunft |
| WorkingArtifact | Arbeitskopie mit Basisquelle, Revisionen und Änderungssätzen |
| DerivedArtifact | Analyse-/Export-/Build-Ergebnis mit Provenienz |
| PlatformProfile / FormatProfile | Hardware-/Revisions- bzw. Formatbeschreibung |
| AddressSpace / MappingRule | Adressraum und zustandsabhängige Abbildung |
| Resource | dekodierte Grafik-, Text-, Audio- oder Levelressource |
| ChangeSet | atomare Änderung mit Basisrevision und Validierung |
| PatchArtifact | exportierter Patch mit Basisidentität und Format |
| EmulatorSession | Adapter, Medien, CPU-Kontexte, Konfiguration und Ereignisse |
| DebugObservation | Register-/Speicher-/Tracebeobachtung mit Zeit und Kontext |
| Annotation | Label, Kommentar und Markierung |
| TestCase / TestRun | reproduzierbare Verifikation |
| Task / AgentRun | autonome Arbeitseinheit mit Rechten und Ergebnis |
| AuditEvent | Sicherheits- und Änderungsprotokoll |

## 4. Artefaktidentität
Artefakte enthalten SHA-256, Größe, ursprünglichen Dateinamen/-pfad als Metadaten, getrennte erkannte und behauptete Formate, Importherkunft und Schutzstatus. Beziehungen zu Parent/Clone/BIOS/Device/CHD/Containerobjekten werden explizit gespeichert.

## 5. Änderungssatzvertrag
Ein ChangeSet enthält Ziel, erwartete Basisrevision/Prüfsumme, geordnete Operationen, betroffene Bereiche, Vorher-/Nachherwerte oder reversible Operation, Begründung, Herkunft, Konflikte, Validierungsresultat, Autor und Exportziel. Anwendung ist atomar. Bei veralteter Basisrevision wird ein Konflikt gemeldet, nicht überschrieben.

## 6. Modulvertrag
Jedes Modul deklariert stabile ID, Version, API-Kompatibilität, Zweck, Domänenobjekte, Ein-/Ausgabeschemata, Plattform-/Formatprofile, Fähigkeiten, Einschränkungen, Berechtigungen, Seiteneffekte, Fehlerklassen, Recovery, Tests, Migration und externe Abhängigkeiten/Lizenzen. Module nutzen definierte Services/Events statt fremde interne Strukturen zu manipulieren.

## 7. Fähigkeiten und Rechte
Beispiele: artifact.read, artifact.create_working_copy, artifact.export, format.identify/decode/validate/encode, memory.read_static, memory.map_address, debugger.pause, debugger.read_register, debugger.read_memory, debugger.write_memory, graphics.decode/encode, audio.preview/encode, patch.create/verify. Jede Fähigkeit definiert Vorbedingungen, Eingaben, Ausgaben, Seiteneffekte, Berechtigung und Nachweis. Schreibrechte sind eigenständig und nie aus Leserechten abgeleitet.

## 8. Ereignis- und Fehlervertrag
Ereignisse sind versioniert und enthalten Event-ID, Zeit, Projekt-/Objektbezug, Akteur, Typ, Parameter, Resultat und Korrelations-ID. Geheimnisse und unnötige Binärinhalte gehören nicht in Logs. Operationsergebnisse unterscheiden Erfolg, Warnung, Ablehnung, nicht unterstützt, ungültige Eingabe, Konflikt, fehlende Abhängigkeit, Timeout, Abbruch und internen Fehler.

## 9. Sitzungs- und Persistenzmodell
Projektpersistenz und Emulatorlaufzeit sind getrennte Lebenszyklen. Sitzungen referenzieren Profil, Adapterversion, Medienidentität, CPU-Kontext und Debugkonfiguration. Save-States sind nur wiederherstellbar, wenn Emulatorbuild, Profil und Medien kompatibel sind.

## 10. Versionierung und Migration
Jede Schemafamilie ist versioniert. Module deklarieren unterstützte Versionen. Migrationen werden vor Ausführung validiert und sichern den Ausgangszustand. Datenverlustfreie Migration ist Standard; verlustbehaftete Migration braucht explizite Zustimmung. Unbekannte Felder bleiben soweit möglich erhalten.

## 11. Abnahme
Alle Module verwenden dieselben Identitäten und Begriffe; Änderungen sind atomar und konfliktbewusst; Herkunft/Audit sind rekonstruierbar; API-/Schema-Versionierung und Migration sind spezifiziert.


## 12. Ergänzungen aus den vertieften Referenzfällen (D31)

Die Referenzfälle zeigen, dass generische Plattform-/Adressmodelle zusätzliche Identitäts- und Laufzeitdimensionen benötigen. Folgende Erweiterungen sind verbindlich zu berücksichtigen:

- **PlatformProfile:** Board-/Modellrevision, Region, BIOS-/Firmwareidentität, MAME machine-/driver-ID und gepinnter Quellstand.
- **AddressSpace:** CPU-/Geräteinstanz, Bus, Adressbreite, Endianness, Alias-/Cache-Sicht und Zugriffsmasken.
- **AddressMapping:** Mappingmodus, Bankzustand, Registerabhängigkeit, Mirrorregel, Gültigkeitsbereich und Rückabbildbarkeit.
- **HardwareDevice:** Instanz-ID, Busanschluss, Registerräume, DMA-/Interruptfähigkeiten und Timing-Evidenzstatus.
- **RomRegion:** MAME-Regionsname, CPU-/Busbezug, Byteordnung, Ladeoperationen, CRC/SHA1 und Provenienz.
- **MediaSet:** BIOS-/Device-/Parent-/Clone-/CHD-/CD-Abhängigkeiten sowie MAME-Setdefinitionsversion.
- **DerivedArtifact:** Quellartefakte, Transformation, Parameter, Schlüsselreferenz (niemals Klartextschlüssel), Tool-/Profilversion und Hash.
- **DebugObservation:** Emulatorbuild, Session, CPU-/Geräteinstanz, Frame/Zeit, Adressraum und aktiver Mappingzustand.

Diese Felder sind je nach Objekt Pflicht oder optional, müssen aber explizit als nicht vorhanden/unbekannt darstellbar sein. Ein fehlender Wert darf nicht durch einen geratenen Default ersetzt werden.
