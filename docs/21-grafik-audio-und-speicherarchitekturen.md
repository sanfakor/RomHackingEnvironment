# Grafik-, Audio- und Speicherarchitekturen

## 1. Zweck
Ergänzt CPU-Profile um Grafik-, Audio-, Speicher- und Busmodelle. Profile sind revisionsgebunden; Unbekanntes bleibt ausdrücklich unbekannt.

## 2. Grafikprofil
Ein Profil kann mehrere VDPs/GPUs/PPUs, Tile- und Character-Generatoren, Sprite-Engines, Layer, Framebuffer, Paletten, DMA, Raster-/VBlank-Interrupts und Spezialeffekte beschreiben. Pflichtfelder: Chip/Revision/Rolle; Register mit Breite, Zugriff und Seiteneffekt; VRAM-/Palette-/Sprite-Speicher; Tilegeometrie, Bitplane-/Packed-Layout, Pixel- und Tile-Reihenfolge; Farbtiefe und Farbformat; Layer-/Sprite-Limits und Prioritäten; DMA-/Timingverhalten; Quellen und Vertrauensgrad.

Eine Grafikressource bindet Quelldatei und Bytebereich, Profilrevision, Dekodierungsparameter, Geometrie, Bittiefe, Palette, Tile-/Sprite-/Layerzuordnung, Bankzustand, Änderungssatz und Validierungsstatus. Rohdatenbezug und Dekodierungsparameter bleiben jederzeit sichtbar. Eine plausible Vorschau ist kein Korrektheitsnachweis.

## 3. Audio-Profil
Zu erfassen sind PSG, FM/AM, PCM/ADPCM, Wavetable, Sample-Playback, Audio-CPUs, DSPs, Sequencer, Mixer, Sound-ROM/RAM, Soundbanks, DMA, Timer und Interrupts. Pflichtfelder: Chip/Revision/Takt; Register und Zugriff; Kanal-/Stimmenmodell; Synthese-/Sampleverfahren; Sampleformat, Rate, Bittiefe, Kanäle und Endianness; Loop-/Envelope-/Modulationsparameter; Sequenz-/Eventformat; Instrumentenreferenzen; Speicher-/Banklayout; Synchronisation; Emulatorabweichungen und Quellen.

Audioressourcen werden als Rohsample, komprimiertes Sample, Sequenz, Instrument/Patch, Soundbank, Registerzustand oder Stream modelliert. Re-Encoding dokumentiert Parameter und Werkzeugversion. Loopgrenzen, Samplelängen, Bankgrenzen und Pointer sind zu validieren. IDE-Wiedergabe ist nur Vorschau, kein Beweis identischer Hardwareausgabe.

## 4. Speicher- und Busmodell
Zu unterscheiden sind ROM, RAM, VRAM, SRAM, NVRAM, EEPROM, Flash, Cache, Shared Memory, I/O-Register, Speicherfenster, Cartridge-Erweiterungen und virtuelle Bereiche.

Ein Busprofil enthält Businstanz, Adress-/Datenbreite, Endianness, Master/Slaves, Arbitration/DMA, Adressräume, Spiegelungen/Overlays/Fenster, Bank-/Mapperregister, Read/Write/Execute-Rechte, Seiteneffekte, Timing, Resetstatus und Open-Bus-Verhalten, soweit bekannt.

Eine Mappingregel definiert Quellraum, Zielbereich, Priorität, Bedingung, Bank-/Registerzustand, Zugriffstyp und Gültigkeit. Überlappungen müssen deterministisch auflösbar oder als mehrdeutig ausgewiesen sein. Datei-/Medienoffset, physische Adresse, logische CPU-Adresse und Laufzeitadresse dürfen nie pauschal gleichgesetzt werden.

## 5. Statisch und dynamisch
Statische ROM-Struktur und dynamischer Emulatorzustand sind getrennte Datenquellen. Laufzeitänderungen sind Beobachtungen oder temporäre Änderungen der Sitzung und werden nie stillschweigend in ROM-Artefakte geschrieben.

## 6. Gemeinsame Anforderungen und Abnahme
Profile sind versioniert und quellenbelegt. Automatische Erkennung liefert Hypothesen mit Vertrauensgrad. Editoren erhalten unbekannte Bits/Metadaten. Änderungssätze sind transaktional. Jede editierbare Ressource benötigt Referenzdekodierung und Export-/Round-trip-Test. Laufzeit- und Dateidaten dürfen nicht verwechselt werden.
