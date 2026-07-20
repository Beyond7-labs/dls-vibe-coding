# VC_Bootcamp — Projekt-Kontext

## Worum geht's

Dies ist ein kleines **Vibe-Coding-Projekt**. Es dient vor allem als **Lernprojekt** im Rahmen einer Claude-Code-Schulung — hier wird ausprobiert, gezeigt und gespielt. Es muss nicht production-ready sein; der Lerneffekt steht im Vordergrund.

## Wer

Der Nutzer ist **Hendrik**. (Weitere Details zu Hendrik kommen zentral aus der globalen `~/.claude/CLAUDE.md`.)

Zusätzlicher Nutzer-Kontext wird per Import eingebunden:

@user-context.md

## Arbeitsweise — wichtig

- **Erst planen, dann machen.** Hendrik hört gerne, *was* du vorhast, **bevor** du es umsetzt.
- **Plan sichtbar im Chat zeigen.** Schreib deinen Plan kurz in den Chat, bevor du Dateien anlegst oder änderst — so kann Hendrik mitlesen und ggf. eingreifen.
- Kleine, nachvollziehbare Schritte sind besser als große, undurchsichtige Sprünge.


Lies den ORdner Clients, wann immer wie über Kundenprojekte sprechen.

## Projektstruktur

```
VC_Bootcamp/
├── CLAUDE.md                 # dieses Briefing (Projekt-Kontext)
├── user-context.md           # per @-Import in CLAUDE.md eingebunden
├── clients/                  # Kundenprojekte
│   ├── claude.md             # Unterordner-CLAUDE.md, nur geladen wenn hier gearbeitet wird
│   └── client-list.md
└── .claude/
    ├── settings.local.json   # Permissions & Modi (persönlich, nicht eingecheckt)
    ├── rules/
    │   └── clients.md        # path-scoped Rule, triggert bei clients/**
    └── skills/
        └── projekt-ueberblick/SKILL.md   # Skill, Aufruf: /projekt-ueberblick
```