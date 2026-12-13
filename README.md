# zmxnpquryet-gif

Systems programmer and local-AI engineer based in South Korea.

I work at the boundary where models meet hardware: inference engines, quantization, GPU pipelines, and Android internals. My rule is simple — if it does not exist, build it; if it is a black box, open it. I would rather understand the memory layout than trust a benchmark, and I would rather run a small model well on hardware I own than rent a large one from a cloud I do not control.

Most of what I build leans the same way: **local first, offline by default, and no account or telemetry unless there is a good reason.**

## OffconAI

**[OffconAI](https://github.com/zmxnpquryet-gif/OffconAI)** is a local-first, offline AI client for Android and desktop. Website: https://zmxnpquryet-gif.github.io/OffconAI/

Cloud AI clients assume a connection, an account, and a subscription. OffconAI assumes none of those. Models, prompts, conversations, document indexes, and voice all stay on the device, and network access is something you turn on deliberately — to download a model, reach an MCP server, or expose a local API — never something that happens behind your back.

What it does:

- **On-device inference** — GGUF models through llama.cpp and LiteRT-LM bundles, with explicit CPU fallback when the hardware cannot prove an acceleration path
- **Vision and native voice** — image input, speech in and speech out, running entirely on-device
- **Document RAG** — on-device indexing with OCR for scanned PDFs, encrypted local history
- **MCP client** — local stdio and remote HTTP/SSE servers, five tool-call dialects, per-call approval before anything executes
- **Local API server** — Ollama and OpenAI-compatible endpoints, so other tools on your network can use the model running on your phone or desktop
- **Model catalog** — curated entries with exact files, sizes, and licenses; bring your own model by URL, mirror, Hugging Face repository, or local file

Apache-2.0. Android 7.0+ and desktop (Windows/Linux).

## Open-source contributions

### [tiann/iDroid](https://github.com/tiann/iDroid)

Running the iOS user space natively on Android — GPU, camera, and display plumbing included. My merged work there is mostly memory and pipeline plumbing:

| PR | What it does |
|---|---|
| [#71](https://github.com/tiann/iDroid/pull/71) | Display refresh-rate lifecycle restore |
| [#110](https://github.com/tiann/iDroid/pull/110) | GPU host condition-variable split |
| [#508](https://github.com/tiann/iDroid/pull/508) | Jetsam / memory-pressure handling |
| [#510](https://github.com/tiann/iDroid/pull/510) | Camera capture GPU pipeline separation |
| [#511](https://github.com/tiann/iDroid/pull/511) | Lock owner relaxed ordering |
| [#513](https://github.com/tiann/iDroid/pull/513) | ADPF PerformanceHintSession and P-core placement |
| [#600](https://github.com/tiann/iDroid/pull/600) | Compute pipeline Vulkan creation deferral (large RSS reduction) |
| [#601](https://github.com/tiann/iDroid/pull/601) | Camera memory pools trimmed, unused ISP effects off |
| [#907](https://github.com/tiann/iDroid/pull/907) | Camera stills reuse the preview stream on 8 GB devices |
| [#1047](https://github.com/tiann/iDroid/pull/1047) | Frame hint session capped at 32 threads |

In review: #512 (big.LITTLE perflevels / QoS mapping), #943 (feedback-loop shader blends), #1050 (lossless-compressed IOSurface formats), #1051/#1052 (DNS fallback), #1054/#1055 (CLAT networking).

## Other work

- **Offline knowledge systems** — building a 350GB "digital fortress": Kiwix knowledge bases, local models, and recovery tools on one drive that keeps working with the network unplugged
- **Android systems and security** — custom ROMs, work-profile isolation, Shizuku/APatch/KernelSU, root-detection mechanisms
- **Native desktop apps** — Rust with Slint
- **3D / virtual pipelines** — full-body tracking, VRM and Live2D avatar tooling
- **Smart home control** — Google Home API and local device control

## Interests

Local LLM inference and low-bit quantization · Android internals · GPU and rendering pipelines · offline-first design · self-hosted infrastructure · Rust · Kotlin / Compose Multiplatform · C++
