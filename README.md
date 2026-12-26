# DCN AI Assistant — Portable Multi-Provider Desktop Coding & Reasoning Studio

<p align="center">
  <img src="DCN_logo.png" alt="DCN AI Assistant Logo" width="96" height="96" />
</p>

<p align="center">
  <strong>One Portable Binary. Seven Cloud &amp; Local AI Providers. Zero-Plaintext AES-256-GCM Key Vault. Built-In 15-Language &amp; Multi-File Project Playground + Documentation &amp; Diagram Studio.</strong>
</p>

<p align="center">
  <a href="https://ai-ide.digitalcloudnest.com/"><strong>🌐 Official Portal &amp; 15-Day Free Pro Trial</strong></a> •
  <a href="https://github.com/digitalcloudnest/dcn-ai-assistant/releases/latest"><strong>📥 Download Latest Release (Windows • macOS • Linux)</strong></a> •
  <a href="docs/QUICK_START.md"><strong>🚀 Quick Start</strong></a> •
  <a href="docs/VALUE_PROPOSITION_USP.md"><strong>💎 Top 10 USPs</strong></a> •
  <a href="docs/FEATURES_GUIDE.md"><strong>✨ Features &amp; Logging</strong></a>
</p>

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

### Verify Binary Checksum (`SHA256SUMS.txt`)
- **Windows PowerShell**:
  ```powershell
  Get-FileHash .\DCN-AI-Assistant-windows-amd64.exe -Algorithm SHA256
  ```
- **macOS / Linux**:
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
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

---

## 📖 Product Documentation

| Guide | What You'll Learn |
| :--- | :--- |
| **[Product Guide](docs/PRODUCT_GUIDE.md)** | Overview, 4-panel UI tour, editions comparison, and keyboard shortcuts |
| **[Value Proposition & Top 10 USPs](docs/VALUE_PROPOSITION_USP.md)** | Why DCN AI Assistant, Top 10 USPs, and comparison matrix |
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

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
