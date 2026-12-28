# Hi, I'm Alexander.

20 years in Linux, networking, servers, and self-hosted infrastructure — now focused on applied AI: local LLM inference on consumer GPUs, AI agents, MCP servers, and reproducible evaluation workflows.

---

## Local Inference

- **[maya-inkling-mini (v1.1.85-dev.1)](https://github.com/Realmagnum/maya-inkling-mini/releases/tag/v1.1.85-dev.1)** — CUDA/C++ two-way VRAM handoff in `maya-ik2` on a 16 GB GPU: dynamically unloads the speculative drafter to pinned host RAM to grow KV cache to 225K tokens, shrinks and transactionally restores it for short sessions, verified with fault-injection rollback tests.
- **[benchmark-models](https://github.com/Realmagnum/benchmark-models)** — Local LLM test bench on RTX 4060 Ti 16 GB + 64 GB DDR5 (`llama.cpp` / `llama-swap`): KV-cache quantization, tiered VRAM/RAM offloading, MTP/n-gram speculative decoding, and retrieval checks up to 250K+ tokens.
- **[local-llm-skills](https://github.com/Realmagnum/local-llm-skills)** — AI-agent skills for local LLM operations (`llama-swap`), reproducible GPU benchmarking (`llama.cpp`, `Strata` / `Tundra`), and Ada (`sm_89`) CUDA inference engineering on 8–32 GB VRAM.
- **[orbitlm-16gb](https://github.com/Realmagnum/orbitlm-16gb)** — Benchmarks and self-quantized GGUF builds (`Q8_0`, `Q4_K_M`) for looped-depth `OrbitLM-1.8B-Thinking` on 16 GB VRAM: vLLM FP8 vs. `llama.cpp`, 44K context via Q4 KV + YaRN, MATH-500 token economics.
- **[asr-bench](https://github.com/Realmagnum/asr-bench)** — Reproducible Russian ASR/STT benchmarks on Apple Silicon (`GigaAM v3/v4`, `GigaAM-Dev`, `TinyASR`) across 356 FLEURS phrases, 1,804 dictation clips, IT-terminology accuracy, and speed metrics.
- **[local-llm-speedup-docs](https://github.com/Realmagnum/local-llm-speedup-docs)** — Technical talk, slides, and runnable demos on local inference speedup methods (May–Dec 2026).

## AI Agents, MCP & Tooling

- **[hermes-max-integration](https://github.com/Realmagnum/hermes-max-integration)** — Official catalog plugin for Nous Research's Hermes Agent bridging MAX messenger (streaming, STT voice, buttons, Desktop sessions).
- **[oxidized-mcp](https://github.com/Realmagnum/oxidized-mcp)** & **[deepseek-search-mcp](https://github.com/Realmagnum/deepseek-search-mcp)** — Read-only MCP server over Oxidized network config backups (D-Link, ELTEX, SNR) with secret redaction; zero-dependency Python stdlib MCP server for DeepSeek Search & Fetch.
- **[agent-instructions](https://github.com/Realmagnum/agent-instructions)** & **[agent-workflow](https://github.com/Realmagnum/agent-workflow)** — Compact EN/RU `AGENTS.md` rule kit (43 verification checks) and local CLI for evidence-based coding-agent workflows.
- **[GolosYaka](https://github.com/Realmagnum/GolosYaka)** — Maintained Apple Silicon macOS fork of Golosok for offline dictation (`GigaAM` / `Whisper`), media transcription, and hotkey LLM text transform.
- **OpenCode plugins** — [opencode-llama-swap-stats](https://github.com/Realmagnum/opencode-llama-swap-stats) (live `tok/s`, KV/cache & GPU telemetry), [opencode-translate-selection](https://github.com/Realmagnum/opencode-translate-selection), [opencode-desktop-terminal-theme](https://github.com/Realmagnum/opencode-desktop-terminal-theme), [opencode-session-timestamps](https://github.com/Realmagnum/opencode-session-timestamps), [opencode-provider-tags](https://github.com/Realmagnum/opencode-provider-tags), [opencode-spans](https://github.com/Realmagnum/opencode-spans).

## Open Source Contributions

- **[AntigravityManager](https://github.com/Draculabo/AntigravityManager)** *(15 merged PRs)* — Multi-account model playground ([PR #385](https://github.com/Draculabo/AntigravityManager/pull/385), [#399](https://github.com/Draculabo/AntigravityManager/pull/399)), SQLite audit retention & IPC fixes ([#383](https://github.com/Draculabo/AntigravityManager/pull/383), [#394](https://github.com/Draculabo/AntigravityManager/pull/394)), anti-fraud circuit breaker & durable OAuth recovery ([#411](https://github.com/Draculabo/AntigravityManager/pull/411)), context caching & Gemini compatibility ([#378](https://github.com/Draculabo/AntigravityManager/pull/378), [#392](https://github.com/Draculabo/AntigravityManager/pull/392), [#397](https://github.com/Draculabo/AntigravityManager/pull/397), [#405](https://github.com/Draculabo/AntigravityManager/pull/405), [#508](https://github.com/Draculabo/AntigravityManager/pull/508)).
- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — Admitted and maintained `max-platform` in the official plugin catalog ([PR #137501](https://github.com/NousResearch/hermes-agent/pull/137501), [#168171](https://github.com/NousResearch/hermes-agent/pull/168171)).
- **[OpenCode](https://github.com/anomalyco/opencode)** — Line-comment modifier-key submit fix ([Issue #61789](https://github.com/anomalyco/opencode/issues/61789), merged upstream in [#62070](https://github.com/anomalyco/opencode/pull/62070)); open PR for Rust/Rune `markdown-*` theme tokens ([#73517](https://github.com/anomalyco/opencode/pull/73517)).
- **Ecosystem fixes** — `EACCES` uploads & Edge TTS v2 `Sec-MS-GEC` in [opencode-telegram-bot](https://github.com/grinev/opencode-telegram-bot) ([#285](https://github.com/grinev/opencode-telegram-bot/pull/285), [#287](https://github.com/grinev/opencode-telegram-bot/pull/287)); merged fixes in [opencode-models-discovery#200](https://github.com/yuhp/opencode-models-discovery/pull/200), [mcp-antigravity#2](https://github.com/BharathASL/mcp-antigravity/pull/2), and [human-search-skill#1](https://github.com/arterm-sedov/human-search-skill/pull/1).

## Infrastructure & Self-Hosted

- **[tailscale-self-hosted-guide](https://github.com/Realmagnum/tailscale-self-hosted-guide)** — Self-hosted Headscale (`0.29.x`) + Tailscale guide (EN/RU): internal HTTPS, DERP relays, subnet routing, hardening, and AI-agent rollout runbook.
- **[rustdesk-address-book](https://github.com/Realmagnum/rustdesk-address-book)** (maintained Rust fork: client compat, HTTPS, hardening) · **[vaultwarden-web-dnd](https://github.com/Realmagnum/vaultwarden-web-dnd)** (Web Vault drag-and-drop) · **[yandex-station-speak](https://github.com/Realmagnum/yandex-station-speak)** (Glagol WSS notifications).

## Stack

- **AI & Inference:** `llama.cpp`, `llama-swap`, `vLLM`, `Ollama`, GGUF / KV-cache quantization, MTP/n-gram speculative decoding, MCP, Hermes Agent, OpenCode, `GigaAM` / `Whisper`
- **Systems & Infra:** Linux, networking (Oxidized), Tailscale / Headscale, self-hosted services, security hardening, VoIP
- **Languages:** Python, TypeScript / JavaScript, Shell / PowerShell, plus project work in CUDA/C++, Swift, and Rust
