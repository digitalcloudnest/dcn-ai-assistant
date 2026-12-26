# DCN AI Assistant `v2026.12.26` — Community & Pro Editions

Portable, single-binary desktop coding IDE, 5-mode AI documentation & Mermaid diagram studio, 15-language + multi-file project execution playground, and Dual-Layer `AES-256-GCM` Key Vault for **Windows**, **macOS**, and **Ubuntu/Linux**.

🌐 **Official Portal & 15-Day Free Pro Trial**: [https://ai-ide.digitalcloudnest.com/](https://ai-ide.digitalcloudnest.com/) • 🏢 **DigitalCloudNest**: [https://www.digitalcloudnest.com/](https://www.digitalcloudnest.com/)

---

## 🛠️ What's New in `v2026.12.26`

- **Direct WebPortal Licensing & One-Click GitHub Docs in Settings**:
  - Updated all Pro license activation, upgrade, download, and renewal hyperlinks in **DCN Settings, License & Multi-Provider API** to link directly to **[https://ai-ide.digitalcloudnest.com/](https://ai-ide.digitalcloudnest.com/)**.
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

### `SHA256SUMS.txt` (`v2026.12.26`)
```text
fb3b39f82efbbaa1ba7f9cb1684e7d1788a72afc750edb13909a5c99cd6d0468  DCN-AI-Assistant-linux-amd64
f3d9f5f9057de3ab00ad0778c6ab776efdef965db7cb9ba6405cf2e2f883f027  DCN-AI-Assistant-linux-arm64
3f12842f91b6c5395a289d62f61a0810ef792b90649b5fc6a54d0464afa4c05c  DCN-AI-Assistant-macos-amd64
a6ae0e3939df06cd35adf09d75fd1b5c11d998920407d40486f33d923080e85e  DCN-AI-Assistant-macos-arm64
9de4420ecc969d4b774e19cff0433f4580ddc29c3d3aa385895c559963160fc0  DCN-AI-Assistant-Pro-linux-amd64
725fec1b724773814cbdc4a810d7e1aea78832a21a640d79ccd3635a8ca3031a  DCN-AI-Assistant-Pro-linux-arm64
8da67811cc7c43472db8a9adaa84ba80aa4d29511114bd734f8749ea17189513  DCN-AI-Assistant-Pro-macos-amd64
2e81f2fec651231fd86a120930ad6cb7d8c2c9bfe007ede93737368be0c2c2bf  DCN-AI-Assistant-Pro-macos-arm64
5007d9881e5ea243a3345c07dac6c228ec9335a194a095f09928fdb4993b401f  DCN-AI-Assistant-Pro-windows-amd64.exe
361999f9659dce3370aeb92c829e00e25b3c42db32d358ad7a53a65e67a9c4bb  DCN-AI-Assistant-windows-amd64.exe
```

📖 **Full Documentation**: [Quick Start Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/QUICK_START.md) • [Features & Logging Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/FEATURES_GUIDE.md) • [Security Whitepaper](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/SECURITY_WHITEPAPER.md) • [Release Notes](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/RELEASE_NOTES.md)
