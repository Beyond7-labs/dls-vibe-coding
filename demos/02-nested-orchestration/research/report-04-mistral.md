# Mistral — Neueste agentische Modelle (Stand Juli 2026)

## Neueste Modelle
- **Devstral 2 & Devstral Small 2** (9. Dez. 2025): 123B- bzw. 24B-Parameter, spezialisiert auf autonome Software-Engineering-Aufgaben. Released mit **Mistral Vibe CLI** (nativer CLI-Agent).
- **Mistral Small 4** (16. Maerz 2026): Unified-Modell (119B MoE, 6,5B aktive Parameter), vereint Reasoning (vormals Magistral), Vision (vormals Pixtral) und agentisches Coding (vormals Devstral). Apache-2.0, 256K Kontext.
- **Mistral Medium 3.5 + Remote Agents in Vibe** (29. Apr. 2026): Flagship (128B dense) fuer Reasoning+Coding+Instruction-Following.

## Agentische Faehigkeiten
- **Devstral 2**: 72,2 % (123B) bzw. 68,0 % (Small 2) auf SWE-bench Verified — Spitzenwerte fuer Open-Weight. Bis 7x kosteneffizienter als Claude Sonnet, laeuft lokal (RTX 4090 / 32GB Mac). Vibe CLI fuer End-to-End-Code-Automatisierung.
- **Small 4**: konfigurierbarer "Reasoning Effort", 40 % schnellere Antwortzeiten, 3x Durchsatz vs. Small 3.
- **Medium 3.5**: 77,6 % SWE-Bench Verified. Kernneuerung: **cloudbasierte, mehrstuendige, parallel laufende Agenten** (GitHub-PRs, Linear/Jira-Issues, Sentry-Incidents), "Teleport" von lokaler CLI in die Cloud, menschliche Freigabe fuer sensible Aktionen; neuer "Work Mode" in Le Chat.

## Alleinstellung
- Starke Open-Weight-Strategie bei Top-Coding-Benchmarks (Apache 2.0), Konsolidierung mehrerer Faehigkeiten in einem Modell (Small 4), native Cloud-Agent-Infrastruktur mit Enterprise-Tool-Integrationen (Medium 3.5/Vibe) als Antwort auf Claude Code / Codex CLI.

## Quellen
- https://mistral.ai/news/devstral-2-vibe-cli/
- https://mistral.ai/news/devstral/
- https://mistral.ai/news/mistral-small-4/
- https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03
- https://mistral.ai/news/vibe-remote-agents-mistral-medium-3-5/
- https://mistral.ai/news/
- https://docs.mistral.ai/getting-started/changelog
- https://www.marktechpost.com/2026/05/02/mistral-ai-launches-remote-agents-in-vibe-and-mistral-medium-3-5-with-77-6-swe-bench-verified-score/
- https://venturebeat.com/ai/mistral-launches-powerful-devstral-2-coding-model-including-open-source
- https://venturebeat.com/technology/mistrals-small-4-consolidates-reasoning-vision-and-coding-into-one-model-at
