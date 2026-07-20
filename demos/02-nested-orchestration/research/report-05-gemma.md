# Google Gemma — Neueste agentische Modelle (Stand Juli 2026)

## Neueste Modelle
- **Gemma 3** (Maerz 2025): Basis auf Gemini-2.0-Technologie; Function Calling, strukturierte Outputs, 128K-Kontext.
- **Gemma 3 270M** (2025): sehr kompaktes Modell fuer hyper-effiziente, spezialisierte Aufgaben.
- **FunctionGemma** (18. Dez. 2025): Feinabstimmung von Gemma 3 270M, spezialisiert auf Function Calling fuer On-Device-Agenten.
- **Gemma 4** (2. April 2026): aktuelles Flaggschiff, Groessen E2B, E4B, 26B-MoE und 31B-Dense.

## Agentische Faehigkeiten
- **FunctionGemma**: generiert strukturierte API-Calls, fasst Ergebnisse natuerlichsprachlich zusammen; Genauigkeit in Mobile-Actions-Tests von 58 % auf 85 % gesteigert. Arbeitet eigenstaendig oder als "Traffic Controller", der komplexe Anfragen an groessere Gemma-3-27B-Modelle weiterleitet.
- **Gemma 4**: native Unterstuetzung fuer Function Calling, JSON-Output, System-Instructions; verbessertes Multi-Step-Planning/Reasoning; tau2-bench (agentisches Tool-Use) 86,4 % beim 31B-Modell. Multimodal (Video/Bild/Audio), 140+ Sprachen, 128K-256K Kontext, Apache-2.0. Arena-AI-Leaderboard: 31B Platz #3, 26B Platz #6 unter offenen Modellen. Lauffaehig auf Android/Edge (z. B. 133 Tok/s auf Raspberry Pi 5).

## Alleinstellung
- Fokus auf "Agentic Skills" direkt auf dem Geraet — autonome, mehrstufige Aufgaben ohne Cloud-Anbindung.

## Quellen
- https://deepmind.google/en/models/gemma/gemma-3/
- https://blog.google/technology/developers/gemma-3/
- https://developers.googleblog.com/en/introducing-gemma-3-270m/
- https://blog.google/technology/developers/functiongemma/
- https://deepmind.google/models/gemma/gemma-4/
- https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/
- https://developers.googleblog.com/bring-state-of-the-art-agentic-skills-to-the-edge-with-gemma-4/
- https://android-developers.googleblog.com/2026/04/gemma-4-new-standard-for-local-agentic-intelligence.html
- https://ai.google.dev/gemma/docs/core/model_card_4
