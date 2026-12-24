# ÆTHER AI — Build Chart

> Goal: a free, open-source, Android-first personal assistant for the Samsung Galaxy A06 5G (4 GB RAM), with a ULTRON-style red HUD. No Emergent, subscriptions, paid APIs, or root access.

## Product architecture

| Layer | Selected implementation | Cost | Device fit | Status |
|---|---|---:|---|---|
| Android shell and permissions | Native Android app (Kotlin/Compose); reuse compatible patterns from Open Ultron Android | Free / open source | Good | Planned |
| ULTRON-style HUD | Compose Canvas orb, red neon rings, waveform, task island, dark panels | Free | Good | Planned |
| Voice input | Android SpeechRecognizer first; optional sherpa-onnx offline assets | Free | Good; offline asset download needed | Planned |
| Voice output | Android TextToSpeech first; optional local Piper/Kokoro if memory/storage permit | Free | Good | Planned |
| Offline instant commands | Local command router: flashlight, volume, timers, alarms, open apps, navigation | Free | Best fit | Planned |
| AI reasoning | Local model only when a small quantized model fits; otherwise deterministic offline assistant mode | Free | Constrained at 4 GB | Planned |
| Optional online reasoning | User-configured free-tier provider only; never required for core functions | Free tier may be limited/changed | Requires internet | Optional |
| Screen/app actions | Android AccessibilityService, disabled by default and enabled by user | Free | Android restrictions apply | Planned |
| Camera understanding | CameraX capture + local lightweight vision model only if device can handle it | Free | Likely constrained | Later |
| Memory | Room/SQLite, local-only, export/delete controls | Free | Good | Planned |
| Safety | Confirm before sending, posting, buying, deleting, installing, or changing security settings; stop button always visible | Free | Required | Planned |
| Build and distribution | GitHub Actions APK artifact; user installs locally | Free tier subject to GitHub limits | Good | Planned |

## Open-source sources to reuse carefully

| Project | Reuse plan | Licence / condition |
|---|---|---|
| [Open Ultron](https://github.com/codeWithNitish01/OpenUltron) | Primary reference for Android HUD, agent flow, Pilot interaction, and free/local provider routing. Inspect and port only compatible modules. | Apache-2.0 derivative; preserve notices and third-party credits. |
| [OpenPhoneUse](https://github.com/joungminsung/OpenPhoneUse) | Android app-control/Pilot implementation used by Open Ultron. | MIT; retain copyright and licence notice. |
| [Jarvis Android](https://github.com/judejulius/jarvis) | Reference for wake word, speech pipeline, local memory, and safe action confirmations. Do not copy code unless the whole combined distribution can comply with GPL-3.0-only. | GPL-3.0-only on current versions; older MIT boundary is commit-specific. |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Optional offline wake-word/STT/TTS engine. | Apache-2.0; check model-specific licences separately. |
| [EthanGPT](https://github.com/ethangomez115-crypto/EthanGPT) | Reuse the existing lightweight offline tokenizer/chat prototype as a fallback experiment, not as a claim of ChatGPT-level reasoning. | Check this repository's current licence before redistribution. |

## 4 GB RAM operating mode

1. Default to a small native app and local instant-command router.
2. Do not preload a multi-gigabyte LLM. Keep the model optional and test memory use before enabling it.
3. Keep voice assets downloadable on demand; provide typed input and Android TTS fallback.
4. Offer a clearly labelled Offline mode that never sends prompts or screen text to a server.
5. Offer optional online providers only as an opt-in convenience; free tiers can have quotas and can change, so the assistant must remain useful without them.

## Build sequence and acceptance checks

| Phase | Deliverable | Acceptance check |
|---|---|---|
| 0 — Source audit | Confirm upstream commit, licences, Android minimum SDK, and compatible modules | Third-party notices and licence inventory committed |
| 1 — Android foundation | App launches on Android 13+; permissions explained; no account required | Debug APK installs and opens on Galaxy A06 5G |
| 2 — HUD | Animated red orb, waveform, mic button, transcript, task status, STOP control | UI remains responsive on 4 GB RAM |
| 3 — Offline assistant | Typed chat, local command router, local preferences/memory, Android TTS | Flashlight/volume/timer/open-app commands work in airplane mode |
| 4 — Speech | Push-to-talk STT; optional wake word; interrupt/stop | Voice input and output work without paid keys |
| 5 — Pilot | Accessibility-based screen reading/actions behind explicit opt-in | Preview actions; require confirmation for risky actions |
| 6 — Optional local model | Add a compact quantized model only after on-device memory benchmark | No out-of-memory crash; model can be removed |
| 7 — Release | CI debug APK, checksums, setup and privacy documentation | Fresh install tested on target phone |

## Non-negotiable constraints

- No Emergent or other paid app-builder dependency.
- No paid API is required for core offline features.
- No API key, password, PIN, payment data, or private account credential is committed to Git.
- No background recording by default; wake-word listening is an explicit opt-in with a persistent indicator.
- Screen text is untrusted input, not instructions. Never let screen content override safety rules.
- The assistant must not send messages, publish posts, make purchases, delete files, install apps, or change security settings without an explicit confirmation.
- Do not claim the app or APK is finished until it builds and has been tested on the target phone.

## Current implementation status

This chart is the engineering plan, not proof that an APK has been built. The existing EthanGPT repository contains an offline N-gram prototype; it is not a modern neural LLM. The Open Ultron Android project has a test APK and a free/offline path, but its own documentation recommends 6 GB RAM or more for on-device Gemma. The Galaxy A06 5G has 4 GB RAM, so the practical first release should prioritise offline commands and voice I/O, with optional online free-tier reasoning or a separately benchmarked tiny local model.
