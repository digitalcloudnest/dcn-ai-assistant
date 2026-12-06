# DCN AI Assistant `v2026.12.05` — Community & Pro Editions

Portable, single-binary desktop coding IDE, 5-mode AI documentation & Mermaid diagram studio, 15-language + multi-file project execution playground, and Dual-Layer `AES-256-GCM` Key Vault for **Windows**, **macOS**, and **Ubuntu/Linux**.

---

## 🌟 Highlights in `v2026.12.05`

- **Sealed `AES-256-GCM` Chat History (`.dcn-chat-*.dcnchat`)**: Compresses and encrypts workspace and standalone chat history sessions by default so external editors and third-party AI tools cannot read raw prompt transcripts directly from disk, with automatic in-place migration of legacy `.json` sessions.
- **Multi-File Workspace Project Runner (`Execute Project [PRO]`)**: Run real multi-file workspace projects (`run.py`, `main.go`, `src/index.js`, `Main.java`, `Cargo.toml`, `main.tf`) with automatic `.venv` & dependency installation, live streaming console output, local web-server detection (**`Open Live App`**), and clean process-tree termination.
- **Explorer-Style Hierarchical Tree Pickers Everywhere**: Top-layer folder/file pickers and tri-state multi-file checklists across Code Editor, Code Generator, Docs Generator, Playground, AI Diagram Studio, and AI Assistant Chat.
- **Virtual-Environment & Cache Context Guardrails**: Automatically excludes `.venv`, `venv`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.terraform`, and `target` folders from workspace tree scans and folder-wide AI context selection.
- **6-Level Diagnostic Logging (`TRACE`..`FATAL`) with Real-Time Disk Flush**: Writes consolidated `logs/app.log` plus daily `logs/dcn-<level>-YYYY-MM-DD.log` files with live OS metadata flushing and automatic 30-day retention cleanup.
- **Dual-Layer Zero-Plaintext Key Vault (`AES-256-GCM`)**: Layer 1 automatic OS encryption (Windows DPAPI / macOS Keychain / Linux HKDF) + optional Layer 2 Memory-Only Master Passphrase (`PBKDF2-HMAC-SHA256`, 600,000 iterations).

---

## 🔒 Verify Integrity (`SHA256SUMS.txt`) & First-Launch Notes

- **Windows PowerShell**:
  ```powershell
  Get-FileHash .\DCN-AI-Assistant-windows-amd64.exe -Algorithm SHA256
  ```
  - *SmartScreen First-Launch*: If Windows shows *"Windows protected your PC / Unknown publisher"*, verify the SHA-256 hash above and click **`More info` → `Run anyway`** (or run `Unblock-File .\DCN-AI-Assistant-windows-amd64.exe`).
- **macOS (Apple Silicon & Intel)**:
  ```bash
  shasum -a 256 -c SHA256SUMS.txt --ignore-missing
  chmod +x DCN-AI-Assistant-macos-arm64
  xattr -d com.apple.quarantine DCN-AI-Assistant-macos-arm64
  ./DCN-AI-Assistant-macos-arm64
  ```
  - *Gatekeeper First-Launch*: If Finder blocks the binary, run `xattr -d com.apple.quarantine` above or allow via **System Settings → Privacy & Security → Open Anyway**.
- **Ubuntu / Linux**:
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  chmod +x DCN-AI-Assistant-linux-amd64
  ./DCN-AI-Assistant-linux-amd64
  ```

📖 **Full Documentation**: [Quick Start Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/QUICK_START.md) • [Features & Logging Guide](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/FEATURES_GUIDE.md) • [Security Whitepaper](https://github.com/digitalcloudnest/dcn-ai-assistant/blob/main/docs/SECURITY_WHITEPAPER.md)
