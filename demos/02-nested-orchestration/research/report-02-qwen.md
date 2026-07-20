# Qwen / Alibaba — Neueste agentische Modelle (Stand Juli 2026)

## Neueste Modelle
- **Qwen3-Coder-Next** (Feb. 2026): Hybrid-MoE, 80B Gesamt-/3B aktive Parameter (Gated DeltaNet + Gated Attention, 512 Experten), 256K native Kontextlaenge, FIM-Support.
- **Qwen3.6-35B-A3B** (16. April 2026): Sparse MoE.
- **Qwen3.6-27B** (22. April 2026): erstes dichtes 27B-Modell der Reihe.
- **Qwen3.7-Max** (20. Mai 2026, Alibaba Cloud Summit): aktuelles Flaggschiff-Agentenmodell, Kontext von 256K auf **1M Token** erweitert.

## Agentische Faehigkeiten
- **Qwen3-Coder-Next**: Long-Horizon Reasoning, komplexe Tool-Nutzung, Fehler-Recovery. SWE-bench Verified 70,6 %, TerminalBench 2 36,2 % — vergleichbar mit Modellen mit 10-20x mehr aktiven Parametern.
- **Qwen3.6**: "Thinking Preservation" (Reasoning-Kontext bleibt ueber Konversationen erhalten), MCPMark-Score 37 % (mehr als doppelt so gut bei MCP-Funktionsaufrufen wie Vorgaenger). 27B uebertrifft angeblich ein 397B-MoE bei Agentic-Coding-Benchmarks.
- **Qwen3.7-Max**: Demonstrierte 35-Stunden-Autonomiesession mit **1.158 Tool-Aufrufen** ohne menschliches Eingreifen. Artificial Analysis Intelligence Index 56,6 (Platz 5 weltweit).

## Alleinstellung
- Kleine Active-Parameter-Budgets (3B) liefern Frontier-nahe Agentic-Coding-Leistung; zunehmender Fokus auf sehr lange, autonome Multi-Step-Aufgaben statt reiner Chat-Faehigkeit.

## Quellen
- https://arxiv.org/pdf/2603.00729
- https://huggingface.co/Qwen/Qwen3-Coder-Next
- https://github.com/QwenLM/Qwen3.6
- https://huggingface.co/Qwen/Qwen3.6-35B-A3B
- https://www.marktechpost.com/2026/04/22/alibaba-qwen-team-releases-qwen3-6-27b-a-dense-open-weight-model-outperforming-397b-moe-on-agentic-coding-benchmarks/
- https://www.marktechpost.com/2026/05/21/qwen-introduces-qwen3-7-max-a-reasoning-agent-model-with-a-1m-token-context-window/
- https://github.com/QwenLM/Qwen3-Coder
- https://www.alibabagroup.com/en-US/document-1886524500057522176
