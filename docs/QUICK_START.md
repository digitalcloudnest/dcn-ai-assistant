# Quick Start Guide

Get **DCN AI Assistant** (Community or Pro Edition) running on Windows, Ubuntu/Linux, or macOS in under 5 minutes.

---

## 1. Launch the Application

No external compiler, Node.js, or Python installation is required on your machine to launch DCN AI Assistant.

### Windows
- **Double-click** `DCN-AI-Assistant-windows-amd64.exe` (Community) or `DCN-AI-Assistant-Pro-windows-amd64.exe` (Pro), or run from PowerShell:
  ```powershell
  .\DCN-AI-Assistant-windows-amd64.exe
  ```
- **First-Launch SmartScreen Notice**: When running a freshly downloaded release for the first time, Windows may show *"Windows protected your PC / Unknown publisher"*. After verifying the file hash against `SHA256SUMS.txt`, click **`More info` → `Run anyway`** (or run `Unblock-File .\DCN-AI-Assistant-windows-amd64.exe` in PowerShell / check **Unblock** in File Properties).
- Compiled as a native Windows GUI binary (`-H=windowsgui`) — launches directly in a **maximized desktop window** (`--start-maximized`) with **zero background CMD window**.

### Ubuntu / Linux (Desktop or Headless Server)
```bash
chmod +x DCN-AI-Assistant-linux-amd64          # or DCN-AI-Assistant-Pro-linux-amd64
./DCN-AI-Assistant-linux-amd64
```
- **First-Launch Permission Note**: Downloaded Linux binaries do not have execute permission (`+x`) by default. Always run `chmod +x` first (if double-clicking in Ubuntu Files opens a text/unknown dialog, launch via Terminal with `./DCN-AI-Assistant-linux-amd64`).
- **Ubuntu Desktop**: Automatically opens Chrome, Chromium, or Microsoft Edge in App Mode (or falls back to `xdg-open`).
- **Headless Ubuntu Server (via SSH Tunnel)**:
  ```bash
  ./DCN-AI-Assistant-linux-amd64 -no-browser -port 3000
  ```
  Forward port `3000` from your laptop (`ssh -L 3000:127.0.0.1:3000 user@server`) and open `http://127.0.0.1:3000`.

### macOS (Apple Silicon & Intel)
```bash
chmod +x DCN-AI-Assistant-macos-arm64          # or DCN-AI-Assistant-macos-amd64 (Intel)
xattr -d com.apple.quarantine DCN-AI-Assistant-macos-arm64 2>/dev/null || true
./DCN-AI-Assistant-macos-arm64
```
- **First-Launch Gatekeeper Note**: If macOS blocks launching from Finder with *"Apple cannot check it for malicious software"*, run the `xattr -d com.apple.quarantine ...` command above in Terminal, **or** open **System Settings → Privacy & Security → Open Anyway**.

### Automatic Lifecycle & Command-Line Flags
- **Single-Instance Reuse**: If DCN AI Assistant is already running on `127.0.0.1:3000`, launching the executable a second time reuses the running local engine and opens a new window immediately.
- **Automatic Shutdown**: Closing the desktop window (or clicking the Sidebar **Power** button → **Shut Down & Exit**) stops the local background server automatically and clears decrypted keys from memory.

| Flag | Default | Description |
| :--- | :--- | :--- |
| `-port` | `3000` | Local server port on `127.0.0.1` (`0` = random free port; auto-falls back if `3000` is occupied) |
| `-no-browser` | `false` | Start the local backend without opening a desktop window |

---

## 2. Configure Cloud & Local AI Provider Keys

> **Detailed Walkthrough**: For step-by-step instructions on where to generate API keys for **Gemini**, **Claude**, **OpenAI**, and **Nebius**, or how to install and connect **Ollama** and **LM Studio** on your laptop, see **[Cloud API Keys & Local Ollama / LM Studio Setup Guide](LLM_PROVIDER_SETUP_GUIDE.md)**.

1. Click **DCN Settings & API** (gear icon at the bottom of the left Sidebar).
2. Enter API keys only for the providers you plan to use:
   - **Claude API Key** (`sk-ant-...`) — [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
   - **Gemini API Key** (`AIza...`) — [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
   - **Nebius API Key** — [studio.nebius.com](https://studio.nebius.com/)
   - **OpenAI API Key** (`sk-proj-...` / `sk-...`) — [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
3. *(Pro Edition — Local Offline & Self-Hosted LLMs)* Connect your local laptop models in one click:
   - **Ollama (`:11434`)**: Start Ollama locally (`ollama pull qwen2.5-coder:7b`), click **`Detect Models`** on the **Ollama (:11434)** card in Settings, and pick your detected model from the **Ollama Model Name** dropdown.
   - **LM Studio (`:1234`) / vLLM (`:8000`)**: Start LM Studio's Local Server on port `1234`, click the **`LM Studio (:1234)`** button on the **LM Studio / vLLM** card in Settings (which auto-fills `http://127.0.0.1:1234/v1/chat/completions` and detects loaded models), and select your model from the **Model Name** dropdown.
4. Pick your **Default Coding Model** from the grouped dropdown and click **Save Settings**.
   - **Automatic Encryption**: On save, every API key is immediately encrypted with **Layer 1 `AES-256-GCM`** (`dcn-enc:v1:...`) bound to your OS user account (Windows DPAPI / macOS Keychain / Linux HKDF).

---

## 3. Activate a Pro or 15-Day Trial License *(Pro Edition Build)*

If you are running **`DCN-AI-Assistant-Pro`**:
1. Open **DCN Settings & API** and locate the **License & Edition** section.
2. Click **Copy** next to your hardware **Machine ID** (`DCN-MCH-XXXX-XXXX-XXXX`).
3. Submit your Machine ID at **[https://ai-ide.digitalcloudnest.com/](https://ai-ide.digitalcloudnest.com/)** to claim your **15-Day Free Pro Trial** or purchase an offline Ed25519-signed Pro license key (`DCN-PRO-...`).
4. Paste the `DCN-PRO-...` key into the **Pro License Key** box and click **Activate License**.
5. The status badge immediately turns green (**`PRO ACTIVE`**) and displays your plan (`trial`, `pro`, or `enterprise`), expiry date, and remaining days.

---

## 4. Enable Layer 2 Master Passphrase Vault *(Optional Extra Security)*

By default, **Layer 1 (OS Key Vault)** encrypts your API keys on disk automatically. For maximum protection on shared workstations or high-security laptops:

1. Open **DCN Settings & API → DCN Secure Key Vault (AES-256-GCM)**.
2. Click **Enable Layer 2 Master Passphrase Lock**.
3. Enter and confirm a strong **Master Passphrase** (8+ characters) and click **Enable Passphrase Lock**.
4. **What happens next**:
   - Your keys are re-encrypted on disk using a key derived from your passphrase via **600,000 iterations of `PBKDF2-HMAC-SHA256`**.
   - Neither your passphrase nor the decryption key is ever saved to disk — it lives **strictly in RAM**.
   - Whenever you start DCN AI Assistant (or click **Lock Vault** in the top bar), the **Unlock DCN Secure Key Vault** modal prompts for your Master Passphrase.
   - If you ever forget your passphrase, click **Forgot Passphrase? Reset Vault & Wipe Saved Keys** on the unlock screen to safely wipe only the encrypted keys while keeping all your workspaces, files, and chat history intact.

---

## 5. Add Your First Workspace & Customize View

1. Click **`+`** next to **Workspaces** in the left Sidebar.
2. Click **Browse Folder** to open the foreground native OS folder picker (Win32 COM `IFileOpenDialog` on Windows, Finder on macOS, `zenity`/`kdialog` on Linux) or paste the folder path directly.
3. Navigate files across every tab using the **Explorer-style hierarchical folder & file tree pickers** (supporting folder-level selection, search filtering, and Expand/Collapse All).
4. *(Optional — Diagnostic Logging)* In **DCN Settings & API → Application Diagnostic Logging**, choose your verbosity level (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`). DCN always writes `logs/app.log` plus daily `dcn-info-*.log`, `dcn-error-*.log`, and `dcn-fatal-*.log` files (auto-purging files older than 30 days).
5. Use the **Top Navigation Bar** anytime to:
   - Adjust code editor font size with **`A-` / `A+`** (`sm`, `md`, `lg`, `xl`) without affecting UI button layout.
   - Switch between **Dark Theme (default)** and **Light Theme** using the Sun/Moon toggle.

---

## 6. Verifying Release Checksums, GPG Signature & Upgrading

Every release includes `SHA256SUMS.txt` and an Ed25519 GPG detached signature `SHA256SUMS.txt.asc` (`DigitalCloudNest Release Signing <security@DigitalCloudNest.com>`, Fingerprint: `973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE`):

- **Optional GPG Signature Verification (`SHA256SUMS.txt.asc`)**:
  ```bash
  gpg --import DCN-RELEASE-SIGNING-KEY.asc
  gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
  ```
- **Windows (PowerShell)**:
  ```powershell
  (Get-FileHash .\DCN-AI-Assistant-Pro-windows-amd64.exe -Algorithm SHA256).Hash.ToLower()
  ```
- **Ubuntu / Linux**:
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```
- **macOS**:
  ```bash
  shasum -a 256 -c SHA256SUMS.txt --ignore-missing
  ```

**Upgrading**: Replace your old executable with the new binary and launch it. Your encrypted `settings.json`, `usage_analytics.json`, workspaces, and `.dcn-chat-*.json` history files are preserved automatically (and legacy `NebiusCodeAgent/` configs migrate automatically to `DCN-AI-Assistant/`).

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
