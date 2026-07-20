# Demo 1: Prompt Chaining (Sequenziell)

**Muster aus der Präsentation:** Teil 2, Variante 1 — *Recherche → Draft → Polish, mit Checkpoints dazwischen* (Folie 15).

**Kernbotschaft für die Teilnehmer:**
> Jeder Agent bekommt nur das Ergebnis des vorherigen Schritts — nicht die Chat-Historie. **Kontext-Isolation ist das Feature.**

## Die Kette

| Schritt | Agent        | liest                      | schreibt              |
|---------|--------------|----------------------------|-----------------------|
| 1       | `researcher` | Thema (vom Orchestrator)   | `output/01-research.md` |
| 2       | `drafter`    | `output/01-research.md`    | `output/02-draft.md`  |
| 3       | `polisher`   | `output/02-draft.md`       | `output/03-final.md`  |

## Live-Ablauf (3 Trigger mit Checkpoints)

1. **Researcher starten:**
   > „Ruf den researcher auf, Thema: *Was ist ein KI-Agent?*"

   → Checkpoint: `output/01-research.md` gemeinsam anschauen (Stichpunkte).

2. **Drafter starten:**
   > „Jetzt der drafter."

   → Checkpoint: `output/02-draft.md` — aus Stichpunkten ist Fließtext geworden.

3. **Polisher starten:**
   > „Jetzt der polisher."

   → Checkpoint: `output/03-final.md` — die fertige, polierte Fassung.

**Talking Point zwischendurch:**
> „Der drafter hat meine Chat-Historie nie gesehen — nur die eine Datei. Genau deshalb kann ich ihn überall wiederverwenden."

## Hinweis: Agent-Typen laden
Die drei Agenten liegen in `.claude/agents/`. Neu angelegte Agenten erkennt Claude Code in der Regel erst nach einem **Reload/Neustart** der Session als aufrufbare Typen. Vor der Live-Demo einmal Claude Code neu starten — dann sind `researcher`, `drafter` und `polisher` direkt beim Namen aufrufbar.
