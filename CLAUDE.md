# Waldorf Pulse Editor — Arbeitsanweisung für Claude Code

Diese Datei gilt für alle Sitzungen, Subagenten und Prompts in diesem Repository.
Sie beschreibt, wie hier gearbeitet wird — nicht, was fachlich gilt. Die fachliche
Wahrheit steht im Wiki.

## Projektziel und fachliche Grenzen

Der Waldorf Pulse Editor wird eine Windows-Desktop-Anwendung für Musiker zum Editieren
von MIDI- und SysEx-Parametern eines Waldorf Pulse Synthesizers — inklusive Preset-Verwaltung,
Auswahl eines MIDI-Interfaces und einer Oberfläche im Farbschema des Originalgeräts.

Verbindliche fachliche Quelle ist das Planungs-Wiki. Es gilt bei Konflikten mit jeder
anderen Dokumentation; Abweichungen werden trotzdem gemeldet, nicht stillschweigend aufgelöst.

| Thema | Quelle |
|---|---|
| Einstieg / Inhaltsverzeichnis | `../../02 Wiki/Waldorf Pulse Editor Wiki/wiki/index.md` |
| Projektziel | `../../02 Wiki/Waldorf Pulse Editor Wiki/wiki/Projektplanung/projektziel.md` |
| Funktionsumfang A1–A17 inkl. „Offene Punkte" | `../../02 Wiki/Waldorf Pulse Editor Wiki/wiki/Projektplanung/anforderungen.md` |
| Klangparameter des Geräts | `../../02 Wiki/Waldorf Pulse Editor Wiki/wiki/Geraet/` |
| Controller-Nummern, SysEx-Dump-Formate | `../../02 Wiki/Waldorf Pulse Editor Wiki/wiki/MIDI-Implementierung/` |
| Arbeitsmodell (ausführlich) | [leitfaden-zusammenarbeit-mit-claude-code](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/leitfaden-zusammenarbeit-mit-claude-code) im Wiki, Bereich „Arbeitsweise" |

## Projektstatus

Planungsphase. Dieses Repository enthält bisher **keinen Anwendungscode** — nur die
Arbeitsstruktur. `src/` und `tests/` sind leere Platzhalter.

## Technologischer Rahmen

Entschieden:

- **Sprache/Laufzeit**: C# / .NET
- **UI-Framework**: WPF
- **Zielplattform**: ausschließlich Windows
- **Auslieferung**: self-contained Single-File-EXE, portabel ohne Installation
- **Runde Regler**: eigenes WPF-Control auf Basis von `RangeBase`/`Slider`, Darstellung als
  Vektorgrafik im `ControlTemplate`

Die MIDI-Ein-/Ausgabe soll hinter einer eigenen Abstraktionsschicht liegen, damit ein späterer
Bibliothekswechsel möglich bleibt.

Änderungen am Tech-Stack nur nach ausdrücklicher Freigabe; anschließend Wiki aktualisieren.

## Ausdrücklich offen

Diese Punkte sind **nicht** entschieden und dürfen nicht durch eine plausible Annahme
geschlossen werden. Sie bleiben sichtbar offen, bis der Mensch entscheidet:

- **.NET-Version**
- **MIDI-Bibliothek** — Kandidaten DryWetMIDI, Commons.Music.Midi, RtMidi.Core. Auswahlkriterium
  ist der zuverlässige SysEx-Empfang, insbesondere der Program Bulk Dump; zu prüfen mit einem
  Durchstich am echten Gerät
- **Architektur/Schichtung** (MIDI-I/O, Parametermodell, Oberfläche)
- **Umsetzung von A7** (bidirektionale Nachführung)
- **Präzisierung von A16** (UI-Entwurf über „modernes Layout im Farbschema des Pulse" hinaus)
- **Teststrategie, Logging, Persistenz der Preset-Bibliothek (A10), Build-/Release-Prozess**

Die Technologieentscheidung liegt bisher nur als Rohnotiz in
`../../02 Wiki/Waldorf Pulse Editor Wiki/raw/Technologieentscheidung 2026-07-27.md` vor und ist
noch nicht als Wiki-Seite aufgenommen. Neue Grundsatzentscheidungen werden als ADR unter
`docs/adr/` festgehalten.

## Arbeitsweise

- **Analyse vor Änderung**: Für größere Änderungen ist der Plan Mode verpflichtend — lesen,
  Iststand ermitteln, Fakten/Annahmen/offene Fragen trennen, Risiken und Alternativen benennen,
  abgegrenzten Plan vorlegen, auf Freigabe warten.
- **Freigaberegel**: Eine Freigabe gilt ausschließlich für den ausdrücklich beschriebenen Datei-,
  Paket- und Funktionsumfang. Frühere Freigaben gelten nicht automatisch weiter.
- Der tatsächliche Repository-Stand wird vor jedem Schritt erneut geprüft — Dokumentation ist
  keine unfehlbare Quelle.
- Bei Widersprüchen zwischen Dokumentation und Iststand: Abweichung melden.
- Vorhandene Benutzeränderungen im Arbeitsbaum werden geschützt, nicht überschrieben.

## Rollen und Ablauf

| Rolle | Datei | Verantwortung |
|---|---|---|
| Analyst | `.claude/agents/analyst.md` | Iststand, Risiken, Inkonsistenzen, offene Fragen |
| Planner | `.claude/agents/planner.md` | Zerlegung, Scope, Abnahmekriterien, Prompt-Erstellung |
| Implementer | `.claude/agents/implementer.md` | Umsetzung ausschließlich im freigegebenen Umfang |
| Reviewer | `.claude/agents/reviewer.md` | Unabhängige Prüfung mit frischem Kontext |

`TASK.md` ist die priorisierte Themenliste — **kein** Implementierungsauftrag. Freigegebene
Arbeits-Prompts werden unter `docs/prompts/` archiviert.

## Verifikation

- Was automatisiert prüfbar ist (Build, Tests, Diff), wird auch geprüft und wahrheitsgemäß
  berichtet — auch fehlgeschlagene oder nicht vorhandene Tests.
- **Prüfungen am echten Gerät führt der Mensch durch.** A4 (Geräteerkennung), A17 (Betrieb setzt
  ein verbundenes Gerät voraus) und der Durchstich zur Auswahl der MIDI-Bibliothek sind ohne
  angeschlossenen Pulse nicht verifizierbar. Solche Prüfungen werden ausdrücklich als offene
  manuelle Prüfung benannt und niemals als erledigt dargestellt.

## Verbotene Aktionen

Ohne ausdrückliche Freigabe verboten:

- Dateien anlegen, verändern, verschieben oder löschen
- Pakete hinzufügen, entfernen oder aktualisieren
- Secrets, Zertifikate oder produktive Zugangsdaten erzeugen
- Sicherheitsmechanismen deaktivieren
- nicht angeforderte Refactorings
- `git push --force`, `git reset --hard`, `git clean`
- Branches oder produktive Daten löschen
- Inhalte in `../../02 Wiki/Waldorf Pulse Editor Wiki/raw/` und `clippings/` verändern —
  diese sind unveränderlich

Ein pauschaler Auto-Accept-Modus widerspricht diesem Arbeitsmodell und wird nicht verwendet.
Technisch abgesichert wird das über `.claude/settings.json`.

## Für Arbeiten im Wiki

Für Änderungen im Wiki gilt dessen eigene `CLAUDE.md` samt der Workflows unter
`../../02 Wiki/Waldorf Pulse Editor Wiki/.claude/workflow/`. Diese Regeln haben dort Vorrang.
