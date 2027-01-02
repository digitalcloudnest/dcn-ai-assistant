# DCN AI Assistant `v2027.01.02` — The 8 MB Privacy-First AI Coding IDE (Community & Pro)

**The 8 MB Privacy-First AI Coding IDE — Cloud + Local Ollama, Zero Electron, Zero Proxy.**  
Portable, single-binary desktop coding IDE, 5-mode AI documentation & Mermaid diagram studio, 15-language + multi-file project execution playground, and Dual-Layer `AES-256-GCM` Key Vault for **Windows**, **macOS**, and **Ubuntu/Linux**.

🌐 **Official Portal & 15-Day Free Pro Trial**: [https://ai-ide.digitalcloudnest.com/](https://ai-ide.digitalcloudnest.com/) • 🏢 **DigitalCloudNest**: [https://www.digitalcloudnest.com/](https://www.digitalcloudnest.com/)

---

## 🛠️ What's New in `v2027.01.02`

- **Core & Orbit Brand Identity, Native Windows PE Metadata & Application Icon**:
  - Embedded a multi-resolution (`16×16` to `256×256` PNG) native Windows PE icon resource, official Windows `VS_VERSION_INFO` (`DigitalCloudNest` / `DCN AI Assistant` `2027.1.2.0`), and an `asInvoker` Windows 10/11 UAC manifest directly into `DCN-AI-Assistant-windows-amd64.exe` and `DCN-AI-Assistant-Pro-windows-amd64.exe`, alongside native Win32 Registry/process-tree APIs and reproducible `-trimpath` builds across all platforms.
  - Updated in-app UI icons and multi-size browser/PWA favicons (`favicon.ico`, `favicon-32x32.png`, `favicon-16x16.png`, `apple-touch-icon.png`).
- **Cryptographic Ed25519 OpenPGP Release Signing (`SHA256SUMS.txt.asc`)**:
  - Every GitHub Release now includes `SHA256SUMS.txt.asc` signed by `DigitalCloudNest Release Signing <security@DigitalCloudNest.com>` (`DCN-RELEASE-SIGNING-KEY.asc`, Ed25519 Fingerprint: `973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE`).
- **Terminal Package Managers (`winget` & Homebrew) & IDE Comparison Guides**:
  - Added [Installation via Homebrew & `winget`](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/INSTALLATION_HOMEBREW_WINGET.md) (`brew install digitalcloudnest/tap/dcn-ai-assistant-pro` and `winget install DigitalCloudNest.DCNAIAssistant.Pro`) and [IDE Architectural Comparison](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/IDE_COMPARISON.md) (vs. Cursor, ChatGPT Desktop & OpenWebUI).

---

## 🌟 Core Platform Highlights

- **Sealed `AES-256-GCM` Chat History (`.dcn-chat-*.dcnchat`)**: Compresses and encrypts workspace and standalone chat history sessions by default so external editors and third-party AI tools cannot read raw prompt transcripts directly from disk, with automatic in-place migration of legacy `.json` sessions.
- **Multi-File Workspace Project Runner (`Execute Project [PRO]`)**: Run real multi-file workspace projects (`run.py`, `main.go`, `src/index.js`, `Main.java`, `Cargo.toml`, `main.tf`) with automatic `.venv` & dependency installation, live streaming console output, local web-server detection (**`Open Live App`**), and clean process-tree termination.
- **Explorer-Style Hierarchical Tree Pickers Everywhere**: Top-layer folder/file pickers and tri-state multi-file checklists across Code Editor, Code Generator, Docs Generator, Playground, AI Diagram Studio, and AI Assistant Chat.
- **Virtual-Environment & Cache Context Guardrails**: Automatically excludes `.venv`, `venv`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.terraform`, and `target` folders from workspace tree scans and folder-wide AI context selection.
- **6-Level Diagnostic Logging (`TRACE`..`FATAL`) with Real-Time Disk Flush**: Writes consolidated `logs/app.log` plus daily `logs/dcn-<level>-YYYY-MM-DD.log` files with live OS metadata flushing and automatic 30-day retention cleanup.
- **Dual-Layer Zero-Plaintext Key Vault (`AES-256-GCM`)**: Layer 1 automatic OS encryption (Windows DPAPI / macOS Keychain / Linux HKDF) + optional Layer 2 Memory-Only Master Passphrase (`PBKDF2-HMAC-SHA256`, 600,000 iterations).

---

## 🔒 Verify Integrity (`SHA256SUMS.txt` & GPG `SHA256SUMS.txt.asc`)

### 1. Optional Cryptographic GPG Signature Check (`SHA256SUMS.txt.asc`)
- **Signer**: `DigitalCloudNest Release Signing <security@DigitalCloudNest.com>`
- **Ed25519 Fingerprint**: `973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE`
- **Public Key**: [`DCN-RELEASE-SIGNING-KEY.asc`](https://raw.githubusercontent.com/digitalcloudnest/dcn-ai-assistant/main/DCN-RELEASE-SIGNING-KEY.asc)

```bash
gpg --import DCN-RELEASE-SIGNING-KEY.asc
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
```

### 2. OS Checksum & First-Launch Notes

- **Windows PowerShell (x64)**:
  ```powershell
  # Community Edition:
  (Get-FileHash .\DCN-AI-Assistant-windows-amd64.exe -Algorithm SHA256).Hash.ToLower()

  # Pro Edition (15-Day Free Trial / Licensed):
  (Get-FileHash .\DCN-AI-Assistant-Pro-windows-amd64.exe -Algorithm SHA256).Hash.ToLower()
  ```
  - *SmartScreen First-Launch*: If Windows shows *"Windows protected your PC / Unknown publisher"*, verify the SHA-256 hash against `SHA256SUMS.txt` and click **`More info` → `Run anyway`** (or run `Unblock-File .\DCN-AI-Assistant-Pro-windows-amd64.exe`).
- **macOS (Apple Silicon `arm64` & Intel `amd64`)**:
  ```bash
  shasum -a 256 -c SHA256SUMS.txt --ignore-missing
  # Replace binary name with DCN-AI-Assistant-Pro-macos-arm64 (or -macos-amd64) as downloaded:
  chmod +x DCN-AI-Assistant-Pro-macos-arm64
  xattr -d com.apple.quarantine DCN-AI-Assistant-Pro-macos-arm64
  ./DCN-AI-Assistant-Pro-macos-arm64
  ```
  - *Gatekeeper First-Launch*: If Finder blocks the binary, run `xattr -d com.apple.quarantine` above or allow via **System Settings → Privacy & Security → Open Anyway**.
- **Ubuntu / Linux (`amd64` & `arm64`)**:
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  # Replace binary name with DCN-AI-Assistant-Pro-linux-amd64 (or Community / -linux-arm64) as downloaded:
  chmod +x DCN-AI-Assistant-Pro-linux-amd64
  ./DCN-AI-Assistant-Pro-linux-amd64
  ```

### `SHA256SUMS.txt` (`v2027.01.02`)
```text
f75fb4292c7afbe78bca61f772e2ada42535fd1e6fa57fe4924aeef3d9a318e1  DCN-AI-Assistant-linux-amd64
a7291905f15320567903bf4f9d7c78bee7de38f9f9a5b9b02d966cf1700a1328  DCN-AI-Assistant-linux-arm64
63359c9307eeb2d6fc910ce57d076719d672f3aa35c69bf3b536eb13e4b2c5d5  DCN-AI-Assistant-macos-amd64
d3dee922a5ab1412c2ae3c70b0053bc7a694c3a716459b029c680dfc4cd60575  DCN-AI-Assistant-macos-arm64
604afd90eaa5ed752cb1c6080ff81f715a56735fa6745b7f76418f715d4d52b6  DCN-AI-Assistant-Pro-linux-amd64
4d34f4b88e9f20c7d4500a83ef6b1a4cb37b796326fa583b172b7f80e177dd25  DCN-AI-Assistant-Pro-linux-arm64
117a337e32e61dc2a44c4becf6c604be7e5f11a235a5110d47d10e4347559e11  DCN-AI-Assistant-Pro-macos-amd64
8717dd8015018f1d267308639f0341be4a4d82e3224baaf37af53e48df783254  DCN-AI-Assistant-Pro-macos-arm64
0e60b485979bfd69b1fbb38a274dcb8a80d85a0e5e3ad138dc08bc67094e8335  DCN-AI-Assistant-Pro-windows-amd64.exe
bccf257daacd40b691e138e37591ea303186c8c62eb0b4037103834cc5afd5d4  DCN-AI-Assistant-windows-amd64.exe
```

📖 **Full Documentation**: [Quick Start Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/QUICK_START.md) • [Homebrew & `winget` Install](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/INSTALLATION_HOMEBREW_WINGET.md) • [IDE Comparison](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/IDE_COMPARISON.md) • [Features & Logging Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/FEATURES_GUIDE.md) • [Security Whitepaper](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/SECURITY_WHITEPAPER.md) • [Release Notes](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/RELEASE_NOTES.md)
