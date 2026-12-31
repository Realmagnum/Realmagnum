# Hi, I'm Alexander.

20 years in Linux, networking, servers, and self-hosted infrastructure — now focused on applied AI: local LLM inference on consumer GPUs, AI agents, MCP servers, and reproducible evaluation workflows.

**Looking for roles around LLMs, AI agents, and local inference.** The sysadmin habits carry over directly: change nothing without a rollback path, measure before and after, and write down what was *not* verified.

- **Rollback first:** the VRAM handoff in [maya-inkling-mini](https://github.com/Realmagnum/maya-inkling-mini/releases/tag/v1.1.85-dev.1) restores state transactionally and is checked with fault-injection rollback tests.
- **Measure, then claim:** upstream Strata/Tundra PR [#5](https://github.com/alesha-pro/Tundra/pull/5) reports before/after `tok/s` on real hardware and lists the builds that were *not* run (HIP, SYCL, Metal).
- **Least privilege by default:** [oxidized-mcp](https://github.com/Realmagnum/oxidized-mcp) is read-only over network config backups and redacts secrets.
- **Don't lock yourself out:** the [Headscale guide](https://github.com/Realmagnum/tailscale-self-hosted-guide/releases/tag/v1.7.1) ships `sshd -t` validation and a fix for a default `PermitRootLogin no` lockout in its Ansible playbook.

---

## Local Inference

- **[Strata / Tundra](https://github.com/alesha-pro/Tundra)** *(upstream contribution)* — merged [PR #5](https://github.com/alesha-pro/Tundra/pull/5) (3 files, +14/−2): restores the default `--lookup-max-t 12` on CUDA builds with `STRATA_WINDOW_MAX_T >= 12`. On RTX 4060 Ti 16 GB (MTP4, 1M INT8 KV) `code-edit` decode went **243.4 → 316.8 tok/s** (+30.2%). Open PRs for Ada (`sm_89`): [#6](https://github.com/alesha-pro/Tundra/pull/6), [#7](https://github.com/alesha-pro/Tundra/pull/7), [#8](https://github.com/alesha-pro/Tundra/pull/8), [#54](https://github.com/alesha-pro/Tundra/pull/54), [#55](https://github.com/alesha-pro/Tundra/pull/55).
- **[maya-inkling-mini (v1.1.85-dev.1)](https://github.com/Realmagnum/maya-inkling-mini/releases/tag/v1.1.85-dev.1)** — CUDA/C++ two-way VRAM handoff in `maya-ik2` on a 16 GB GPU: dynamically unloads the speculative drafter to pinned host RAM to grow KV cache to 225K tokens, shrinks and transactionally restores it for short sessions, verified with fault-injection rollback tests.
- **[benchmark-models](https://github.com/Realmagnum/benchmark-models)** — Local LLM test bench on RTX 4060 Ti 16 GB + 64 GB DDR5 (`llama.cpp` / `llama-swap`): KV-cache quantization, tiered VRAM/RAM offloading, MTP/n-gram speculative decoding, and retrieval checks up to 250K+ tokens.
- **[local-llm-skills](https://github.com/Realmagnum/local-llm-skills)** ([v1.1.0](https://github.com/Realmagnum/local-llm-skills/releases/tag/v1.1.0)) — AI-agent skills for local LLM operations (`llama-swap`), reproducible GPU benchmarking (`llama.cpp`, `Strata` / `Tundra`), and Ada (`sm_89`) CUDA inference engineering on 8–32 GB VRAM. Includes stdlib-only `depth_bench.py` (TTFT, ITL `p50`/`p95`/`p99`, KV reuse on a `cold → warm1 → warm2` protocol), an experiment protocol (`ABAB` runs, noise thresholds), and 3-level skill evals (24 trigger cases, 18 unit tests, 12 engineering scenarios).
- **[orbitlm-16gb](https://github.com/Realmagnum/orbitlm-16gb)** — Benchmarks and self-quantized GGUF builds (`Q8_0`, `Q4_K_M`) for looped-depth `OrbitLM-1.8B-Thinking` on 16 GB VRAM: vLLM FP8 vs. `llama.cpp`, 44K context via Q4 KV + YaRN, MATH-500 token economics.
- **[asr-bench](https://github.com/Realmagnum/asr-bench)** — Reproducible Russian ASR/STT benchmarks on Apple Silicon (`GigaAM v3/v4`, `GigaAM-Dev`, `TinyASR`) across 356 FLEURS phrases, 1,804 dictation clips, IT-terminology accuracy, and speed metrics.
- **[local-llm-speedup-docs](https://github.com/Realmagnum/local-llm-speedup-docs)** — Technical talk, slides, and runnable demos on local inference speedup methods (May–Dec 2026).

## AI Agents, MCP & Tooling

- **[hermes-max-integration](https://github.com/Realmagnum/hermes-max-integration)** — Official catalog plugin for Nous Research's Hermes Agent bridging MAX messenger (streaming, STT voice, buttons, Desktop sessions).
- **[oxidized-mcp](https://github.com/Realmagnum/oxidized-mcp)** & **[deepseek-search-mcp](https://github.com/Realmagnum/deepseek-search-mcp)** — Read-only MCP server over Oxidized network config backups (D-Link, ELTEX, SNR) with secret redaction; zero-dependency Python stdlib MCP server for DeepSeek Search & Fetch.
- **[agent-instructions](https://github.com/Realmagnum/agent-instructions)** ([v1.1.0](https://github.com/Realmagnum/agent-instructions/releases/tag/v1.1.0)) & **[agent-workflow](https://github.com/Realmagnum/agent-workflow)** — Compact EN/RU `AGENTS.md` rule kit (61 verification scenarios, harness setup for OpenCode, Antigravity, Codex) and local CLI for evidence-based coding-agent workflows. The `clear-ru-tech` skill ships with an eval suite: mean blind-judge score 3.91 (baseline) → 4.35 across 4 model tiers.
- **[GolosYaka](https://github.com/Realmagnum/GolosYaka)** — Maintained Apple Silicon macOS fork of Golosok for offline dictation (`GigaAM` / `Whisper`), media transcription, and hotkey LLM text transform.
- **OpenCode plugins** — [opencode-llama-swap-stats](https://github.com/Realmagnum/opencode-llama-swap-stats) (live `tok/s`, KV/cache & GPU telemetry), [opencode-translate-selection](https://github.com/Realmagnum/opencode-translate-selection), [opencode-desktop-terminal-theme](https://github.com/Realmagnum/opencode-desktop-terminal-theme), [opencode-session-timestamps](https://github.com/Realmagnum/opencode-session-timestamps), [opencode-provider-tags](https://github.com/Realmagnum/opencode-provider-tags), [opencode-spans](https://github.com/Realmagnum/opencode-spans).

## Open Source Contributions

- **[AntigravityManager](https://github.com/Draculabo/AntigravityManager)** *(15 merged PRs)* — Multi-account model playground ([PR #385](https://github.com/Draculabo/AntigravityManager/pull/385), [#399](https://github.com/Draculabo/AntigravityManager/pull/399)), SQLite audit retention & IPC fixes ([#383](https://github.com/Draculabo/AntigravityManager/pull/383), [#394](https://github.com/Draculabo/AntigravityManager/pull/394)), anti-fraud circuit breaker & durable OAuth recovery ([#411](https://github.com/Draculabo/AntigravityManager/pull/411)), context caching & Gemini compatibility ([#378](https://github.com/Draculabo/AntigravityManager/pull/378), [#392](https://github.com/Draculabo/AntigravityManager/pull/392), [#397](https://github.com/Draculabo/AntigravityManager/pull/397), [#405](https://github.com/Draculabo/AntigravityManager/pull/405), [#508](https://github.com/Draculabo/AntigravityManager/pull/508)).
- **[Strata / Tundra](https://github.com/alesha-pro/Tundra)** — Merged CUDA engine fix with measured +30.2% decode ([PR #5](https://github.com/alesha-pro/Tundra/pull/5)); five Ada (`sm_89`) PRs open (see Local Inference).
- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — Admitted and maintained `max-platform` in the official plugin catalog ([PR #137501](https://github.com/NousResearch/hermes-agent/pull/137501), [#168171](https://github.com/NousResearch/hermes-agent/pull/168171)).
- **[OpenCode](https://github.com/anomalyco/opencode)** — Line-comment modifier-key submit fix ([Issue #61789](https://github.com/anomalyco/opencode/issues/61789), merged upstream in [#62070](https://github.com/anomalyco/opencode/pull/62070)); open PR for Rust/Rune `markdown-*` theme tokens ([#73517](https://github.com/anomalyco/opencode/pull/73517)).
- **Ecosystem fixes** — `EACCES` uploads & Edge TTS v2 `Sec-MS-GEC` in [opencode-telegram-bot](https://github.com/grinev/opencode-telegram-bot) ([#285](https://github.com/grinev/opencode-telegram-bot/pull/285), [#287](https://github.com/grinev/opencode-telegram-bot/pull/287)); merged fixes in [opencode-models-discovery#200](https://github.com/yuhp/opencode-models-discovery/pull/200), [mcp-antigravity#2](https://github.com/BharathASL/mcp-antigravity/pull/2), and [human-search-skill#1](https://github.com/arterm-sedov/human-search-skill/pull/1).

## Infrastructure & Self-Hosted

- **[tailscale-self-hosted-guide](https://github.com/Realmagnum/tailscale-self-hosted-guide)** ([v1.7.1](https://github.com/Realmagnum/tailscale-self-hosted-guide/releases/tag/v1.7.1)) — Self-hosted Headscale (`0.29.x`) + Tailscale guide (EN/RU): internal HTTPS, DERP relays, subnet routing, hardening, and AI-agent rollout runbook. The latest hardening pass covers Ansible and `cloud-init` (`sshd -t` check, lockout fix), Kubernetes sidecar and Compose examples, Traefik/Caddy configs, and GitHub Actions pinned by commit SHA.
- **[rustdesk-address-book](https://github.com/Realmagnum/rustdesk-address-book)** (maintained Rust fork: client compat, HTTPS, hardening) · **[vaultwarden-web-dnd](https://github.com/Realmagnum/vaultwarden-web-dnd)** (Web Vault drag-and-drop) · **[yandex-station-speak](https://github.com/Realmagnum/yandex-station-speak)** (Glagol WSS notifications).

## Stack

- **AI & Inference:** `llama.cpp`, `llama-swap`, `vLLM`, `Ollama`, `Strata` / `Tundra`, GGUF / KV-cache quantization, MTP/n-gram speculative decoding, MCP, Hermes Agent, OpenCode, `GigaAM` / `Whisper`
- **Systems & Infra:** Linux, networking (Oxidized), Tailscale / Headscale, Ansible, `cloud-init`, Kubernetes/Compose examples, Traefik / Caddy, self-hosted services, security hardening, VoIP
- **Languages:** Python, TypeScript / JavaScript, Shell / PowerShell, plus project work in CUDA/C++, Swift, and Rust
