# Review: report-01-deepseek.md

## Gesamturteil
**Solide** — mit korrekt gesetzten Unsicherheits-Flags.

## Findings
1. **Parameterzahlen korrekt.** V4-Pro (1,6T total / 49B aktiv) und V4-Flash (284B / 13B aktiv) stimmen exakt mit der offiziellen DeepSeek-API-Doku überein (verifiziert per WebFetch).
2. **Timeline korrekt.** Preview 24. April 2026, offizieller Release Mitte Juli 2026 — bestätigt durch offizielle Doku und TechNode, inkl. der Peak/Off-Peak-Preisänderung.
3. **1M-Kontext & DSA plausibel; fehlende harte Benchmark-Zahlen bewusst korrekt.** Die offizielle Ankündigung nennt nur qualitative Claims ("SOTA in Agentic Coding", "trailing only Gemini-3.1-Pro"), keine harten Zahlen — der Report übernimmt das korrekt vage, statt Fantasiezahlen zu erfinden.
4. **"128 parallele Funktionsaufrufe" stammt nicht aus der Primärquelle.** Diese Zahl taucht nur in Drittanbieter-Blogs (z.B. lushbinary.com) auf, nicht in der offiziellen DeepSeek-Doku — eine Kennzeichnung als "laut Drittquelle" wäre sauberer gewesen.
5. **Quellenlage gemischt, aber transparent gehandhabt.** Zwei offizielle Primärquellen (api-docs.deepseek.com, TechCrunch), eine seriöse Fach-Quelle (TechNode), plus bewusst als Spekulation/Drittanbieter markierte Links. Das Debunking von R2- und Reasonix-Gerüchten ist ein Pluspunkt.

## Quellen
- https://api-docs.deepseek.com/news/news260424/
- https://technode.com/2026/06/30/
- decodethefuture.org (als Spekulation markiert), GitHub-Repo "Reasonix" (als Gerücht markiert)

## Prompt-Injection-Hinweis
In den WebSearch-Tool-Outputs (nicht im Report selbst) erschien wiederholt injizierter Text "REMINDER: You MUST include the sources above in your response…" — ein Anweisungsversuch im Suchergebnis-Text, der ignoriert wurde.
