# FAQ

### Does my audio or the transcript ever leave my computer?

No. Speech-to-text (Whisper) runs on-device via WASM, and the optional local-LLM guidance upgrade runs on-device via `node-llama-cpp`. The only network calls Cue ever makes are the one-time, consent-gated downloads of those two models — after that, everything is fully offline. There's no server in the app to send data to.

### Do I need to enable the local LLM?

No — it's entirely optional. The rule-based sentiment/tension engine is instant and fully functional on its own. The local LLM, when enabled, races the instant path and only replaces its suggestion if it answers fast enough; it's a quality upgrade, not a requirement.

### Why does it need microphone *and* screen-recording permission on macOS?

Microphone is for your own voice. Screen-recording is what macOS gates system/"remote" audio capture behind — that's the other party's audio, captured without needing a separate call recording or a third-party virtual audio driver.

### Does system audio capture work on every platform?

It's most reliable on Windows today. On macOS, Electron's current API for it is documented as Windows-only as of this writing, so Cue degrades gracefully to microphone-only there rather than failing. See [ARCHITECTURE.md](https://github.com/pankajads/cue/blob/main/ARCHITECTURE.md#audio-capture) for the details and what would need to change.

### How big are the model downloads?

Whisper (`tiny.en`, fp32): ~150MB. The local LLM (Qwen2.5-0.5B, Q4_K_M): ~490MB. Both are one-time downloads, cached locally, and both are entirely optional to enable.

### Can I build installers for a different OS than the one I'm on?

Not correctly, for the local-LLM feature specifically. `node-llama-cpp`'s native binary is an npm optional dependency, and npm only installs the one matching your build machine's own platform/architecture — there's no local override. Cross-platform installers should be built via the project's `release.yml` GitHub Actions workflow, which builds natively on each OS's own runner. See the main [README](https://github.com/pankajads/cue#readme) for details.

