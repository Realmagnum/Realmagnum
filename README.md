# Hi there, I'm Magnum 👋

Systems & macOS Engineer | Local AI & Infrastructure Enthusiast

---

## 🛠 Featured Open Source Contributions

### [Golosok](https://github.com/Berliner187/Golosok) — Native macOS Voice & Local AI Assistant (Swift, AppKit)

Core contributions focusing on system-level macOS integrations, low-level window management, network resilience, and real-time LLM inference:

* **Global AI Text Selection Transform ([PR #8](https://github.com/Berliner187/Golosok/pull/8) · [Issue #7](https://github.com/Berliner187/Golosok/issues/7))**
  * Built an end-to-end macOS selection transformation system triggered via a dedicated global Carbon hotkey (`⌥ + ⇧ + Space`).
  * Combined non-destructive Accessibility API text extraction (`kAXSelectedTextAttribute`) with clipboard synthesis fallback (`Cmd+C`).
  * Designed a floating prompt palette floating over native Full Screen Spaces (`KeyableSelectionPanel` at `.screenSaver` level) with circular arrow navigation and dynamic height.
  * Implemented an active-screen status pill overlay with background hover tracking (`activeAlways`) and direct click-to-cancel event handling.
  * Structured automatic note history persistence in clean localized sections with distinct purple AI badge indicators.

* **Real-time SSE Streaming & Reasoning Controls ([PR #6](https://github.com/Berliner187/Golosok/pull/6))**
  * Implemented Server-Sent Events (SSE, `stream: true`) client over `URLSessionDataDelegate` streaming tokens into SwiftUI markdown views with live auto-scroll.
  * Added live reasoning stream in italics, transitioning seamlessly into a collapsible `▶ 💭 Reasoning` accordion once generation completes.
  * Designed dynamic token headroom calculation (`minTokensForOutput = approxPromptTokens + 512`) preventing note truncation.
  * Added reasoning effort controls (`low`, `medium`, `high`) and reasoning token budgets to curb runaway thinking loops on local models (Qwen, DeepSeek R1).
  * Solved macOS App Transport Security (ATS) precedence conflicts allowing plain HTTP inference to Tailscale CGNAT subnets (`100.64.0.0/10`).

* **Per-Provider Configuration Persistence ([PR #10](https://github.com/Berliner187/Golosok/pull/10) · [Issue #9](https://github.com/Berliner187/Golosok/issues/9))**
  * Re-architected provider settings storage from flat global keys to isolated per-provider entries (`ai.provider.<id>.*`).
  * Ensured custom endpoints (Tailscale/LAN) and models are never wiped when switching between provider presets.

* **macOS Accessibility Signature Mismatch Detection ([PR #5](https://github.com/Berliner187/Golosok/pull/5))**
  * Diagnosed and resolved silent macOS TCC permission failures caused by code signature invalidation across dev/ad-hoc builds.
  * Added proactive signature mismatch detection, actionable re-add guidance, and automated re-check upon app activation.

* **Release Status Indicator ([PR #4](https://github.com/Berliner187/Golosok/pull/4))**
  * Added dynamic update badge and version freshness indicator in About view.

---

## 💻 Tech Stack & Interests

* **Languages & Frameworks:** Swift, SwiftUI, AppKit, Objective-C / C bridges, Python, Shell (Bash/Zsh)
* **macOS Internals:** Accessibility API (`AXUIElement`), TCC permissions, Carbon Event HotKeys, `CGEvent` synthesis, `NSPanel` / WindowServer levels, `URLSession` SSE streaming
* **AI & Local Inference:** llama.cpp, llama-swap, Ollama, vLLM, OpenAI-compatible APIs, Reasoning Models (DeepSeek R1, Qwen Thinking, o1)
* **Networking & Systems:** Tailscale (CGNAT routing, exit nodes, headscale), ATS rules, HTTP/HTTPS proxies, Linux system administration

---

## 📈 Planned Additions (Draft / In Progress)

- [ ] Additional systems & open-source projects
- [ ] Architecture notes and benchmarks
- [ ] Personal tooling and automation scripts

