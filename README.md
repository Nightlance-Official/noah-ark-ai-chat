<p align="center">
  <b>English</b> | <a href="README_TH.md">ภาษาไทย</a>
</p>

# Noah Ark AI Chat

**A fast, lightweight, privacy-first Windows desktop AI chat & tool-agent app — 100% free, no account required, no monthly subscription.**

Run **Local AI (Ollama / LM Studio)** completely offline, or plug in your own **Cloud API keys (Google Gemini, OpenRouter, NVIDIA NIM, Groq, DeepSeek, OpenAI, Mistral AI, and custom OpenAI-compatible servers)** in one unified interface.

- **Latest Release (Windows 64-bit):** [Download `NoahArkAIChat_Setup_v1.0.0.exe`](https://github.com/Nightlance-Official/noah-ark-ai-chat/releases/latest)
- **Official Page & Support:** [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial)
- **Companion AI IDE:** [Noah Ark Code Studio](https://github.com/Nightlance-Official/noah-ark-code-studio)

---

## Screenshots

<img width="2880" height="1704" alt="Noah Ark AI Chat image" src="https://github.com/user-attachments/assets/a0a2721a-2de4-492c-af45-8b5c91ded122" />

<img width="2880" height="1704" alt="Noah Ark AI Chat test1" src="https://github.com/user-attachments/assets/020f4e91-6fd3-45b2-aa55-1ad6fbc01470" />


<img width="2880" height="1704" alt="Noah Ark AI Chat test2" src="https://github.com/user-attachments/assets/e7efa98f-efe4-45b6-a107-f6e1d88b0c28" />


---

## Why Noah Ark AI Chat?

- **Zero Lock-In (Local + BYOK):** Use local models for free with Ollama or LM Studio, or connect directly to your own Cloud API keys (including free tiers on Gemini, OpenRouter `:free`, and NVIDIA NIM). No middleman markup, no forced login, no cloud telemetry.
- **Lightweight Native Desktop Performance:** Engineered for Windows with a minimal memory footprint (~90–100 MB idle RAM) and crisp Pure Black (`OLED #000000`), Dark, and Light themes.
- **Built-In Anti-Burn & Zero-Trust Controls:** Prevent runaway API spend with configurable token limits, request-round checkpoints, OpenRouter USD cost caps, automatic Loop Breaker, and confirmation gates before sending local data to external Cloud models.

---

## Key Features

### 1. Multi-Provider AI (Local & Cloud)
- **Local Ollama (`http://127.0.0.1:11434`):** Auto-discovery of installed models + built-in **Local Model Hub** (25 curated models for chat, coding, vision, and audio).
- **Cloud Providers & 7 Quick Presets:** Dedicated cards for **Google Gemini** and **OpenRouter** (`:free` filter & cost tracking) plus **3 Custom OpenAI-Compatible slots** with one-click presets for **NVIDIA NIM, Groq, DeepSeek, OpenAI, Mistral AI, LM Studio (Local), and llama.cpp (Local)**.
- **Full Modern Reasoning & Tool Streaming:** Preserves thinking/reasoning blocks, parallel tool calls, and provider signatures cleanly across multi-step tool loops.

### 2. Multi-Room Concurrent Chat & Native Windows UX
- **Concurrent Multi-Room Execution:** Chat in multiple Local and Cloud rooms simultaneously without blocking the UI, with live status indicators.
- **Real-Time Hardware Monitor:** Live RAM / GPU VRAM readout directly in the sidebar.
- **System Tray & Smart Alerts:** Optionally minimize to tray while AI is replying, with gentle 2-tone sound notifications and Windows taskbar flash when a reply finishes or needs confirmation.
- **Live Bilingual UI (`English | ไทย`):** Switch languages instantly in Settings without restarting.
- **Reliable Local Storage:** Isolated SQLite (WAL mode) database in `%LOCALAPPDATA%\NoahArkChat\` with one-click **Backup**, **Selective Room Restore/Merge**, and lock-safe **Database Compaction (`VACUUM`)**.

### 3. 18 Built-In Opt-In Tools (5 Categories)
All tool categories are opt-in and configurable per room:
- **Core (2):** Local system date/time, safe math calculator.
- **Web (2):** Multi-engine web search (`Auto`, DuckDuckGo, Brave, Tavily) and clean web page reader.
- **Room Files (4):** Search, create, diff-based edit, and compare files saved inside the room's workspace.
- **Local File & Media Utilities (9):** Inspect folders, read local text/code files, visual media description (Vision model), short audio transcription (`<= 60s`), image resizing/conversion, duplicate file scanning/cleanup (via Recycle Bin), and AI-assisted media batch rename (preview-first).
- **Past Chats (1):** Search across previous chat rooms locally.

### 4. Zero-Trust Security & Anti-Burn Engine
- **Two Cloud Confirmation Policies:** `Standard` (UX-first with *"Allow Rest of This Turn"* for safe web steps) and `Strict` (confirm every sensitive/external action).
- **Anti-Burn Guardrails:** Pause and ask before exceeding your configured per-turn Cloud token limit, API round checkpoint, or OpenRouter cost cap.
- **Loop Breaker & Secret Redaction:** Automatically breaks repetitive tool/parse loops and strips API keys from error logs.
- **Protected AppData Guard:** Blocks generic file tools from reading protected application configuration/database folders.

### 5. Companion IDE & External Plugin Architecture
- **Noah Ark Code Studio Bridge:** Automatically detects [Noah Ark Code Studio](https://github.com/Nightlance-Official/noah-ark-code-studio) if installed and lets you hand off the current project folder, model selection, and conversation context in one click.
- **Opt-In Plugin Manager:** Install external `.zip` plugins from Settings with Zip-Slip protection, SHA-256 tamper verification, and isolated subprocess execution.

---

## Installation & Updating

1. Download **`NoahArkAIChat_Setup_v1.0.0.exe`** from the [Releases page](https://github.com/Nightlance-Official/noah-ark-ai-chat/releases/latest).
2. Run the installer and follow the wizard (no Python installation required).
   > **Note on Windows SmartScreen:** Because this is an independent desktop release without a paid EV code-signing certificate, Windows may show a blue *"Windows protected your PC"* prompt on first run. Click **More info** -> **Run anyway** to proceed safely.
3. On first launch, choose **Local Ollama** or enter your **Cloud API Key** in **Settings**.
4. **Updating to a newer version:** Click **Check for Updates** in **Settings -> About**, download the new installer, and install right over the previous version. All chats, settings, and attachments in `%LOCALAPPDATA%\NoahArkChat\` are preserved automatically.

### System Requirements
- **OS:** Windows 10 / Windows 11 (64-bit)
- **RAM:** 4 GB minimum (8 GB+ recommended; 16 GB+ if running local Ollama models)
- **Optional:** [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/) for offline local models; optional custom `FFmpeg` path for media/audio tools (not bundled).

---

## License & Open Source Notices

Noah Ark AI Chat is distributed as freeware for personal and commercial use.

This application dynamically links to **Qt for Python (PySide6)** and **Qt6** libraries licensed under the **GNU Lesser General Public License v3.0 (LGPLv3)**. All Qt/PySide6 shared libraries (`.dll` / `.pyd`) remain separate, replaceable files inside the installation directory in compliance with LGPLv3 Section 4(d)(1). Full third-party notices are included in `THIRD-PARTY-LICENSES.txt` and viewable inside **Settings -> About -> Open Source Licenses**.

---

## Contact & Feedback

- **Official Page:** https://www.facebook.com/NightlanceOfficial
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/Nightlance-Official/noah-ark-ai-chat/issues)
