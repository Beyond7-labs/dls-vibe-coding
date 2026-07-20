# Anbieter-Liste für den LLM-Agent-Radar

Diese Liste steuert, **welche** Bereiche der Research-Radar abdeckt. Sie ist bewusst
ausgelagert, damit sie ohne Änderung der Prozedur (`SKILL.md`) leicht erweitert oder
angepasst werden kann.

**Regel:** Pro Eintrag wird genau **ein** `secure-researcher` (Research) und später genau
**ein** Reviewer gespawnt. Aktuell 5 Einträge → 5 Researcher, 5 Reviewer.
Wenn du Einträge hinzufügst/entfernst, skaliert der Skill automatisch mit.

| # | Slug | Bereich | Fokus |
|---|------|---------|-------|
| 01 | `deepseek` | **DeepSeek** | neueste V-/R-Modelle, Tool-Calling, API-Kompatibilität |
| 02 | `qwen` | **Qwen / Alibaba** | Qwen-Coder & Flaggschiff, Long-Horizon-Tool-Use |
| 03 | `china-weitere` | **Zhipu GLM, Moonshot Kimi, MiniMax** (gebündelt) | Coding-Agenten, Agent-Swarms, Kontextlänge |
| 04 | `mistral` | **Mistral** | Devstral/Coding, Reasoning, Remote/Cloud-Agenten |
| 05 | `gemma` | **Google Gemma** | offene Modelle, On-Device-Agentik, Function-Calling |

## Einheitlicher Prompt-Rahmen (für jeden Research-Subagenten)

> „Was sind die **neuesten Modelle** von **\<Bereich>** (Stand: \<heutiges Datum>)?
> Fokus auf **agentische Fähigkeiten** (Tool-Use, Coding-Agenten, autonome mehrstufige
> Aufgaben, Reasoning). Nenne Modellnamen, Release-Zeitraum, agentische Kern-Neuerungen
> und Alleinstellungsmerkmale. Max. ~250 Wörter, **mit Quellen-URLs**. Bevorzuge
> offizielle Quellen."

## Einheitlicher Prompt-Rahmen (für jeden Reviewer)

> „Lies die Datei `<Report-Pfad>` mit dem Read-Tool. Reviewe kritisch:
> (1) **Faktische Korrektheit** — stimmen Modellnamen, Release-Zeiträume, Benchmark-Zahlen?
> Prüfe die wichtigsten Behauptungen per Web-Gegencheck (bevorzugt offizielle Quellen).
> (2) **Quellen-Qualität** — offiziell vs. spekulativ?
> (3) **Plausibilität & Lücken** — wirkt etwas übertrieben/erfunden, fehlt Wichtiges?
> Gib ein **Gesamturteil** (solide / teils spekulativ / problematisch) plus 3–5 konkrete
> Findings mit Quellen-URLs. Max. ~250 Wörter."
