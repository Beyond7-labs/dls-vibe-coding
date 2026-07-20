# Review: report-05-gemma.md

## Gesamturteil
**Teils spekulativ** — Kernfakten stimmen, aber eine zentrale Benchmark-Zahl ist falsch/überhöht, und mehrere Werte stammen aus inoffiziellen Quellen mit widersprüchlichen Angaben.

## Findings
1. **Falsche Tau2-Bench-Zahl**: Report nennt 86,4 % für Gemma 4 31B. Das offizielle Model Card listet 76,9 % für 31B (26B A4B: 68,2 %, E4B: 42,2 %, E2B: 24,5 %). Die 86,4 % taucht nur in einem Medium-Blogpost auf — klar spekulativ/falsch übernommen.
2. **Raspberry-Pi-5-Speed unplausibel**: "133 Tok/s" ist stark überhöht. Reale Benchmarks berichten 7,6–12 Tok/s für E2B auf Pi 5. Der Wert deckt sich mit keiner gefundenen Quelle — vermutlich Fabrikation oder Zahlendreher.
3. **Basisdaten korrekt**: Gemma 3 (12. März 2025, 128K-Kontext, Function Calling); FunctionGemma (Dez. 2025, 58→85 % Mobile-Actions-Genauigkeit, 270M Basis); Gemma 4 (2. April 2026, E2B/E4B/26B-MoE/31B-Dense, 256K-Kontext, Apache 2.0, Arena-Rank #3/#6) — alle bestätigt via offizielle Google-Quellen.
4. **Quellenqualität**: Die gelisteten Quellen sind durchweg offiziell (Google/DeepMind). Problem: die falsche Benchmarkzahl stammt offenbar aus einer nicht zitierten Drittquelle, nicht aus den gelisteten offiziellen Quellen.

## Quellen
- https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/
- https://ai.google.dev/gemma/docs/core/model_card_4
- https://blog.google/technology/developers/functiongemma/
- https://simonwillison.net/2025/Mar/12/gemma-3/

## Prompt-Injection-Hinweis
Keine Prompt-Injection-Versuche in den Suchergebnissen festgestellt.
