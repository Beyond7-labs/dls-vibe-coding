# DeepSeek — Neueste agentische Modelle (Stand Juli 2026)

## Neueste Modelle
- **DeepSeek-V4-Serie** — Preview seit 24. April 2026, offizieller Release fuer Mitte Juli 2026 angekuendigt. Open-Weight (MIT-Lizenz) auf Hugging Face.
  - **DeepSeek-V4-Pro**: ~1,6 Billionen Gesamtparameter, ~49B aktive Parameter (MoE), Premium-Tier.
  - **DeepSeek-V4-Flash**: ~284 Mrd. Gesamtparameter, ~13B aktive Parameter, schnell/guenstig fuer hohes Volumen.
- Beide Modelle: 1M Token Kontextfenster.
- Hinweis: Ein offiziell bestaetigtes "R2" existiert weiterhin nicht (nur Spekulation). "DeepSeek Reasonix" ist KEIN DeepSeek-Modell, sondern ein Drittanbieter-Coding-Agent, der die DeepSeek-API nutzt.

## Agentische Faehigkeiten
- Natives Tool-/Function-Calling; V4-Pro unterstuetzt bis zu **128 parallele Funktionsaufrufe**.
- Dual-Modus "Thinking" / "Non-Thinking" fuer flexibles Reasoning je Aufgabe.
- API-Endpunkte OpenAI-ChatCompletions- UND Anthropic-kompatibel -> direkte Integration in Claude Code, OpenCode u. a.
- **DeepSeek Sparse Attention (DSA)** fuer lange Agenten-Loops bei reduziertem Compute/Memory.
- Laut DeepSeek "Open-Source SOTA in Agentic Coding Benchmarks" (V4-Pro); treibt bereits interne Coding-Agenten an.

## Alleinstellung
- Kombination aus 1M-Kontext, guenstiger Sparse-Attention-Architektur und nativer Multi-Tool-Parallelitaet, speziell fuer lange, mehrstufige Agenten-Sessions.

## Quellen
- https://api-docs.deepseek.com/news/news260424/
- https://technode.com/2026/06/30/deepseek-to-launch-v4-in-mid-july-with-new-peak-time-api-pricing/
- https://techcrunch.com/2026/04/24/deepseek-previews-new-ai-model-that-closes-the-gap-with-frontier-models/
- https://api-docs.deepseek.com/guides/coding_agents/
- https://decodethefuture.org/en/deepseek-r2-explained/
- https://github.com/esengine/deepseek-reasonix
