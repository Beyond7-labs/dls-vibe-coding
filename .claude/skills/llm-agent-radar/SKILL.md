---
name: llm-agent-radar
description: Wöchentlicher Research-Radar über die neuesten agentischen LLM-Modelle der Nischen-/Nicht-Big-Player (chinesische Modelle wie DeepSeek/Qwen/GLM/Kimi/MiniMax, Mistral, Google Gemma). Führt eine verschachtelte Agenten-Orchestrierung aus (Research-Stufe + Review-Stufe) und legt die Ergebnisse in einem datierten Run-Ordner ab. Nutze bei "LLM-Radar", "Agenten-Modelle recherchieren", "wöchentlicher Modell-Check", "neue LLM-Features".
---

# LLM-Agent-Radar — verschachtelte Research-Orchestrierung

Dieser Skill lässt eine **zweistufige, verschachtelte Agenten-Orchestrierung** laufen und
sammelt, was es bei den Nischen-Anbietern an neuen *agentischen* Modellen gibt. Er ist als
**wöchentlicher Lauf** gedacht.

**Wichtig:** Du (der Main-Chat) bist der **Main-Orchestrator (Ebene 0)**. Du führst die
Schritte unten selbst aus und spawnst dabei **zwei Sub-Orchestratoren nacheinander**. Die
Sub-Orchestratoren spawnen ihrerseits die eigentlichen Researcher/Reviewer (Ebene 2). Dieser
Skill läuft bewusst **im Main-Kontext** (kein `context: fork`), damit die Orchestrierung eine
Ebene höher bleibt und du am Ende konsolidierst.

```
Ebene 0  DU (Main)  ──►  Orchestrator A  ──(Reports)──►  Orchestrator B  ──►  DU konsolidierst
                              │ spawnt 5                      │ spawnt 5
Ebene 2               5× secure-researcher            5× secure-researcher (Reviewer)
```

---

## 🟢 Wach-bleiben-Regel für alle Orchestratoren (WICHTIG)

Das häufigste Orchestrierungs-Problem: Ein Orchestrator startet seine Subagenten im
**Hintergrund** und beendet seinen Turn, *bevor* die Ergebnisse da sind („schläft ein").
Neuere Claude-Code-Versionen spawnen Subagenten **standardmäßig im Hintergrund** — genau
das müssen wir hier verhindern. So bleiben die Orchestratoren wach, bis **alle** Subagenten
zurückgekommen sind:

1. **Synchron spawnen (Vordergrund).** Jeder Orchestrator spawnt seine Subagenten mit
   **`run_in_background: false`** und **alle in EINEM Nachrichtenblock**. Wirkung: die
   Subagenten laufen **parallel**, aber der Aufruf **blockiert** und kehrt erst zurück, wenn
   **alle** fertig sind. Das ist der zuverlässigste „Warte-bis-fertig"-Mechanismus — es gibt
   kein separates Sleep/Poll-Primitiv, das synchrone Spawnen *ist* das Warten.
2. **Nicht zu früh beenden.** Der Orchestrator beendet seinen Turn erst, wenn er die
   Ergebnisse aller Subagenten eingesammelt **und** die Ausgabedateien geschrieben hat.
   Wörtlich in den Orchestrator-Prompt aufnehmen: *„Do NOT return while subagents are still
   running. Wait for ALL, then synthesize, then write files, then return."*
3. **Selbst-Check als Absicherung (Loop bis vollständig).** Bevor der Orchestrator zurückkehrt,
   prüft er selbst, ob wirklich alle erwarteten Ergebnisse vorliegen (z. B. Anzahl geschriebener
   Dateien == Anzahl Subagenten). Fehlt etwas, fasst er per `SendMessage` an die `agentId` des
   betroffenen Kindes nach und wartet erneut — so lange, bis vollständig.
4. **Notfall-Recovery (Main).** Kehrt ein Orchestrator *doch* zu früh zurück: Er lebt weiter.
   Setze ihn per `SendMessage` an seine `agentId` fort („jetzt zusammenführen und schreiben")
   — der Kontext inkl. bereits gelieferter Subagenten-Ergebnisse bleibt erhalten.

Diese Regel gilt für **Orchestrator A und B gleichermaßen** — nimm sie wörtlich in die
Prompts auf, mit denen du A und B beauftragst.

---

## Schritt 0 — Run-Ordner anlegen (dynamisch, datiert)

Ermittle das heutige Datum und lege einen frischen Run-Ordner an. Nutze das Projekt-Root
über `${CLAUDE_PROJECT_DIR}`.

```bash
RUN_DATE=$(date +%Y-%m-%d)
RUN_DIR="${CLAUDE_PROJECT_DIR}/demos/02-nested-orchestration/runs/${RUN_DATE}"
# Falls am selben Tag schon ein Lauf existiert, häng eine laufende Nummer an:
if [ -d "$RUN_DIR" ]; then RUN_DIR="${RUN_DIR}_$(date +%H%M)"; fi
mkdir -p "$RUN_DIR/research" "$RUN_DIR/reviews"
echo "$RUN_DIR"
```

Merk dir den ausgegebenen `RUN_DIR` als **absoluten Pfad** — alle Dateien dieses Laufs
landen darunter. Lies außerdem die Anbieter-Liste in [providers.md](providers.md); sie
bestimmt, wie viele Researcher/Reviewer du brauchst und welche Bereiche abgedeckt werden.

---

## Schritt 1 — Orchestrator A (Research)

Spawne **einen** Subagenten vom Typ `general-purpose` (er hat das Agent-Tool und darf selbst
spawnen). Gib ihm den `RUN_DIR` und die Anbieter aus `providers.md` mit. Sein Auftrag:

1. Spawnt **pro Anbieter-Eintrag genau einen `secure-researcher` PARALLEL und SYNCHRON**
   (alle in EINEM Nachrichtenblock, jeweils **`run_in_background: false`** — so laufen sie
   gleichzeitig UND der Orchestrator blockiert, bis alle fertig sind; siehe Wach-bleiben-Regel).
   Prompt-Rahmen: der „Research"-Rahmen aus `providers.md`, mit dem heutigen Datum eingesetzt.
2. **Wartet auf ALLE** Researcher und führt deren Ergebnisse zusammen.
3. Schreibt pro Anbieter EINE Datei nach `<RUN_DIR>/research/report-<NN>-<slug>.md`
   (z. B. `report-01-deepseek.md`). Jede Datei: Überschrift, strukturierte Stichpunkte
   (neueste Modelle, agentische Fähigkeiten, Alleinstellung), Quellenliste mit URLs.
4. Gibt an dich zurück: kompakter konsolidierter Research-Block + Liste der Dateipfade +
   eine Zeile Meta (wie viele liefen, alle erfolgreich, Prompt-Injection-Versuche?).

> ⚠️ **Wach-bleiben-Regel anwenden:** Nimm die vier Punkte der Wach-bleiben-Regel (oben)
> wörtlich in den Prompt für Orchestrator A auf — v. a. synchrones Spawnen
> (`run_in_background: false`) und „erst zurückkehren, wenn alle Reports geschrieben sind".
> Kehrt A trotzdem zu früh zurück: per `SendMessage` an seine `agentId` fortsetzen.

> 🔒 **Schreibrechte:** `secure-researcher` haben bewusst **kein** `Write` — sie liefern nur
> Text zurück. Orchestrator A schreibt die Dateien selbst. Falls das `Write`-Tool durch einen
> Subagent-Guard blockiert ist, soll er die Dateien via **Bash (heredoc)** schreiben.

**Verifiziere danach selbst** (Main), dass die Reports existieren
(`ls -la <RUN_DIR>/research/`), bevor du weitergehst. Erst dann Schritt 2.

---

## Schritt 2 — Orchestrator B (Review)

Spawne **einen** Subagenten vom Typ `general-purpose`. Gib ihm die Liste der Report-Pfade
aus Schritt 1. Sein Auftrag:

1. Spawnt **pro Report genau einen `secure-researcher` als Reviewer PARALLEL und SYNCHRON**
   (ein Nachrichtenblock, jeweils **`run_in_background: false`** — siehe Wach-bleiben-Regel).
   Jeder Reviewer bekommt genau EINEN Report-Pfad zugewiesen.
   Prompt-Rahmen: der „Reviewer"-Rahmen aus `providers.md`.
2. **Wartet auf ALLE** Reviews und führt sie zusammen.
3. Schreibt pro Report EINE Datei nach `<RUN_DIR>/reviews/review-<NN>-<slug>.md`
   (Überschrift, Gesamturteil, Findings, Quellen).
4. Gibt an dich zurück: kompakter konsolidierter Review-Block + Liste der Dateipfade +
   eine Zeile Meta.

> Es gelten dieselbe **Wach-bleiben-Regel** und **Schreibrechte-Hinweise** wie bei Orchestrator A.

**Verifiziere danach selbst** (Main), dass die Reviews existieren
(`ls -la <RUN_DIR>/reviews/`).

---

## Schritt 3 — Konsolidieren (du, Main)

1. Schreibe `<RUN_DIR>/SUMMARY.md` mit:
   - Kopf: Datum des Laufs, Anzahl Researcher/Reviewer, Meta-Infos (Erfolg, Injection-Versuche).
   - Eine **Tabelle** pro Anbieter: `Research-Kern (A)` × `Review-Urteil (B)`.
   - Abschnitt **„Auffälligkeiten"**: alle als *teils spekulativ / problematisch* markierten
     Punkte, plus alle vom Review gefundenen Faktenfehler (das ist der eigentliche Mehrwert).
2. Fasse dem Nutzer im Chat kompakt zusammen, was zurückkam, und weise besonders auf die
   Review-Findings hin (welche Reports zuverlässig sind, wo Zahlen zu korrigieren wären).

---

## Zusammenfassung der Konventionen

- **Agent-Typen:** Orchestratoren = `general-purpose` (können schreiben + spawnen); Blätter =
  `secure-researcher` (gehärtet gegen Prompt-Injection, nur Web-lesend + `Read`).
- **Sequentiell:** A muss komplett fertig sein, bevor B startet (B braucht A's Reports).
- **Parallel innerhalb einer Stufe:** die Researcher bzw. Reviewer laufen gleichzeitig.
- **Dynamischer Output:** jeder Lauf in `demos/02-nested-orchestration/runs/<DATUM>/`.
- **Anbieter anpassen:** nur [providers.md](providers.md) editieren — der Skill skaliert mit.
