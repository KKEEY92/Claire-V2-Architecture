<div align="center">

<img src="https://img.shields.io/badge/Claire_V2-Architecture_Showcase-blueviolet?style=for-the-badge" alt="Claire V2"/>
<img src="https://img.shields.io/badge/LiveKit-Agents-FF6B35?style=for-the-badge&logo=webrtc&logoColor=white" alt="LiveKit"/>
<img src="https://img.shields.io/badge/Vertex_AI-Gemini_2.5-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Vertex AI"/>
<img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>

<br/>

# 🎙️ Claire V2 — Architecture Showcase

### Autonomous voice-AI companion · EmotionEngine · persistent memory · real-time audio

*This is a **public architecture write-up** of a proprietary system. It documents how
Claire V2 is built — the design, the engineering decisions and the hard-won fixes —
**without exposing source code.***

</div>

> 🔒 **Source code is private & proprietary.** This repository is documentation only.
> © 2026 Kevin Kuck — All Rights Reserved. Demo / access on request.

---

## 📋 What is Claire V2?

Claire is a **fully autonomous, emotionally aware voice agent**: real-time spoken dialog
with a consistent persona, a deterministic emotional state, and a **persistent cross-session
memory**. Not a chatbot wrapper — a character with continuity, built end-to-end from the
cognitive core down to containerized deployment.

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

## ⚡ Latency Optimization — Case Study

Bringing a local LLM into a real-time voice loop is a latency game. Measured on Apple Silicon:

| Change | Time-to-First-Token | Verdict |
|---|---|---|
| DeepSeek-R1-14B (reasoning) | **17.2 s** | unusable for voice |
| → Qwen2.5-7B (instruct) | **1.2 s** | voice-grade ✅ |
| LM Studio context 128K (default) | 18.4 s prefill | RAM-bound, KV-cache blowup |
| → context 8K + full GPU offload | **0.19 s** prefill | fixed |

**Takeaways:** instruct ≫ reasoning models for voice TTFT; cap context to fit RAM; warm the model.

## 🛡️ Reliability — Forensic Debugging

A 60-second "process is unresponsive" hang was traced — by measurement, not guessing — to a
**broken `multiprocessing`-IPC health-check under a pre-release Python runtime**. Fix: an
env-driven **job-executor switch** (`thread` on the unstable host, `process` in the stable
Linux container) + **containerization** (Python 3.12) which also unlocked Silero VAD
(`onnxruntime` unavailable on the alpha runtime). The browser-side WebRTC audio issue was
isolated to a beta-OS network stack and documented honestly.

## 🧰 Tech & APIs

**LiveKit Agents** (WebRTC voice) · **Google Cloud STT / TTS (Chirp3-HD)** · **Vertex AI Gemini 2.5 Flash** ·
**Google Drive API** (memory) · **Vertex embeddings** · **LM Studio** (local LLM) · **Docker / Cloud Run** ·
**React + Vite** frontend.

## 🎬 Demo

> _Placeholder — Demo-Video / Screenshots folgen._
> <!-- ![Claire UI](docs/claire-ui.png) -->
> <!-- [▶️ Demo video](…) -->

## 📄 License & Copyright

**© 2026 Kevin Kuck — All Rights Reserved.** Architecture documentation only; the Claire V2
source code is proprietary and not included here.

<div align="center"><sub>Built by Kevin Kuck · KKI</sub></div>
