# Hi, I'm Alexander (Magnum)

Systems, networking, and Linux engineer building applied AI tooling — local LLM inference on consumer GPUs, coding-agent extensions, MCP servers, and reproducible verification workflows.

Most of my public work starts from daily operational friction: getting long context and usable throughput out of a single 16 GB GPU, connecting real infrastructure and messengers to agents, and putting explicit guardrails around AI-assisted engineering.

---

## Local LLM Inference & Benchmarking

- **[benchmark-models](https://github.com/Realmagnum/benchmark-models)** — Reproducible local LLM test bench on a single RTX 4060 Ti 16 GB + 64 GB DDR5 host (`llama.cpp` / `llama-swap`): KV-cache quantization, tiered VRAM/RAM offloading, MTP and n-gram speculative decoding, and retrieval checks up to 250K+ tokens.
- **[orbitlm-16gb](https://github.com/Realmagnum/orbitlm-16gb)** — Measurements and self-quantized GGUF builds (`Q8_0`, `Q4_K_M`) for running the looped-depth `OrbitLM-1.8B-Thinking` model (4 passes per token) on 16 GB VRAM: vLLM FP8 vs. `llama.cpp`, 44K usable context via Q4 KV + YaRN, and MATH-500 token-efficiency comparisons.
- **[local-llm-speedup-docs](https://github.com/Realmagnum/local-llm-speedup-docs)** — Slides, speaker notes, and runnable demos documenting practical local inference speedup methods tested from May to December 2026.

---

## AI Agents, MCP & Coding-Agent Tooling

- **[hermes-max-integration](https://github.com/Realmagnum/hermes-max-integration)** — Official catalog plugin for Nous Research's Hermes Agent bridging the MAX messenger (streaming replies, STT voice transcription, interactive buttons, files, and Desktop sessions sidebar).
- **[oxidized-mcp](https://github.com/Realmagnum/oxidized-mcp)** — Read-only stdio MCP server for structured search over Oxidized Git network configuration backups (D-Link, ELTEX, SNR) with secret redaction and staleness checks.
- **[deepseek-search-mcp](https://github.com/Realmagnum/deepseek-search-mcp)** — Zero-dependency Python stdlib MCP server (stdio / Streamable HTTP) for DeepSeek's Search and Fetch APIs.
- **[agent-instructions](https://github.com/Realmagnum/agent-instructions)** & **[agent-workflow](https://github.com/Realmagnum/agent-workflow)** — Compact EN/RU `AGENTS.md` rule kit (43 verification scenarios) and a local CLI for evidence-based coding-agent workflows (explicit approval, recorded checks, independent review).
- **[GolosYaka](https://github.com/Realmagnum/GolosYaka)** — Maintained Apple Silicon macOS fork of Golosok for offline voice dictation (`GigaAM v3` & `Whisper`), local media transcription, and hotkey-driven LLM text transformation.
- **OpenCode Desktop & TUI plugins** — Tools for daily work in OpenCode across Electron and Rust/Rune: [opencode-llama-swap-stats](https://github.com/Realmagnum/opencode-llama-swap-stats) (live `tok/s`, prompt-cache hit rate, MTP acceptance, GPU/RAM telemetry), [opencode-translate-selection](https://github.com/Realmagnum/opencode-translate-selection) (hybrid LLM/MT inline translation), [opencode-desktop-terminal-theme](https://github.com/Realmagnum/opencode-desktop-terminal-theme) (TUI-faithful Markdown theme), [opencode-session-timestamps](https://github.com/Realmagnum/opencode-session-timestamps), and [opencode-provider-tags](https://github.com/Realmagnum/opencode-provider-tags).

---

## Selected Open Source Contributions

### [AntigravityManager](https://github.com/Draculabo/AntigravityManager) — Local API Gateway & Multi-Account Manager *(15 merged PRs)*
*TypeScript, Electron, Node.js, SQLite*

- **Model Playground & Traffic Diagnostics** ([PR #385](https://github.com/Draculabo/AntigravityManager/pull/385), [PR #399](https://github.com/Draculabo/AntigravityManager/pull/399), [PR #381](https://github.com/Draculabo/AntigravityManager/pull/381), [PR #400](https://github.com/Draculabo/AntigravityManager/pull/400)) — Built a multi-account testing playground with latency tracking, raw request/response inspection, and account filtering in traffic views.
- **Audit Store Reliability** ([PR #383](https://github.com/Draculabo/AntigravityManager/pull/383), [PR #394](https://github.com/Draculabo/AntigravityManager/pull/394)) — Fixed SQLite worker stalls through retention disk eviction, payload indexing, disk reclamation, and removing high-frequency IPC polling floods.
- **Gateway Hardening & Model Compatibility** ([PR #411](https://github.com/Draculabo/AntigravityManager/pull/411) · [Issue #408](https://github.com/Draculabo/AntigravityManager/issues/408), [PR #378](https://github.com/Draculabo/AntigravityManager/pull/378), [PR #392](https://github.com/Draculabo/AntigravityManager/pull/392), [PR #397](https://github.com/Draculabo/AntigravityManager/pull/397), [PR #405](https://github.com/Draculabo/AntigravityManager/pull/405), [PR #508](https://github.com/Draculabo/AntigravityManager/pull/508)) — Hardened upstream anti-fraud circuit breaker, quarantine controls, and durable OAuth recovery; added context caching, `/v1/models` token limits, Gemini tool-calling fixes, and tier routing.

### [Hermes Agent](https://github.com/NousResearch/hermes-agent) — Agent Platform (Nous Research)
*Python*

- **Official Plugin Catalog** ([PR #137501](https://github.com/NousResearch/hermes-agent/pull/137501), [PR #168171](https://github.com/NousResearch/hermes-agent/pull/168171)) — Packaged, admitted, and updated the `max-platform` adapter in the official Hermes plugin catalog.

### [OpenCode](https://github.com/anomalyco/opencode) — Open Source AI Coding Agent
*TypeScript, Rust / Rune*

- **Line-Comment Submit Fix** ([Issue #61789](https://github.com/anomalyco/opencode/issues/61789), [PR #61790](https://github.com/anomalyco/opencode/pull/61790), merged upstream in [PR #62070](https://github.com/anomalyco/opencode/pull/62070)) — Diagnosed stale modifier-key tracking that caused plain line-comment clicks to dispatch direct prompts.
- **Rune Markdown Theming** *(in progress)* — Adding optional `markdown-*` theme token support to the Rust/Rune desktop renderer ([PR #73517](https://github.com/anomalyco/opencode/pull/73517)).

### [opencode-telegram-bot](https://github.com/grinev/opencode-telegram-bot) & Ecosystem Fixes
*TypeScript, Python*

- **opencode-telegram-bot** — Fixed `EACCES` upload failures via OS temp staging ([PR #287](https://github.com/grinev/opencode-telegram-bot/pull/287)) and restored Microsoft Edge TTS with v2 `Sec-MS-GEC` tokens ([PR #285](https://github.com/grinev/opencode-telegram-bot/pull/285)).
- **Other merged PRs** — Provider-advertised token limits in [opencode-models-discovery#200](https://github.com/yuhp/opencode-models-discovery/pull/200), updated CLI OAuth layout in [mcp-antigravity#2](https://github.com/BharathASL/mcp-antigravity/pull/2), and Windows encoding / search cascade fixes in [human-search-skill#1](https://github.com/arterm-sedov/human-search-skill/pull/1).

---

## Infrastructure & Self-Hosted Projects

- **[rustdesk-address-book](https://github.com/Realmagnum/rustdesk-address-book)** — Maintained Rust fork of the self-hosted RustDesk Pro API address book server (desktop/Flutter client compatibility, HTTPS, security hardening).
- **[vaultwarden-web-dnd](https://github.com/Realmagnum/vaultwarden-web-dnd)** — Custom Vaultwarden Web Vault build adding drag-and-drop for organizational collections with automated build/deploy pipelines.
- **[yandex-station-speak](https://github.com/Realmagnum/yandex-station-speak)** — Local Python utility for speaking notifications on Yandex Station via Glagol WSS with playback pause and volume restore.

---

## Focus Areas & Stack

- **Local Inference & Quantization:** `llama.cpp`, `llama-swap`, `vLLM`, `Ollama`, GGUF quantization, KV-cache compression, speculative decoding (MTP / n-gram), OpenAI-compatible gateways
- **AI Agents & Integrations:** MCP (stdio / Streamable HTTP), Hermes Agent, OpenCode (Desktop Rune/Psychoscript & TUI), voice/STT pipelines (`GigaAM`, `Whisper`), structured agent rules & verification loops
- **Systems & Infrastructure:** Linux administration, networking & Oxidized, Tailscale, self-hosted services, security hardening, VoIP
- **Languages:** Python, TypeScript / JavaScript, Shell / PowerShell, plus project work in Swift and Rust
