# Installation Guide — Homebrew (`macOS` & `Linux`), `winget` (`Windows`) & Portable Binaries

Install **DCN AI Assistant** (*Free Community Edition* or *Pro Edition*) in seconds using your native terminal package manager or as a standalone portable executable (`~8 MB`, zero external runtime dependencies).

🌐 **Official Portal & 15-Day Free Pro Trial**: [https://ai-ide.digitalcloudnest.com](https://ai-ide.digitalcloudnest.com/)

---

## 1. macOS & Ubuntu / Linux — Install via Official Homebrew Tap (`brew`)

Our official Homebrew Tap (`digitalcloudnest/tap`) automatically detects your OS (**macOS** or **Linux**) and CPU architecture (**Apple Silicon `arm64`**, **Linux `arm64`/Graviton**, or **Intel/AMD `x86_64`**), verifies the **SHA-256 checksum** automatically, and places the binary on your `PATH`.

### Install Community or Pro Edition
```bash
# Option A — Pro Edition (Supports 15-Day Free Pro Trial & Pro/Enterprise License Keys):
brew install digitalcloudnest/tap/dcn-ai-assistant-pro
dcn-ai-assistant-pro

# Option B — Free Forever Community Edition:
brew install digitalcloudnest/tap/dcn-ai-assistant
dcn-ai-assistant
```

### Headless Linux Server Launch (SSH Port Forwarding)
```bash
dcn-ai-assistant-pro -no-browser -port 3000
# On your laptop: ssh -L 3000:127.0.0.1:3000 user@remote-server
# Open http://127.0.0.1:3000 in your local browser
```

### Upgrade or Uninstall via Homebrew
```bash
# Upgrade to the latest release (preserves your encrypted settings.json, vault & workspaces):
brew update && brew upgrade dcn-ai-assistant-pro

# Uninstall binary only:
brew uninstall dcn-ai-assistant-pro
```

---

## 2. Windows 10 & Windows 11 — Install via Windows Package Manager (`winget`)

On Windows 10 / 11, open **PowerShell** or **Windows Terminal** and install the verified portable executable directly via `winget`:

### Install Community or Pro Edition
```powershell
# Option A — Pro Edition (Supports 15-Day Free Pro Trial & Pro/Enterprise License Keys):
winget install DigitalCloudNest.DCNAIAssistant.Pro

# Option B — Free Forever Community Edition:
winget install DigitalCloudNest.DCNAIAssistant
```

Launch anytime from Start Menu / PowerShell (`dcn-ai-assistant-pro` or `dcn-ai-assistant`). Compiled with `-H=windowsgui`, it opens directly in a maximized desktop window with **zero background CMD console window**.

### Upgrade or Uninstall via `winget`
```powershell
# Upgrade to the latest release:
winget upgrade DigitalCloudNest.DCNAIAssistant.Pro

# Uninstall binary:
winget uninstall DigitalCloudNest.DCNAIAssistant.Pro
```

---

## 3. Direct Portable Binary Download & `SHA-256` Checksum Verification

Prefer zero package managers (e.g., air-gapped laptops, USB drives, or restricted corporate workstations)? Download the standalone binary directly from **[https://ai-ide.digitalcloudnest.com/downloads](https://ai-ide.digitalcloudnest.com/downloads)** or **[GitHub Releases](https://github.com/digitalcloudnest/dcn-ai-assistant/releases/latest)**:

| Platform | Free Community Binary | Pro Edition Binary *(15-Day Free Trial / Licensed)* |
| :--- | :--- | :--- |
| **Windows (x64)** | `DCN-AI-Assistant-windows-amd64.exe` | `DCN-AI-Assistant-Pro-windows-amd64.exe` |
| **macOS (Apple Silicon M1–M4)** | `DCN-AI-Assistant-macos-arm64` | `DCN-AI-Assistant-Pro-macos-arm64` |
| **macOS (Intel x86_64)** | `DCN-AI-Assistant-macos-amd64` | `DCN-AI-Assistant-Pro-macos-amd64` |
| **Ubuntu / Linux (x86_64)** | `DCN-AI-Assistant-linux-amd64` | `DCN-AI-Assistant-Pro-linux-amd64` |
| **Ubuntu / Linux (ARM64)** | `DCN-AI-Assistant-linux-arm64` | `DCN-AI-Assistant-Pro-linux-arm64` |

### Verify `SHA256SUMS.txt`, Optional GPG Signature (`SHA256SUMS.txt.asc`) & First-Launch OS Notes

- **Optional Cryptographic GPG Signature Check** (`DigitalCloudNest Release Signing <security@DigitalCloudNest.com>` • Fingerprint `973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE`):
  ```bash
  gpg --import DCN-RELEASE-SIGNING-KEY.asc
  gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
  ```

- **Windows PowerShell**:
  ```powershell
  (Get-FileHash .\DCN-AI-Assistant-Pro-windows-amd64.exe -Algorithm SHA256).Hash.ToLower()
  Get-Content .\SHA256SUMS-windows.txt
  ```
  - *SmartScreen First-Launch*: If Windows displays *"Windows protected your PC"*, verify the SHA-256 hash matches `SHA256SUMS-windows.txt` and click **`More info` → `Run anyway`** (or run `Unblock-File .\DCN-AI-Assistant-Pro-windows-amd64.exe`).

- **macOS Terminal**:
  ```bash
  shasum -a 256 -c SHA256SUMS-macos.txt --ignore-missing
  chmod +x DCN-AI-Assistant-Pro-macos-arm64
  xattr -d com.apple.quarantine DCN-AI-Assistant-Pro-macos-arm64
  ./DCN-AI-Assistant-Pro-macos-arm64
  ```

- **Ubuntu / Linux Terminal**:
  ```bash
  sha256sum -c SHA256SUMS-linux.txt --ignore-missing
  chmod +x DCN-AI-Assistant-Pro-linux-amd64
  ./DCN-AI-Assistant-Pro-linux-amd64
  ```

---

## 4. Next Steps After Installing

1. **Claim Your 15-Day Free Pro Trial**: Open **DCN Settings & API**, copy your hardware **Machine ID (`DCN-MCH-...`)**, and activate your free offline Ed25519 key at **[https://ai-ide.digitalcloudnest.com/license](https://ai-ide.digitalcloudnest.com/license)**.
2. **Connect Cloud & Local Ollama Models**: Follow [LLM_PROVIDER_SETUP_GUIDE.md](LLM_PROVIDER_SETUP_GUIDE.md).
3. **5-Minute Onboarding Tour**: Read [QUICK_START.md](QUICK_START.md).

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
