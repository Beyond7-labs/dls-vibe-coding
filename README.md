# DLS Vibe Coding — Multi-Agent-Systeme & Orchestrierung

Begleitmaterial zum **AI Vibecoding Bootcamp** der Digitale Leute School.
Session: *Multi Agent Systeme und Orchestrierung* — gebaut mit **Claude Code**.

> Dieses Repo ist **live in den Sessions entstanden**. Es ist bewusst eine Lern- und Demo-Spielwiese, kein Production-Code — der Lerneffekt steht im Vordergrund.

## Worum geht's?

Wie orchestriert man mehrere KI-Agenten, statt alles einem einzigen Agenten aufzuhalsen? Dieses Material zeigt die gängigen Orchestrierungs-Muster direkt in Claude Code — vom einfachen Subagenten bis zur verschachtelten Multi-Agenten-Pipeline.

## Schnellstart

Voraussetzung: **Claude Code** ist installiert.

```bash
git clone https://github.com/Beyond7-labs/dls-vibe-coding.git
cd dls-vibe-coding
claude
```

> **Tipp:** Die Subagenten in `.claude/agents/` erkennt Claude Code erst nach dem Start in diesem Ordner. Danach kannst du sie beim Namen aufrufen, z. B. *„ruf den researcher auf, Thema: …"*.

## Was ist drin?

| Ordner | Inhalt |
|--------|--------|
| `.claude/agents/` | Die Subagenten: `researcher`, `drafter`, `polisher` (Prompt-Chaining), `dash-cleaner` (Lektor) und `vc-finance` / `vc-people` / `vc-product` (VC-Panel) |
| `.claude/skills/` | Skills: `projekt-ueberblick` (Onboarding) und `llm-agent-radar` (verschachtelte Research-Orchestrierung) |
| `.claude/rules/` | `clients.md` — Beispiel für eine **path-scoped Rule**, die nur in bestimmten Ordnern greift |
| `demos/01-prompt-chaining/` | **Variante 1: Prompt Chaining.** Recherche → Draft → Polish: drei Agenten nacheinander, jeder bekommt nur das Ergebnis des vorherigen |
| `demos/02-nested-orchestration/` | **Verschachtelte Orchestrierung.** Ein Lead-Agent delegiert an mehrere Research-Worker plus eine Review-Stufe |

## Die Orchestrierungs-Muster im Überblick

1. **Prompt Chaining** — sequenzielle Schritte mit Checkpoints (siehe `demos/01`)
2. **Routing** — Input klassifizieren, an spezialisierten Pfad leiten
3. **Parallelization** — unabhängige Teilaufgaben gleichzeitig, oder mehrere Perspektiven auf dieselbe Aufgabe
4. **Orchestrator-Workers** — ein Lead zerlegt dynamisch und delegiert (das Muster hinter Claude Codes Subagenten)
5. **Evaluator-Optimizer** — ein Agent erzeugt, ein zweiter prüft kritisch

**Leitgedanke:** Start simple. Nur so viel Orchestrierung wie nötig, und Claude vieles davon selbst entscheiden lassen.

## Hinweis

Die Inhalte (auch der `clients/`-Ordner) sind reine **Demo-Platzhalter** für die Schulung, keine echten Daten.

---

Erstellt in den Live-Sessions mit 🤖 Claude Code · Beyond7
