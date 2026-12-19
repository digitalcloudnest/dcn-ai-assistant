# DCN AI Assistant — Security & Privacy Architecture Whitepaper

**DCN AI Assistant** is engineered from the ground up for individual developers, engineering teams, and security-conscious enterprises that require modern multi-provider AI coding assistance **without surrendering control of their source code, credentials, or local environment**.

---

## 1. Executive Summary: Core Security USPs

| Security Pillar | How DCN AI Assistant Implements It | Threat Mitigated |
| :--- | :--- | :--- |
| **1. Dual-Layer Zero-Plaintext Key Vault (`AES-256-GCM`)** | Encrypts all 7 API and license key fields in `settings.json` (`dcn-enc:v1:...`) via **Layer 1 OS DPAPI / Keychain / HKDF** by default, plus an optional **Layer 2 Memory-Only Master Passphrase (`PBKDF2-HMAC-SHA256`, 600,000 iterations)** | Ransomware file theft, infostealer malware harvesting `%APPDATA%` / `~/.config`, unauthorized access on shared laptops |
| **2. Zero Middleware / Direct-to-Provider Networking** | Connects directly from `127.0.0.1` on the developer's machine over TLS (`HTTPS`) to the chosen LLM endpoint (or local `127.0.0.1` Ollama/vLLM server) | Third-party proxy logging, man-in-the-middle relay servers, vendor data harvesting |
| **3. 100% Air-Gapped Local LLM Readiness *(Pro)*** | Native support for local **Ollama**, **vLLM**, and private on-premise OpenAI-compatible inference servers | Cloud data egress restrictions, regulated/classified source code compliance |
| **4. Pure-Go Single Binary (Zero External Go Dependencies)** | Backend is compiled with `CGO_ENABLED=0` using **only the Go 1.24+ standard library** (`crypto/aes`, `crypto/cipher`, `crypto/ed25519`, `crypto/sha256`, `net/http`) | Third-party npm/Go backend supply-chain backdoors and transitive dependency CVEs |
| **5. Strict Workspace Sandbox & Path-Traversal Guard** | All file read, write, batch-write, and directory operations validate target paths against strict workspace boundary checks before touching disk | Prompt-injection directory escape (`../../`) outside the active workspace |
| **6. Offline Ed25519 Cryptographic Licensing** | Verifies Pro/Trial licenses offline using an embedded Ed25519 public key and a privacy-safe SHA-256 hardware fingerprint (`DCN-MCH-XXXX-XXXX-XXXX`) | "Phone-home" license telemetry and internet outage lockouts |

---

## 2. Dual-Layer Encrypted Key Vault Architecture

Most desktop AI tools store LLM API keys as plain text inside JSON or `.env` configuration files. If a machine is hit by an infostealer, backup leak, or ransomware exfiltration, plain-text keys are immediately compromised.

**DCN AI Assistant** eliminates plain-text secret storage on disk through a two-tier encryption architecture implemented natively in the local security engine.

### Protected Secret Fields
All seven credential fields in `settings.json` are encrypted before being written to disk:
1. `apiKey` (Nebius Token Factory)
2. `openaiApiKey` (OpenAI)
3. `geminiApiKey` (Google Gemini)
4. `claudeApiKey` (Anthropic Claude)
5. `vllmApiKey` (Self-Hosted vLLM Bearer Key)
6. `customLlmApiKey` (Custom Self-Hosted LLM Key)
7. `licenseKey` (DCN Pro License Key)

### Ciphertext Format
Each encrypted secret is formatted as:
```text
dcn-enc:v1:<base64url(12-byte-random-GCM-nonce || ciphertext || 16-byte-GCM-auth-tag)>
```
- **Cipher**: `AES-256-GCM` (Authenticated Encryption with Associated Data, NIST SP 800-38D).
- **Nonce**: Fresh 96-bit (12-byte) cryptographically random nonce generated via `crypto/rand` on every save operation.
- **Integrity**: The 128-bit GCM authentication tag detects any tampering or corruption of the ciphertext.

### Layer 1: Automatic OS-Bound Key Vault (`vaultMode: "os"`, Default)
- **Windows **: Generates a 256-bit random master key and seals it via native Windows Data Protection API (**DPAPI**, `CryptProtectData` in `crypt32.dll`, current-user scope) into `%APPDATA%\DCN-AI-Assistant\vault.dpapi`. Only the logged-in Windows user account on that specific physical machine can unseal the key.
- **macOS **: Stores the 256-bit master key inside the user's macOS Login Keychain (`security add-generic-password -s DCN-AI-Assistant-Vault`).
- **Ubuntu / Linux **: Derives a machine-and-user-bound sealing key using `HKDF-SHA256` over `/etc/machine-id`, the POSIX `uid`, and a local `0600` random salt file (`~/.config/DCN-AI-Assistant/vault.key`).

### Layer 2: Memory-Only Master Passphrase Lock (`vaultMode: "passphrase"`, Optional)
For developers requiring explicit startup authentication or protection against physical access to an unlocked OS session:
- **Key Derivation**: Derives the 256-bit `AES-256-GCM` key from the user's Master Passphrase using **600,000 iterations of `PBKDF2-HMAC-SHA256`** (OWASP 2024–2026 recommendation) with a cryptographically random 128-bit salt (`vaultKdfSalt`).
- **Strict RAM-Only Key Lifetime**:
  - Neither the Master Passphrase nor the derived 256-bit key is ever written to disk, OS Keychain, or swap files.
  - Clicking **`Lock Vault`** in the top navigation bar (or closing the application) immediately zeroes the in-memory key slice (`for i := range v.key { v.key[i] = 0 }`).
- **Safe Self-Service Lockout Recovery**:
  - If a user forgets their Master Passphrase, the encrypted API keys cannot be decrypted without the passphrase.
  - However, clicking **`Forgot Passphrase? Reset Vault & Wipe Saved Keys`** on the unlock modal safely purges only the 7 encrypted key strings, resets the vault mode to Layer 1 (`os`), and preserves 100% of the user's workspaces, source files, and chat history.

---

## 3. Data Flow & Network Isolation

```mermaid
flowchart LR
    subgraph LocalHost["Developer Machine (127.0.0.1 Only)"]
        UI["Embedded React UI"] <-->|"Loopback HTTP / SSE<br/>(127.0.0.1:3000)"| GoServer["Pure-Go Backend"]
        GoServer <-->|"AES-256-GCM"| Vault["Encrypted settings.json"]
        GoServer <-->|"isSafeSubPath Guard"| Workspace["Local Project Files"]
        GoServer <-->|"Optional 100% Offline"| LocalLLM["Local Ollama (:11434) / vLLM (:8000)"]
    end

    subgraph CloudProviders["Selected Cloud AI Provider (Direct TLS 1.3)"]
        Claude["api.anthropic.com"]
        Gemini["generativelanguage.googleapis.com"]
        Nebius["api.tokenfactory.*.nebius.com"]
        OpenAI["api.openai.com"]
    end

    GoServer -.->|"Direct HTTPS SSE (Only When Cloud Model Selected)"| CloudProviders
```

1. **Loopback-Only Binding**: The local HTTP server binds strictly to `127.0.0.1` (`localhost`) and is never exposed to the LAN or public network interfaces.
2. **Zero Central DCN Telemetry Server**: DCN AI Assistant does not transmit prompts, source files, usage analytics, or license checks to any DigitalCloudNest server. Token analytics (`usage_analytics.json`) and logs (`logs/app.log`) are stored 100% locally on the user's disk.
3. **Explicit Context Attachment**: Workspace files are only included in an LLM prompt when the user explicitly selects them in Code Gen / Docs Gen or leaves the active file attached in the Chat **Context** bar.

---

## 4. Workspace & Runtime Execution Safeguards

- **Path Traversal Prevention (`isSafeSubPath`)**: Every file read, write, batch-write, directory creation, multi-file project entrypoint, and chat history endpoint resolves canonical paths with `filepath.Clean` and `filepath.Rel` and rejects any path escaping the registered workspace root (`..`).
- **Bounded Execution Timeouts & Process-Tree Isolation**:
  - Scratchpad code execution runs with a strict **45-second context timeout** (`context.WithTimeout`).
  - **Pro Multi-File Project Execution** runs inside an isolated OS process group (`Setpgid` on macOS/Linux) or Windows Job Object / `taskkill /T /F` tree (`proc_windows.go`) with a 15-minute maximum session bound and immediate child-tree cleanup on **`Stop Process`** or app shutdown—preventing zombie background servers.
  - Python project dependency auto-installation scopes packages strictly inside a workspace-local `.venv` virtual environment (`-m venv .venv`), never mutating global system Python packages.
- **Local-Only Multi-Level Diagnostic Logs with Automatic 30-Day Retention Purge**:
  - Operational logs (`logs/app.log`) and daily per-level logs (`logs/dcn-<level>-YYYY-MM-DD.log` across `TRACE`..`FATAL`) remain 100% on the local disk inside the user's OS config folder, never log plaintext API keys, and automatically purge daily log files older than **30 days**.
- **Zero-`sudo` Linux User-Space Runtimes**: On Ubuntu and Linux, **Python** (via Astral `uv`), **Go**, **Node.js**, and **Rust** install directly into user space (`~/.dcn-runtimes/*` and `~/.cargo/bin`), avoiding unnecessary root privileges and protecting the host OS's `/usr/bin/python3`.

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
