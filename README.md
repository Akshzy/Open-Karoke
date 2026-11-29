<div align="center">
  <img src="public/icon.svg" width="112" height="112" alt="OpenKaraoke Studio logo">

  # OpenKaraoke Studio

  **Separate vocals and instrumentals from your audio—entirely in your browser.**

  [![MIT License](https://img.shields.io/badge/license-MIT-d7ff52?style=flat-square&labelColor=171712)](LICENSE)
  ![No backend](https://img.shields.io/badge/backend-none-d7ff52?style=flat-square&labelColor=171712)
  ![Local processing](https://img.shields.io/badge/audio-local%20only-d7ff52?style=flat-square&labelColor=171712)
  ![PWA](https://img.shields.io/badge/PWA-installable-d7ff52?style=flat-square&labelColor=171712)

  [Features](#what-it-does) · [Run locally](#run-locally) · [Deploy](#deploy-to-vercel) · [Contribute](CONTRIBUTING.md)
</div>

---

OpenKaraoke Studio is a free, open-source browser-based audio separation tool built with Vite, React and TypeScript. Import a supported audio file and separate vocals from accompaniment locally, without an account, subscription, paid API or hosted inference. The project is under active development; vocal and instrumental separation are its primary supported workflow.

> [!IMPORTANT]
> Process only audio you have permission to use. The project does not download songs or bypass streaming-service protections.

## What it does

| Step | Capability |
| --- | --- |
| **1 · Upload** | Reads local MP3/WAV or browser-supported FLAC metadata, then runs `UVR-MDX-NET-Inst_HQ_3` locally to create instrumental + vocal WAV stems. |
| **2 · Download** | Save the separated instrumental and vocal WAV stems. |

## How it stays private

```mermaid
flowchart LR
  A[Local song] --> B[Browser separator]
  B --> C[Instrumental WAV]
  B --> D[Vocal WAV]
```

- Audio uses local object URLs and never leaves the device.
- There is no account, analytics, database or hosted inference.
- Model/runtime files are fetched on demand and cached locally.
- Settings persist locally; large audio stems remain session-only.

## Mobile processing and limitations

Mobile browsers have much lower per-tab memory limits than desktops. The app therefore:

- Uses **WASM-only compatibility mode on phones**, avoiding unstable mobile WebGPU inference.
- Streams model downloads into Cache Storage instead of retaining every network chunk in JavaScript memory.
- Loads the separator from the cached local model, avoiding a second model download during inference.
- Reads upload metadata without decoding the complete song.
- Prevents song replacement while an inference job owns the audio.
- Applies a device-aware duration guard: 3 minutes on reported 2 GB devices, 5 minutes by default, and up to 8 minutes on reported 8 GB+ phones.

Keep the phone awake and the browser tab in the foreground. Mobile performance still depends on the browser, available RAM and thermal limits; real Android coverage is welcomed in [device reports](CONTRIBUTING.md#device-reports).

## Current limitations

- Large or long audio files may fail on mobile browsers because of memory, processing and thermal constraints. Desktop Chromium is recommended for demanding files.
- Separation quality and processing time vary with the source recording and device.
- Lyric synchronization and the synchronized karaoke video workflow are experimental and are not currently supported features.

## Run locally

Requirements: Node.js 20+ and pnpm.

```bash
pnpm install
pnpm dev
```

Validation:

```bash
pnpm test
pnpm typecheck
pnpm build
pnpm preview
```

The dev and preview servers include COOP/COEP headers for `SharedArrayBuffer` and multithreaded WASM.

## Deploy to Vercel

1. Fork or push this repository to GitHub.
2. Import the repository into Vercel.
3. Keep the detected framework as **Vite**.
4. Deploy—`vercel.json` already defines the build, `dist` output, SPA rewrite, caching and required security/isolation headers.

No environment variables, functions, database or paid service are required.

## Browser support

- Current Chromium desktop provides the best separation experience.
- Android uses the conservative WASM mobile path.
- iOS may terminate a backgrounded or memory-heavy tab; keep it foregrounded.
- FLAC support depends on the browser; use WAV or MP3 when unavailable.

Unsupported capabilities produce an error or fallback—the app does not report fake success.

## Open-source stack and licensing

The application is licensed under [MIT](LICENSE). Important components and model provenance are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

- React + Vite + TypeScript
- `web-audio-separation` + ONNX Runtime Web
- UVR / MDX-Net pretrained separation models

Contributions, reproducible bug reports and real-device results are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">
  <strong>Private by design · Free to use · Open to improve</strong>
</div>
