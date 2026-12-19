# DCN AI Assistant `v2026.12.19` — Community & Pro Editions

Portable, single-binary desktop coding IDE, 5-mode AI documentation & Mermaid diagram studio, 15-language + multi-file project execution playground, and Dual-Layer `AES-256-GCM` Key Vault for **Windows**, **macOS**, and **Ubuntu/Linux**.

🌐 **Official Portal & 15-Day Free Pro Trial**: [https://aichat.digitalcloudnest.com/](https://aichat.digitalcloudnest.com/) • 🏢 **DigitalCloudNest**: [https://www.digitalcloudnest.com/](https://www.digitalcloudnest.com/)

---

## 🛠️ What's New in `v2026.12.19`

- **Direct WebPortal Licensing & One-Click GitHub Docs in Settings**:
  - Updated all Pro license activation, upgrade, download, and renewal hyperlinks in **DCN Settings, License & Multi-Provider API** to link directly to **[https://aichat.digitalcloudnest.com/](https://aichat.digitalcloudnest.com/)**.
  - Added one-click **`Docs`** (header) and **`GitHub Docs`** (footer) buttons in Settings opening the official documentation suite on GitHub (`https://github.com/digitalcloudnest/dcn-ai-assistant/tree/main/docs`).
  - Standardized all corporate copyright hyperlinks across the desktop UI and documentation to `© 2026 DigitalCloudNest (https://www.digitalcloudnest.com/). All rights reserved.`.
- **Gemini Model Catalog Cleanup & Seamless Preset Migration**:
  - Removed the retired `Gemini 4 Argon` preset from the active Gemini catalog (`Gemini 4 Hydrogen`, `Gemini 4 Carbon`, `Gemini 4 Neon`, `Gemini 3.8 Flash`, `Gemini 3.6 Flash`, and `Gemini 3.5 Flash-Lite` remain active) and added automatic migration so any previously saved `gemini-4-argon` setting transparently upgrades to `gemini-4-hydrogen`.
- **Pro & 15-Day Free Trial License Persistence & Silent Windows GUI**:
  - Preserves activated offline Ed25519 Pro / Trial license keys across all Settings updates and app restarts, and enforces silent Windows GUI launch (`-H=windowsgui`) with zero background console window across all Windows executables.

---

## 🌟 Core Platform Highlights

- **Sealed `AES-256-GCM` Chat History (`.dcn-chat-*.dcnchat`)**: Compresses and encrypts workspace and standalone chat history sessions by default so external editors and third-party AI tools cannot read raw prompt transcripts directly from disk, with automatic in-place migration of legacy `.json` sessions.
- **Multi-File Workspace Project Runner (`Execute Project [PRO]`)**: Run real multi-file workspace projects (`run.py`, `main.go`, `src/index.js`, `Main.java`, `Cargo.toml`, `main.tf`) with automatic `.venv` & dependency installation, live streaming console output, local web-server detection (**`Open Live App`**), and clean process-tree termination.
- **Explorer-Style Hierarchical Tree Pickers Everywhere**: Top-layer folder/file pickers and tri-state multi-file checklists across Code Editor, Code Generator, Docs Generator, Playground, AI Diagram Studio, and AI Assistant Chat.
- **Virtual-Environment & Cache Context Guardrails**: Automatically excludes `.venv`, `venv`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.terraform`, and `target` folders from workspace tree scans and folder-wide AI context selection.
- **6-Level Diagnostic Logging (`TRACE`..`FATAL`) with Real-Time Disk Flush**: Writes consolidated `logs/app.log` plus daily `logs/dcn-<level>-YYYY-MM-DD.log` files with live OS metadata flushing and automatic 30-day retention cleanup.
- **Dual-Layer Zero-Plaintext Key Vault (`AES-256-GCM`)**: Layer 1 automatic OS encryption (Windows DPAPI / macOS Keychain / Linux HKDF) + optional Layer 2 Memory-Only Master Passphrase (`PBKDF2-HMAC-SHA256`, 600,000 iterations).

---

## 🔒 Verify Integrity (`SHA256SUMS.txt`) & First-Launch Notes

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

### `SHA256SUMS.txt` (`v2026.12.19`)
```text
abe4145dba2996e6714ea85f0069cbefa5d8b4095c17c12d2134b6bb4b584aaf  DCN-AI-Assistant-linux-amd64
a321cffd59872681c5ab5e9f2fcdce21a1551cb238bc82dd1dc53219ce17d660  DCN-AI-Assistant-linux-arm64
0ea1a15b91ea353ed162d6c7df9fb36e2abac1d7baf55359f9411ee1d518ea80  DCN-AI-Assistant-macos-amd64
01bc28d634359b002a0339a200918f904824cafe313b890d6dddb136e32146ad  DCN-AI-Assistant-macos-arm64
cf036f5c7f091dbedef89d67c16ec37f4bb3642194dfc401002a62695662b383  DCN-AI-Assistant-Pro-linux-amd64
9d158842535fb04fb1384bbcc88661b8aaa71c264068ebf235d016e8c2cfe45c  DCN-AI-Assistant-Pro-linux-arm64
d679c2e56c248ca5c283b1cdae7bbd7293eba36a055f9c29ce52bf6f81e53e7c  DCN-AI-Assistant-Pro-macos-amd64
2607060faccf6f76286c43ecb43a1bb0dece195a43c8c26489d3f33e62d7a9b1  DCN-AI-Assistant-Pro-macos-arm64
d29db8e9dd41122c71569ae2d9f53ae4f235feed445b80e1ed8745fce98d04d4  DCN-AI-Assistant-Pro-windows-amd64.exe
9f85cfb89e5d8d0976ea04a3b28f6831bf624905864044f5cb8fda82fb2db3d8  DCN-AI-Assistant-windows-amd64.exe
```

📖 **Full Documentation**: [Quick Start Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/QUICK_START.md) • [Features & Logging Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/FEATURES_GUIDE.md) • [Security Whitepaper](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/SECURITY_WHITEPAPER.md) • [Release Notes](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/RELEASE_NOTES.md)
