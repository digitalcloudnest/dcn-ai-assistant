# Troubleshooting & FAQ

---

## 🗂️ Data & File Locations

*(Legacy `NebiusCodeAgent/` directories are automatically migrated to `DCN-AI-Assistant/` on startup.)*

| Data | Windows | macOS | Linux / Ubuntu |
| :--- | :--- | :--- | :--- |
| **Encrypted Settings & Key Vault** | `%APPDATA%\DCN-AI-Assistant\settings.json` | `~/Library/Application Support/DCN-AI-Assistant/settings.json` | `~/.config/DCN-AI-Assistant/settings.json` |
| **Layer 1 OS Vault Seal File** | `%APPDATA%\DCN-AI-Assistant\vault.dpapi` | macOS Login Keychain (`DCN-AI-Assistant-Vault`) | `~/.config/DCN-AI-Assistant/vault.key` (`0600`) |
| **Consolidated Application Log** | `%APPDATA%\DCN-AI-Assistant\logs\app.log` | `~/Library/Application Support/DCN-AI-Assistant/logs/app.log` | `~/.config/DCN-AI-Assistant/logs/app.log` |
| **Daily Per-Level Diagnostic Logs** *(30d auto-purge)* | `%APPDATA%\DCN-AI-Assistant\logs\dcn-<level>-YYYY-MM-DD.log` | `~/Library/Application Support/DCN-AI-Assistant/logs/dcn-<level>-YYYY-MM-DD.log` | `~/.config/DCN-AI-Assistant/logs/dcn-<level>-YYYY-MM-DD.log` |
| **Usage & Token Analytics** | `%APPDATA%\DCN-AI-Assistant\usage_analytics.json` | `~/Library/Application Support/DCN-AI-Assistant/usage_analytics.json` | `~/.config/DCN-AI-Assistant/usage_analytics.json` |
| **Workspace Chat History (Sealed `AES-256-GCM`)** | `<project>\<subfolder>\.dcn-chat-*.dcnchat` | `<project>/<subfolder>/.dcn-chat-*.dcnchat` | `<project>/<subfolder>/.dcn-chat-*.dcnchat` |
| **Standalone Chat History** *(no workspace)* | `%APPDATA%\DCN-AI-Assistant\chat_history\` | `~/Library/Application Support/DCN-AI-Assistant/chat_history/` | `~/.config/DCN-AI-Assistant/chat_history/` |
| **Linux User-Space Runtimes** | — | — | `~/.dcn-runtimes/{python,go,node,uv}`, `~/.cargo/bin` |

> **Security Note**: All 7 sensitive API and license keys in `settings.json` are encrypted at rest (`dcn-enc:v1:...`) via **Layer 1 `AES-256-GCM` + Windows DPAPI / OS Keychain** by default, or via **Layer 2 Memory-Only Master Passphrase (`PBKDF2-HMAC-SHA256`, 600,000 iterations)** when enabled. Workspace and standalone chat histories are compressed (`zlib`) and encrypted (`AES-256-GCM`) inside `.dcn-chat-*.dcnchat` containers (`DCNCHAT1:...`), and legacy `.dcn-chat-*.json` files are automatically migrated in-place. Add `.dcn-chat-*` to your project's `.gitignore` if you do not want sealed chat containers committed to Git.

---

## ⚙️ System Limits & Guardrails

| Setting / Limit | Value | Notes |
| :--- | :--- | :--- |
| **Max Editable File Size** | `5 MB` | Files larger than 5 MB are blocked from opening in the Code Editor |
| **Playground Execution Timeout** | `45 seconds` (Scratchpad) / `15 minutes` (Pro Project Stream) | Long-running web servers in **`Execute Project [PRO]`** stream live and can be stopped anytime via **`Stop Process`** |
| **Runtime Install / Upgrade Timeout** | `5 minutes` | Applies to `/api/playground/install` commands |
| **Max LLM Output Tokens** | `8,192` default (up to `32,768`) | Configurable in **Chat → Params** |
| **Attached Past History Context Guard** | `~32,000 characters` | Prevents checked `.dcn-chat-*.dcnchat` sessions from overflowing model context windows |
| **Minimum AI Assistant Chat Width** | `460 px` | Prevents Chat header controls and thinking toggles from overlapping |
| **Default Ignored Explorer Entries** | `.git`, `.svn`, `.hg`, `node_modules`, `vendor`, `__pycache__`, `.venv`, `venv`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.terraform`, `target`, `.idea`, `.vscode`, `dist`, `build`, `bin`, `obj`, `.DS_Store`, `Thumbs.db`, `.dcn-chat-*` | Plus patterns listed in your project's `.gitignore` |

---

## 🛠️ Common Issues & Solutions

### 1. Upgrading Python or Installing Runtimes on Ubuntu asks for a `sudo` password
- **How Python, Go, Node.js, and Rust Work on Ubuntu**:
  - In the latest build, **Python** (via Astral `uv`), **Go**, **Node.js v22 LTS**, and **Rust** (`rustup`) all install and upgrade directly into **user space** (`~/.dcn-runtimes/{python,go,node,uv}` and `~/.cargo/bin`) with **zero `sudo` password required** and without modifying Ubuntu's system `/usr/bin/python3`.
  - If you are running an older Linux build where Python still invokes `apt-get`, click **`Customize Cmd`** next to Python in **Manage / Install Runtimes** and run:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh && "$HOME/.local/bin/uv" python install --default --reinstall && "$HOME/.local/bin/python3" --version
    ```
- **How System Compilers (`gcc`, `g++`, `default-jdk`, `ruby`, `php`, `powershell`) Work on Ubuntu**:
  - On Ubuntu Desktop, DCN automatically invokes `pkexec` to pop up Ubuntu's native **Graphical Password Dialog** when `sudo` requires a password. On headless SSH servers without a GUI, run the displayed `sudo apt-get install ...` command in your terminal.

### 2. Why Is the Language Dropdown Disabled (`🔒 Locked to file extension`) in Playground?
- **Cause**: When a workspace file with a known extension (e.g., `sum.py` or `main.go`) is loaded in Playground, DCN locks the runtime selector to that file's language so you don't accidentally run Python code under another language compiler.
- **Fix**: Click the **`✕` (Detach)** button on the file pill in the Playground toolbar to return to free-form Scratchpad mode and unlock all languages.

### 3. I Can Still Open `settings.json` in a Text Editor — Is It Encrypted?
- **Yes**: `settings.json` keeps non-sensitive structure (like workspace folder paths and default model ID) in readable JSON so the app can boot cleanly, while **all 7 secret fields** (`apiKey`, `openaiApiKey`, `geminiApiKey`, `claudeApiKey`, `vllmApiKey`, `customLlmApiKey`, `licenseKey`) are replaced with `dcn-enc:v1:...` **`AES-256-GCM` ciphertext**.
- If an attacker or ransomware steals `settings.json`, the `dcn-enc:v1:...` strings cannot be decrypted without your Windows DPAPI user session (Layer 1) or your 600,000-iteration `PBKDF2-HMAC-SHA256` Master Passphrase (Layer 2).

### 4. What If I Forget My Layer 2 Master Passphrase? Can I Be Locked Out Forever?
- **No — You cannot permanently brick the app**:
  - Because `AES-256-GCM` + `PBKDF2` has no backdoor, the encrypted API keys themselves cannot be recovered without the passphrase.
  - However, on the **Unlock DCN Secure Key Vault** modal, you can click **`Forgot Passphrase? Reset Vault & Wipe Saved Keys`**. This wipes only the 7 encrypted keys, switches the vault back to **Layer 1 (Default OS Encryption)**, and preserves 100% of your workspaces, source files, and chat history so you can simply paste your API keys back in.
  - You can also click the **`✕`** close button on the unlock modal to use the **Code Editor** and **Language Playground** offline without unlocking API keys.

### 5. The App Opened in Light Theme Instead of Dark Theme
- **Cause**: **Dark Theme is the default** (`<html class="dark">`). However, if Light mode was clicked earlier during testing, your browser profile remembers `dcn_ui_theme = "light"` in `localStorage`.
- **Fix**: Click the **Moon** icon in the top-right navigation bar once to switch back to Dark mode; it will remain Dark across all future launches.

### 6. "<Provider> API key is not configured" or "Vault is locked"
- **Fix**: If Layer 2 Passphrase Lock is active, click **`Unlock Vault`** in the top bar and enter your Master Passphrase. Otherwise, open **DCN Settings & API** and enter the API key for the selected model's provider.

### 7. Running Multi-File Projects (`main.py` / `run.py` / `main.go`) or Missing Local Packages in Playground
- **Scratchpad vs. `Execute Project [PRO]`**:
  - For standalone scripts in **Scratchpad** mode, check **`Run in <Project> dir`** so the script runs inside your workspace root.
  - For full multi-file applications (e.g., a Flask/FastAPI app with `run.py`, SQLite database, and subfolders, or a multi-package Go/Node/Java project), switch to **`Execute Project PRO`** in the Playground header, select your **`Project Directory:`** and **`Main Entrypoint:`** from the Explorer tree pickers, keep **`Auto-install deps`** checked (automatically creates `.venv` & installs `requirements.txt` / `go mod tidy` / `npm install`), and click **`Run Project`**.

### 8. Pro License Key Says "Machine ID Mismatch" or "License Expired"
- **Cause**: Standard Pro and 15-Day Trial keys (`DCN-PRO-...`) are cryptographically bound to the hardware **Machine ID** (`DCN-MCH-XXXX-XXXX-XXXX`) displayed in **Settings → License & Edition**.
- **Fix**: Copy the exact `DCN-MCH-...` ID from the target machine and generate/request a key matching that Machine ID (or use an Enterprise `-machine "*"` key).

### 9. Intermittent `"Failed to fetch"` Errors After Leaving the App Minimized
- **How DCN Prevents This**: DCN uses a background Web Worker heartbeat (`/api/lifecycle/ping`, immune to browser background-tab timer throttling) with a 90-second server grace window, plus 30-second pooled TCP connection idle rotation and automatic pre-stream retry on stale upstream sockets. If an upstream local server (such as Ollama or LM Studio) is stopped, DCN displays a clear diagnostic message indicating whether the local engine or the upstream LLM endpoint is unreachable.

### 10. `"Prompt is too large for the model context window"` When Selecting a Folder in Docs Generator or Multi-Context
- **Cause**: Selecting an entire workspace folder that contains third-party virtual environments, compiled artifacts, or large data files can push total prompt tokens past a model's context window (e.g., `131,072` tokens).
- **How DCN Prevents This & Best Practices**:
  - DCN automatically excludes `.venv`, `venv`, `node_modules`, `vendor`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.terraform`, `target`, `dist`, `build`, `bin`, `obj`, `.dcn-chat-*`, and any folders matched by your `.gitignore`.
  - If you use a custom virtual-environment name (for example `env_custom/` or `testdata_dumps/`), either add it to `.gitignore` or uncheck that subfolder inside the Explorer-style multi-file tree selector before clicking **Generate**.

---

## 📋 Diagnostic Logging Architecture & Troubleshooting Guide

DCN AI Assistant writes structured diagnostic logs to `%APPDATA%\DCN-AI-Assistant\logs\` (Windows), `~/Library/Application Support/DCN-AI-Assistant/logs/` (macOS), or `~/.config/DCN-AI-Assistant/logs/` (Linux).

### How `app.log` and Daily `dcn-<level>-YYYY-MM-DD.log` Files Work Together
- **`logs/app.log` (Consolidated Timeline)**: Records all active log events in chronological order in a single file so you can trace a complete workflow (HTTP request → LLM call → file save) in one place. Whenever `app.log` exceeds `5 MB`, entries older than 30 days are automatically pruned while `app.log` itself is preserved.
- **`logs/dcn-<level>-YYYY-MM-DD.log` (Daily Per-Level Files)**: Splits logs by severity and calendar day:
  - **`INFO`**, **`ERROR`**, and **`FATAL`** are **Always On** (`mandatory`) so operational milestones and errors are always captured.
  - **`TRACE`**, **`DEBUG`**, and **`WARN`** are optional checkboxes under **DCN Settings & API → Daily Application Log Levels (30-Day Auto-Purge)** (click **`All Levels`** to turn all 6 on immediately, or **`Default`** to return to `INFO` + `ERROR` + `FATAL`).
  - Daily files rotate automatically at midnight (`00:00`) and files older than **30 days** are automatically purged.

### Understanding the 6 Log Levels
- **`TRACE`**: Finest wire-level flow — every `[HTTP->IN]` / `[HTTP<-OUT]` call, file read, `[LLM FirstToken]` (`TTFT`), `[LLM StreamProgress]` chunk milestone, and SSE heartbeat.
- **`DEBUG`**: Developer configuration & routing context — `[LLM Config]` endpoint/temperature/maxTokens, `[Files]` byte counts written, local Ollama/LM Studio model discovery probes, and Playground working-directory plans.
- **`INFO`** *(Always On)*: High-level operational audit — startup/shutdown, `[LLM Start]`, `[LLM Complete]` (prompt/completion tokens, latency, `tok/s`), Playground completions, runtime installs, and legacy `.json` → `.dcnchat` migrations.
- **`WARN`**: Recoverable anomalies — `HTTP 4xx` validation/tier rejections, automatic `[LLM Retry]` on stale sockets, and non-zero user script exit codes in Playground.
- **`ERROR`** *(Always On)*: Failed operations — `[LLM Error]` upstream API errors (token limit exceeded, invalid key, rate limits), `HTTP 5xx` failures, unreachable local LLM servers, or disk I/O errors.
- **`FATAL`** *(Always On)*: Unrecoverable process-terminating errors right before the binary exits.

### Why Are `dcn-warn-*.log` or `dcn-fatal-*.log` Sometimes `0 KB` Even With "All Levels" Enabled?
- **Empty Severity = Clean Session**: Pre-creating enabled daily files allows live log viewers to attach right away. If zero warnings (`WARN`) and zero crashes (`FATAL`) happened today, those two files will have `0` lines (`0 KB`) — which is expected and healthy!
- **Real-Time Windows Explorer File Sizes**: DCN calls `Sync()` immediately on `INFO`, `WARN`, `ERROR`, and `FATAL` writes (and every `2s` on `DEBUG`/`TRACE`) so Windows NTFS updates file sizes in File Explorer while the app is open (press `F5` in Explorer to refresh the view).

### Live Log Tailing Commands
- **Windows PowerShell**:
  ```powershell
  Get-Content "$env:APPDATA\DCN-AI-Assistant\logs\dcn-error-$(Get-Date -Format yyyy-MM-dd).log" -Wait -Tail 30
  ```
- **Ubuntu / Linux / macOS**:
  ```bash
  tail -f ~/.config/DCN-AI-Assistant/logs/app.log
  ```

---

## ❓ Frequently Asked Questions (FAQ)

**Q: Why does Model Thinking appear in Chat, but not inside generated code or documentation files?**  
By design! In **AI Assistant Chat**, reasoning tokens are captured and shown in collapsible **`Model Thinking`** cards (and can optionally be written to files as syntax-valid comments when **`Write Thinking to File`** is checked). In **DCN Code Generator**, **DCN Docs Generator**, and **AI Diagram Studio**, internal reasoning is automatically suppressed so your source code, docs, and Mermaid diagrams never get corrupted by chain-of-thought text.

**Q: What happens if a long model response or generated code file stops mid-way (reaches the token limit)?**  
In **both Community and Pro Editions**, DCN AI Assistant automatically detects when a response hits the model's output token limit (`finish_reason: "length"` / `"max_tokens"` / `"MAX_TOKENS"`) or stops inside an unclosed ```` ``` ```` code block:
- **In AI Assistant Chat**: An amber notice and **`Continue Generating →`** button appear right at the bottom of the assistant message bubble (along with a **`Continue Response`** button on the latest reply). Clicking it instructs the model to resume from the exact cutoff character and **streams the remaining code/text directly into the same message bubble** so your code file stays unbroken and ready to save or open in the Code Editor.
- **In DCN Code Generator**: An amber banner with **`Continue Generating Code →`** (and a **`Continue Code`** action in the preview header) resumes streaming from the exact last line and appends the remaining lines directly into the code editor.
- You can also raise **Max Tokens** (up to `32,768`) in **Chat → Params**.

**Q: Can I write code or chat responses directly to a subfolder in Community Edition?**  
Yes. The **`Selected Folder:`** dropdown in the Chat panel and the **`Write to /<folder>`** buttons on every code block and assistant message bubble work in **both Community and Pro Editions**. (Pro Edition additionally isolates `.dcn-chat-*.dcnchat` chat history per subfolder and enables multi-session history context checkboxes.)

**Q: Can someone open my `.dcn-chat-*.dcnchat` chat history files in Notepad or upload them to another AI tool?**  
No. By default, DCN compresses (`zlib`) and encrypts (`AES-256-GCM`) every chat history session into a sealed `DCNCHAT1:...` binary envelope (`.dcn-chat-*.dcnchat`) and blocks direct reads via `/api/files/read`. Opening the file outside DCN shows only opaque authenticated ciphertext, and any byte tampering fails `AES-256-GCM` authentication.

**Q: How do I export a Diagram to PDF without the DCN logo or diagonal watermark?**  
In **Pro Edition**, open **5. AI Diagram**, check **`Hide PDF Logo/Watermark`** in the toolbar, and click **`Print / Save PDF`**.

**Q: Where can I inspect backend or LLM API error details and change log verbosity?**  
Open `logs/app.log` or `logs/dcn-error-YYYY-MM-DD.log` in your OS config folder (`%APPDATA%\DCN-AI-Assistant\logs\` on Windows or `~/.config/DCN-AI-Assistant/logs/` on Ubuntu/Linux). **`INFO`**, **`ERROR`**, and **`FATAL`** daily files are always captured by default, and you can enable **`TRACE`**, **`DEBUG`**, and **`WARN`** anytime in **DCN Settings & API → Daily Application Log Levels (30-Day Auto-Purge)** (see the **Diagnostic Logging Architecture & Troubleshooting Guide** section above for full details).

---

## 📬 Need Help? Support & Contact Channels

Please include **`[AI Chat]`** in your email subject line so your request reaches the right team immediately:
- **Technical Support**: `support@DigitalCloudNest.com` *(Subject: `[AI Chat] Support — <Summary>`)*
- **Pro Licenses, 15-Day Trials & Billing**: `billing@DigitalCloudNest.com` *(Subject: `[AI Chat] Pro License / Trial`)*
- **Product Queries**: `queries@DigitalCloudNest.com` *(Subject: `[AI Chat] Query — <Summary>`)*
- **Security Disclosures**: `security@DigitalCloudNest.com` *(Subject: `[AI Chat] [SECURITY] <Summary>`)*
- **General / Enterprise Contact**: `contact@DigitalCloudNest.com` *(Subject: `[AI Chat] <Topic>`)*

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
