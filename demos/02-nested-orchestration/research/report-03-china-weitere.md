# Weitere chinesische Anbieter — Zhipu GLM, Moonshot Kimi, MiniMax (Stand Juli 2026)

## Zhipu / Z.ai — GLM-5.2
- Release **13. Juni 2026**, offene Gewichte unter MIT-Lizenz.
- Coding-first, **1-Mio-Token-Kontext** (5x mehr als GLM-5.1), bis zu 131K Output-Tokens.
- Agentisch: repo-weite Softwareentwicklung, Plan/Code/Test/Loop in langlaufenden Agenten-Workflows. Nah an Claude Opus 4.8 im Agentic-Benchmark bei ~1/5 der Kosten; Platz 2 auf Code Arena.
- Alleinstellung: sehr grosser Kontext + offene Gewichte zu aggressivem Preis.

## Moonshot AI — Kimi K2.7-Code
- Release **12. Juni 2026** (Modified-MIT-Lizenz, Basis K2.6).
- MoE, 1 Billion Gesamtparameter / 32 Mrd. aktiv. +21,8 % auf Kimi Code Bench v2 ggue. K2.6, 30 % weniger Reasoning-Tokens.
- Agentisch: integriert in "Kimi Code" (eigener Terminal-Coding-Agent, Abo ab $19/Monat). Vorgaenger K2.6 mit Agent-Swarm (bis 300 Sub-Agenten, 4.000 koordinierte Schritte), 24/7-Hintergrundagenten.
- Alleinstellung: Token-Effizienz + eigenes Coding-Agent-Produkt nach Claude-Code-Vorbild.

## MiniMax — MiniMax M3
- Angekuendigt **1. Juni 2026**, HF-Release 7. Juni 2026, offene Gewichte.
- 428 Mrd. Gesamtparameter / 23 Mrd. aktiv (MoE), 1-Mio-Token-Kontext via "MiniMax Sparse Attention" (MSA), nativ multimodal (Bild/Video), Reasoning per Toggle.
- Agentisch: erstes offenes Modell, das Reasoning und Agenten-Faehigkeiten in einem Release vereint. Demo: 12h autonome Datensynthese, Training und Iteration fuer vier Basismodelle ohne menschliches Eingreifen. Preis $0,30/$1,20 pro Mio. Tokens.
- Alleinstellung: native Multimodalitaet + Selbst-Trainings-Autonomie.

## Quellen
- https://www.eigent.ai/blog/glm-5-2
- https://techsy.io/en/blog/glm-5-2
- https://docs.z.ai/release-notes/new-released
- https://www.marktechpost.com/2026/06/12/moonshot-ai-releases-kimi-k2-7-code-a-coding-model-reporting-21-8-on-kimi-code-bench-v2-over-k2-6/
- https://devops.com/moonshot-ais-kimi-k2-7-code-targets-token-efficiency-in-agentic-coding/
- https://huggingface.co/moonshotai/Kimi-K2.6
- https://github.com/moonshotai/kimi-k2
- https://www.minimax.io/blog/minimax-m3
- https://www.minimax.io/models/text/m3
- https://www.marktechpost.com/2026/06/01/minimax-releases-minimax-m3-with-msa-architecture-supporting-1m-token-context-native-multimodality-and-agentic-coding/
