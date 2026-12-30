# Doxa™ Presentation Studio — AI-Agent-Powered Worship Software (Releases)

Official public **Windows** and **macOS** installer releases for **Doxa™ Presentation Studio** by **Alvin Belmonte / [AwtomateAI](https://awtomateai.com/doxa)** — an offline-first worship presentation studio for English & Filipino churches powered by a **built-in Master Orchestrator AI Agent & MCP Server**.

> **Note:** This repository hosts **official compiled release binaries only** (source code is private).

---

## Download Latest Release — v0.4.0 (Windows & macOS)

| Platform | Direct Installer | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Windows 10/11 (64-bit)** | [Doxa-Setup-0.4.0-Public.exe](https://github.com/sanau0716/doxa-releases/releases/download/v0.4.0/Doxa-Setup-0.4.0-Public.exe) | 149.1 MB | `F58E3372C0A7EA17408CB93D58CE3273E56301CD0F68E52D1D229A9E8F1EF5DE` |
| **macOS (Apple Silicon M1–M4)** | [Doxa-0.4.0-Public-arm64.dmg](https://github.com/sanau0716/doxa-releases/releases/download/v0.4.0/Doxa-0.4.0-Public-arm64.dmg) | 159.6 MB | `EA2CADC369712139BC2E6C4432936EA872AA9AD02BC449C36D3827DDABBDD580` |
| **macOS (Intel x64)** | [Doxa-0.4.0-Public-x64.dmg](https://github.com/sanau0716/doxa-releases/releases/download/v0.4.0/Doxa-0.4.0-Public-x64.dmg) | 166.4 MB | `242594F90A6F9D38BF715AAC1F1B0A5E2E2D1F600E990224DEEC4F5D98CACB66` |

- **Release Notes:** [v0.4.0 Release Page](https://github.com/sanau0716/doxa-releases/releases/tag/v0.4.0)
- **Product Page & Plan Details:** [https://awtomateai.com/doxa](https://awtomateai.com/doxa)

*First-time install notes:*
- **Windows:** If Windows SmartScreen appears before code signing is complete, click **More info** → **Run anyway**.
- **macOS:** Open the `.dmg`, drag **Doxa** to **Applications**, then on first launch open **System Settings → Privacy & Security → Open Anyway**.
- **iPhone / iPad:** No App Store install needed — connect on the same church Wi-Fi in Safari for Wireless Remote (`/remote`), Stage Monitor (`/output/stage`), or Congregation QR View (`/follow`).

---

## Built-In AI Agent Architecture (Master Orchestrator)

Doxa is engineered with the same deterministic guardrails and agentic orchestration principles used in production AI automation systems:

- **Provider-Agnostic ReAct Tool-Calling Loop:** Runs natively against **self-hosted offline LLMs** (`Ollama` 3B/7B, `LM Studio`, or a 2nd church LAN PC) *or* **BYO Cloud APIs** (`OpenAI`, `Google Gemini`, `Groq`, `OpenRouter`, `DeepSeek`, `Anthropic Claude`)—zero monthly lock-in and **100% dormant by default** until configured.
- **19 Validated Tools Split by Safety Boundary:**
  - **13 Prep & Orchestration Tools (Immediate):** `get_studio_context`, `search_songs`, `fetch_song_lyrics`, `create_song`, `lookup_bible`, `find_verse_semantic`, `add_song_to_order`, `add_scripture_to_order`, `build_and_queue_sermon_deck`, `create_custom_slides_item`, `reorder_or_remove_order_item`, `set_mode_or_background`, `audit_service_order`
  - **6 Live On-Air Broadcast Tools (Human-in-the-Loop Safe Mode):** `project_scripture_live`, `project_order_item_live`, `control_timer`, `send_stage_note`, `send_sanctuary_alert`, `trigger_panic_override` — **staged for 1-click operator approval by default** so the AI never flashes an unapproved slide during worship.
- **Zero Scripture Hallucination:** Every Bible verse is queried verbatim from the local **SQLite FTS5** database—never generated from LLM memory.
- **File Attachments & Persistent Skills Library:** Attach `PDF`, `PPTX`, `DOCX`, or images directly inside the AI Orchestrator chat and reuse custom persistent prompt/workflow skills across services.
- **Built-In MCP Server (`doxa-worship-mcp`, JSON-RPC 2.0 at `/mcp`):** Ready to connect **n8n workflows** and external AI agents directly to Doxa.

---

## Key Worship Studio Highlights

- **100% Offline-First Desktop App (Windows & macOS)** with built-in **Lite Mode** (runs smoothly on older 4–8 GB RAM church laptops)
- **5 Pre-Loaded Public-Domain Bibles** (`ASV`, `BSB`, `KJV`, `TLAB Tagalog 1905`, `CEB Cebuano 1917` — 155,494 verses) + Softcopy Bible Importer (8 formats)
- **Bilingual Parallel or Single-Language Toggle** (up to 2-way in Community Free, 3-way in Pro Church)
- **Volunteer-Proof `Studio ↔ Go Live` Switcher** + `Ctrl+K` Spontaneous Worship Jump + `Backspace` Undo Live
- **Live Congregation View via QR Code** — no app download required (synced lyrics/PDF slides, personal Bible switching, verse bookmarks, `.txt` sermon notes export)
- **Faithful `PPTX`, `DOCX`, `PDF` & Video Imports** (preserves original design + PowerPoint click-build animations)
- **Bulk Song Library Migrator** (EasyWorship 6/7, ProPresenter 4–7, OpenLP, OpenSong, FreeShow, SongBeamer, VideoPsalm, Quelea, ChordPro, CCLI SongSelect)

---

## Plans Overview

| Plan | Pricing (PH / Global) | Highlights |
| :--- | :--- | :--- |
| **Community Free** | **₱0 / $0 Forever** | Zero watermarks, no expiry, 5 offline Bibles + importer, Sanctuary output, Lite Mode, Go Live lock, 2-way parallel Bibles, AI Find-That-Verse, Congregation QR Sync, 10-format song migrator |
| **Pro Church** | ₱299/mo · ₱2,990/yr · ₱6,990 Lifetime ($12/mo · $119/yr · $249 Lifetime) | Everything in Free + Stage/Foldback Display (monitor & tablet), OBS/vMix transparent lower-thirds, 3-way parallel Bibles, self-hosted localhost/LAN AI Copilot & Slides, offline hardware-locked `DOXA2` key (30-day free trial once per device) |
| **Ministry Network** | ₱699/mo · ₱6,990/yr · ₱14,990 Lifetime ($29/mo · $279/yr · $549 Lifetime) | Everything in Pro + multi-campus licensing, shared libraries, priority Sunday support & custom MCP integrations |

---

## System Requirements

- **OS:** Windows 10/11 (64-bit) or macOS 12+ (Apple Silicon M1–M4 & Intel x64), 400 MB free disk space
- **Companion Devices:** Any iPhone, iPad, or Android tablet via Safari/Chrome on church Wi-Fi (`/remote`, `/output/stage`, `/follow`)
- **Minimum:** Dual-Core 2.0 GHz+, 4 GB RAM (enable Lite Mode on 4–8 GB laptops)
- **Recommended (Motion Shaders / OBS / Local AI):** Quad-Core i5 / Ryzen 5 / Apple Silicon M1+, 8–16 GB RAM

---

Built by **Alvin Belmonte** — AI Automation Specialist & AI Agent Developer · [awtomateai.com](https://awtomateai.com) · [admin@awtomateai.com](mailto:admin@awtomateai.com)
