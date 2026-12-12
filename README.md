# zmxnpquryet-gif

I build local-first AI software and contribute to open-source Android infrastructure.

Most of my work starts from one question: how much can run on hardware you already own, with no cloud in the loop?

## OffconAI

**[OffconAI](https://github.com/zmxnpquryet-gif/OffconAI)** — a local-first, offline AI client for Android and desktop. Site: https://zmxnpquryet-gif.github.io/OffconAI/

- On-device GGUF inference with llama.cpp, plus LiteRT-LM bundles
- Vision models and native voice (speech in, speech out) on-device
- Document RAG with OCR, encrypted local history
- MCP client with per-call approval (local stdio and remote HTTP/SSE)
- Local Ollama/OpenAI-compatible API server
- No account, no telemetry, no cloud round trips. Apache-2.0.

## Open-source contributions

### [tiann/iDroid](https://github.com/tiann/iDroid)

Android container infrastructure. Merged PRs:

| PR | Area |
|---|---|
| [#71](https://github.com/tiann/iDroid/pull/71) | Display refresh-rate lifecycle restore |
| [#110](https://github.com/tiann/iDroid/pull/110) | GPU host condition-variable split |
| [#508](https://github.com/tiann/iDroid/pull/508) | Jetsam / memory pressure handling |
| [#510](https://github.com/tiann/iDroid/pull/510) | Camera capture GPU pipeline separation |
| [#511](https://github.com/tiann/iDroid/pull/511) | Lock owner relaxed ordering |
| [#600](https://github.com/tiann/iDroid/pull/600) | Compute pipeline Vulkan creation deferral |

More in review: #512 (big.LITTLE perflevels/QoS), #513 (ADPF PerformanceHintSession), #601 (camera pool reduction).

## Interests

- Local LLM inference, quantization, and low-bit model behavior
- Android systems: containers, GPU pipelines, memory management
- Offline-first design and self-hosted infrastructure
- Rust, Kotlin / Compose Multiplatform, C++
