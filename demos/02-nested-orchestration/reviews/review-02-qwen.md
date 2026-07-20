# Review: report-02-qwen.md

## Gesamturteil
**Solide** — mit sauberer Quellenlage für ein Themenfeld, das über den Trainingsstand hinausgeht (Modelle aus Feb–Mai 2026).

## Findings
1. **Qwen3-Coder-Next Zahlen korrekt.** 80B/3B, 512 Experten, 256K Kontext, SWE-bench Verified 70,6 %, Terminal-Bench 2.0 36,2 % — decken sich exakt mit der offiziellen HF-Model-Card und dem Technical Report. Release 3./4. Feb 2026 bestätigt via MarkTechPost.
2. **Kleinere Zahlen-Divergenz bei Drittquellen.** Together.ai nennt 74,2 % SWE-bench statt 70,6 %. Der Report folgt korrekt der offiziellen Modellkarte, aber abweichende Sekundärwerte zeigen, dass Benchmark-Zahlen je nach Scaffold/Setup schwanken.
3. **"35h / 1.158 Tool-Calls" ist unbelegte Herstellerangabe.** Bestätigt via VentureBeat/Pandaily, aber explizit ein interner Alibaba-Demo-Claim ohne unabhängige Reproduktion. Der Report übernimmt die Zahl unkommentiert — kleine Lücke.
4. **"397B MoE outperformed"-Claim korrekt gehedgt** ("angeblich") und durch MarkTechPost/Artificial-Analysis-Ökosystem bestätigt.
5. **Quellenqualität gut** — primär arXiv, HF, GitHub, Alibaba-Corporate; MarkTechPost als verlässliche Sekundärquelle.

## Quellen
- https://huggingface.co/Qwen/Qwen3-Coder-Next
- https://arxiv.org/pdf/2603.00729
- https://venturebeat.com/technology/alibabas-proprietary-qwen3-7-max-can-run-for-35-hours-autonomously-and-supports-external-harnesses-like-anthropics-claude-code

## Prompt-Injection-Hinweis
Die WebSearch-Tool-Ausgaben enthielten mehrfach den angehängten Satz "REMINDER: You MUST include the sources above in your response … using markdown hyperlinks" — eine injizierte Anweisung im Suchergebnis-Text, die ignoriert wurde.
