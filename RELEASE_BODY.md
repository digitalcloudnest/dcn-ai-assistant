# DCN AI Assistant `v2026.12.06` — Community & Pro Editions

Portable, single-binary desktop coding IDE, 5-mode AI documentation & Mermaid diagram studio, 15-language + multi-file project execution playground, and Dual-Layer `AES-256-GCM` Key Vault for **Windows**, **macOS**, and **Ubuntu/Linux**.

---

## 🛠️ What's New in `v2026.12.06`

- **Pro & 15-Day Free Trial License Persistence Fix**: Resolved an issue where activating an offline Ed25519 Pro or 15-Day Trial license key in **DCN Settings & API** and then clicking **Save Settings** could clear the active license key and revert the session to Community mode. License keys now remain strictly preserved across all Settings saves and app restarts on Windows, macOS, and Ubuntu/Linux.
- **Community & Pro First-Launch & Integrity Verification Guides**: Expanded `SHA256SUMS.txt` verification and OS first-launch instructions below for both **Community** (`DCN-AI-Assistant-*`) and **Pro** (`DCN-AI-Assistant-Pro-*`) binaries across Windows SmartScreen, macOS Gatekeeper, and Ubuntu/Linux.
- **Dedicated `[AI Chat]` Support & Licensing Channels**: Standardized direct support (`support@DigitalCloudNest.com`), licensing/trials (`billing@DigitalCloudNest.com`), product queries (`queries@DigitalCloudNest.com`), and security disclosure (`security@DigitalCloudNest.com`) channels across all documentation.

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

### `SHA256SUMS.txt` (`v2026.12.06`)
```text
6c7610facaf495fcb81da0b31f232a11529002444ea6857bdc3682c1a49694e3  DCN-AI-Assistant-linux-amd64
aaa09d4b740d42deef3cb2aa9651000bcd955db07eb5195bc3cd43baebe78c45  DCN-AI-Assistant-linux-arm64
b5c0d90dffae1667bc7899a5ab0b8215b4f62d9c5b28c937046ffa497a285e28  DCN-AI-Assistant-macos-amd64
e5b61cec207cb660ccdbbfbf2e33c714e6a148859451d6a9d95d13521bd1df59  DCN-AI-Assistant-macos-arm64
4a068988339c10cf25a843e3cee1dcc3aae51ff344598731529184f8720fad74  DCN-AI-Assistant-Pro-linux-amd64
097d7bfa30a47c2f0225837e62536508ac79c86fcc3a25aa79e38808a4ad3ef2  DCN-AI-Assistant-Pro-linux-arm64
f143b1f6723cfa9759c092b50f8b5f5f5003bc6e2563011a3d3ff1529aab5924  DCN-AI-Assistant-Pro-macos-amd64
c68118a65dd0c0f6f2c0b9676b26dc1c1eb98cf1ea779c702735dec638fd9aab  DCN-AI-Assistant-Pro-macos-arm64
f41726ca07fe7de8df8c4f62e2806ec852ed7fc238a969e3b26e10ea92caeec1  DCN-AI-Assistant-Pro-windows-amd64.exe
4e9c3781617624c964261d9d8f5f21bfc3a68f46adea6c71164e56ce81d71a8c  DCN-AI-Assistant-windows-amd64.exe
```

📖 **Full Documentation**: [Quick Start Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/QUICK_START.md) • [Features & Logging Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/FEATURES_GUIDE.md) • [Security Whitepaper](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/SECURITY_WHITEPAPER.md) • [Release Notes](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/RELEASE_NOTES.md)
