# Waldorf Pulse Editor

Der Waldorf Pulse Editor soll eine Windows-Desktop-Anwendung werden. Ziel ist das Editieren von
MIDI- und SysEx-Parametern, das Verwalten und Erstellen von Presets sowie das Auswählen eines
MIDI-Interfaces, mit einer grafischen Benutzeroberfläche, die farblich an das originale Gerät
angelehnt ist.

## Status

**Planungsphase.** Dieses Repository enthält bisher keinen Anwendungscode — nur die
Arbeitsstruktur für die Zusammenarbeit mit Claude Code. `src/` und `tests/` sind leere
Platzhalter, es gibt weder Solution noch Projektdateien.

## Technologischer Rahmen

Entschieden: C# / .NET (Version noch offen), WPF, ausschließlich Windows, Auslieferung als
self-contained Single-File-EXE ohne Installation, runde Regler als eigenes WPF-Control.

Ausdrücklich offen: MIDI-Bibliothek, Architektur/Schichtung, Umsetzung der bidirektionalen
Nachführung (A7), Präzisierung der Oberfläche (A16), Teststrategie und Build-/Release-Prozess.
Siehe [CLAUDE.md](CLAUDE.md) und [TASK.md](TASK.md).

## Aufbau

```
.claude/agents/     Subagenten-Rollen (Analyst, Planner, Implementer, Reviewer)
.claude/commands/   Wiederverwendbare Slash-Commands (bisher leer)
.claude/settings.json  Permissions
docs/adr/           Architekturentscheidungen
docs/prompts/       Archiv der freigegebenen Arbeits-Prompts
src/                Anwendungscode (noch leer)
tests/              Tests (noch leer)
CLAUDE.md           Verbindliche Arbeitsanweisung
TASK.md             Priorisierte Themenliste
```

## Dokumentation

Die fachliche Planung — Projektziel, Funktionsumfang A1–A17 und die vollständig aufbereiteten
Gerätegrundlagen aus dem Bedienhandbuch (Klangparameter, Controller-Zuordnung, SysEx-Dump-Formate)
— liegt im Planungs-Wiki unter `02 Wiki/Waldorf Pulse Editor Wiki/wiki/`. Das Wiki ist die
verbindliche fachliche Quelle.

Das Arbeitsmodell ist in `03 Ressourcen/leitfaden-zusammenarbeit-mit-claude-code.md` beschrieben.

Beide liegen außerhalb dieses Repositories im übergeordneten Projektverzeichnis.
