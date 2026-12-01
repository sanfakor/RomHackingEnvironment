# Plattform-Referenzkatalog

## 1. Zweck
Dieser Katalog macht den universellen Anspruch durch konkrete Familien prüfbar. Er ist eine priorisierte Referenzliste, keine vollständige Aufzählung aller Systeme. Ein Eintrag bedeutet weder Implementierung noch Support.

## 2. Konsolen
| Hersteller/Familie | Referenzsysteme | Technische Kontrastfälle |
|---|---|---|
| Atari | 2600, 5200, 7800, Jaguar | Custom-Chips, Cartridge-Layouts, unterschiedliche CPU-/Videoarchitekturen |
| Nintendo | NES/Famicom, SNES, N64, GameCube, Wii, Wii U, Switch | Mapper, Co-Prozessoren, optische Medien, SoC-Generationen |
| Sega | SG-1000, Master System, Mega Drive, 32X, Saturn, Dreamcast | VDP-Varianten, Multi-CPU, CD/GD-ROM |
| NEC | PC Engine, SuperGrafx, PC-FX | Video-/Audio- und Medienvarianten |
| SNK | Neo Geo AES/MVS/CD | BIOS, ROM-Board, Cartridge/CD |
| Sony | PlayStation, PS2, PS3, PS4, PSP, Vita | optische Medien, mehrere Prozessoren, proprietäre SoCs |
| Microsoft | Xbox, Xbox 360 | PC-nahe und proprietäre Architekturen |
| Weitere | 3DO, CD-i, WonderSwan, Panasonic/Philips u.a. | CD-/Cartridge-/Firmwarevarianten |

## 3. Handhelds
Nintendo Game Boy/Color/Advance/DS/3DS; Sega Game Gear/Nomad; Atari Lynx; SNK Neo Geo Pocket/Color; Sony PSP/Vita; NEC TurboExpress; Bandai WonderSwan/Color. Profile müssen Mapper, Save-Speicher, CPU-/GPU-/Audio-SoCs, Medien und Revisionen abbilden.

## 4. Heim- und Retrocomputer
Commodore PET/VIC-20/C64/C128/Amiga; Atari 400/800/XL/XE/ST/Falcon; Sinclair ZX80/81/Spectrum/QL; Amstrad CPC/PCW; MSX1/2/2+/Turbo R; Apple II/Macintosh; IBM-PC/XT/AT/DOS; Acorn BBC Micro/Archimedes; Sharp X68000; NEC PC-88/98; Fujitsu FM-7/FM Towns. Relevante Kontraste: ROM/RAM-Fenster, Banks/Slots, Custom-Chips, Disketten-/Tape-/Festplattenformate, Co-Prozessoren und Dateisysteme.

## 5. Arcade
| Hersteller/Familie | Referenzboards | Zu spezifizierende Besonderheiten |
|---|---|---|
| SNK | Neo Geo MVS/AES/CD | ROM-Board, BIOS, Parent/Clone, Sound-CPU |
| Capcom | CPS-1/2/3 | Board-/Region-/Revision, Sicherheit, CPU-/Soundkomponenten |
| Sega | System 1/2/16/18/24/32, Model 1/2/3, NAOMI/2, Triforce | Multi-CPU, ROM-/GD-ROM, I/O und Sicherheitskomponenten |
| Taito | F2/F3/Z/G-NET | Boardfamilien, Varianten, Sound-/Grafiksysteme |
| Namco | System 1/2/21/22/23, System 11/12 | Multi-CPU, 3D-/Geometrieprozessoren |
| Konami | GX, System 573 und weitere | CD/DVD/Festplatte, Boardvarianten |
| Irem | M62/M72/M92/M107 | Familien- und Revisionsprofile |
| Atari/Midway/Williams | Raster-, 6809-, 68000- und 3D-Systeme | Generationen- und CPU-/Soundprofile |

Weitere Kandidaten: Data East, Jaleco, Toaplan, Psikyo, Cave, Raizing, Tecmo, Kaneko, Seibu, Universal, Nichibutsu, Seta, Video System, Technos, Gaelco und weitere.

## 6. Referenzprofile für erste Spezifikationsserie
Mindestens: (1) 8-Bit-Cartridge mit Mapper; (2) 16-Bit-Konsole mit mehreren Grafiklayern; (3) Handheld mit Mapper und batteriegepuffertem Speicher; (4) 8-Bit-Computer mit ROM/RAM-Fenstern und Diskette; (5) Multi-CPU-System mit Custom-Chips; (6) CD-System mit Dateisystem/Tracks; (7) Neo Geo MVS; (8) CPS-2; (9) CPS-3; (10) Sega NAOMI. Exakte Revisionen und rechtlich nutzbare Testdaten werden separat festgelegt.

Die konkreten zehn Referenzfälle werden in [D27 – Technische Referenzprofile](27-technische-referenzprofile.md) beschrieben. Die dort aufgeführten Testfälle sind Spezifikationsanforderungen; sie behaupten keine bereits vorhandenen Test-ROMs oder Implementierungen.

## 7. Abdeckungsstatus
Jeder Eintrag führt kanonische ID, Aliase, Hersteller, Familie, Modell, Revision, Region, Komponenten, Medien, Beziehungen, Quellen, Testdaten, offene Fragen und Status je Werkzeugmodul: nicht untersucht, untersucht, spezifiziert, implementiert, getestet, eingeschränkt oder nicht unterstützt.

„Im Katalog“ ist nicht „unterstützt“; „erkannt“ ist nicht „verstanden“; „geöffnet“ ist nicht „editierbar“; „Emulator startet“ ist nicht „Debugger funktioniert“. Status gilt nur für konkrete Revisionen, Fähigkeiten und Testnachweise.
