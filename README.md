# DCN AI Assistant — The 8 MB Privacy-First AI Coding IDE

<p align="center">
  <img src="DCN_logo.png" alt="DCN AI Assistant Logo" width="96" height="96" />
</p>

<p align="center">
  <strong>The 8 MB Privacy-First AI Coding IDE — Cloud + Local Ollama, Zero Electron, Zero Proxy.</strong><br/>
  <sub>One Portable Binary • Seven Cloud &amp; Local AI Providers • Dual-Layer AES-256-GCM Key Vault • 15-Language &amp; Multi-File Project Playground • 5-Mode Docs &amp; Mermaid PDF Studio</sub>
</p>

<p align="center">
  <a href="https://ai-ide.digitalcloudnest.com/"><img src="https://img.shields.io/badge/Portal_%26_15--Day_Free_Trial-ai--ide.digitalcloudnest.com-2563eb?style=flat-square" alt="Official Portal" /></a>
  <a href="https://github.com/digitalcloudnest/dcn-ai-assistant/releases/latest"><img src="https://img.shields.io/badge/Single_Portable_Binary-~8_MB_(Win_%E2%80%A2_macOS_%E2%80%A2_Linux)-10b981?style=flat-square" alt="Single Binary ~8 MB" /></a>
  <a href="docs/SECURITY_WHITEPAPER.md"><img src="https://img.shields.io/badge/Key_Vault-Dual--Layer_AES--256--GCM-f59e0b?style=flat-square" alt="AES-256-GCM Key Vault" /></a>
  <a href="docs/LLM_PROVIDER_SETUP_GUIDE.md"><img src="https://img.shields.io/badge/LLMs-Claude_%E2%80%A2_Gemini_%E2%80%A2_OpenAI_%E2%80%A2_Nebius_%E2%80%A2_Ollama-7c3aed?style=flat-square" alt="7 Cloud & Local LLM Providers" /></a>
</p>

<p align="center">
  <a href="https://ai-ide.digitalcloudnest.com/"><strong>🌐 Official Portal &amp; 15-Day Free Pro Trial</strong></a> •
  <a href="https://github.com/digitalcloudnest/dcn-ai-assistant/releases/latest"><strong>📥 Download Latest Release (Windows • macOS • Linux)</strong></a> •
  <a href="docs/QUICK_START.md"><strong>🚀 Quick Start</strong></a> •
  <a href="docs/VALUE_PROPOSITION_USP.md"><strong>💎 Top 10 USPs</strong></a> •
  <a href="docs/FEATURES_GUIDE.md"><strong>✨ Features &amp; Logging</strong></a>
</p>

<p align="center">
  <a href="https://ai-ide.digitalcloudnest.com/">
    <img src="demo-preview-0.gif" alt="DCN AI Assistant — Cloud + Local Ollama Switch & Multi-Provider Studio" width="840" />
  </a>
</p>
<details>
  <summary align="center"><strong>🎬 View Multi-File Playground &amp; Mermaid Architecture Studio Preview</strong></summary>
  <p align="center">
    <img src="demo-preview-1.gif" alt="DCN AI Assistant — 15-Language Playground & Mermaid Diagram Studio" width="840" />
  </p>
</details>

---

## 🌟 What Is DCN AI Assistant?

**DCN AI Assistant** is a lightweight, local-first desktop coding IDE, reasoning studio, 5-mode documentation & Mermaid diagram publisher, 15-language + multi-file project execution playground, and token telemetry suite — compiled into a **single portable executable** for **Windows**, **macOS**, and **Ubuntu/Linux** with **zero runtime dependencies** required on your machine.

- **7 Cloud & Local LLM Providers**: Switch seamlessly mid-conversation between **Anthropic Claude**, **Google Gemini**, **Nebius Token Factory**, **OpenAI**, and (in Pro) local/remote **Ollama**, **LM Studio**, **vLLM**, and **Custom Self-Hosted** endpoints.
- **Dual-Layer Zero-Plaintext Key Vault (`AES-256-GCM`)**: Protects all API keys and license credentials at rest via **Layer 1 Automatic OS Encryption** (Windows DPAPI / macOS Keychain / Linux HKDF) plus an optional **Layer 2 Memory-Only Master Passphrase** (`PBKDF2-HMAC-SHA256`, 600,000 iterations).
- **Sealed Encrypted Chat History (`.dcn-chat-*.dcnchat`)**: Automatically compresses and encrypts workspace and standalone chat sessions with `AES-256-GCM` so external editors or third-party AI tools cannot read raw prompt transcripts directly from disk.
- **Built-In 15-Language Playground & Pro Multi-File Project Runner**: Execute Python, JavaScript, TypeScript, Go, Rust, C, C++, Java, Ruby, PHP, **Terraform HCL**, Bash, PowerShell, Batch, and HTML/CSS/JS — or launch full multi-file workspace projects (`run.py`, `main.go`, `src/index.js`, etc.) with automatic `.venv` & dependency installation and live streaming output.
- **Direct-to-Provider Privacy**: Runs 100% locally on `127.0.0.1` and connects directly to your chosen LLM provider — no third-party proxy servers or telemetry harvesting.

---

## 📥 Download & Verify Integrity

Download the pre-built executable for your operating system from the **[Official DCN Portal (`ai-ide.digitalcloudnest.com`)](https://ai-ide.digitalcloudnest.com/)** or **[GitHub Releases](https://github.com/digitalcloudnest/dcn-ai-assistant/releases/latest)**:

| Operating System | Community Edition (Free) | Pro Edition (15-Day Free Trial / Licensed) |
| :--- | :--- | :--- |
| **Windows (x64)** | `DCN-AI-Assistant-windows-amd64.exe` | `DCN-AI-Assistant-Pro-windows-amd64.exe` |
| **macOS (Apple Silicon M1–M4)** | `DCN-AI-Assistant-macos-arm64` | `DCN-AI-Assistant-Pro-macos-arm64` |
| **macOS (Intel x86_64)** | `DCN-AI-Assistant-macos-amd64` | `DCN-AI-Assistant-Pro-macos-amd64` |
| **Ubuntu / Linux (x86_64)** | `DCN-AI-Assistant-linux-amd64` | `DCN-AI-Assistant-Pro-linux-amd64` |
| **Ubuntu / Linux (ARM64)** | `DCN-AI-Assistant-linux-arm64` | `DCN-AI-Assistant-Pro-linux-arm64` |

### Verify Binary Checksum (`SHA256SUMS.txt`) & Optional GPG Signature (`SHA256SUMS.txt.asc`)
- **Optional Cryptographic GPG Signature Check** (`DigitalCloudNest Release Signing <security@DigitalCloudNest.com>` • Ed25519 Fingerprint `973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE` • [`DCN-RELEASE-SIGNING-KEY.asc`](DCN-RELEASE-SIGNING-KEY.asc)):
  ```bash
  gpg --import DCN-RELEASE-SIGNING-KEY.asc
  gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
  ```
- **Windows PowerShell**:
  ```powershell
  (Get-FileHash .\DCN-AI-Assistant-Pro-windows-amd64.exe -Algorithm SHA256).Hash.ToLower()
  ```
- **macOS / Linux**:
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing   # macOS: shasum -a 256 -c SHA256SUMS.txt --ignore-missing
  ```

### Terminal Package Manager Install (Windows `winget` & macOS / Linux `Homebrew`)
- **macOS & Linux (`Homebrew Tap`)**:
  ```bash
  # Free Community Edition:
  brew install digitalcloudnest/tap/dcn-ai-assistant

  # Pro Edition (15-Day Free Trial / Licensed):
  brew install digitalcloudnest/tap/dcn-ai-assistant-pro
  ```
- **Windows 10 / 11 (`winget`)**:
  ```powershell
  # Free Community Edition:
  winget install DigitalCloudNest.DCNAIAssistant

  # Pro Edition (15-Day Free Trial / Licensed):
  winget install DigitalCloudNest.DCNAIAssistant.Pro
  ```

---

## 💎 Community vs. Pro Edition

| Capability | Community Edition (Free) | Pro Edition |
| :--- | :--- | :--- |
| **Cloud LLM Providers** | Claude, Gemini, Nebius, OpenAI | Claude, Gemini, Nebius, OpenAI |
| **Local & Remote Self-Hosted LLMs** | — | **Ollama** (`:11434`), **LM Studio** (`:1234`), **vLLM** (`:8000`), **Custom Endpoints** |
| **AI Assistant Chat & Model Thinking** | Streaming chat, Display/Write Thinking, EOS & Plan Tracker, Continue Generating, Explorer folder tree `Write to /<Folder>` | Everything in Community + **`+ Files PRO`** hierarchical multi-context tree + live `TTFT` / `tok/s` pills |
| **Sealed Chat History (`.dcnchat`)** | Project root sealed history | **Per-Subfolder Scoped Sealed History** + **Multi-Session Context Checkboxes** |
| **DCN Code Generator** | Single-file generation (15 languages incl. Terraform HCL), `+ Chat History` context, Continue Generating | **Single-File & Multi-File Batch Generation** + **`+ Multi-Context Files PRO`** tree |
| **DCN Docs Generator** | **Project README** & **Inline Code Comments** | Adds **API Reference**, **Architecture Document**, and **Mermaid Diagram Docs** |
| **Language Playground** | **6 Free Languages**: Python, JS, HTML/CSS/JS, Bash, PowerShell, Batch | **All 15 Languages** (adds Go, TS, Rust, C, C++, Java, Ruby, PHP, Terraform HCL) + **`Execute Project [PRO]`** multi-file runner |
| **AI Diagram Studio** | Live 50/50 Mermaid editor, SVG export, PDF print with DCN watermark | Adds **Hide PDF Logo/Watermark** for clean executive PDFs |
| **Usage & Token Analytics** | Today's per-model totals | **Daily / Weekly / Monthly / All-Time** trends, **Group by Model**, latency/`TTFT`/`tok/s` & **CSV Export** |
| **Dual-Layer Vault & 6-Level Logs** | Layer 1 OS Vault + Layer 2 Passphrase + `app.log` & daily `TRACE`..`FATAL` logs (30d purge) | Layer 1 OS Vault + Layer 2 Passphrase + `app.log` & daily `TRACE`..`FATAL` logs (30d purge) |

👉 **Claim your 15-Day Free Pro Trial or download verified binaries at [https://ai-ide.digitalcloudnest.com](https://ai-ide.digitalcloudnest.com/)**.

---

## ⚔️ How DCN AI Assistant Compares (vs. Cursor, ChatGPT Desktop & Open WebUI)

| Dimension | **DCN AI Assistant** | **Cursor** *(Electron IDE Fork)* | **ChatGPT Desktop** | **Open WebUI** |
| :--- | :--- | :--- | :--- | :--- |
| **Install & Footprint** | **Single `~8 MB` portable binary** *(zero external runtime or installer)* | `~500 MB+` Electron installer / `1–2 GB` RAM | Vendor desktop companion app | Docker / Python server stack (`1–2 GB+` image) |
| **Code & Prompt Routing** | **100% Direct `127.0.0.1` → Chosen Cloud or Local LLM** *(zero proxy server)* | Routes prompts & codebase indexing via vendor cloud | OpenAI cloud servers only | Local/self-hosted server → configured backend |
| **LLM Provider Choice** | **7 Providers**: Claude, Gemini, OpenAI, Nebius + **Ollama, LM Studio, vLLM** *(switch mid-chat)* | Vendor subscription models *(limited BYOK)* | OpenAI models only | Ollama & OpenAI-compatible endpoints |
| **API Key & Chat Storage Security** | **Dual-Layer `AES-256-GCM` Vault** *(OS DPAPI/Keychain + 600k PBKDF2 RAM Passphrase)* + **Sealed `.dcnchat`** | Cloud session / plaintext local config | Cloud account session | Unencrypted SQLite / server DB by default |
| **Local Workspace Read/Write & Editor** | **Built-in Multi-Tab Code Editor**, Explorer tree pickers & 1-click multi-file workspace writes | Full VS Code fork | Read-only companion / manual copy-paste | Browser chat UI only *(no local repo file writer)* |
| **Built-In Code Execution Playground** | **15 Languages** *(Python, Go, TS, Rust, C/C++, Java, Terraform HCL, Shell)* + **Multi-File Runner** *(auto `.venv` & live server)* | Manual terminal & `.venv` setup | Cloud sandbox only *(no local repo/ports)* | Browser Pyodide / server sandbox only |
| **Docs & Mermaid Architecture Studio** | **5-Mode Repo Docs Generator** + **50/50 Mermaid Studio** with **Watermark-Free PDF Export** | Requires 3rd-party extensions | Basic inline code blocks | Basic inline Mermaid chat render |
| **100% Air-Gapped Offline Operation** | **Yes** *(Local Ollama / LM Studio / vLLM + Offline Ed25519 License Key)* | No *(requires cloud sign-in)* | No *(requires internet)* | Yes *(after Docker/Python stack setup)* |
| **Pricing & Licensing** | **Free Community Edition** + **15-Day Free Pro Trial** + fair BYOK Pro license at **[ai-ide.digitalcloudnest.com](https://ai-ide.digitalcloudnest.com/)** | Monthly per-seat SaaS subscription | Monthly SaaS subscription | Free self-hosted *(bring your own server)* |

---

## 📖 Product Documentation

| Guide | What You'll Learn |
| :--- | :--- |
| **[Product Guide](docs/PRODUCT_GUIDE.md)** | Overview, 4-panel UI tour, editions comparison, and keyboard shortcuts |
| **[Value Proposition & Top 10 USPs](docs/VALUE_PROPOSITION_USP.md)** | Why DCN AI Assistant, Top 10 USPs, and comparison matrix |
| **[Comparison vs. Cursor, ChatGPT & Open WebUI](docs/IDE_COMPARISON.md)** | Deep-dive architecture, privacy, memory footprint, and workflow comparison |
| **[Homebrew, winget & Binary Installation Guide](docs/INSTALLATION_HOMEBREW_WINGET.md)** | Terminal package manager install (`brew` / `winget`), upgrades, and `SHA-256` verification |
| **[Quick Start Guide](docs/QUICK_START.md)** | 5-minute setup on Windows, macOS, and Ubuntu/Linux |
| **[Cloud API & Local Ollama / LM Studio Setup](docs/LLM_PROVIDER_SETUP_GUIDE.md)** | Step-by-step guide to obtaining API keys and connecting local models |
| **[Features, Security & Logging Guide](docs/FEATURES_GUIDE.md)** | Deep dive into all 6 workspace tabs, Sealed Chat History, Dual-Layer Vault, and 6-level diagnostic logging |
| **[Page-by-Page User Manual](docs/PAGE_BY_PAGE_USER_MANUAL.md)** | Exhaustive screen-by-screen manual covering every panel, button, and modal |
| **[End-to-End Workflow Recipes](docs/WORKFLOW_RECIPES.md)** | Step-by-step workflows for coding, debugging, docs, diagrams, and runtimes |
| **[Security & Privacy Whitepaper](docs/SECURITY_WHITEPAPER.md)** | Dual-Layer `AES-256-GCM` Key Vault, sealed `.dcnchat`, local networking, and offline licensing |
| **[Troubleshooting, Logs & FAQ](docs/TROUBLESHOOTING_FAQ.md)** | Data & log locations, live log tailing, common fixes, and FAQs |
| **[Release Notes](docs/RELEASE_NOTES.md)** | Version history and release highlights |

---

## 💬 Support, Licensing & Contact Channels

Please prefix email subject lines with **`[AI Chat]`** so your message is routed immediately:

| Purpose | Email Address | Recommended Subject Prefix |
| :--- | :--- | :--- |
| **Technical Support & Troubleshooting** | `support@DigitalCloudNest.com` | `[AI Chat] Support — <Summary>` |
| **15-Day Free Pro Trial, Billing & Licenses** *(include Name, Email & Machine ID `DCN-MCH-...`)* | `billing@DigitalCloudNest.com` | `[AI Chat] Pro License / Trial` |
| **Product & Pre-Sales Queries** | `queries@DigitalCloudNest.com` | `[AI Chat] Query — <Summary>` |
| **Security Vulnerability Disclosures** *(see [SECURITY.md](SECURITY.md))* | `security@DigitalCloudNest.com` | `[AI Chat] [SECURITY] <Summary>` |
| **General & Enterprise Inquiries** | `contact@DigitalCloudNest.com` | `[AI Chat] <Topic>` |

- **Bug Reports & Feature Requests**: Open an issue on this repository using our [Issue Templates](https://github.com/digitalcloudnest/dcn-ai-assistant/issues/new/choose).

---

### 🏷️ Topics & Ecosystem Keywords

`local-llm` • `ollama` • `ai-ide` • `mermaid` • `developer-tools` • `privacy-first` • `lm-studio` • `vllm` • `claude` • `gemini` • `openai` • `terraform` • `code-playground` • `aes-256-gcm` • `portable-app`

🌐 **Try DCN AI Assistant**: [https://ai-ide.digitalcloudnest.com](https://ai-ide.digitalcloudnest.com/) • 🏢 **DigitalCloudNest**: [https://www.digitalcloudnest.com](https://www.digitalcloudnest.com/)

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
