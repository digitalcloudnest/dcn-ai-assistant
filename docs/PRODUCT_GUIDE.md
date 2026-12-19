# DCN AI Assistant — Product Guide

**DCN AI Assistant** is a portable, local-first desktop coding IDE, documentation & architecture studio, **15-language & multi-file project execution playground**, and token telemetry suite powered by **Claude**, **Gemini**, **Nebius**, **OpenAI**, and local/remote **Ollama / LM Studio / vLLM / Custom Self-Hosted** models.

---

## 📚 Documentation Map

| Guide | What You'll Learn |
| :--- | :--- |
| **[Value Proposition & Top 10 USPs](VALUE_PROPOSITION_USP.md)** | Executive positioning, Top 10 Unique Selling Points, competitor comparison matrix, and value by engineering role |
| **[Page-by-Page User Manual](PAGE_BY_PAGE_USER_MANUAL.md)** | Exhaustive screen-by-screen manual covering how to use every bar, panel, tab, modal, button, checkbox, and workflow |
| **[Quick Start Guide](QUICK_START.md)** | Launch on Windows, Ubuntu/Linux, or macOS; configure Cloud & Local LLM keys; activate a Pro license; enable the Layer 2 Master Passphrase Vault |
| **[Cloud API Keys & Local Ollama / LM Studio Setup Guide](LLM_PROVIDER_SETUP_GUIDE.md)** | How to get Gemini, Claude, OpenAI & Nebius API keys; how to install & run Ollama and LM Studio locally; one-click DCN integration |
| **[Features & How-To Guide](FEATURES_GUIDE.md)** | Complete walkthrough of the Top Bar, 6-Tab Workspace, Model Thinking controls, Direct Folder Writing, Language Playground, Diagram PDF export, Analytics, Sealed Chat History, Multi-Level Logging, and Dual-Layer Key Vault |
| **[End-to-End Workflow Recipes](WORKFLOW_RECIPES.md)** | 8 step-by-step real-world workflows for building, debugging, reasoning inspection, local Ollama/vLLM coding, diagram PDF publishing, and Ubuntu zero-`sudo` runtime setup |
| **[Troubleshooting & FAQ](TROUBLESHOOTING_FAQ.md)** | File & log locations, diagnostic logging guide, system limits, Ubuntu runtime tips, Vault recovery, license troubleshooting, and FAQs |
| **[Security & Privacy Whitepaper](SECURITY_WHITEPAPER.md)** | Deep dive into Dual-Layer `AES-256-GCM` Key Vault (DPAPI/Keychain + 600k PBKDF2 RAM-Only Passphrase), Sealed `.dcnchat` containers, network isolation, and air-gapped LLM readiness |
| **[Release Notes & Changelog](RELEASE_NOTES.md)** | Milestone release notes covering Community & Pro capabilities |

---

## 🌟 Why DCN AI Assistant?

- **Zero-Dependency Single Portable Binary**: Ships as one self-contained executable per OS (Windows x64 with silent `-H=windowsgui`, Ubuntu/Linux x86_64 & ARM64, macOS Apple Silicon & Intel). No Go, Node.js, Python, or Electron installation is required to run the IDE.
- **7 Cloud & Local LLM Providers**: Switch seamlessly between **Claude**, **Gemini**, **Nebius Token Factory**, **OpenAI**, and (in Pro) local **Ollama**, **vLLM**, and **Custom Self-Hosted** OpenAI-compatible servers mid-conversation without losing chat context.
- **Dual-Layer Zero-Plaintext Key Vault (`AES-256-GCM`)**: Protects all API keys and license credentials in `settings.json` against ransomware and file theft using **Layer 1 automatic OS encryption** (Windows DPAPI / macOS Keychain / Linux HKDF) plus an optional **Layer 2 Memory-Only Master Passphrase (`PBKDF2-HMAC-SHA256`, 600,000 iterations)**.
- **Transparent Model Thinking & Smart `<end of token>` Plan Tracking**: View or hide collapsible **Model Thinking** reasoning cards in Chat, track planned vs. completed files with an **Internal Generation Plan** progress bar and duplicate-file circuit breaker, and optionally write reasoning to disk as syntax-valid code comments (`#`, `//`, `REM`, `--`, `<!-- -->`, `/* */`) or Markdown sections.
- **Explorer-Style Hierarchical Tree Pickers Everywhere**: Top-layer folder and file tree dropdowns and multi-select checklists across Code Editor, Code Generator, Docs Generator, Playground, Diagram Studio, and AI Assistant Chat—supporting one-click whole-folder selection with individual file overrides.
- **Built-In 15-Language Playground (incl. Terraform HCL) & Pro Multi-File Project Runner**: Run standalone snippets or full multi-file workspace entrypoints (`run.py`, `main.go`, `src/index.js`, `Main.java`, `Cargo.toml`, `main.tf`) with automatic `.venv` & dependency installation, live streaming console output, local web server URL detection, and zero-`sudo` Linux user-space runtimes.
- **Tiered Usage & Token Analytics + Multi-Level Logging**: Track prompt vs. completion tokens, latency, `TTFT`, and `tok/s` with per-model bar chart breakdowns and period-filtered telemetry logs, backed by consolidated `app.log` and daily `TRACE`..`FATAL` diagnostic log files (30-day auto-purge).

---

## 💎 Community vs. Pro Editions

| Feature Area | Community Edition (Free) | Pro Edition (`DCN-AI-Assistant-Pro`) |
| :--- | :--- | :--- |
| **Cloud LLM Providers** | Claude, Gemini, Nebius, OpenAI | Claude, Gemini, Nebius, OpenAI |
| **Local & Remote Self-Hosted LLMs** | — | **Ollama** (`:11434`), **LM Studio** (`:1234`), **vLLM** (`:8000`), and **Custom Endpoints** |
| **AI Assistant Chat & Thinking** | Streaming chat, **Display/Write Thinking**, **EOS & Plan Tracker**, **Continue Generating**, Explorer-tree **`Write to /<Folder>`** (individual files or `.md`) | Everything in Community + **`+ Files PRO`** hierarchical multi-context tree + live telemetry pills (`tok`, `TTFT`, `tok/s`) |
| **Workspace Chat History** | Project root sealed `.dcn-chat-*.dcnchat` history | **Per-Subfolder Scoped Sealed Chat History (`.dcnchat`)** + **Multi-Session Context Checkboxes** |
| **DCN Code Generator** | Single-file generation (15 languages incl. **Terraform HCL**), Explorer tree pickers, **`+ Chat History`** context, **`Continue Generating`** | **Single-File & Multi-File Batch Generation** (`=== FILE: path ===`) + **`+ Multi-Context Files PRO`** hierarchical folder/file tree |
| **DCN Docs Generator** | **Project README** & **Inline Code Comments** + Explorer folder/file tree + **`Continue Generating`** | Adds **API Reference**, **Architecture Document**, and **Mermaid Diagram Docs** |
| **Language Playground** | **6 Free Languages**: Python, JavaScript, HTML/CSS/JS, Bash, PowerShell, Windows Batch | **All 15 Languages** (adds Go, TypeScript, Rust, C, C++, Java, Ruby, PHP, **Terraform HCL**) + **`Execute Project [PRO]`** multi-file workspace runner |
| **AI Diagram Studio** | Explorer file-tree picker, 50/50 live Mermaid split editor, theme-synced popout, SVG export, PDF print with DCN watermark | Adds **Hide PDF Logo/Watermark** for clean client/executive PDF exports |
| **Usage & Token Analytics** | **Today's** total token consumption per model | **Daily / Weekly / Monthly / All-Time** history, **Group by Model** bar chart toggle, period-filtered telemetry log, TTFT, `tok/s` & **CSV Export** |
| **Dual-Layer Vault & Diagnostic Logs** | Layer 1 OS Vault + Layer 2 Master Passphrase + `app.log` & daily `TRACE`..`FATAL` logs (30d purge) | Layer 1 OS Vault + Layer 2 Master Passphrase + `app.log` & daily `TRACE`..`FATAL` logs (30d purge) |

---

## 🖥️ Interface Tour (Top Bar + 4-Panel Layout)

```mermaid
flowchart TD
    Top["Top Navigation Bar<br/>(6 Workspace Tabs • Active File Pill • AES-256 Vault Lock/Unlock • Editor Font A-/A+ • Dark/Light Theme)"]
    P1["1. Sidebar<br/>(Workspaces, Open Tabs, Settings, Branded Exit Dialog)"] --- P2["2. File Explorer<br/>(Tree, New File/Dir, Selected Subfolder)"]
    P2 --- P3["3. Central 6-Tab Workspace<br/>(Editor • Code Gen • Docs Gen • Playground • Diagram • Analytics)"]
    P3 --- P4["4. DCN AI Assistant Chat (min 460px)<br/>(Grouped Models, Display/Write Thinking, Write to Folder, History, Params)"]
    Top --> P1 & P2 & P3 & P4
```

| UI Area | Purpose | Customization / Resize |
| :--- | :--- | :--- |
| **Top Navigation Bar** | Switch across the 6 central tabs, lock/unlock the **AES-256 Key Vault**, scale editor font size (`A-` / `A+`), and toggle **Dark / Light Theme** (Dark is default) | Locked at fixed `16px` UI scale so controls never overflow the viewport (`100dvh`) |
| **1. Sidebar** | Switch workspaces, jump between open editor tabs, open **DCN Settings & API**, or click the **Power** button to open the branded **Close DCN AI Assistant?** dialog | Collapse to a slim 48px icon bar; restore from the top bar |
| **2. File Explorer** | Browse files (`.gitignore`-aware), create files/folders inline, and select the active **Selected Folder** for saving generated files and (in Pro) subfolder chat history | Collapse to hide; restore via the **Explorer** pill in the top bar |
| **3. Central 6-Tab Workspace** | Work across **Code Editor**, **AI Code Gen**, **AI Docs Gen**, **Playground**, **AI Diagram**, and **Analytics** without interrupting your active chat | Full-height center canvas; editor text scales with `A-` / `A+` (`sm` `12px` to `xl` `18px`) |
| **4. DCN AI Assistant** | Stream responses and model thinking, attach active files or prior sessions, and write code or full responses directly to your selected folder | Drag left border to resize (**minimum `460px`** up to full width), use `460px / 720px` quick toggle, or collapse |

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Context | Action |
| :--- | :--- | :--- |
| `Ctrl + S` / `Cmd + S` | Code Editor | Save the currently active file to disk |
| `Ctrl + Enter` / `Cmd + Enter` | Language Playground (Code Editor or CLI Args) | Execute the code immediately |
| `Enter` | DCN AI Assistant Chat input | Send message to the selected LLM |
| `Shift + Enter` | DCN AI Assistant Chat input | Insert a new line without sending |
| `Enter` | AI Diagram Studio prompt box | Generate or update the Mermaid diagram |
| `Shift + Enter` | AI Diagram Studio prompt box | Insert a new line in the multi-line diagram prompt |
| `Escape` | Branded Exit Confirmation Dialog / Explorer inline form | Dismiss modal (`Stay in Workspace`) or cancel inline creation |

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
