# CPU- und Hardwarearchitekturen

## 1. Zweck

Dieses Dokument definiert die Hardware- und Prozessorinformationen, die Plattformprofile und Analysewerkzeuge abdecken müssen. Es legt keine einzelne CPU als universellen Standard fest. Die RHE muss heterogene und proprietäre Architekturen über Profile und Adapter aufnehmen können.

## 2. CPU-/ISA-Katalog

Die Plattformprofile müssen CPU-Familien und Varianten erfassen können, darunter – nicht abschließend:
- MOS Technology 6502-Familie und Ableger;
- Zilog Z80 und kompatible Varianten;
- Motorola 6800/6809 und 68000-Familie;
- Intel 8080/8085, 8086/x86 und spätere x86-Varianten;
- ARM-Architekturen und Thumb-Modi;
- MIPS;
- SuperH;
- PowerPC;
- SPARC und weitere Computerarchitekturen;
- RISC-V, sofern relevante Plattformen/Medien unterstützt werden;
- proprietäre Konsolen- und Arcade-CPUs;
- Mikrocontroller und Sicherheits-MCUs;
- DSPs und dedizierte Audio-/Signalprozessoren.

Diese Liste ist ein Mindestinventar typischer Familien, keine Begrenzung des Architekturmodells.

## 3. Pflichtangaben je Prozessorinstanz

- Hersteller, Modell, Revision und Varianten;
- ISA, Befehlssatzrevision und Betriebsmodus;
- Wortbreite, Registerbreite und Datenpfadbreite;
- Endianness und Bit-/Byte-Anordnung;
- Ausrichtungs- und Zugriffsbeschränkungen;
- Register, Flags und Spezialregister;
- Interrupt-, Exception- und Resetverhalten;
- Adressbus- und physische Adressbreite;
- MMU/MPU, Banking, Segmentierung oder Mapper;
- Cache und relevante Speicherhierarchie, soweit vorhanden;
- Bus-/Takt-/Synchronisationsinformationen, soweit bekannt;
- Co-Prozessoren, DMA und gemeinsame Speicherbereiche;
- Disassembler-/Debugger-Unterstützung und deren Version;
- Quellen, Unsicherheiten und revisionsspezifische Abweichungen.

## 4. Speicher- und Adressmodell

Die Architektur muss unterscheiden:
- Datei- und Medienoffset;
- physischer Speicher-/Busadresse;
- logischer CPU-Adresse;
- virtueller Adresse, falls MMU vorhanden;
- Laufzeitadresse in Emulator/Debugger;
- ROM-, RAM-, VRAM-, SRAM-, NVRAM- und I/O-Bereichen;
- Bank-/Mapperzustand und dynamische Zuordnung;
- Spiegelungen, Overlays, Fenster und Memory-Mapped I/O.

Mappingregeln können zustandsabhängig sein. Jede Adressabbildung muss den notwendigen Zustand (Bankregister, Mapper, Modus, Prozessorkontext) erfassen und Mehrdeutigkeit ausweisen.

## 5. Multi-CPU- und Co-Prozessor-Systeme

Ein Plattformprofil muss mehrere Prozessorinstanzen und ihre Beziehungen modellieren können:
- Haupt- und Sub-CPU;
- Audio-CPU;
- Grafik-/Geometrieprozessor;
- DSP und Spezialbeschleuniger;
- Sicherheits-/I/O-MCU;
- DMA- und Busmaster-Komponenten.

Zu dokumentieren sind Kommunikationswege, gemeinsame Speicherbereiche, Interrupt-/Mailboxmechanismen, Reset-/Startreihenfolge und Synchronisationsabhängigkeiten, soweit bekannt.

## 6. Disassembly- und Analyseanforderungen

- Disassembler muss ISA- und Modusvarianten explizit angeben.
- Rohbytes, Datei-Offset und alle gültigen Adresskontexte müssen sichtbar bleiben.
- Instruktionslängen, Alignment und Endianness müssen korrekt berücksichtigt werden.
- Code-/Datenmarkierungen sind projektbezogen und mit Herkunft zu speichern.
- Unbekannte Opcodes und illegale Instruktionen sind darzustellen, nicht zu verschweigen.
- Automatische Codeerkennung ist als heuristisch zu markieren.
- Cross-References müssen ihren Analyseursprung und Vertrauensgrad zeigen.
- Unterschiedliche CPU-Instanzen erhalten getrennte Adressräume und Symbolkontexte.

## 7. Debugger- und Laufzeitmodell

Debuggeradapter müssen Fähigkeiten pro CPU-Instanz melden:
- Register lesen/schreiben;
- Speicher lesen/schreiben;
- Breakpoints und Watchpoints;
- Einzelschritt und Fortsetzen;
- Disassembly und Symbolbezug;
- Trace und Ereignisaufzeichnung;
- Reset-/Interruptkontrolle, soweit unterstützt.

Schreiboperationen in Laufzeitspeicher sind getrennt von Leseoperationen berechtigt und protokolliert. Nicht unterstützte oder nur teilweise verfügbare Operationen werden explizit angezeigt.

## 8. Validierung und Abnahme

- Testvektoren je unterstützter ISA-Variante.
- Referenztests für Endianness, Alignment und Instruktionsgrenzen.
- Testfälle für lineare, bankgeschaltete und dynamische Adressabbildung.
- Multi-CPU-Testfälle für getrennte Register-/Adresskontexte.
- Abweichungen zwischen Emulator und dokumentierter Hardware werden als solche protokolliert.
- Ein erfolgreicher Test für eine CPU-Variante darf nicht auf alle Varianten derselben Familie übertragen werden.
