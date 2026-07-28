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

Die fachliche Planung und die vollständig aufbereiteten Gerätegrundlagen aus dem Bedienhandbuch
liegen im [Wiki dieses Repositories](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki).
Das Wiki ist die verbindliche fachliche Quelle.

| Thema | Seite |
|---|---|
| Projektziel | [projektziel](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/projektziel) |
| Funktionsumfang A1–A17 inkl. offener Punkte | [anforderungen](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/anforderungen) |
| Überblick über das Gerät | [pulse-hardware-uebersicht](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/pulse-hardware-uebersicht) |
| MIDI-Steuerung | [midi-steuerung](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/midi-steuerung) |
| Controller-Nummern je Klangparameter | [midi-controller-zuordnung](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/midi-controller-zuordnung) |
| SysEx-Dump-Formate | [sysex-program-dump](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/sysex-program-dump) · [sysex-program-bulk-dump](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/sysex-program-bulk-dump) · [sysex-dump-requests](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/sysex-dump-requests) |
| Begriffe | [glossar](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki/glossar) |

Die Klangparameter im Einzelnen — Oszillatoren, Mischer, Filter, VCA, Hüllkurven, LFOs,
Modulationsmatrix, Arpeggiator, Globalparameter — sind als eigene Wiki-Seiten dokumentiert; das
Inhaltsverzeichnis steht auf der [Startseite des Wikis](https://github.com/A-v-L-303/WaldorfPulseEditor/wiki).

Das Arbeitsmodell für die Zusammenarbeit mit Claude Code ist in `CLAUDE.md` zusammengefasst. Der
ausführliche Leitfaden dazu ist noch nicht ins Wiki aufgenommen.
