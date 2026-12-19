# Features & How-To Guide

A complete reference to every navigation control, panel, workspace tab, reasoning option, and security feature in **DCN AI Assistant**.

---

## 1. Top Navigation Bar, Theme & Editor Font Scaling

The top bar provides global workspace switching and appearance/security controls:

- **6 Central Workspace Tabs**: Switch anytime between **1. Code Editor**, **2. AI Code Gen**, **3. AI Docs Gen**, **4. Playground**, **5. AI Diagram**, and **6. Analytics**. Switching tabs never interrupts or clears your active chat session.
- **Secure Key Vault Pill**:
  - When **Layer 1 (OS Vault)** is active: displays **`AES-256`** emerald shield indicator (clicking opens **DCN Settings & API**).
  - When **Layer 2 (Master Passphrase Lock)** is enabled and unlocked: displays **`Lock Vault`**, letting you zero the in-memory decryption key with a single click before stepping away from your desk.
  - When **Layer 2** is locked: displays **`Unlock Vault`** (amber badge), opening the passphrase unlock prompt.
- **Editor-Only Font Scaling (`A-` / `A+`)**:
  - Cycles through **`SM` (`12px`)**, **`MD` (`13.5px`, default)**, **`LG` (`15.5px`)**, and **`XL` (`18px`)**.
  - Scoped strictly to `.dcn-editor-font` (code editors, synchronized line-number gutters, and terminal output consoles) while locking global UI chrome to `100dvh` (`16px`) so navigation bars and buttons never clip or overflow.
- **Dark / Light Theme Toggle (Sun / Moon Icon)**:
  - **Dark Theme is the default** out-of-the-box (`<html class="dark">`).
  - Clicking the Sun/Moon toggle switches between **Dark** and **Light** themes and remembers your choice in `localStorage` (`dcn_ui_theme`).

---

## 2. Sidebar, File Explorer & Branded Exit Dialog

### Sidebar (Workspaces, Open Files & Quit)
- **Multi-Project Workspaces**: Add multiple repositories and switch between them in one click. Closing (`×`) or removing (trash icon) a workspace only unregisters it from DCN — files on disk are never deleted.
- **Open Editor Tabs List**: Lists all open files with an amber dot (`•`) when a tab has unsaved changes.
- **DCN Settings & API Button**: Shows a green **`Ready`** indicator when at least one provider API key is configured, or an amber **`Set Key`** reminder when unconfigured.
- **Branded Exit Confirmation Modal (`Power` Icon)**:
  - Clicking the **Power** button in the Sidebar footer opens the branded **`Close DCN AI Assistant?`** modal (`<dialog>`):
    - Displays the DCN logo and explains that closing stops the local background service and clears decrypted Secure Vault keys from RAM while keeping workspaces, chat history, and AES-256 encrypted settings saved on disk.
    - **Unsaved File Detection**: Automatically highlights the exact count and filenames of any open editor tabs with unsaved changes and switches the confirm button to **`Discard & Exit`**.
    - **Graceful Shutdown**: Stops the Go backend (`POST /api/app/shutdown`) and closes the app window (or transitions to a **`Session Ended Safely`** screen if opened in a regular browser tab).

### File Explorer & Selected Working Folder
- **In-Place File & Folder Creation**: Click **`+ File`** or **`+ Folder`** in the Explorer header (or hover over any subfolder) to create files or nested directory paths directly on disk.
- **Selected Folder (`activeSubDir`)**:
  - Click any **folder** in the Explorer to highlight it in amber and set it as your active **Selected Folder** (synced with the **`Selected Folder:`** dropdown in the AI Assistant Chat panel).
  - Click the **workspace root header** to reset back to `/` (Project Root).
  - Used for direct one-click file writing (`Write to /<folder>`) in all editions, and for **subfolder-scoped `.dcn-chat-*.json` chat history** in Pro Edition.

---

## 3. Tab 1 — Code Editor

- **Multi-File Tab Bar & Explorer-Tree Quick Open**:
  - Open multiple files simultaneously, switch tabs, close individual tabs, or close all tabs.
  - Beside **`New File`** in the top tab bar, click **`Open File (N)...`** (or beside **`Create New File`** in the empty state, click **`Select File from Workspace (N)...`**) to open any file from an **Explorer-style hierarchical folder/file tree** with live search and Expand/Collapse All.
- **Synchronized Line Gutter & `Ctrl+S` Save**: Line numbers scale dynamically with `A-` / `A+`; saving displays a confirmation toast.
- **Markdown `Edit / Split / Preview`**: When viewing `.md` files (such as `docs/ARCHITECTURE_DIAGRAMS.md`), toggle between raw Markdown editing, side-by-side Split view, or full Preview. Every Mermaid block in Preview includes a one-click **`Open in AI Diagram`** button.
- **Direct Tool Handoffs**: One-click toolbar buttons send the active file directly to **Code Gen**, **Docs Gen**, **Playground** (`Playground`), or **AI Diagram**.

---

## 4. Tab 2 — DCN Code Generator

Generate complete new source files, refactor existing workspace files, or scaffold multi-file modules from plain-English specifications across **15 languages (including Terraform HCL)**.

- **Generation Modes**:
  - **Single-File Mode** *(All Editions)*: Generates or modifies a single target file (`Target File Path`, e.g., `pkg/auth/jwt.go` or `infra/main.tf`). If the file already exists in your workspace, DCN loads its current contents so the LLM refactors it intelligently.
  - **Multi-File Mode** *(Pro Edition)*: Generates multiple coordinated project files in a single pass (`=== FILE: relative/path.ext ===`), with a file switcher and one-click **`Write All (N) Files`**.
- **Language Selector (15 Languages)**: Explicitly choose Python, Node.js/JavaScript, TypeScript, Go, Java, Rust, C, C++, Ruby, PHP, **Terraform (HCL)**, Bash, PowerShell, Batch, HTML/CSS, SQL, or **`Auto-detect from path`**.
- **Explorer-Style Hierarchical Context & Chat History Attachments**:
  - **`Pick Folder...` & `Modify File...`**: Browse your workspace directory hierarchy beside **Target File Path** to select a target folder or an existing file to modify.
  - **`Spec / Context File:`**: Pick a primary requirements/spec file (`.md`, `.sql`, `.json`, etc.) from an Explorer-style hierarchical folder/file dropdown.
  - **`+ Multi-Context Files PRO`**: Opens an **Explorer-style hierarchical folder/file checklist** with tri-state folder checkboxes—click a folder to attach all files under it at once, then optionally uncheck individual subfolders or files.
  - **`+ Chat History`**: Attach one or more saved `.dcn-chat-*.json` conversation sessions (from workspace root or subfolders) so Code Generator has full context of your prior architectural discussions.
- **Automatic Thinking Suppression, `<end of token>` Plan Tracking & Continuation**:
  - Internal model reasoning (`<think>...</think>`, `reasoning_content`) and outer markdown fences are automatically stripped.
  - **Provider `<end of token>` (`eosReached`) & Internal Generation Plan**: Tracks planned vs. completed files in Multi-File Mode, prevents duplicate file loops, and displays a high-contrast **`Continue Generating Code →`** button (visible in both Dark and Light Themes) whenever output is truncated or pending files remain.
- **Actions**: **`Run in Playground`** and **`Write to Workspace`**.

---

## 5. Tab 3 — DCN Docs Generator

Generate structured technical documentation from selected workspace folders/files or custom pasted code.

### Supported Documentation Types

| Documentation Type | Edition | Default Target Path | What It Generates |
| :--- | :--- | :--- | :--- |
| **1. Project README** (`readme`) | All Editions | `README.md` | Full project overview, architecture summary, setup, usage examples, and license |
| **2. Inline Code Comments** (`inline`) | All Editions | *Selected source file* | Adds docstrings, parameter descriptions, and inline comments to update the file in place |
| **3. API Reference** (`api`) | **Pro** | `API.md` | Endpoints, public functions, request/response schemas, parameter tables, and error codes |
| **4. System Architecture** (`architecture`) | **Pro** | `ARCHITECTURE.md` | Layered architecture, component responsibilities, control/data flow, security, and deployment |
| **5. Mermaid Diagram** (`mermaid`) | **Pro** | `diagram.mmd` | Valid Mermaid diagram syntax with a one-click **`Open in AI Diagram`** button |

- **Explorer-Style Hierarchical Source Selector**: Select an entire folder (recursively checking all files inside it via tri-state checkboxes) and optionally uncheck individual files or subfolders, with live search and **Expand / Collapse**.
- **Hierarchical `Pick Folder...` Target Directory Browser**: Located beside **`Save Target Path`**, letting you pick `/ (Workspace Root)` or any nested subfolder from an Explorer folder tree.
- **`Continue Generating` Across All 5 Doc Types & Copyright Year Accuracy**: Supports seamless **`Continue Generating`** across all 5 documentation modes when output reaches token limits before `<end of token>`, and automatically normalizes stale LLM training-cutoff copyright years (e.g., `© 2023`) to the current year (`2026`).

---

## 6. Tab 4 — Language Playground (15 Languages + Pro Multi-File Project Runner)

Execute standalone code snippets or full multi-file workspace projects locally with CLI arguments, standard input, automatic `.venv` & dependency installation, and live web-server streaming.

### Supported Languages by Edition

| Edition | Unlocked Languages |
| :--- | :--- |
| **Community Edition (6 Free Languages)** | **Python**, **JavaScript (Node.js)**, **HTML / CSS / JS (Live Browser Sandbox)**, **Bash / Shell (`.sh`)**, **PowerShell (`.ps1`)**, **Windows Batch (`.bat` / `.cmd`)** |
| **Pro Edition (All 15 Languages)** | All 6 Community languages **plus** **Go (`golang`)**, **TypeScript (`tsx` / Node)**, **Rust (`rustc` / `cargo`)**, **C (`gcc` / `clang`)**, **C++ (`g++` / `clang++`)**, **Java (`JDK`)**, **Ruby**, **PHP (`CLI`)**, and **Terraform (`HCL` / `.tf`)** |

### Two Execution Modes: `Scratchpad` vs. `Execute Project [PRO]`
1. **`Scratchpad` Mode *(All Editions)***:
   - Pick any file from the Explorer-style **`Select File from Explorer...`** tree picker (which automatically locks the runtime selector to that file's extension; click `✕` to detach) or write standalone snippets, including **Terraform (`.tf`)** syntax & configuration validation (`terraform init -backend=false` + `terraform validate` + `terraform fmt`).
2. **`Execute Project [PRO]` Mode *(Pro Edition)***:
   - Switch to **`Execute Project PRO`** in the Playground header to run real multi-file workspace applications (e.g., Flask/FastAPI `run.py` + SQLite DB + templates, Go `cmd/server/main.go`, Express/Node `src/index.js`, multi-class `Main.java`, `Cargo.toml`, or multi-file `main.tf`).
   - **Hierarchical `Project Directory:` & `Main Entrypoint:` Tree Pickers**: Filter by subfolder and select your main execution file (primary entrypoints like `run.py`, `main.py`, `main.go`, `index.js` are highlighted with an **`Entry`** star badge).
   - **`Auto-install deps` & `.venv` Provisioning**: Automatically creates/reuses `.venv` and installs `requirements.txt` (Python), runs `go mod tidy` (Go), or runs `npm install` (Node.js/TypeScript) before launching.
   - **`Sync edits before run`**: Automatically writes live editor changes to the entrypoint file on disk right before running.
   - **Live Streaming Console, Web Server Launcher & Clean Process Stop**: Streams `stdout`/`stderr` live over SSE, detects bound local URLs (e.g. `http://127.0.0.1:5000`) with a one-click **`Open Live App`** button, and terminates the entire process tree cleanly via **`Stop Process`** (Windows Job Objects / Unix process groups).

### Passing Dynamic CLI Arguments (`Args`) & Standard Input (`Stdin`)
Click **`Args / Stdin`** in the Playground toolbar:
1. **CLI Args (`argv`)**: Space-separated arguments supporting single and double quotes (e.g., `--env prod --title "DCN AI Assistant"`).
2. **Standard Input (`stdin`)**: Multi-line text piped directly into your program's standard input (`input()`, `fmt.Scan`, `scanf`, `std::cin`, `Scanner`).

### Installing & Upgrading Runtimes (Including Zero-`sudo` Ubuntu/Linux Support)
Click **`Manage / Install Runtimes`** (or the inline **`Install <LANG>`** button) to open the Runtime Manager:
- **Ubuntu / Linux Zero-`sudo` User-Space Runtimes**:
  - **Python**: Installs/upgrades the latest standalone upstream CPython directly into `~/.dcn-runtimes/python/bin` via Astral `uv` — **no `sudo` password required** and **never modifies Ubuntu's system `/usr/bin/python3`**.
  - **Go**: Downloads the latest official Go release into `~/.dcn-runtimes/go/bin` (**no `sudo` required**).
  - **JavaScript / TypeScript (Node.js)**: Downloads the latest Node.js v22 LTS into `~/.dcn-runtimes/node/bin` (**no `sudo` required**).
  - **Rust**: Installs/updates via `rustup` into `~/.cargo/bin` (**no `sudo` required**).
- **Ubuntu Desktop Graphical Password Prompt (`pkexec`) for System Packages**:
  - For system compilers and runtimes installed via `apt-get` or `snap` (**C `gcc`**, **C++ `g++`**, **Java `default-jdk`**, **Ruby**, **PHP**, **PowerShell**), if passwordless `sudo` is not configured, DCN automatically invokes `pkexec` to display Ubuntu's native **Graphical Password Dialog**.
- **Windows & macOS**: Uses `winget` / `rustup` on Windows and Homebrew / `rustup` on macOS.
- **Customize Command**: Click **`Customize Cmd`** next to any language to inspect or edit the shell command before running.
- **Immediate Detection**: Newly installed or upgraded runtimes are prepended to `PATH` immediately with zero IDE restart required.

### One-Click Error Resolution
Whenever execution fails (compilation error or runtime traceback), click **`Resolve Error in AI Assistant`** in the console header to send the code, command, and error output directly to the AI Chat Panel for an immediate fix.

---

## 7. Tab 5 — AI Diagram Studio (Mermaid)

- **Explorer-Style Hierarchical File Picker**: Click **`Select File from Explorer...`** in the top toolbar to browse nested folders and load `.mmd` / `.mermaid` diagram files (highlighted with a purple diagram badge) or source code files as diagram context.
- **Expandable Multi-Line AI Prompt Bar**: Describe a new diagram or request changes to the current diagram; click **`Expand`** / **`Compact`** to toggle between a 2-row and 6-row multi-line prompt editor (`Enter` submits, `Shift+Enter` inserts a new line).
- **50/50 Live Split & Minimizable Code Pane**: Displays the Mermaid code editor and live rendered canvas in an exact 50–50 split; click **`Minimize`** on the code editor header (or **`Show Code Editor`** on the canvas toolbar) to dedicate 100% width to the diagram canvas.
- **Theme-Synced Popup Window**: Click **`Popup Window`** to open the diagram in a standalone browser window that automatically matches your active **Dark or Light UI theme** and normalizes SVG `viewBox` pixel dimensions so large diagrams always render crisp and full-size.
- **SVG & Clean PDF Export (`Print / Save PDF`)**:
  - **Download SVG / Copy SVG**: Exports standard vector graphics.
  - **Print / Save PDF**: Opens a dedicated print view containing **only** the diagram, header logo, and subtle diagonal `DCN` watermark (no clutter metadata).
  - **Pro Feature — `Hide PDF Logo/Watermark`**: Check **`Hide PDF Logo/Watermark`** in the toolbar before clicking **Print / Save PDF** to export a 100% unbranded, watermark-free PDF for client deliverables and executive presentations.

---

## 8. Tab 6 — Usage & Token Analytics

Monitor token consumption and real-time inference speed stored locally in `usage_analytics.json`:

- **Community Edition (Free)**:
  - Displays **Today's** total token consumption per model and Today's total request count.
- **Pro Edition**:
  - **Time Period Filters**: Switch between **Daily (`Today`)**, **Weekly (`7D`)**, **Monthly (`30D`)**, and **All-Time**.
  - **Granular KPI Cards**: **Total Tokens**, **Input (Prompt) vs. Output (Completion) Tokens**, **Average Response Time (`ms`)**, **Average Time-to-First-Token (`TTFT`)**, **Average Streaming Speed (`tok/s`)**, and **Local vs. Cloud Execution Split**.
  - **Period-Matched Trend Chart + `Group by Model` Dimension Toggle**: Automatically updates the chart title and window (**`Daily Token Consumption Trend`**, **`Weekly Token Consumption Trend (7-Day Window)`**, **`Monthly Token Consumption Trend (30-Day Window)`**) and includes a **`Group by Model`** checkbox to switch the stacked bar chart between Input/Output split and per-model breakdown.
  - **Per-Model & Per-Module Breakdowns**: Compare token share and throughput across models and across modules (`chat`, `codegen`, `docsgen`, `diagram`).
  - **Period-Filtered Recent Request Telemetry Log & CSV Export**: Automatically filters the telemetry table to match your selected period (`Today`, `7D`, `30D`, or `All-Time`, up to 200 records) with one-click **`Export CSV`**.

---

## 9. DCN AI Assistant Chat Panel (`min 460px`)

### Multi-Provider Cloud & Local Model Selector
Switch between **Claude**, **Gemini**, **Nebius**, **OpenAI**, and (in Pro) **Ollama**, **vLLM**, and **Custom Self-Hosted** models at any time.

### Model Thinking / Reasoning Controls
When chatting with reasoning-capable models (such as DeepSeek V4 Pro, Qwen, Claude Extended Thinking, Gemini 4 Thinking, OpenAI `o`-series, or Ollama DeepSeek-R1):
1. **`Display Thinking` Toggle (Chat Header)**:
   - When **ON** (default), each reasoning response includes a collapsible **`Model Thinking`** card above the final answer so you can inspect the model's step-by-step chain of thought.
   - When **OFF**, thinking cards are hidden in the chat stream for a compact view.
2. **`Write Thinking to File` / Per-Message `Include Thinking` Checkbox**:
   - Check **`Write Thinking to File`** in the Chat sub-header (or toggle **`Include Thinking`** on an individual message bubble) before clicking **`Write to /<folder>`**:
     - **Markdown & Text Files (`.md`, `.txt`)**: Prepends the model's thinking process as a clean Markdown blockquote (`> **Model Thinking Process**`).
     - **Source Code Files (`.py`, `.go`, `.js`, `.ts`, `.rs`, `.c`, `.cpp`, `.java`, `.rb`, `.php`, `.sh`, `.ps1`, `.bat`, `.sql`, `.html`, `.css`)**: Wraps the model's thinking process in syntax-valid comments (`#`, `//`, `REM`, `--`, `<!-- -->`, `/* */`) at the top of the file so the saved code still compiles and executes without syntax errors!

### Explorer Folder Writing, Multi-Context Tree & `<end of token>` Plan Tracking
- **Hierarchical `Selected Folder:` Picker**: Choose `/ (<Project> Root)` or any nested subfolder from the Explorer-style **`Selected Folder:`** tree picker in the Chat sub-header (available in **both Community and Pro**).
- **Hierarchical `+ Files PRO` Multi-Context Picker**: Click **`+ Files PRO`** in Chat to open an Explorer-style folder/file checklist where checking a folder attaches all files inside it (with individual file/subfolder overrides, `Select Folder`, and `Clear All`).
- **Smart `<end of token>` Detection & Internal Generation Plan**:
  - Tracks planned files from the model's initial outline (`Internal Generation Plan: X / Y planned files completed`), suppresses `Continue Generating` once `<end of token>` is reached and all planned files are complete, and halts duplicate file generation loops automatically.
- **Individual Multi-File Saving (`Write to /<folder>`)**:
  - **On Every Code Block**: Automatically detects the real relative file path from markdown headings (e.g., ``1. `src/index.js` ``), code fences, or top comments and pre-fills the folder-scoped save bar (including an Explorer **`Folder...`** tree picker).
  - **On Multi-File Assistant Responses**: Clicking **`Write to /<folder>`** on the message header defaults to **`Individual Files (N)`** mode (writing each extracted code block to its exact relative file path on disk) with a toggle for **`Single .md Note`**.

### Sealed Encrypted Workspace Chat History (`.dcn-chat-*.dcnchat`)
- **Default Encrypted Container (`DCNCHAT1:...`)**: Conversations are automatically compressed (`zlib`) and encrypted (`AES-256-GCM`) into hidden timestamped `.dcn-chat-YYYY-MM-DD_HH-mm-ss.dcnchat` files so third-party editors, browser scripts, and external AI tools cannot read raw prompt/code transcripts directly from disk.
- **Seamless Legacy `.json` Auto-Migration**: Existing legacy `.dcn-chat-*.json` files are automatically migrated in-place to sealed `.dcnchat` files when opened or listed, and can also be attached directly inside **DCN Code Generator** via **`+ Chat History`**.
- **Direct File-Read Protection**: The `/api/files/read` and `/api/files/write` workspace endpoints explicitly block direct access to `.dcn-chat-*` containers so chat sessions are exclusively decrypted and rendered inside DCN's Chat History engine.
- **Pro Subfolder History & Multi-Session Context Checkboxes**:
  - In **Pro Edition**, each workspace subfolder maintains its own isolated `.dcn-chat-*.dcnchat` history when selected in Explorer or `Selected Folder:`.
  - Open **`History (N)`** and check the checkbox next to one or more older sessions to attach them as prior context (up to ~32,000 characters) for your next prompt.

---

## 10. Dual-Layer Encrypted Key Vault, Multi-Level Logging & Offline Licensing

### Dual-Layer Key Vault (`Settings → DCN Secure Key Vault`)
All 7 credential fields (`apiKey`, `openaiApiKey`, `geminiApiKey`, `claudeApiKey`, `vllmApiKey`, `customLlmApiKey`, `licenseKey`) are stored in `settings.json` as `dcn-enc:v1:...` `AES-256-GCM` ciphertext:
- **Layer 1 (Default — Automatic OS Key Vault)**: Seals the 256-bit master key via Windows DPAPI (`CryptProtectData`), macOS Keychain, or Linux user+machine HKDF. Zero password prompts during daily use while rendering `settings.json` unreadable if copied off your computer.
- **Layer 2 (Optional — Memory-Only Master Passphrase)**: Derives the 256-bit key in RAM via 600,000 iterations of `PBKDF2-HMAC-SHA256`. Supports one-click **`Lock Vault`** from the top bar, passphrase rotation, switching back to Layer 1, and a self-service **`Forgot Passphrase? Reset Vault & Wipe Saved Keys`** recovery option.

### Multi-Level Daily Diagnostic Logging (`Settings → Daily Application Log Levels`)

DCN AI Assistant ships with a thread-safe, pure-Go structured logging engine (`backend/logger.go`) designed for both everyday operational visibility and deep LLM/API diagnostics without external log collectors.

#### 1. Log Directory Locations
All logs are stored inside the user's OS application data folder:
- **Windows**: `%APPDATA%\DCN-AI-Assistant\logs\` (e.g., `C:\Users\<User>\AppData\Roaming\DCN-AI-Assistant\logs\`)
- **macOS**: `~/Library/Application Support/DCN-AI-Assistant/logs/`
- **Ubuntu / Linux**: `~/.config/DCN-AI-Assistant/logs/`

*(The exact resolved folder path on your machine is also displayed at the bottom of the **Daily Application Log Levels** card in **DCN Settings & API**.)*

#### 2. Dual-Output Log Architecture (`app.log` + Daily Per-Level Files)
Every qualifying log event is routed through two complementary streams simultaneously:
1. **Consolidated Operational Log (`logs/app.log`)**:
   - Provides a single, chronological timeline across application restarts and calendar days.
   - Always records **`INFO`**, **`WARN`**, **`ERROR`**, and **`FATAL`** events, and automatically includes **`DEBUG`** and **`TRACE`** entries whenever those levels are enabled in Settings.
2. **Daily Per-Level Diagnostic Files (`logs/dcn-<level>-YYYY-MM-DD.log`)**:
   - Isolates each severity into its own daily file (`dcn-trace-YYYY-MM-DD.log`, `dcn-debug-YYYY-MM-DD.log`, `dcn-info-YYYY-MM-DD.log`, `dcn-warn-YYYY-MM-DD.log`, `dcn-error-YYYY-MM-DD.log`, `dcn-fatal-YYYY-MM-DD.log`).
   - **Mandatory Always-On Baseline**: **`INFO`**, **`ERROR`**, and **`FATAL`** are locked `Always` on (`NormalizeLogLevels`) so critical startup events, API failures, and crashes are never missed even on default settings.
   - **On-Demand Verbose Levels**: **`TRACE`**, **`DEBUG`**, and **`WARN`** can be toggled individually (or enabled together via **`All Levels`**) in **DCN Settings & API** with zero restart required.
   - **Why Some Daily Files Stay `0 KB`**: When a level is enabled, DCN pre-creates that day's `dcn-<level>-YYYY-MM-DD.log` file so external log tailers (`Get-Content -Wait` / `tail -f`) can attach immediately. If zero warnings or zero fatal crashes occur that day, `dcn-warn-*.log` and `dcn-fatal-*.log` legitimately remain `0 KB` — indicating a healthy session free of warnings or crashes.

#### 3. Anatomy of a Log Line & Subsystem Tags
Every log line uses a deterministic, grep-friendly format with millisecond timestamps, severity badge, exact Go source file & line number, and bracketed subsystem tag:

```text
2026-12-05 08:14:22.418 [INFO ] nebius.go:294: [LLM Start] provider=nebius model=deepseek-ai/DeepSeek-V3-0324 endpoint=https://api.studio.nebius.com/v1/chat/completions msgs=4 maxTokens=8192 temp=0.20 reasoning=true
2026-12-05 08:14:23.105 [TRACE] nebius.go:618: [LLM FirstToken] model=deepseek-ai/DeepSeek-V3-0324 ttft=687ms
2026-12-05 08:14:29.882 [INFO ] nebius.go:674: [LLM Complete] provider=nebius model=deepseek-ai/DeepSeek-V3-0324 promptTokens=1420 completionTokens=842 totalLatency=7464ms tokPerSec=124.3 eos=true
```

Key subsystem tags emitted across the backend include:
- **`[HTTP->IN]` / `[HTTP<-OUT]`**: Incoming REST/SSE request start and completion status code + latency (`TRACE` for routine `2xx`/`3xx`, escalated automatically to `WARN` for `HTTP 4xx` and `ERROR` for `HTTP 5xx`).
- **`[LLM Start]` / `[LLM Config]` / `[LLM FirstToken]` / `[LLM StreamProgress]` / `[LLM Retry]` / `[LLM Complete]` / `[LLM Error]`**: Full lifecycle of every cloud or local LLM call, including endpoint URL, message count, temperature, Time-To-First-Token (`TTFT`), streaming token progress every 200 chunks, stale-socket retry attempts, final token throughput (`tok/s`), and upstream HTTP error bodies.
- **`[Files]`**: Workspace file reads, writes, batch multi-file writes, and directory creation with byte sizes.
- **`[Playground Start]` / `[Playground Done]` / `[Playground Project Start]` / `[Playground Project Done]` / `[Runtime Install]`**: Single-file scratchpad runs, Pro multi-file project execution plans (`.venv` setup, working directory, entrypoint), exit codes, and runtime installations.
- **`[Lifecycle]` & `stdlib:`**: Startup port binding, single-instance checks, Web Worker heartbeat/window close shutdown, chat history `.json` → `.dcnchat` migrations, and routed Go standard-library `http.Server` messages.

#### 4. Detailed Explanation of Each Log Level (Lowest to Highest Severity)
- **`TRACE` — Wire-Level & Per-Chunk Execution Flow**:
  - The finest-grained diagnostic stream. Captures every incoming HTTP API call (`[HTTP->IN]`) and response (`[HTTP<-OUT]`), workspace tree scans, file reads, LLM Time-To-First-Token (`[LLM FirstToken]`), live streaming token progress milestones (`[LLM StreamProgress]`), and SSE lifecycle heartbeats. Enable `TRACE` when diagnosing UI-to-backend request timing or stalled token streams.
- **`DEBUG` — Configuration, Routing & Parameter Inspection**:
  - Captures developer-level context without per-chunk noise: resolved provider endpoints and model parameters (`[LLM Config]`), file/batch-write byte counts (`[Files]`), local Ollama/LM Studio/vLLM discovery probes, Playground execution working directories, and Settings/Vault state transitions. Enable `DEBUG` when verifying which model, endpoint, temperature, or file path was used.
- **`INFO` — Standard Operational Milestones *(Always On)* **:
  - Records clean, high-signal business events: application startup, active edition & port, workspace additions, `[LLM Start]` and `[LLM Complete]` summaries (tokens, latency, `tok/s`), Playground run completions, runtime installs, and graceful shutdown. Kept lightweight enough to run permanently with negligible disk use.
- **`WARN` — Degraded or Recoverable Conditions**:
  - Signals something unexpected happened that DCN recovered from or rejected safely without failing the engine: `HTTP 4xx` client/validation rejections (e.g., invalid path traversal attempt, missing parameter, Community tier gate), transient upstream socket resets that succeeded on automatic `[LLM Retry]`, non-zero user script exit codes in Playground, or partial `.gitignore` / legacy file fallbacks.
- **`ERROR` — Failed User Operation *(Always On)* **:
  - Recorded whenever a requested operation could not be completed and returned an error to the UI: upstream LLM `HTTP 400/401/429/500` failures (such as context-window overflow, invalid API key, or rate limit in `[LLM Error]`), unreachable Ollama/LM Studio servers, failed runtime installations, license verification errors, or disk write permission failures.
- **`FATAL` — Unrecoverable Process-Stopping Failure *(Always On)* **:
  - Reserved strictly for catastrophic startup or runtime faults where the DCN backend process cannot continue running (for example, inability to initialize any local TCP listener or unrecoverable process panic) right before flushing logs and exiting with a non-zero status code.

#### 5. Quick Reference Summary Table

| Level | Default State | Daily File Pattern | Primary Events Captured | When to Inspect / Enable |
| :--- | :--- | :--- | :--- | :--- |
| **`TRACE`** | Optional (Settings) | `dcn-trace-YYYY-MM-DD.log` | `[HTTP->IN]`, `[HTTP<-OUT]`, `[LLM FirstToken]`, `[LLM StreamProgress]`, file reads, SSE pings | Diagnosing slow responses, network stalls, or live stream behavior |
| **`DEBUG`** | Optional (Settings) | `dcn-debug-YYYY-MM-DD.log` | `[LLM Config]`, `[Files]` writes, local LLM model probes, settings & Playground parameter details | Verifying resolved endpoints, model params, and workspace paths |
| **`INFO`** | **Always On** | `dcn-info-YYYY-MM-DD.log` | Startup/shutdown, `[LLM Start]`, `[LLM Complete]` (tokens & `tok/s`), Playground & History milestones | Normal operational audit trail |
| **`WARN`** | Optional (Settings) | `dcn-warn-YYYY-MM-DD.log` | `HTTP 4xx` rejections, automatic `[LLM Retry]` on stale sockets, non-zero user script exits | Spotting retries, blocked requests, or subtle config issues |
| **`ERROR`** | **Always On** | `dcn-error-YYYY-MM-DD.log` | `[LLM Error]` (context overflow, auth, rate limits), `HTTP 5xx`, runtime/file I/O failures | Investigating any failed AI prompt, generation, or tool error |
| **`FATAL`** | **Always On** | `dcn-fatal-YYYY-MM-DD.log` | Unrecoverable server startup or process-terminating panics | Diagnosing why the desktop binary exited unexpectedly |

#### 6. Real-Time Disk Flush (`Sync()`), Midnight Rollover & 30-Day Retention
- **Immediate NTFS / OS File Metadata Flushing**: Windows NTFS normally caches file-size metadata at `0 KB` in File Explorer while a handle remains open. DCN explicitly calls `Sync()` immediately on every **`INFO`**, **`WARN`**, **`ERROR`**, and **`FATAL`** write (and every `2 seconds` during high-frequency **`DEBUG`** / **`TRACE`** bursts) so file sizes and log lines appear live in Windows Explorer, Notepad, and `Get-Content -Wait` **while DCN AI Assistant is running**.
- **Automatic Midnight Rotation**: If DCN stays open across midnight (`00:00`), `ensureOpenLocked` seamlessly closes yesterday's `dcn-<level>-YYYY-MM-DD.log` handles and opens new files stamped with the new date.
- **30-Day Auto-Purge & `app.log` Size Guard**: On startup and during daily rotation, `PurgeOldLogFiles` automatically deletes daily `dcn-<level>-YYYY-MM-DD.log` files older than **1 calendar month**. Meanwhile, `app.log` is preserved permanently on disk; whenever `app.log` grows past **`5 MB`**, lines older than 1 month are trimmed automatically so disk usage stays bounded.

### Offline Ed25519 Machine-Bound Licensing (`Settings → License & Edition`)
- Displays your current edition badge (**`COMMUNITY`** or **`PRO ACTIVE`**) and your hardware-derived **Machine ID** (`DCN-MCH-XXXX-XXXX-XXXX`).
- Verify and activate `DCN-PRO-...` keys completely offline using the embedded Ed25519 public key.

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
