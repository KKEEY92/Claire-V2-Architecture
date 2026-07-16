<div align="center">
  <h1>🎙️ Claire V2 (Architecture)</h1>
  <p><b>Public Architecture Showcase of a Proprietary Voice AI Agent</b></p>
  
  [![Claire V2](https://img.shields.io/badge/Claire_V2-Architecture_Showcase-blueviolet?style=for-the-badge)]()
  [![LiveKit](https://img.shields.io/badge/LiveKit-Agents-FF6B35?style=for-the-badge&logo=webrtc&logoColor=white)]()
  [![Vertex AI](https://img.shields.io/badge/Vertex_AI-Gemini_2.5-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)]()
  [![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)]()
</div>

<br/>

> 🔒 **Source code is private & proprietary.** This repository is documentation only.
> © 2026 Kevin Kuck — All Rights Reserved. Demo / access on request.

## 🎯 Executive Summary (Business Value)

This repository serves as a **public architectural showcase** of **Claire V2**, a proprietary autonomous, emotionally aware voice AI companion. 

This architecture documents how to scale real-time audio intelligence without relying on standard chatbot wrappers. By combining an **EmotionEngine** (deterministic psychological state tracking) with **Memory 2.0 (Drive RAG)**, Claire V2 represents the absolute cutting-edge of personalized, low-latency B2C/B2B voice companions.

---

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph CLIENT["🖥️ Client (Browser)"]
        UI["React / Vite Frontend"]
        MON["Live Monitor (data channel)"]
    end
    subgraph EDGE["🔴 LiveKit (WebRTC)"]
        ROOM["LiveKit Room / SFU"]
    end
    subgraph AGENT["🤖 Claire Agent (Container · Linux/Py3.12)"]
        SESS["AgentSession"]
        subgraph PIPE["Voice Pipeline"]
            STT["Google STT (de-DE)"]
            LLM["LLM switch:<br/>Gemini 2.5 ⇄ local (LM Studio)"]
            TTS["Google TTS (Chirp3-HD)"]
            VAD["Silero VAD"]
        end
        subgraph COG["Cognition"]
            EE["EmotionEngine (0.0–1.0)"]
            PERS["Persona OS (7 layers)"]
            MEM["Memory 2.0 (Drive RAG)"]
        end
    end
    subgraph CLOUD["☁️ Google Cloud"]
        VERTEX["Vertex AI / Gemini"]
        DRIVE["Drive (facts, transcripts)"]
        EMB["Embeddings"]
    end
    UI --> ROOM --> SESS
    SESS --> STT --> LLM --> TTS --> ROOM --> UI
    LLM <--> COG
    MEM <--> DRIVE & EMB
    LLM <--> VERTEX
    SESS -. telemetry/events .-> MON
```

## 🧠 Engineering Highlights

| Area | What makes it interesting |
|---|---|
| **EmotionEngine** | Deterministic energy model (0.0–1.0), circadian baseline, per-turn shift with negation-aware triggers; drives tone *and* speech prosody. |
| **Persona OS** | 7-layer identity framework — static core (identity/biography/voice) + dynamic per-turn layers (emotional state, situational anchor). |
| **Memory 2.0 (RAG)** | Drive-backed long-term memory, 7 fact categories, >60% overlap dedup, semantic recall (Vertex embeddings + keyword fallback), **proactive RAG injection** independent of tool-calling, post-call extraction safety net. |
| **Voice pipeline** | Real streaming TTS (text fed as it arrives), energy-coupled prosody, deterministic `<think>`-tag filtering for reasoning models. |
| **Hybrid LLM** | `.env` switch between **Cloud Gemini** and a **local instruct model** (LM Studio) — same agent, two brains. |
| **Observability** | Live monitor over the LiveKit data channel + SSE container-log stream — visible even when audio media fails. |

---

## 💼 About the Architect (Available for Freelance)

Built and architected by **Kevin Kuck**. 
I specialize in bridging the gap between cutting-edge Artificial Intelligence and polished, native Apple ecosystems. 

**Looking for an expert to build or scale your next AI product?**
- 👨‍💻 **Role:** IT-Support Specialist | AI Architect | Apple Developer
- 👔 **LinkedIn:** [Kevin Kuck](https://www.linkedin.com/in/kevin-kuck-it)
- 🦊 **GitLab:** [KKEEY92](https://gitlab.com/KKEEY92)
- 📄 **Interactive CV & Portfolio:** [CV_IT_KKEEY](https://kkeey92.github.io/CV_IT_KKEEY/)
- 🤝 **Hire Me:** Available for freelance consulting, architecture design, and full-stack AI development.
