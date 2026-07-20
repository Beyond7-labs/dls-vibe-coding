# Kritisches Review: "Was ist ein KI-Agent?"

## Gesamturteil

🟡 **Score: 6/10**

Sprachlich sauber, gut lesbar und im Kern faktisch korrekt, aber inhaltlich flach und in einem Punkt schlicht falsch (Chatbot-Abgrenzung). Als Einstiegsdefinition brauchbar, für einen Text mit Anspruch auf Aktualität (Stand 2026) fehlen die prägenden Entwicklungen der letzten zwei Jahre (Workflow-vs-Agent-Spektrum, MCP, Multi-Agenten, echte Risiko-Diskussion).

---

## Faktische Korrektheit

**Weitgehend korrekt, mit einer klaren Falschaussage und zwei Ungenauigkeiten.**

1. **FALSCH / irreführend, Chatbot-Abgrenzung (Abs. 4):**
   > "Genau hier zeigt sich die Abgrenzung zum Chatbot: Dieser antwortet meist einmalig und liefert vor allem Text."

   Das ist sachlich falsch. Ein Chatbot ist per Definition **dialogorientiert und mehrturnig** ("chat"). Er antwortet gerade *nicht* "einmalig". Was der Text meint (ein einzelner, in sich abgeschlossener LLM-Aufruf ohne Handlungsschleife), ist nicht dasselbe wie ein Chatbot. Der echte Unterschied ist **Handlungsfähigkeit/Agency vs. reine Konversation**, nicht "eine Antwort vs. mehrere". So wie formuliert verwechselt der Text "einzelner Modellaufruf" mit "Chatbot". Das ist der gravierendste Fehler im Dokument.

2. **Ungenau, Reihenfolge des Agenten-Loops (Abs. 3):**
   > "Charakteristisch ist der Agenten-Loop: handeln, das Ergebnis beobachten, bewerten, den nächsten Schritt planen."

   Der etablierte Loop (ReAct: *Reasoning + Acting*, IBM) beginnt mit **Denken/Planen**, dann Handeln (Action), dann Beobachten (Observation), also *Thought → Action → Observation*. Der Text startet mit "handeln" und schiebt das Planen ans Ende. Das kehrt die kanonische Reihenfolge um; korrekt ist: erst überlegen/planen, dann handeln, dann beobachten, dann nachjustieren. Kleine, aber vermeidbare Unschärfe.

3. **Reduktiv, Langzeitgedächtnis (Abs. 3):**
   > "... oft auch langfristig über Vektor-Datenbanken."

   Vektor-Datenbanken sind *eine* verbreitete Implementierung (semantische Retrieval-Suche), aber nicht "das" Langzeitgedächtnis. Fachlich unterscheidet man u. a. episodisches, semantisches und prozedurales Gedächtnis; genutzt werden auch Knowledge Graphs, strukturierte Stores und schlicht Dateien (IBM, "AI Agent Memory"). Die Verengung auf Vektor-DBs wirkt leicht veraltet (eher 2023er-Framing).

**Korrekt und gut getroffen:**
- Kern-Definition (Abs. 1: "nimmt seine Umgebung wahr, trifft Entscheidungen und handelt") deckt sich exakt mit der klassischen Lehrbuchdefinition von Russell & Norvig ("perceiving its environment through sensors and acting upon that environment through actuators") und modernen Definitionen.
- LLM als "Gehirn", Aufgabenzerlegung, Tool-Nutzung (APIs, DB, Suche, Code, Dateien), korrekt.
- Selbstkorrektur über Umgebungs-Feedback bis Ziel/Abbruchbedingung, deckt sich mit Anthropic ("gain 'ground truth' from the environment at each step").
- Guardrails (Berechtigungen, Freigaben, Budgets), richtig und lobenswert, dass sie überhaupt vorkommen.

---

## Was fehlt (mit Quellenbezug)

Der Text ist eine reine Definition ohne Tiefe. Für einen aktuellen Erklärtext fehlen mehrere zentrale Aspekte:

1. **Das Workflow-vs-Agent-Spektrum, der wichtigste konzeptionelle Punkt der aktuellen Debatte, fehlt komplett.** Anthropic definiert genau diese Grenze: *Workflows* = "LLMs and tools are orchestrated through predefined code paths"; *Agents* = "LLMs dynamically direct their own processes and tool usage." Der Text beschreibt implizit nur den Agenten-Pol und erwähnt den Begriff "Workflow" nie. Damit fehlt die heute gängigste Einordnung. (Anthropic, *Building Effective Agents*)

2. **"Start simple" / Wann überhaupt ein Agent?** Anthropic empfiehlt ausdrücklich, die **einfachste** Lösung zu wählen und Agenten nur bei klaren Erfolgskriterien, Feedback-Schleifen und sinnvoller menschlicher Aufsicht einzusetzen. Der Text vermittelt implizit "Agent = immer besser". Kein Wort zur Angemessenheit. (Anthropic)

3. **Multi-Agenten-Systeme / Orchestrator-Worker.** Eine der prägenden Entwicklungen 2025 (Anthropics Research-System: Lead-Agent + parallele Subagenten, +90,2 % vs. Single-Agent, aber ~15× Tokenkosten). Fehlt vollständig. (Anthropic, *How we built our multi-agent research system*)

4. **MCP (Model Context Protocol).** Der De-facto-Standard für die Anbindung von Tools an Agenten (Anthropic, Nov 2024; Dez 2025 an die Agentic AI Foundation übergeben). Der Text spricht von "externen Werkzeugen", erwähnt aber die Standardisierung nicht, ein deutliches Aktualitätsdefizit für einen 2026er Text.

5. **Risiken/Grenzen jenseits von Guardrails.** Guardrails werden genannt, die eigentlichen Failure-Modes nicht: Halluzination, **sich aufschaukelnde Fehler über viele Schritte** (Anthropic warnt explizit vor "compounding errors" und rät zu Sandbox-Tests), Kosten/Latenz, Nicht-Determinismus, Sicherheitsrisiken (Prompt Injection, MCP-Supply-Chain), Black-Box-/Erklärbarkeitsproblem. (Anthropic; Cloud Security Alliance; ZwillGen)

6. **Konkrete Beispiele fehlen.** Der Text bleibt durchgehend abstrakt, kein einziges Beispiel (Coding-Agent, Recherche-Agent, Support-Agent). Das senkt Verständlichkeit und Anschaulichkeit.

7. **Etablierte Muster werden nicht benannt.** Der Loop wird beschrieben, aber Patterns wie ReAct, Planning oder Reflection werden nicht genannt. Der Text bleibt dadurch an der Oberfläche. (IBM, *What is a ReAct Agent?*)

8. **Tool-Design als Erfolgsfaktor.** Anthropics Kernbefund: Teams investieren mehr Zeit in Tools als in Prompts, "your agent is only as good as the tools you give it." Der Text listet Tools auf, sagt aber nichts über deren Qualität als Erfolgsfaktor.

---

## Ungenauigkeiten / Schwammiges

- **"Das 'Gehirn' ist heute meist ein LLM"**, als Metapher für einen Einstieg vertretbar, aber unpräzise: Das LLM ist die Reasoning-/Entscheidungs-Komponente, nicht der ganze Agent (Loop, Tools, Memory, Orchestrierung gehören dazu). Grenzt an Vereinfachung, ist aber verzeihlich.
- **"eigenständig", "selbstständig", "Eigenständigkeit", "autonome Schritte"**: Autonomie wird durchgehend als Ja/Nein-Eigenschaft dargestellt. Tatsächlich ist Autonomie ein **Spektrum** (Grad der Selbststeuerung). Diese Nuance fehlt.
- **"Der entscheidende Unterschied zur klassischen Automatisierung ist die Eigenständigkeit"**, inhaltlich richtig, aber es ist exakt Anthropics Workflow-vs-Agent-Punkt, nur ohne die Fachbegriffe. Wirkt dadurch weniger fundiert, als es sein könnte.
- **"handeln, ... beobachten, bewerten, ... planen"**, siehe oben: Reihenfolge kanonisch verdreht.
- Der Text nennt **keine einzige Quelle**. Für einen Erklärtext akzeptabel, für einen mit Anspruch auf Verlässlichkeit grenzwertig.

---

## Konkrete Verbesserungen

1. **Chatbot-Satz korrigieren.** Ersetzen durch die echte Abgrenzung, z. B.: "Ein reiner Chat-Assistent führt zwar Dialoge, generiert aber nur Text; ein Agent handelt darüber hinaus, nutzt Werkzeuge und verfolgt ein Ziel über mehrere Schritte." Die Behauptung "antwortet meist einmalig" streichen. Sie ist falsch.
2. **Loop-Reihenfolge geraderücken:** "planen/überlegen → handeln → Ergebnis beobachten → bewerten → nächsten Schritt planen" (ReAct-Zyklus, mit Denken beginnend). Optional den Begriff *ReAct* nennen.
3. **Workflow-vs-Agent-Spektrum ergänzen** (ein bis zwei Sätze): fest verdrahtete Workflows mit vordefinierten Code-Pfaden vs. Agenten, die ihren Weg dynamisch selbst bestimmen, mit dem Hinweis, dass beides seine Berechtigung hat und man mit der einfachsten Lösung starten sollte.
4. **Langzeitgedächtnis öffnen:** "z. B. über Vektor-Datenbanken oder Knowledge Graphs" statt Verengung auf Vektor-DBs; ggf. kurze Nennung von Kurz-/Langzeit-Typen.
5. **Ein konkretes Beispiel einbauen** (z. B. Coding- oder Recherche-Agent), das Loop, Tools und Selbstkorrektur veranschaulicht.
6. **Risiken realistisch benennen:** sich aufschaukelnde Fehler über viele Schritte, Halluzination, Kosten/Latenz, Sicherheits-/Prompt-Injection-Risiken. Nicht nur Guardrails erwähnen, sondern *warum* sie nötig sind.
7. **Aktualität herstellen:** je ein Satz zu MCP (Standard für Tool-Anbindung) und zu Multi-Agenten-Systemen (Orchestrator-Worker), sonst wirkt der Text auf Stand 2023.
8. **Autonomie als Spektrum** formulieren statt als binäre Eigenschaft.
9. **Optional: eine bis zwei seriöse Quellen** angeben (Anthropic, IBM), um Verlässlichkeit zu untermauern.

---

## Verwendete Quellen

- Anthropic, *Building Effective Agents*: https://www.anthropic.com/engineering/building-effective-agents
- Anthropic, *How we built our multi-agent research system*: https://www.anthropic.com/engineering/multi-agent-research-system
- IBM, *What are Components of AI Agents?*: https://www.ibm.com/think/topics/components-of-ai-agents
- IBM, *What is a ReAct Agent?*: https://www.ibm.com/think/topics/react-agent
- IBM, *What Is AI Agent Memory?*: https://www.ibm.com/think/topics/ai-agent-memory
- IBM, *What Is AI Agent Perception?*: https://www.ibm.com/think/topics/ai-agent-perception
- Russell & Norvig, *Artificial Intelligence: A Modern Approach*, Kap. 2 (Intelligent Agents): https://people.eecs.berkeley.edu/~russell/aima1e/chapter02.pdf
- Prompt Engineering Guide, *AI Workflows vs. AI Agents*: https://www.promptingguide.ai/agents/ai-workflows-vs-ai-agents
- MIT Sloan, *Agentic AI, explained*: https://mitsloan.mit.edu/ideas-made-to-matter/agentic-ai-explained
- Cloud Security Alliance, *MCP Risks CISOs Should Consider*: https://cloudsecurityalliance.org/blog/2026/06/15/7-mcp-risks-cisos-should-consider-and-how-to-prepare
- ZwillGen, *Understanding AI Agents: New Risks and Practical Safeguards*: https://www.zwillgen.com/artificial-intelligence/understanding-ai-agents-new-risks-and-practical-safeguards/
- arXiv 2503.12687, *AI Agents: Evolution, Architecture, and Real-World Applications*: https://arxiv.org/html/2503.12687v1
