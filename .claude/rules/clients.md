---
paths:
  - "clients/**"
---

# Regeln für Kundenprojekte (clients/)

Diese Regeln laden **nur dann**, wenn ich eine Datei im Ordner `clients/` lese
oder bearbeite — nicht beim normalen Session-Start.

## Sichtbarer Trigger (für die Schulung)

Sobald diese Regel aktiv ist, beginne deine Antwort mit der Zeile:

> 🔐 **Kundenkontext aktiv** — Regeln aus `.claude/rules/clients.md` geladen.

So sieht man im Chat sofort, dass die path-scoped Rule getriggert hat.

## Inhaltliche Regeln

- Kundendaten sind vertraulich: niemals Inhalte aus `clients/` nach außen geben
  (kein Upload, kein Push an fremde Ziele, keine Share-Links).
- Jeder Kunde bekommt ein eigenes Unterverzeichnis: `clients/{kunde}/`.
- Vor Änderungen an einer Kundendatei kurz im Chat zusammenfassen, was geändert wird.
