# Cue

**Real-time conversation coaching that never leaves your machine.**

Cue sits quietly in your menu bar during a call. It listens, transcribes, and reads the tone of the conversation as it happens — then hands you a short, concrete suggestion for what to say next, right when it matters. Audio capture, transcription, and sentiment analysis all run **entirely on-device**. No audio, no transcript, no API call ever leaves the machine.

[![CI](https://github.com/pankajads/cue/actions/workflows/ci.yml/badge.svg)](https://github.com/pankajads/cue/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/pankajads/cue/blob/main/LICENSE)
![platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-blue)
![privacy](https://img.shields.io/badge/audio%20%26%20transcripts-never%20leave%20the%20machine-brightgreen)

---

## The problem

Anyone on a live, high-stakes call is flying blind about their own delivery. A support agent can't tell in the moment whether a customer's frustration just tipped from "annoyed" to "about to escalate." An HR partner delivering a warning can't easily tell if their tone is landing as intended. A manager in a tense 1:1 is too busy thinking about what to say next to notice a pattern repeating for the third time.

The tools that already exist solve a different problem:

- **Post-call analytics** (Gong, Chorus, and similar) tell you how the call went — tomorrow, in a dashboard. Too late to change anything.
- **Cloud sentiment APIs** work live, but every word of the conversation leaves the building to get scored — a non-starter for HR conversations, healthcare, legal, or anything involving PII.
- **Manual self-awareness** is what everyone actually falls back on, which is exactly what's hardest to do while you're also listening, thinking, and talking.

## What Cue does about it

- **Listens locally** — your microphone, and separately, the other party's audio (system/"remote" audio), no separate call recording needed.
- **Transcribes locally** — Whisper runs on-device, no cloud speech-to-text API.
- **Reads the tone as it happens** — a rule-based sentiment/tension engine scores every turn instantly, and escalates its language if a bad pattern persists instead of repeating the same tip forever.
- **Tells you what to actually do about it** — not just "sentiment: negative," but a concrete line to say or action to take. *"Still critical after 3 turns — naming an apology again won't land twice. Name the pattern explicitly and offer one concrete next step with a timeframe."*
- **Optionally upgrades that suggestion with a local LLM** — a small model (Qwen2.5-0.5B) running entirely on-device, racing the instant rule-based read on every turn and only replacing it if it answers fast enough (measured in practice: well under a second, once warm). The instant path is never blocked waiting on it.
- **Never sends anything anywhere.** The privacy story isn't a policy promise, it's architectural — there's no server in this app to send data to.

## Who it's for

| Use case | What it catches |
|---|---|
| **Customer support** | A frustrated customer's tension climbing turn over turn, before it becomes an escalation you can't walk back |
| **HR / people ops** | Whether a difficult-feedback or warning conversation is landing as firm-but-professional, or just firm |
| **Sales** | Whether a prospect's engagement is genuinely warming up or you're talking past a stall |
| **1:1s and management** | A recurring issue that keeps resurfacing without ever being named directly |

## How it works

```mermaid
flowchart LR
    Mic["Microphone"] --> Capture
    Sys["System audio (the other party)"] --> Capture
    Capture["Local audio capture"] --> STT["Whisper (on-device, WASM)"]
    STT --> Engine["Sentiment + tension engine (instant, rule-based)"]
    Engine --> Panel["Guidance panel in the tray popover"]
    Engine -. "optional, local" .-> LLM["Local LLM upgrade (Qwen2.5-0.5B)"]
    LLM -. "richer phrasing, if it wins the race" .-> Panel
```

| Layer | Choice | Why |
|---|---|---|
| Shell | Electron + TypeScript | One codebase, three OSes |
| Speech-to-text | Whisper via `@huggingface/transformers` (WASM, in-renderer) | No native addon, no per-platform binary matrix |
| Local LLM (optional) | Qwen2.5-0.5B-Instruct via `node-llama-cpp` (main process) | The one piece that genuinely needs a native addon |
| Sentiment/guidance | Hand-written TypeScript, zero dependencies | Instant, explainable, no ML latency in the critical path |

See the [main README](https://github.com/pankajads/cue#readme) for install instructions and [ARCHITECTURE.md](https://github.com/pankajads/cue/blob/main/ARCHITECTURE.md) for the full technical design, including every real bug this project's own tests have caught along the way.

## Status

End-to-end and test-covered: 48 automated tests (unit/integration/e2e) plus two reliability tests that run the real, unstubbed Whisper and local-LLM pipelines against real inputs — no manual clicking required to verify any of it.

**Known open items** — system/"remote" audio capture is currently more reliable on Windows than macOS (see [ARCHITECTURE.md](https://github.com/pankajads/cue/blob/main/ARCHITECTURE.md#audio-capture)); no custom app icon or code-signing certificate yet.

## Getting started

```sh
git clone https://github.com/pankajads/cue.git
cd cue
npm install
npm run dev
```

Click the tray icon → **Enable live transcription** → optionally **Enable local LLM guidance** → **Start listening**, and talk.

## Contributing

See [CONTRIBUTING.md](https://github.com/pankajads/cue/blob/main/CONTRIBUTING.md) for the workflow and [CODE_OF_CONDUCT.md](https://github.com/pankajads/cue/blob/main/CODE_OF_CONDUCT.md). Licensed [MIT](https://github.com/pankajads/cue/blob/main/LICENSE).
