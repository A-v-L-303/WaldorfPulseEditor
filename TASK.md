# Aufgabenliste

Grobe, priorisierte Liste möglicher nächster Arbeiten. **Kein Implementierungsauftrag.**
Jede Aufgabe wird vor der Umsetzung einzeln geplant, in einen konkreten Arbeits-Prompt
überführt und ausdrücklich freigegeben (siehe `CLAUDE.md`).

Alle Einträge sind aus dokumentierten offenen Punkten abgeleitet — aus dem Abschnitt
„Offene Punkte" in `anforderungen.md`, aus der Rohnotiz `Technologieentscheidung 2026-07-27.md`
und aus dem Leitfaden. Die Klammerhinweise (A2, A6, …) verweisen auf die Anforderungen im Wiki.

> Diese Liste beschreibt die gewünschte Richtung. Der tatsächliche Repository-Stand beschreibt
> die technische Realität. Vor jeder Umsetzung wird der Iststand erneut geprüft.

## Grundlagen und Entscheidungen

- Technologieentscheidung vom 2026-07-27 als Wiki-Seite aufnehmen (liegt bisher nur als Rohnotiz vor)
- .NET-Version festlegen
- MIDI-Bibliothek entscheiden: Durchstich am echten Gerät mit DryWetMIDI, Commons.Music.Midi und
  RtMidi.Core; Kriterium ist der zuverlässige SysEx-Empfang, insbesondere der Program Bulk Dump.
  Ergebnis als ADR festhalten
- Architektur und Schichtung entwerfen (MIDI-I/O, Parametermodell, Oberfläche)
- Teststrategie festlegen (Framework, Umfang, was ohne Gerät prüfbar ist)
- Projektstruktur anlegen (Solution, Projekte unter `src/` und `tests/`) — erst nach den
  Entscheidungen darüber
- Logging festlegen
- Build- und Release-Prozess für die portable Single-File-EXE festlegen

## MIDI-Anbindung

- Abstraktionsschicht für MIDI-Ein-/Ausgabe entwerfen, damit ein Bibliothekswechsel möglich bleibt
- Unabhängige Auswahl von MIDI-Eingang und MIDI-Ausgang (A2)
- Einstellbaren MIDI-Kanal umsetzen (A3)
- Aktive Geräteerkennung am gewählten Port mit Rückmeldung (A4)
- Zuletzt genutzte Ports und Kanal speichern und beim Start wiederherstellen (A5)

## Editieren

- Parametermodell aus den Wiki-Seiten ableiten: Klangparameter (A12), Globalparameter (A13),
  CV/Gate des Pulse Plus (A14), Polyphonie-Parameter (A15)
- Live-Editing über Control Change umsetzen (A6)
- Bidirektionale Nachführung klären und umsetzen (A7 — technische Lösung noch offen)

## Presets

- Einzelnes Programm vom Gerät holen und zurückschreiben (A8)
- Komplette Programmbank sichern und zurückspielen (A9)
- Lokale Preset-Bibliothek: ablegen, benennen, sortieren, kategorisieren, durchsuchen (A10 —
  Persistenz noch nicht festgelegt)
- Import und Export von `.syx`-Dateien (A11)

## Oberfläche

- A16 präzisieren: Der UI-Entwurf über „modernes Layout im Farbschema des Pulse" hinaus ist noch
  nicht definiert
- Rundes Regler-Control als eigenes WPF-Control umsetzen (`RangeBase`/`Slider`, Vektorgrafik im
  `ControlTemplate`)
- Layout mit allen Parametern sichtbar, im Farbschema des Pulse (A16)

## Betrieb

- Verhalten ohne verbundenes Gerät festlegen und umsetzen: Die Anwendung setzt ein verbundenes
  Gerät voraus und ist ohne Pulse nicht bedienbar — das gilt für den gesamten Funktionsumfang
  einschließlich Preset-Bibliothek und `.syx`-Import/Export (A17)
