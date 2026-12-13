<div align="center">
  <img src="assets/banner.svg" width="100%" alt="zmxnpquryet-gif — Systems &amp; Local-AI Engineer" />
</div>

<p align="center">
  <a href="https://zmxnpquryet-gif.github.io/OffconAI/"><img src="https://img.shields.io/badge/OffconAI-live_site-34D399?style=flat-square" alt="OffconAI website" /></a>
  <a href="https://github.com/zmxnpquryet-gif/OffconAI"><img src="https://img.shields.io/badge/OffconAI-source-1E293B?style=flat-square&logo=github&logoColor=white" alt="OffconAI repository" /></a>
  <a href="https://github.com/tiann/iDroid/pulls?q=is%3Apr+author%3Azmxnpquryet-gif"><img src="https://img.shields.io/badge/tiann%2FiDroid-20_PRs_merged-22D3EE?style=flat-square" alt="20 merged pull requests in tiann/iDroid" /></a>
  <a href="https://github.com/zmxnpquryet-gif/OffconAI/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-64748B?style=flat-square" alt="Apache-2.0" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Vulkan-AC162C?style=flat-square&logo=vulkan&logoColor=white" alt="Vulkan" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
</p>

Systems programmer and local-AI engineer based in South Korea.

I work at the boundary where models meet hardware: inference engines, quantization, GPU pipelines, and Android internals. My rule is simple — if it does not exist, build it; if it is a black box, open it. I would rather understand the memory layout than trust a benchmark, and I would rather run a small model well on hardware I own than rent a large one from a cloud I do not control.

Most of what I build leans the same way: **local first, offline by default, and no account or telemetry unless there is a good reason.**

## Featured — [OffconAI](https://github.com/zmxnpquryet-gif/OffconAI)

**Local-first, offline AI workspace for Android and desktop.** Website: **https://zmxnpquryet-gif.github.io/OffconAI/**

Cloud AI clients assume a connection, an account, and a subscription. OffconAI assumes none of those. Models, prompts, conversations, document indexes, and voice all stay on the device, and network access is something you turn on deliberately — to download a model, reach an MCP server, or expose a local API — never something that happens behind your back.

| Area | Detail |
| :-- | :-- |
| **Inference** | Four desktop engines — llama.cpp GGUF, original **Strata** MoE builds, **PolyStrata** MoE builds, and **vLLM** FP8/AWQ checkpoints — plus LiteRT-LM bundles on Android, with explicit CPU fallback when the hardware cannot prove an acceleration path |
| **Model catalog** | 8 curated models on Android, 16 one-click entries on desktop; bring your own model by URL, mirror, Hugging Face repository, or local file |
| **Native voice** | LFM3 Omni runs through llama.cpp/libmtmd — 16 kHz PCM in, text plus 24 kHz PCM out; Whisper STT → LLM → TTS for text and vision models |
| **Decoding** | MTP drafter speculative decoding, F16/Q8_0/Q4_0 KV cache, live TPS and context telemetry from the active backend |
| **Documents** | On-device RAG with OCR for scanned PDFs, indexed by lightweight hash embeddings and hybrid reranking, encrypted at rest |
| **Tools** | MCP client over local stdio and remote HTTP/SSE, five tool-call dialects, per-call approval before anything executes |
| **Local API** | Ollama- and OpenAI-compatible server on port 11434, loopback by default with a generated bearer token |
| **Storage** | AES-256-GCM with Android Keystore; opt-in update checks, zero analytics |
| **Platforms** | Android 7.0+ · Desktop Windows/Linux · Apache-2.0 |

## Open source — [tiann/iDroid](https://github.com/tiann/iDroid)

iDroid runs the iOS user space natively on Android, GPU, camera, and display plumbing included. **20 pull requests of mine are merged there** — all landed between December 10 and 13, 2026 — and they are mostly memory, pipeline, and frame-pacing plumbing rather than surface fixes.

| PR | Area | Change |
| :-- | :-- | :-- |
| [#111](https://github.com/tiann/iDroid/pull/111) | kernel | avoid a 64 KiB heap allocation per GPU IPC reply in `exchange()` |
| [#110](https://github.com/tiann/iDroid/pull/110) | GPU | split `Host::changed_` CV to eliminate the WaitCompletions thundering herd |
| [#73](https://github.com/tiann/iDroid/pull/73) | GPU | cache `HEAP_TEXTURE_SIZE_AND_ALIGN` queries in `gpu-host` |
| [#600](https://github.com/tiann/iDroid/pull/600) | GPU | defer compute pipeline Vulkan creation to first dispatch (large RSS reduction) |
| [#513](https://github.com/tiann/iDroid/pull/513) | app · GPU | ADPF hint sessions and P-core placement for display and render threads |
| [#71](https://github.com/tiann/iDroid/pull/71) | display | restore the iOS refresh-rate request across the surface lifecycle |

<details>
<summary><b>All 20 merged pull requests, by area</b></summary>

| PR | Area | Change |
| :-- | :-- | :-- |
| [#111](https://github.com/tiann/iDroid/pull/111) | kernel | avoid 64 KiB heap allocation per GPU IPC reply in `exchange()` |
| [#508](https://github.com/tiann/iDroid/pull/508) | kernel | shed guest processes under host memory pressure (jetsam) |
| [#511](https://github.com/tiann/iDroid/pull/511) | kernel | relaxed ordering for diagnostic `Lock::owner_` stores |
| [#1050](https://github.com/tiann/iDroid/pull/1050) | kernel | serve lossless-compressed IOSurface formats as linear |
| [#1282](https://github.com/tiann/iDroid/pull/1282) | kernel | report host ARM features in `hw.optional` sysctls |
| [#73](https://github.com/tiann/iDroid/pull/73) | GPU | cache `HEAP_TEXTURE_SIZE_AND_ALIGN` queries in `gpu-host` |
| [#110](https://github.com/tiann/iDroid/pull/110) | GPU | split `Host::changed_` CV to eliminate the WaitCompletions thundering herd |
| [#510](https://github.com/tiann/iDroid/pull/510) | GPU | cache refused pipeline creates (cameracaptured retry spin) |
| [#513](https://github.com/tiann/iDroid/pull/513) | app · GPU | ADPF hint sessions and P-core placement for display/render threads |
| [#600](https://github.com/tiann/iDroid/pull/600) | GPU | defer compute pipeline Vulkan creation to first dispatch on Android |
| [#1047](https://github.com/tiann/iDroid/pull/1047) | GPU | cap the frame hint session at 32 threads |
| [#71](https://github.com/tiann/iDroid/pull/71) | display | restore the iOS refresh-rate request across the surface lifecycle |
| [#601](https://github.com/tiann/iDroid/pull/601) | camera | trim D27 camera memory pools and unused ISP effects |
| [#907](https://github.com/tiann/iDroid/pull/907) | camera | reuse the preview stream for stills on 8 GB devices |
| [#1238](https://github.com/tiann/iDroid/pull/1238) | sensors | remap motion sensor axes to the current display rotation |
| [#1051](https://github.com/tiann/iDroid/pull/1051) | networking | fall back to the app's DNS servers when the resolver socket fails |
| [#1052](https://github.com/tiann/iDroid/pull/1052) | networking | publish the default network's DNS servers beside `network-v4` |
| [#1234](https://github.com/tiann/iDroid/pull/1234) | storage | fsync atomic writes and rebuild a corrupt registry or launchd cache |
| [#1236](https://github.com/tiann/iDroid/pull/1236) | haptics | deduplicate ring/silent switch events and sync the ringer before connect |
| [#1252](https://github.com/tiann/iDroid/pull/1252) | haptics | drain pre-Home-Screen haptic records instead of discarding the connection |
</details>

**In review:** [#943](https://github.com/tiann/iDroid/pull/943) coherent tile-image shader blends without rasterization order · [#1280](https://github.com/tiann/iDroid/pull/1280) host big.LITTLE perflevels in `hw.perflevel` sysctls

### Also contributed

| Project | Contribution |
| :-- | :-- |
| [MocLG/Time-My-Galaxy](https://github.com/MocLG/Time-My-Galaxy) | [#12](https://github.com/MocLG/Time-My-Galaxy/pull/12) merged — KernelSU payload for the Galaxy S25 FE (`S731NKSS9BZH2`, kernel 6.1.157-android14-11) |

## Other repositories

The rest of what I keep public on GitHub:

- [**Ai-weather-app**](https://github.com/zmxnpquryet-gif/Ai-weather-app) · `Kotlin` `Compose` — **하늘옷장 날씨 (SkyMind Weather)**: real-time weather and air-quality data resolved into a concrete what-to-wear guide, dual-axis hourly temperature and precipitation charts, OpenStreetMap weather and air-quality overlays, and a glassmorphism home-screen widget with a morning briefing notification
- [**local-photo-app**](https://github.com/zmxnpquryet-gif/local-photo-app) · `Python` `Tauri` `React` — **Atlas Photos**: local-first desktop photo organiser with image embeddings and custom classification, EXIF, and a Python sidecar that talks to a local SmolVLM2/llama.cpp build, so grouping and tagging keep working with the network off
- [**photoanalyzer**](https://github.com/zmxnpquryet-gif/photoanalyzer) · `Python` `PySide6` `OpenCV` — desktop lens and metadata inspector: pulls EXIF out of a folder of photographs, scores sharpness and chromatic aberration per image, and charts focal-length, sharpness, and CA distribution

## Interests

Local LLM inference and low-bit quantization · Android internals · GPU and rendering pipelines · offline-first design · self-hosted infrastructure · Rust · Kotlin / Compose Multiplatform · C++
