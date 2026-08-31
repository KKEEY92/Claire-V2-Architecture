<div align="center">
  <h1>🎙️ Claire Architecture</h1>
  <p><b>Public architecture showcase — Claire V2 and Claire V2.5 are separate projects</b></p>
</div>

> 🔒 **Source code is private.** This repository is documentation only.
> © 2026 Kevin Kuck — All Rights Reserved. Demo / access on request.

## Executive Summary

Public architectural showcase for two proprietary voice-AI lines:

- **Claire V2** — container / cloud-capable companion (EmotionEngine, Memory 2.0, LiveKit).
- **Claire V2.5 Native Audio** — local-first native-audio line. See [CLAIRE_V25.md](./CLAIRE_V25.md).

They do not share a release train.

<a id="claire-v2-vs-claire-v25"></a>

## Claire V2 vs Claire V2.5

| | Claire V2 | Claire V2.5 Native Audio |
|---|---|---|
| Goal | Autonomous voice companion, container / cloud | Local-first native audio on device |
| Runtime | Docker / Linux agent | macOS + local backend, hybrid LLM |
| Source | private (`claire-v2`) | private (`claire-v2.5-native-audio`) |
| Public surface | this repo | this repo + `CLAIRE_V25.md` |

## System Architecture (V2)

```mermaid
graph TB
    subgraph CLIENT["Client"]
        UI["React / Vite Frontend"]
        MON["Live Monitor"]
    end
    subgraph EDGE["LiveKit"]
        ROOM["LiveKit Room / SFU"]
    end
    subgraph AGENT["Claire Agent"]
        SESS["AgentSession"]
        STT["STT"]
        LLM["LLM switch: Gemini or local"]
        TTS["TTS"]
        VAD["Silero VAD"]
        EE["EmotionEngine"]
        MEM["Memory 2.0 RAG"]
    end
    UI --> ROOM --> SESS
    SESS --> STT --> LLM --> TTS --> ROOM --> UI
    LLM --> EE
    LLM --> MEM
```

## Engineering Highlights

| Area | Note |
|---|---|
| EmotionEngine | Deterministic energy model, circadian baseline, negation-aware triggers |
| Persona OS | Static core + dynamic per-turn layers |
| Memory 2.0 | Drive-backed RAG, dedup, semantic recall |
| Voice pipeline | Streaming TTS, energy-coupled prosody |
| Hybrid LLM | `.env` switch cloud Gemini ⇄ local instruct model |

## Architect

Kevin Kuck — [LinkedIn](https://www.linkedin.com/in/kevin-kuck-it) · [kkeey.dev](https://kkeey.dev/)
