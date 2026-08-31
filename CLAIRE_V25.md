# Claire V2.5 Native Audio (Architecture)

Public architecture notes for a **separate** local-first project.
Not a release of Claire V2. Source stays private.

## What it is

Local-first full-duplex voice agent: LiveKit 2.x, Silero VAD, EmotionEngine v2, hybrid LLM (Gemini or LM Studio), Drive RAG. Designed to run on-device. Cloud paths exist as fallback, not as the product identity.

## What it is not

- Not Claire V2 with a version bump
- Not the Docker/cloud companion line
- Not an open-source code drop

## Public vs private

| Surface | Where |
|---|---|
| Architecture | this repo (`CLAIRE_V25.md` + README section) |
| Implementation | private repo `claire-v2.5-native-audio` |
| Portfolio card | [kkeey.dev](https://kkeey.dev/) |

Existing public forks of an older public source tree are outside this control plane.

## Pipeline (logical)

```mermaid
graph LR
    UI[UI] --> LK[LiveKit]
    LK --> AG[Agent]
    AG --> STT[STT]
    AG --> LLM[LLM switch]
    AG --> TTS[TTS / on-device fallback]
    AG --> MEM[RAG memory]
```

No cloud project IDs, tokens, or private clone URLs in this file.
