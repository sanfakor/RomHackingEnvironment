# Entwicklungsagent – Status, Checkpoints und Wiederherstellung

## 1. Ziel
Aufgaben müssen nach Prozessabbruch, Modellwechsel, Kontingentende, Rechnerneustart oder Toolausfall sicher fortsetzbar sein. Chatverlauf ist kein persistenter Zustand.

## 2. Getrennte persistente Zustände
1. Projektzustand: Repository, Branch, Commit, Arbeitsbaum.
2. Aufgabenzustand: Ziel, Anforderungen, Abhängigkeiten, Kriterien, Status.
3. Planung: Arbeitspakete, Reihenfolge, Risiken.
4. Ausführung: aktuelle Aktion, betroffene Dateien, Toolaufrufe und Resultate.
5. Tests: Definitionen, Umgebung, letzter Lauf, Logs und Belege.
6. Entscheidungen: Entscheidung, Begründung, Zuständigkeit, Freigaben.
7. Sicherheit: Rechte, Umfang, Ablaufzeit und Audit-Referenz.
8. Übergabe: Zusammenfassung, Blockaden und nächste Aktion.

## 3. Task-Zustände
proposed, ready, blocked, planned, running, validating, awaiting_approval, completed, failed, cancelled, suspended. Übergänge haben Vorbedingungen und Audit-Einträge. completed ist unzulässig, wenn Pflichtkriterien, Tests oder Nachweise fehlen. suspended erfordert Checkpoint.

## 4. Checkpoint-Inhalt
Checkpoint-ID und Schema-Version; Zeit; Task-ID und Abhängigkeiten; Repository/Branch/Commit/Arbeitsbaum; geänderte/neue/gelöschte Dateien; letzter abgeschlossener und aktueller Schritt; Plan und Restaufgaben; Tool-/Befehlsresultate; Teststatus und Belegpfade; Fehler/Hypothesen; Entscheidungen/Freigaben; aktive Rechte; konkrete nächste sichere Aktion. Geheimnisse/Tokens sind verboten.

## 5. Wiederaufnahmeprotokoll
1. Schema und Checkpointintegrität prüfen.
2. Repository, Branch und Commit selbst feststellen.
3. Arbeitsbaum und uncommitted Änderungen untersuchen.
4. gespeicherten mit tatsächlichem Zustand vergleichen.
5. Abweichungen protokollieren und Konflikte bewerten.
6. Rechte/Freigaben neu prüfen; alte Einmalfreigaben nicht wiederverwenden.
7. relevante Spezifikationen und Tests neu lesen.
8. kleinsten sicheren nächsten Schritt bestimmen.
9. erst nach Konsistenzprüfung fortsetzen.

## 6. Modell-/Anbieterwechsel
Übergaben enthalten überprüfbare Fakten, Aufgabenbeschreibung, Plan, Repositoryzustand, Entscheidungen, Testbelege und nächste Aktion. Keine proprietären Reasoning-Traces oder anbieterexklusiven internen Zustände. Der Orchestrator bewahrt Task-ID und Zustand unabhängig vom Modelladapter.

## 7. Fehler- und Wiederholungslogik
Fehlerklassen: transient, Kontingent/Ressource, Spezifikations-/Eingabefehler, Build/Test, Integration/Kompatibilität, Berechtigung/Sicherheit, Repositorykonflikt, unbekannt. Wiederholungen sind begrenzt und benötigen neue Diagnose. Nicht-idempotente Aktionen werden vor Wiederholung anhand des Zielzustands verifiziert.

## 8. Rollback und Rechte
Vor riskanten Änderungen Ausgangspunkt sichern. Rollback darf fremde Nutzeränderungen nicht verwerfen. Destruktive Git-Operationen, Force-Push, irreversible Migrationen oder Löschen großer Datenbereiche benötigen Freigabe. Rechte sind zweckgebunden, zeitlich begrenzt und pfad-/operationsbezogen. Scope- oder Branchwechsel lässt Freigaben verfallen.

## 9. Geordneter Stopp
Bei Kontext-/Kontingentende, Toolausfall oder Nutzerunterbrechung keine neue riskante Aktion beginnen; laufende Operation sicher beenden oder erfassen; Arbeitsbaum/Prozesse prüfen; Checkpoint schreiben; Risiken und nächste Aktion dokumentieren; Task suspended/blocked setzen.

## 10. Abnahmeszenarien
Fortsetzung nach Prozessabbruch; Modell-/Providerwechsel; Kontingentende; geänderter Arbeitsbaum; veralteter Checkpoint; abgelaufene Freigabe; nicht-idempotenter Toolaufruf; fehlgeschlagener Build; Abbruch ohne Verlust fremder Änderungen.

## 11. Abnahme
Ein anderer Agent muss ohne Chatverlauf Aufgabe rekonstruieren, Ist-Zustand prüfen, veraltete Informationen erkennen, Rechte neu bewerten und die nächste sichere Aktion bestimmen.
