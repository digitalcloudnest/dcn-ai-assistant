# DCN AI Assistant — Release Notes & Changelog

---

## Release `2027-01-02` — Core & Orbit Brand Identity, Native Windows PE Metadata & Icon, GPG Release Signing & Package Manager Support

### 🌟 Highlights
Embeds the new **DigitalCloudNest Core & Orbit** brand icon, official Windows `VS_VERSION_INFO` metadata, and an `asInvoker` Windows 10/11 UAC manifest directly into Windows executables (`rsrc_windows_amd64.syso`), updates desktop UI and multi-size favicons, hardens Windows builds with native Win32 Registry/Toolhelp APIs and reproducible `-trimpath` compilation, introduces **Ed25519 OpenPGP cryptographic signing (`SHA256SUMS.txt.asc`)**, and adds official **Homebrew Tap (`macOS` & `Linux`)**, **Microsoft `winget` (`Windows`)**, and **IDE Comparison** documentation.

- **Unified Core & Orbit Brand Icon, Windows PE `VersionInfo` & UAC Manifest** (`rsrc_windows_amd64.syso`, `favicon.ico`, `Sidebar.jsx`):
  - Embedded a 5-resolution (`16×16`, `32×32`, `48×48`, `64×64`, and `256×256` PNG) native Windows PE icon resource, full `VS_VERSION_INFO` (`CompanyName: DigitalCloudNest`, `ProductName: DCN AI Assistant`, `FileVersion: 2027.1.2.0`), and an `asInvoker` Windows 10/11 UAC application manifest directly into `DCN-AI-Assistant-windows-amd64.exe` and `DCN-AI-Assistant-Pro-windows-amd64.exe`.
  - Updated in-app Sidebar vector/icon assets and multi-device browser/PWA favicons (`favicon.ico`, `favicon-32x32.png`, `favicon-16x16.png`, `apple-touch-icon.png`).
- **Native Win32 Hardening & Reproducible `-trimpath` Builds**:
  - Replaced external CLI subprocess calls on Windows with direct Win32 APIs (`RegOpenKeyEx`/`RegQueryValueEx` for hardware `MachineGuid` lookup, preserving existing `DCN-MCH-...` IDs, and Win32 Toolhelp snapshots for clean child process-tree termination), pinned Win32 DLL loading to `%SystemRoot%\System32`, and enabled `-trimpath` across all 10 cross-platform release targets.
- **Cryptographic OpenPGP Release Signing (`SHA256SUMS.txt.asc`)**:
  - Published the official DigitalCloudNest Ed25519 Release Signing public key (`DCN-RELEASE-SIGNING-KEY.asc`, Fingerprint `973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE`) and detached `SHA256SUMS.txt.asc` signature verification workflow across GitHub Releases and WebPortal downloads.
- **Expanded Public Documentation Suite** (`IDE_COMPARISON.md`, `INSTALLATION_HOMEBREW_WINGET.md`):
  - Added architectural comparison guide (**DCN AI Assistant vs. Cursor, ChatGPT Desktop & OpenWebUI**) and terminal package-manager installation guide covering **Homebrew Tap** (`brew install digitalcloudnest/tap/dcn-ai-assistant-pro`) and **Windows Package Manager** (`winget install DigitalCloudNest.DCNAIAssistant.Pro`).

---

## Release `2026-12-26` — Model Catalog Update, WebPortal (`ai-ide.digitalcloudnest.com`) & GitHub Docs Links & Production Launch Polish

### 🌟 Highlights
Removes the unavailable `Gemini 4 Argon` preset (with automatic seamless fallback to `Gemini 4 Hydrogen` for existing configurations), adds direct **WebPortal Licensing** (`https://ai-ide.digitalcloudnest.com/`) and **GitHub Product Docs** hyperlinks inside **DCN Settings & API**, standardizes corporate copyright links to `https://www.digitalcloudnest.com/`, and ensures silent background GUI startup across all Windows builds.

- **Gemini Model Catalog & Automatic Preset Migration**:
  - Removed the unavailable `gemini-4-argon` preset from the active Gemini catalog (`Gemini 4 Hydrogen`, `Gemini 4 Carbon`, `Gemini 4 Neon`, `Gemini 3.8 Flash`, `Gemini 3.6 Flash`, and `Gemini 3.5 Flash-Lite` remain active).
  - Added `NormalizeModelID` migration across settings load/save, endpoint resolution, and streaming so any previously saved `gemini-4-argon` selection transparently upgrades to `gemini-4-hydrogen`.
- **Direct WebPortal Licensing, GitHub Docs & Corporate URLs in Settings**:
  - Updated all Pro activation, upgrade, download, and license-renewal links in **DCN Settings, License & Multi-Provider API** and backend notices to point directly to `https://ai-ide.digitalcloudnest.com/`.
  - Added one-click **`Docs`** (header) and **`GitHub Docs`** (footer) hyperlinks opening `https://github.com/digitalcloudnest/dcn-ai-assistant/tree/main/docs`.
  - Standardized all copyright notices across the desktop UI and documentation to `© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.`.
- **Silent Windows GUI Flag for Local `Pro-Dev` Build** (`build-pro-dev.bat`):
  - Added `-H=windowsgui` to `build-pro-dev.bat` matching `build-cross.bat` and `build.bat` so Windows builds launch without opening a background CMD window.

---

## Release `2026-12-06` — Pro/Trial License Persistence Fix, OS First-Launch Guides & Role Support Channels

### 🌟 Highlights
Fixes a critical Settings persistence bug where clicking **Save Settings** after activating a Pro or 15-Day Trial license key cleared the active license, adds OS first-launch SmartScreen/Gatekeeper verification instructions for Community & Pro binaries, and standardizes `[AI Chat]` role-based support and licensing channels.

- **Pro & 15-Day Trial License Key Persistence on `Save Settings`**:
  - Fixed a state overwrite issue where activating a Pro or 15-Day Free Trial Ed25519 key via **Activate** and then clicking **Save Settings** submitted a stale empty `licenseKey` field, resetting the UI back to Community mode.
  - Added defense-in-depth protection in both `POST /api/settings` (preserving the stored `LicenseKey` whenever an incoming settings payload omits it; license removal remains exclusively handled by **Deactivate** / `DELETE /api/license`) and `SettingsModal.jsx`, verified by `TestSettingsSavePreservesActivatedLicenseKey`.
- **OS First-Launch & `SHA256SUMS.txt` Verification Guides** (`QUICK_START.md`, `RELEASE_BODY.md`):
  - Added step-by-step checksum verification and first-launch instructions for **Windows PowerShell** (`Get-FileHash`, SmartScreen `More info → Run anyway` / `Unblock-File`), **macOS Apple Silicon & Intel** (`shasum -a 256`, `chmod +x`, `xattr -d com.apple.quarantine` / **System Settings → Privacy & Security → Open Anyway**), and **Ubuntu / Linux** (`sha256sum`, `chmod +x`) covering both Community and Pro executables.
- **Dedicated `[AI Chat]` Support, Licensing & Security Channels**:
  - Standardized role-based contact addresses (`support@DigitalCloudNest.com`, `billing@DigitalCloudNest.com`, `queries@DigitalCloudNest.com`, `security@DigitalCloudNest.com`, and `contact@DigitalCloudNest.com`) with `[AI Chat]` subject prefixes and unified `© 2026 DigitalCloudNest (DigitalCloudNest.com). All rights reserved.` notices across all documentation.

---

## Release `2026-12-05` — Sealed `AES-256-GCM` Chat History (`.dcnchat`), Live Log `Sync()` & Virtual-Env Context Guardrails

### 🌟 Highlights
Seals all workspace and standalone chat histories inside **`AES-256-GCM` encrypted `.dcnchat` containers** (with automatic in-place migration of legacy `.json` sessions), ensures Windows Explorer reflects live file sizes on open daily logs (`Sync()`), and excludes virtual-environment/cache folders (`.venv`, `venv`, `.pytest_cache`, `.terraform`, `target`) from folder-wide AI context selection.

- **Default Mode Sealed Encrypted Chat History (`.dcn-chat-*.dcnchat`)**:
  - Compresses (`zlib`) and encrypts (`AES-256-GCM`, `DCNCHAT1:...`) every chat session so external text editors, browser extensions, and third-party AI tools cannot read or ingest raw `.dcn-chat-*` transcripts from disk.
  - **Seamless In-Place Legacy Migration**: Automatically converts existing `.dcn-chat-*.json` sessions into sealed `.dcnchat` files when listed or opened and blocks direct `/api/files/read` and `/api/files/write` editor access on `.dcn-chat-*` files.
  - Added **`AES-256 Sealed`** UI badges in the Chat History drawer and Code Generator **`+ Chat History`** picker.
- **Real-Time NTFS / OS Log Metadata Flushing**:
  - Calls `Sync()` immediately on `INFO`, `WARN`, `ERROR`, and `FATAL` writes (and throttled every `2s` on `DEBUG` and `TRACE` bursts) across both `logs/app.log` and `logs/dcn-<level>-YYYY-MM-DD.log` so Windows File Explorer and live tailing tools see non-zero file sizes and latest entries while DCN AI Assistant remains open.
- **Automatic Virtual-Environment & Tool Cache Exclusion**:
  - Added `.venv`, `venv`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.terraform`, and `target` to `defaultIgnoredNames` so selecting a Python, Terraform, or Rust folder in **DCN Docs Generator**, **Code Generator**, or **Chat Multi-Context** never sweeps thousands of virtual-environment/plugin files into the prompt context window.
- **Expanded Diagnostic Logging Documentation**:
  - Documented the full 6-level logging architecture (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`), dual-output routing, log line anatomy, subsystem tags, live `Sync()` behavior, midnight rotation, and 30-day retention across [FEATURES_GUIDE.md](FEATURES_GUIDE.md), [TROUBLESHOOTING_FAQ.md](TROUBLESHOOTING_FAQ.md), and [PAGE_BY_PAGE_USER_MANUAL.md](PAGE_BY_PAGE_USER_MANUAL.md).

---

## Release `2026-12-03` — Multi-File Project Runner & Explorer-Style Hierarchical Tree Pickers

### 🌟 Highlights
Introduces **Pro Multi-File Workspace Project Execution** (with automatic `.venv` & dependency provisioning and live web-server streaming) and replaces flat `<select>` dropdowns across all six workspace views with **top-layer Explorer-style hierarchical folder & file tree pickers**.

- **Multi-File Workspace Project Execution (`Execute Project [PRO]`)**:
  - Added **`Scratchpad`** vs. **`Execute Project [PRO]`** mode toggle to execute multi-file entrypoints (`run.py`, `main.py`, `cmd/server/main.go`, `src/index.js`, `Main.java`, `Cargo.toml`, `main.tf`) inside the workspace directory with full package, relative module, SQLite DB, and static asset resolution.
  - **Automatic `.venv` & Dependency Provisioning (`Auto-install deps`)**: Automatically creates/reuses `.venv` and installs `requirements.txt` (Python), runs `go mod tidy` (Go), or runs `npm install` (Node.js / TypeScript) before launching.
  - **Live SSE Console, Web Server Detection & Process-Tree Termination**: Streams `stdout`/`stderr` in real time (`/api/playground/run/stream`, up to 15m), auto-detects bound local URLs (e.g., Flask/FastAPI/Express/Go servers) with a clickable **`Open Live App`** button, and stops the entire process tree cleanly (`/api/playground/stop`) via Windows Job Objects / `taskkill /T /F` and Unix process groups.
- **Explorer-Style Hierarchical Folder & File Tree Pickers Across All Views**:
  - Built reusable top-layer Popover & checklist components using native `popover="auto"` + CSS Anchor Positioning (`@supports (position-area: block-end)`) so dropdowns never clip inside scrollbars:
    - **Code Editor**: `Open File (N)...` beside `New File` + `Select File from Workspace (N)...` beside `Create New File`.
    - **DCN Code Generator**: `Pick Folder...` / `Modify File...` beside `Target File Path`, `Spec / Context File` tree picker, and **`+ Multi-Context Files PRO`** tri-state folder/file checklist.
    - **DCN Docs Generator**: Hierarchical **`Pick Folder...`** beside `Save Target Path` (alongside the Explorer multi-file/folder selector).
    - **Language Playground**: `Select File from Explorer...` in Scratchpad mode + **`Project Directory:`** and **`Main Entrypoint:`** (with `Entry` star badges) in `Execute Project PRO`.
    - **AI Diagram Studio**: `Select File from Explorer...` highlighting `.mmd` / `.mermaid` diagram files alongside source files.
    - **AI Assistant Chat**: **`Selected Folder:`** folder tree (plus inline `Folder...` save pickers) + **`+ Files PRO`** tri-state folder/file multi-context checklist.

---

## Release `2026-12-01` — Terraform (`HCL`), `<end of token>` Plan Tracker, Analytics `Model` Dimension & Multi-Level Logging

- **15th Language — Terraform (`HCL` / `.tf`)**:
  - Added **Terraform (`HCL`)** across **Language Playground** (`terraform init -backend=false` + `terraform validate` + `terraform fmt`), **DCN Code Generator**, and **AI Assistant Chat** (`main.tf` inference and `#` thinking comments).
- **Smart `<end of token>` (`eosReached`) & Internal Generation Plan**:
  - Detects explicit end-of-sequence signals across OpenAI/Nebius/Ollama (`stop`), Claude (`end_turn`), and Gemini (`STOP`), suppressing `Continue Generating` when responses finish naturally.
  - Tracks planned vs. completed files (`Internal Generation Plan: X / Y planned files completed`), resumes pending files cleanly, and halts duplicate file generation loops automatically.
- **Code Generator `+ Chat History` & Docs Generator Enhancements**:
  - Attach saved `.dcn-chat-*.json` sessions (across root and subfolders) in **DCN Code Generator** (`/api/chat/history/all`).
  - Added **`Continue Generating`** across all 5 Docs Generator modes, Explorer-style hierarchical **Workspace Explorer** file/folder selection, and automatic normalization of stale training-cutoff copyright years (e.g., `© 2023` → `2026`).
- **Consolidated `app.log` + Daily Per-Level Logs**:
  - Always writes consolidated operational events to `logs/app.log` alongside separate daily files `logs/dcn-<level>-YYYY-MM-DD.log` (`INFO`, `ERROR`, `FATAL` always captured; configurable verbosity from `TRACE` and `DEBUG` up to `FATAL` in **DCN Settings & API**), with automatic **30-day log purge**.
- **Analytics `Group by Model` & Period-Filtered Telemetry**:
  - Added **`Group by Model`** checkbox on the Token Consumption Trend bar chart, period-matched chart headings (**Daily / Weekly / Monthly Token Consumption Trend**), and period-filtered **Recent Request Telemetry Log** (`Today`, `7D`, `30D`, `All-Time`).
- **Desktop Reliability Fixes**:
  - **Foreground Native Windows Folder Picker**: Native Win32 COM `IFileOpenDialog` bound to `GetForegroundWindow()` so **Browse Folder** never opens behind the app window.
  - **Web Worker Heartbeat & Pooled Connection Recovery**: Eliminated background-tab `"Failed to fetch"` timeouts via an unthrottled Web Worker ping (`/api/lifecycle/ping`), 90s idle grace window, 30s pooled TCP idle timeout, and pre-stream socket retry, plus high-contrast Light Theme amber continuation banners.

---

## Release `2026-11-30` — Pro Multi-Context Files, Individual Chat File Saving & Remote Ollama/LM Studio Guide

- **Pro Multi-Context File Attachment**: Added multi-file context selection in both **AI Assistant Chat** (`+ Files PRO`) and **DCN Code Generator** (`+ Multi-Context Files PRO`), plus seamless **Continue Generating** in Chat and Code Generator when responses hit token limits.
- **Individual Multi-File Saving from Chat**:
  - Added heading/numbered-list path extraction (`extractFilePathFromHeadingLine`) so code blocks pick up exact relative paths (e.g., `src/index.js`, `src/components/Header.jsx`) and message-level **`Write to /<folder>`** defaults to **`Individual Files (N)`** mode instead of saving prose as `.md`.
- **Cloud API & Remote Ollama / LM Studio Setup Guide**: Added [LLM_PROVIDER_SETUP_GUIDE.md](LLM_PROVIDER_SETUP_GUIDE.md) covering Gemini, Claude, OpenAI, Nebius API keys, local laptop Ollama/LM Studio setup, and remote server / SSH tunnel topologies.

---

## Release `2026-11-29` — Multi-Provider Studio, Dual-Layer Key Vault & Pro Edition Suite

### 🌟 Highlights
Transformed **DCN AI Assistant** into a full cross-platform desktop coding, reasoning, documentation, diagramming, and analytics suite supporting **7 Cloud & Local LLM providers**, **Community & Pro Editions**, and a **Dual-Layer `AES-256-GCM` Encrypted Key Vault**.

- **Dual-Layer Zero-Plaintext Encrypted Key Vault (`AES-256-GCM`)**:
  - **Layer 1 (Default — Automatic OS Vault)**: Encrypts all 7 sensitive API and license keys in `settings.json` (`dcn-enc:v1:...`) via **Windows DPAPI (`CryptProtectData`)**, **macOS Keychain**, or **Linux Machine+User HKDF**.
  - **Layer 2 (Optional — Memory-Only Master Passphrase Lock)**: Derives the 256-bit key strictly in RAM via **600,000 iterations of `PBKDF2-HMAC-SHA256`**, with top-bar **`Lock Vault` / `Unlock Vault`** toggle, passphrase rotation, and self-service **`Forgot Passphrase? Reset Vault & Wipe Saved Keys`**.
- **Unified `DCN-AI-Assistant` Config Directory**: Standardized config, analytics, and log storage under `DCN-AI-Assistant/` across Windows, macOS, and Linux, with automatic one-time migration from legacy `NebiusCodeAgent/`.
- **Model Thinking Controls & Direct Folder Writing**: Added **`Display Thinking`**, **`Write Thinking to File`** (syntax-valid comments `#`, `//`, `REM`, `--`, `<!-- -->`, `/* */` for code files or Markdown blockquotes for docs), unlocked **`Selected Folder:`** for all editions, and automatic thinking suppression (`newThinkTagStripper`) in Code Gen, Docs Gen, and Diagram Studio.
- **Workspace & UX Enhancements**:
  - Unlocked **Bash, PowerShell, and Windows Batch** in Community Playground + **Automatic File Extension Lock (`isFileLocked`)** + **Ubuntu Zero-`sudo` Python (`uv`)** + `pkexec` graphical prompt.
  - **AI Diagram Studio**: Theme-synced **Popup Window** with `normalizeSvgForPopup`, clean **Print / Save PDF**, and Pro **`Hide PDF Logo/Watermark`**.
  - **Tab 6 — Usage & Token Analytics *(New Tab)***: Community Today per-model totals; Pro historical breakdowns, `TTFT`, `tok/s`, 7d/30d charts, and **CSV Export**.
  - **Silent Windows GUI (`-H=windowsgui`)**, **Dark Theme by default + Light Theme toggle**, **Editor-Only Font Scaling (`A-` / `A+`)** with `100dvh` viewport lock, and branded native `<dialog>` **`ExitConfirmModal.jsx`**.

---

## Release `2026-11-27` — Unlimited Local LLM Streaming & Live Reasoning Deltas

- **Unlimited SSE Stream Duration**: Removed the 10-minute `http.Server.WriteTimeout` and `httpClient.Timeout` cutoffs (`0` timeout, user-cancellable via **Stop**) so slow local LM Studio / Ollama models (`~3 tok/s`) never disconnect mid-generation with `context canceled`.
- **Live Local Reasoning Stream**: Added streaming extraction for `delta.reasoning_content` and `delta.reasoning` across OpenAI-compatible local inference servers (Qwen 3.5, DeepSeek-R1).

---

## Release `2026-11-26` — Community vs. Pro Edition Split, Offline Ed25519 Licensing & Local LLM Discovery

- **Community vs. Pro Build Architecture (`edition_*.go`, `license.go`, `tools/license-gen`)**:
  - Introduced build-tag separation (`Community`, `Pro`, and `Pro-Dev`) with hardware-derived **Machine ID** (`DCN-MCH-XXXX-XXXX-XXXX`), offline **Ed25519** signature verification (`DCN-PRO-...`), 15-day Trial support, and duplicate-trial protection in `licenses.csv`.
- **Local & Self-Hosted LLM Support (`Pro`)**:
  - Added **Ollama (`:11434`)**, **LM Studio (`:1234`)**, **vLLM (`:8000`)**, and **Custom Self-Hosted** endpoints with `/api/llm/local/models` auto-discovery and one-click presets in Settings.
- **Settings UI & Windows Path Normalization**:
  - Widened **DCN Settings & API** into a 2-column layout displaying licensed user `Name` and `Email`.
  - Fixed `isSafeSubPath` in `files.go` to normalize in-project absolute Windows paths (`D:\...`) into clean relative paths without `mkdir` volume-label errors.
  - Added commercial positioning & architecture blueprint in `ai-commercial.md`.

---

## Release `2026-11-22` — Playground Runtime Installer, CLI Args/Stdin & Per-Folder Chat History

- **Language Playground Runtime Installer & Upgrade Manager**:
  - Added one-click **Install** and **Upgrade to Latest** across all Playground languages (using `winget`/`rustup` on Windows, Homebrew/`rustup` on macOS, and user-space Go/Node/Rust + `apt-get` on Linux) with editable custom commands (`Customize Cmd`) and immediate `PATH` enrichment.
- **CLI Arguments (`Args`) & Standard Input (`Stdin`)**:
  - Added an **Args / Stdin** drawer and quote-aware `splitCommandArgs` parser so Playground scripts can accept dynamic flags and multi-line `stdin` without hardcoding inputs.
- **Persistent Per-Folder Hidden Chat History (`chat_history.go`, `hidden_*.go`)**:
  - Persists conversations automatically in hidden timestamped `.dcn-chat-YYYY-MM-DD_HH-mm-ss.json` files scoped to the active working folder (root or subfolder), with **History Drawer** session switching and multi-session context checkboxes.
- **Error Banner & Model Catalog Cleanup**:
  - Added dismiss (`✕`) buttons and auto-fade timers to error banners, and removed non-working Nebius models (`Kimi K3.1 Pro`, `Kimi K3`, `MiniMax M3.1 Flash`).
- **Core Documentation & Publishing Suite**:
  - Created `backend/README.md`, `frontend/README.md`, `github/PUBLISH_GUIDE.md`, and the `docs/` user documentation suite.

---

## Release `2026-11-17` – `2026-11-19` — Multi-Provider LLM Engine, Model Browser & Markdown Alignment

- **Multi-Provider Cloud LLM Integration**:
  - Expanded from Nebius-only to **Anthropic Claude** (`/v1/messages`), **Google Gemini** (`streamGenerateContent?alt=sse`), **OpenAI** (including GPT-6.2/6.1/6/5.4), and **Nebius Token Factory**, with per-provider API key fields, grouped model dropdowns (`<GroupedModelOptions />`), and a searchable **Browse All Provider Models** modal.
- **Current-Date Prompt Context (`currentDateContext()`)**:
  - Injected today's system date into LLM system prompts so generated docs and headers no longer emit random/stale dates.
- **`react-markdown` v9 Alignment & Table Fix**:
  - Replaced deprecated `inline` code prop checks with AST/content-based `isBlock` detection and styled Markdown table wrappers so inline code pills and tables render cleanly in Chat, Docs Preview, and Editor Split View.

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
