<p align="center">
  <b>English</b> | <a href="README_TH.md">ภาษาไทย</a>
</p>

# Noah Ark AI Chat

**A fast, lightweight, privacy-first Windows desktop AI chat & tool-agent app — 100% free, no account required, no monthly subscription.**

Run **Local AI (Ollama / LM Studio / llama.cpp)** completely offline, or connect your own **Cloud API keys (Google Gemini, OpenRouter, NVIDIA NIM, Groq, DeepSeek, OpenAI, Mistral AI, and custom OpenAI-compatible servers)** in one unified native desktop interface.

- **Latest Release (Windows 64-bit):** [Download `NoahArkAIChat` (v1.1.0)](https://github.com/Nightlance-Official/noah-ark-ai-chat/releases/latest)
- **Official Website:** [nightlance.pages.dev](https://nightlance.pages.dev) · [Plugin Hub (`#plugins`)](https://nightlance.pages.dev/#plugins)
- **Official Page & Support:** [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial)
- **Companion Desktop Apps:** [Noah Ark Code Studio](https://github.com/Nightlance-Official/noah-ark-code-studio) · [Ark Image Gen](https://github.com/Nightlance-Official/ark-image-gen) · [Nightlance Downloader Pro](https://github.com/Nightlance-Official/nightlance-downloader)

---

## Screenshots

<!-- Replace the <img> tags below when updated v1.1.0 screenshots are ready -->
<img width="2880" height="1704" alt="Noah Ark AI Chat workspace" src="https://github.com/user-attachments/assets/a0a2721a-2de4-492c-af45-8b5c91ded122" />

<img width="2880" height="1704" alt="Noah Ark AI Chat tools and settings" src="https://github.com/user-attachments/assets/020f4e91-6fd3-45b2-aa55-1ad6fbc01470" />

<img width="2880" height="1704" alt="Noah Ark AI Chat multi-provider view" src="https://github.com/user-attachments/assets/e7efa98f-efe4-45b6-a107-f6e1d88b0c28" />

---

## Why Noah Ark AI Chat?

- **Zero Lock-In (Local + BYOK):** Use local models offline for free with Ollama, LM Studio, or `llama.cpp`, or connect directly to your own Cloud API keys (including free tiers on Gemini, OpenRouter `:free`, and NVIDIA NIM). No middleman markup, no forced account login, no background telemetry.
- **Pre-Send Cloud Privacy Shield:** Optionally mask sensitive personal data locally in RAM before prompts leave your PC, then restore original values automatically in the AI's response.
- **Lightweight Native Desktop App:** Engineered natively for Windows (~90–100 MB idle RAM) with Pure Black (`OLED #000000`), Dark, and Light themes (`11–18 pt` adjustable font size).
- **Anti-Burn & Zero-Trust Controls:** Prevent unexpected API bills with configurable token limits, request-round checkpoints, OpenRouter USD spending caps, automatic Loop Breaker, and human-in-the-loop confirmation gates before local data is sent to Cloud models.

---

## Key Features

### 1. Multi-Provider AI (Local & Cloud)
- **Local Ollama (`http://127.0.0.1:11434`):** Automatic discovery of installed models + built-in **Local Model Hub** featuring 25 curated models for chat, coding, vision, and audio.
- **Cloud Providers & Quick Presets:** Dedicated configuration cards for **Google Gemini** and **OpenRouter** (`:free` model filter & USD cost tracking), plus **3 Custom OpenAI-Compatible slots** with one-click presets for **NVIDIA NIM, Groq, DeepSeek, OpenAI, Mistral AI, LM Studio (Local), and llama.cpp (Local)**.
- **Reasoning & Tool Streaming:** Preserves thinking/reasoning blocks, image/text file attachments, parallel tool calls, and provider signatures cleanly across multi-step tool loops.

### 2. Pre-Send Privacy Shield (Per-Room Toggle)
- Automatically detects and replaces sensitive fields with neutral placeholders (such as `[PHONE_1]`, `[EMAIL_1]`) **before** sending prompts to external Cloud APIs, then unmasks them locally when responses arrive. Mapping tables exist strictly in local RAM.
- Built-in checksum/format detection for **Thai & international formats**: Thai 13-digit National ID, US SSN, IBAN account numbers, Thai (`0x` / `+66`) and international phone numbers, email addresses, 15–16 digit credit cards (Visa / Mastercard / Amex), and common API keys/tokens (including AWS).

### 3. Desktop Productivity, Quick Overlay & Multi-Room UX
- **Quick Overlay & Screen Snip (`v1.1.0`):** Summon a compact floating chat overlay or snip a screen region directly into your conversation without switching windows.
- **Concurrent Multi-Room Chat:** Run multiple Local and Cloud conversations simultaneously without blocking the UI, complete with branching conversation history (edit earlier prompts without losing previous branches) and `.md` / `.txt` export.
- **Real-Time Hardware Monitor & System Tray:** Live RAM / GPU VRAM readout in the sidebar, one-click local model unload, optional minimize-to-tray, 2-tone completion sound alerts, and Windows taskbar flash.
- **Live Bilingual UI (`English | ไทย`):** Switch interface language instantly in Settings without restarting.
- **Reliable Local Storage:** Isolated SQLite (WAL mode) database in `%LOCALAPPDATA%\NoahArkChat\` with one-click **Backup**, **Selective Room Restore/Merge**, and lock-safe **Database Compaction (`VACUUM`)**.

### 4. 18 Built-In Opt-In Tools (5 Categories) + MCP (`stdio`)
All tool categories are opt-in and toggled independently per chat room:
- **Core (2):** `get_datetime` (timezone-aware date/time & interval math) and `calculator` (expressions, unit conversions, dec/hex/bin/oct base conversions).
- **Web (2):** `web_search` (`Auto`/DuckDuckGo, Brave, Tavily) and `read_url` clean page extractor.
- **Room Files (4):** `search_room_files` (text/Regex/JSON/hash), `create_file`, `edit_room_file` (with interactive **Diff** preview), and `compare_room_files`.
- **Local File & Media Utilities (9):** `inspect_folder` (read-only), `read_local_file`, `describe_media` (Vision AI), `listen_audio` (`<= 60s` Audio AI transcription/summary), `process_images` (non-destructive resize/rotate/flip), `scan_duplicate_files`, `clean_duplicate_files` (moves to Recycle Bin after confirmation), and `preview_media_rename` / `apply_media_rename` (rule-based or Vision AI batch rename with mandatory preview).
- **Past Chats (1):** `search_past_chats` across non-archived local rooms.
- **MCP Client (`stdio`, `v1.1.0`):** Connect external local Model Context Protocol (`stdio`) tool servers under the same confirmation and anti-burn guardrails.

### 5. Zero-Trust Security & Anti-Burn Engine
- **Two Cloud Confirmation Policies:** `Standard` (practical UX with *"Allow Rest of This Turn"* for safe web steps) and `Strict` (explicit confirmation displaying tool name, file path, and parameters before any external/sensitive action).
- **Anti-Burn Guardrails:** Configurable context window up to `1,048,576` tokens, Max Tokens, per-turn Cloud token limit, API round checkpoint, OpenRouter USD cap, automatic `429` rate-limit handling, and Loop Breaker.
- **Protected AppData Guard & Secret Redaction:** Blocks generic file tools from accessing protected app configuration/database directories and strips API keys from error logs.

### 6. Companion Apps & External `.zip` Plugin Ecosystem
- **1-Click IDE Handoff:** Pairs automatically with [Noah Ark Code Studio](https://github.com/Nightlance-Official/noah-ark-code-studio) to transfer workspace folder, active model, and conversation context in one click.
- **External `.zip` Plugin Manager:** Install `.zip` plugins with Zip-Slip protection, SHA-256 tamper verification, isolated subprocess execution, inline chat image preview, one-click `--install-plugin` registration for companion apps, and **Live Banner & Timed Reminders** (`HH:MM` alerts with zero background RAM usage when closed).
- **Official Add-ons & Bridges:** Browse free standalone plugins (`Ark Daily Toolkit`, `Ark YouTube Transcript`) and companion app bridges (`Ark Image Gen`, `Nightlance Downloader Pro`) at the [Nightlance Plugin Hub](https://nightlance.pages.dev/#plugins) or [noah-ark-plugins](https://github.com/Nightlance-Official/noah-ark-plugins).

---

## Installation & Updating

1. Download **`NoahArkAIChat_Setup_v1.1.0.exe`** from the [Releases page](https://github.com/Nightlance-Official/noah-ark-ai-chat/releases/latest).
2. Run the installer and follow the setup wizard (no separate Python installation required).
   > **Note on Windows SmartScreen:** Because this is an independent desktop release without a paid EV code-signing certificate, Windows may display a blue *"Windows protected your PC"* prompt on first run. Click **More info** -> **Run anyway** to proceed.
3. On first launch, select **Local Ollama** or enter your **Cloud API Key** in **Settings**.
4. **Updating to a newer version:** Click **Check for Updates** in **Settings -> About**, download the latest installer, and install directly over your existing version. All chats, settings, plugins, and attachments in `%LOCALAPPDATA%\NoahArkChat\` are preserved automatically.

### System Requirements
- **OS:** Windows 10 / Windows 11 (64-bit)
- **RAM:** 4 GB minimum (8 GB+ recommended; 16 GB+ if running local Ollama models)
- **Optional:** [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/) for offline local models; optional custom `FFmpeg` path for local audio/media tools (not bundled).

---

## License & Open Source Notices

Noah Ark AI Chat is distributed as **100% freeware** (Free Forever) for personal and commercial use.

This application dynamically links to **Qt for Python (PySide6)** and **Qt6** libraries licensed under the **GNU Lesser General Public License v3.0 (LGPLv3)**. All Qt/PySide6 shared libraries (`.dll` / `.pyd`) remain separate, replaceable files inside the installation directory in compliance with LGPLv3 Section 4(d)(1). Full third-party notices are included in `THIRD-PARTY-LICENSES.txt` and viewable inside **Settings -> About -> Open Source Licenses**.

---

## Contact & Feedback

- **Official Website:** https://nightlance.pages.dev
- **Official Facebook Page:** https://www.facebook.com/NightlanceOfficial
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/Nightlance-Official/noah-ark-ai-chat/issues)
