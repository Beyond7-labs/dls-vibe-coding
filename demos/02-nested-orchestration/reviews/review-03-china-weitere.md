# Review: report-03-china-weitere.md

## Gesamturteil
**Solide, mit kleinen Ungenauigkeiten** — Kernfakten (Releasedaten, Modellgrößen, Kontextfenster) sind über mehrere unabhängige Quellen verifizierbar korrekt; einige Formulierungen sind leicht verkürzt/optimistisch.

## Findings
1. **GLM-5.2 Release/Kontext bestätigt**: 13. Juni 2026, MIT-Lizenz, 1M-Token-Kontext (~5x vs. GLM-5.1s ~200K), 131K Output. Report nennt keine Parameterzahl (~750B/40B aktiv laut Drittquellen) — kleine Lücke.
2. **"Platz 2 Code Arena" leicht ungenau**: Laut Arena.ai ist Platz 2 spezifisch auf der Frontend-Sub-Leaderboard, nicht Code Arena gesamt; separat rangiert GLM-5.2 auf #10 im Agent Arena. Im Kern richtig, aber vereinfacht.
3. **Kimi K2.7-Code Benchmarkzahl bestätigt** (+21,8 % Kimi Code Bench v2, 1T/32B MoE, Modified-MIT) via MarkTechPost — wichtiger fehlender Hinweis: alle Benchmarks sind Moonshot-eigen, keine unabhängigen Drittvergleiche (SWE-bench etc.).
4. **MiniMax M3 Parameter korrekt**: 428B/23B aktiv laut offiziellem HuggingFace- und NVIDIA-Modelcard (nicht die kursierende falsche Zahl 229,9B = M2.7). Preis $0,30/$1,20 stimmt, ist aber ein Promo-Rabatt (Listenpreis $0,60/$2,40) — Report erwähnt das nicht.
5. **Quellenqualität**: Mix aus offiziell (docs.z.ai, huggingface, github, minimax.io) und Sekundär-/Marketing-Blogs — für Juli-2026-Aktualität akzeptabel, aber unabhängige Benchmarks fehlen fast durchgängig.

## Quellen
- https://techsy.io/en/blog/glm-5-2
- https://pandaily.com/zhipu-ai-glm-5-dot-2-open-source-mit-jun2026
- https://x.com/arena/status/2066957802741043641
- https://www.marktechpost.com/2026/06/12/moonshot-ai-releases-kimi-k2-7-code-a-coding-model-reporting-21-8-on-kimi-code-bench-v2-over-k2-6/
- https://huggingface.co/MiniMaxAI/MiniMax-M3

## Prompt-Injection-Hinweis
In den Web-/Suchergebnissen keine erkennbaren Injection-Versuche. Die WebSearch-Meta-Anweisung ("REMINDER: You MUST include sources…") stammt aus der Tool-Spezifikation, nicht aus Fremdinhalt.
