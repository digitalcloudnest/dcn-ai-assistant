# DCN AI Assistant — Cloud API Keys & Local LLM (Ollama / LM Studio) Setup Guide

This guide walks you step-by-step through:
1. **How to get API keys** for **Google Gemini**, **Anthropic Claude**, **OpenAI**, and **Nebius Token Factory**.
2. **How to install and run Ollama and LM Studio locally** on your Windows, Ubuntu/Linux, or macOS laptop.
3. **How to integrate DCN AI Assistant with local Ollama and LM Studio** on the same laptop.
4. **How to integrate remote-hosted Ollama and LM Studio servers** with **DCN AI Assistant on laptops** (plus hybrid VM/server topologies).

---

## Part 1: How to Obtain Cloud LLM Provider API Keys

You only need API keys for the provider(s) you choose to use. Every key you paste into **DCN Settings & API** is automatically encrypted on disk (`dcn-enc:v1:...`) using **`AES-256-GCM`**.

---

### 1. Google Gemini API Key (`AIza...`)
Google AI Studio offers a generous free tier as well as pay-as-you-go billing for Gemini models.

1. Open **[Google AI Studio](https://aistudio.google.com/apikey)** (`https://aistudio.google.com/apikey`) and sign in with your Google account.
2. Click **`Create API key`** in the top-right corner.
3. Choose an existing Google Cloud project or click **`Create API key in new project`**.
4. Copy the generated key (it starts with **`AIzaSy...`**).
5. In **DCN AI Assistant**, open **DCN Settings & API** (bottom-left gear icon) → **Cloud Provider API Keys → Gemini**, paste the key, and click **`Save Settings`**.

---

### 2. Anthropic Claude API Key (`sk-ant-...`)
Anthropic requires an API Console account with prepaid API credits (note: a consumer `Claude.ai` Pro web subscription is separate from API Console credits).

1. Open the **[Anthropic Console](https://console.anthropic.com/)** (`https://console.anthropic.com/`) and sign in or create an account.
2. Go to **Settings → Billing** (`https://console.anthropic.com/settings/billing`) and add a payment method or purchase prepaid credits (e.g., \$5–\$10 to start).
3. Navigate to **Settings → API Keys** (`https://console.anthropic.com/settings/keys`).
4. Click **`+ Create Key`**, give it a name (e.g., `DCN-AI-Assistant`), and click **`Create Key`**.
5. Copy the key immediately (it starts with **`sk-ant-api03-...`** and is shown only once).
6. In **DCN AI Assistant**, open **DCN Settings & API → Cloud Provider API Keys → Claude**, paste the key, and click **`Save Settings`**.

---

### 3. OpenAI API Key (`sk-proj-...` or `sk-...`)
OpenAI uses Platform API credits (separate from a consumer ChatGPT Plus subscription).

1. Open the **[OpenAI Developer Platform](https://platform.openai.com/api-keys)** (`https://platform.openai.com/api-keys`) and sign in.
2. Go to **Settings → Billing** (`https://platform.openai.com/settings/organization/billing/overview`) and add prepaid credit if your account balance is \$0.
3. Open **Dashboard → API keys** (`https://platform.openai.com/api-keys`) and click **`+ Create new secret key`**.
4. Name the key `DCN-AI-Assistant`, set permissions to **All** (or Ensure `/v1/chat/completions` is allowed), and click **`Create secret key`**.
5. Copy the key immediately (it starts with **`sk-proj-...`** or **`sk-...`**).
6. In **DCN AI Assistant**, open **DCN Settings & API → Cloud Provider API Keys → OpenAI**, paste the key, and click **`Save Settings`**.

---

### 4. Nebius Token Factory API Key (DeepSeek V4, MiniMax M3, Qwen, Hermes)
Nebius Token Factory provides high-speed inference for open-weight models like DeepSeek V4 Pro, MiniMax M3, Qwen 3.8, and Hermes 4 405B.

1. Open **[Nebius Token Factory / Studio](https://studio.nebius.com/)** (`https://studio.nebius.com/`) and sign in.
2. In the left navigation menu, click **`API keys`** (or open your profile → **API Keys**).
3. Click **`Create API key`**, enter a name (e.g., `DCN-AI-Assistant`), and copy the generated token.
4. In **DCN AI Assistant**, open **DCN Settings & API → Cloud Provider API Keys → Nebius**, paste the key, and click **`Save Settings`**.

---

## Part 2: How to Run Ollama and LM Studio Locally on Your Laptop

Running local LLMs gives you **100% air-gapped privacy** (your code never leaves your laptop) and **zero per-token API cost**.

### Which Local Model Size Fits My Laptop RAM / GPU?

| Laptop RAM / VRAM | Recommended Local Models for Coding & Reasoning | Approx. Disk Size |
| :--- | :--- | :--- |
| **8 GB RAM** | `qwen2.5-coder:3b`, `qwen2.5-coder:7b` (Q4), `deepseek-r1:7b`, `llama3.2:3b` | 2.0 – 4.7 GB |
| **16 GB RAM** *(Sweet Spot)* | `qwen2.5-coder:7b`, `qwen2.5-coder:14b`, `deepseek-r1:8b`, `deepseek-r1:14b` | 4.7 – 9.0 GB |
| **32 GB+ RAM / Dedicated GPU** | `qwen2.5-coder:32b`, `deepseek-r1:32b`, `llama3.3:70b` (48 GB+ RAM) | 19 – 42 GB |

---

### Option A: Installing & Running Ollama Locally

Ollama runs as a lightweight background service on port **`11434`** (`http://127.0.0.1:11434`).

#### 1. Install Ollama
- **Windows**: Download and run `OllamaSetup.exe` from **[ollama.com/download/windows](https://ollama.com/download/windows)** (or run `winget install Ollama.Ollama` in PowerShell).
- **Ubuntu / Linux**: Run in your terminal:
  ```bash
  curl -fsSL https://ollama.com/install.sh | sh
  ```
- **macOS**: Download from **[ollama.com/download/mac](https://ollama.com/download/mac)** (or run `brew install --cask ollama`).

#### 2. Download (Pull) a Coding or Reasoning Model
Open a terminal (PowerShell on Windows, Terminal on Ubuntu/macOS) and pull one or more models:
```bash
# Fast everyday coding model (fits on 8GB-16GB laptops)
ollama pull qwen2.5-coder:7b

# Reasoning model with visible <think> chain-of-thought
ollama pull deepseek-r1:8b

# Heavy 14B / 32B coding model (for 16GB-32GB+ laptops)
ollama pull qwen2.5-coder:14b
```

#### 3. Verify Ollama's Local Server Is Running
- On Windows and macOS, the Ollama tray icon runs the server automatically on `127.0.0.1:11434`.
- On Ubuntu/Linux, `systemd` runs `ollama.service` automatically (or you can run `ollama serve` manually).
- Verify your installed models anytime with:
  ```bash
  ollama list
  ```

---

### Option B: Installing & Running LM Studio Locally

LM Studio provides a visual desktop GUI for searching, downloading, and serving Hugging Face `GGUF` models on port **`1234`** (`http://127.0.0.1:1234`).

#### 1. Install LM Studio
- Download the installer for **Windows**, **Ubuntu/Linux (`.AppImage`)**, or **macOS** from **[lmstudio.ai](https://lmstudio.ai/)**.

#### 2. Download a Model Inside LM Studio
1. Launch **LM Studio** and click the **Discover / Search** (magnifying glass) icon on the left sidebar.
2. Search for **`Qwen2.5-Coder-7B-Instruct-GGUF`** or **`DeepSeek-R1-Distill-Qwen-7B-GGUF`**.
3. Click **`Download`** on the recommended **`Q4_K_M`** quantization.

#### 3. Start LM Studio's Local OpenAI-Compatible Server (Port `1234`)
1. Click the **Developer / Local Server (`<>`)** icon on the left sidebar of LM Studio.
2. At the top bar, select your downloaded model to **Load** it into memory.
3. Toggle the **Server Status** switch to **`Running` (Start Server)**.
4. Confirm the server address shows:
   ```text
   http://127.0.0.1:1234
   ```
   *(Specifically exposing `http://127.0.0.1:1234/v1/chat/completions` and `http://127.0.0.1:1234/v1/models`.)*

---

## Part 3: Step-by-Step Integration Between DCN AI Assistant and Ollama / LM Studio

> **Edition Note**: Local & Self-Hosted LLM integration is a **Pro Edition** feature (`DCN-AI-Assistant-Pro` with an active Pro or 15-Day Trial license).

```mermaid
flowchart LR
    subgraph Laptop["Your Laptop (100% Offline / Zero Cloud Traffic)"]
        DCN["DCN AI Assistant (Pro)<br/>(Chat • Code Gen • Docs Gen • Diagram)"]
        Ollama["Ollama Server<br/>http://127.0.0.1:11434/v1/chat/completions"]
        LMStudio["LM Studio Server<br/>http://127.0.0.1:1234/v1/chat/completions"]
        DCN -->|"Detect & Stream SSE"| Ollama
        DCN -->|"Detect & Stream SSE"| LMStudio
    end
```

---

### A. Integrating Ollama with DCN AI Assistant

1. Ensure Ollama is running locally and you have pulled at least one model (e.g., `ollama pull qwen2.5-coder:7b`).
2. In **DCN AI Assistant**, click **DCN Settings & API** (gear icon in the bottom-left Sidebar).
3. On the right column under **Local Offline & Enterprise Providers (`PRO`)**, locate the **`Ollama (:11434)`** card:
   - **Ollama Endpoint**: Leave at the default:
     ```text
     http://127.0.0.1:11434/v1/chat/completions
     ```
   - Click the **`Detect Models`** button on the top-right of the Ollama card:
     - The status badge immediately turns green: **`Online (N)`**.
     - The **Ollama Model Name** field automatically turns into a dropdown listing every model installed in your local Ollama (`qwen2.5-coder:7b`, `deepseek-r1:8b`, etc.).
   - Select the Ollama model you want to use from the **Ollama Model Name** dropdown (or type the exact model tag manually).
4. *(Optional)* If you want Ollama to be your default model on startup, select **`Ollama (Local Offline Model)`** under **Default Coding Model** on the left column.
5. Click **`Save Settings`**.
6. **Use Ollama Across All DCN Modules**:
   - In **AI Assistant Chat**, **DCN Code Generator**, **DCN Docs Generator**, or **AI Diagram Studio**, open the **Model Selector** dropdown and choose **`Ollama (Local Offline Model)`** (listed under **Ollama (Local) Models**).
   - Send your prompt! If you use a local reasoning model like `deepseek-r1:8b`, DCN automatically captures its `<think>...</think>` blocks into collapsible **Model Thinking** cards in Chat and tracks your local GPU/CPU **`tok/s`** speed in the **6. Analytics** tab!

---

### B. Integrating LM Studio with DCN AI Assistant

1. Ensure LM Studio's **Local Server** is **Running** on port `1234` with a model loaded in memory.
2. In **DCN AI Assistant**, click **DCN Settings & API**.
3. Under **Local Offline & Enterprise Providers (`PRO`)**, locate the **`LM Studio / vLLM`** card:
   - Click the **`LM Studio (:1234)`** quick-preset button on the top-right of the card:
     - This automatically sets the endpoint URL to:
       ```text
       http://127.0.0.1:1234/v1/chat/completions
       ```
     - It simultaneously queries LM Studio's `/v1/models` endpoint, turning the status badge green (**`Online (N)`**) and populating the **Model Name** dropdown with all models available in LM Studio!
   - Select your loaded model in the **Model Name** dropdown.
   - **API Key (Optional)**: Leave blank for local LM Studio (or enter your token if you configured authentication in LM Studio).
4. Click **`Save Settings`**.
5. **Use LM Studio Across All DCN Modules**:
   - In the **Model Selector** dropdown of **Chat**, **Code Gen**, **Docs Gen**, or **Diagram Studio**, choose **`vLLM / LM Studio (Custom Local)`**.
   - Your prompts now stream directly from your local LM Studio server with live token and `tok/s` telemetry!

---

## Part 4: Integrating Remote-Hosted Ollama & LM Studio Servers with DCN AI Assistant on Laptops

In many team, homelab, and enterprise setups, heavy LLMs (`14B` / `32B` / `70B`) run on a **shared remote GPU server or workstation**, while developers run **DCN AI Assistant on their lightweight laptops** (or inside an Ubuntu VM).

```mermaid
flowchart LR
    subgraph DevLaptop["Developer Laptop (Windows / macOS / Ubuntu)"]
        DCN_App["DCN AI Assistant (Pro)<br/>(Local Workspace & UI)"]
    end

    subgraph RemoteGPU["Remote GPU Server / Host (e.g. 192.168.1.200 or Cloud VM)"]
        RemoteOllama["Remote Ollama Service<br/>(:11434)"]
        RemoteLMS["Remote LM Studio Server<br/>(:1234)"]
    end

    DCN_App -->|"Option 1: Direct LAN / VPN HTTP<br/>http://192.168.1.200:11434 or :1234"| RemoteGPU
    DCN_App -->|"Option 2: Encrypted SSH Tunnel<br/>ssh -L 11434:127.0.0.1:11434 -L 1234:127.0.0.1:1234"| RemoteGPU
```

---

### Scenario 1: Ollama & LM Studio Hosted on a Remote Server → DCN AI Assistant Running on Your Laptop

You can connect your laptop's DCN AI Assistant to the remote server using either **Direct LAN / VPN IP (Approach 1A)** or an **Encrypted SSH Tunnel (Approach 1B)**.

---

#### Approach 1A: Direct LAN / Corporate VPN Connection (`http://<SERVER-IP>:11434` or `:1234`)

By default, both Ollama and LM Studio bind only to `127.0.0.1` (`localhost`) on the machine where they are installed. To allow laptops on your network to connect directly to the remote server's IP (for example, `192.168.1.200`):

##### Step 1 — Configure the Remote Ollama Server to Listen on `0.0.0.0:11434`

* **If the Remote Ollama Server is Ubuntu / Linux**:
  1. Run:
     ```bash
     sudo systemctl edit ollama.service
     ```
  2. Add these lines under the `[Service]` section and save:
     ```ini
     [Service]
     Environment="OLLAMA_HOST=0.0.0.0:11434"
     ```
  3. Reload and restart Ollama, and open port `11434` in the firewall if `ufw` is active:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl restart ollama
     sudo ufw allow 11434/tcp
     ```

* **If the Remote Ollama Server is Windows**:
  1. Open **PowerShell (Administrator)** on the remote Windows machine and set `OLLAMA_HOST`:
     ```powershell
     [System.Environment]::SetEnvironmentVariable("OLLAMA_HOST", "0.0.0.0:11434", "User")
     New-NetFirewallRule -DisplayName "Ollama LAN Access" -Direction Inbound -LocalPort 11434 -Protocol TCP -Action Allow
     ```
  2. Right-click the **Ollama icon** in the Windows system tray, click **Quit Ollama**, and launch **Ollama** again from the Start Menu.

##### Step 2 — Configure the Remote LM Studio Server to Listen on `0.0.0.0:1234`

1. On the remote server running **LM Studio**, open the **Developer / Local Server (`<>`)** tab.
2. In the **Server Options** panel on the left:
   - Enable the **`Serve on Local Network`** toggle (this changes LM Studio's bind address from `127.0.0.1:1234` to `0.0.0.0:1234`).
   - *(Optional)* Enable **`CORS`** if prompted, or configure an optional bearer token.
   - *(Headless CLI alternative)*: Run `lms server start --host 0.0.0.0 --port 1234` or `lms server start --cors`.
3. Load your desired model at the top of LM Studio and toggle **Server Status** to **`Running`**.
4. Ensure TCP port **`1234`** is allowed through the remote server's firewall:
   - **Ubuntu / Linux**: `sudo ufw allow 1234/tcp`
   - **Windows (Admin PowerShell)**:
     ```powershell
     New-NetFirewallRule -DisplayName "LM Studio LAN Access" -Direction Inbound -LocalPort 1234 -Protocol TCP -Action Allow
     ```

##### Step 3 — Connect DCN AI Assistant on Your Laptop to the Remote Server IP

1. Launch **DCN AI Assistant (Pro)** on your laptop and open **DCN Settings & API** (bottom-left gear icon).
2. **To Connect to Remote Ollama**:
   - Under **Local Offline & Enterprise Providers (`PRO`) → Ollama (:11434)**, change **Ollama Endpoint** from `127.0.0.1` to your remote server's IP or hostname:
     ```text
     http://192.168.1.200:11434/v1/chat/completions
     ```
     *(Replace `192.168.1.200` with your remote server's IP address.)*
   - Click **`Detect Models`** — DCN queries `http://192.168.1.200:11434/api/tags`, turns the badge green (**`Online (N)`**), and populates the **Ollama Model Name** dropdown with all models installed on the remote server!
   - Pick your model from the dropdown and click **`Save Settings`**.
3. **To Connect to Remote LM Studio**:
   - Under **LM Studio / vLLM**, enter the remote server's LM Studio URL:
     ```text
     http://192.168.1.200:1234/v1/chat/completions
     ```
   - Click **`Detect`** *(note: do not click the `LM Studio (:1234)` preset button here, because that preset resets the IP back to `127.0.0.1:1234` — click **`Detect`** right next to it so it uses your `192.168.1.200` URL!)*.
   - The badge turns green (**`Online (N)`**) and lists all models loaded on the remote LM Studio server.
   - Select your model in the **Model Name** dropdown and click **`Save Settings`**.
4. In **Chat**, **Code Gen**, **Docs Gen**, or **Diagram Studio**, select **`Ollama (Local Offline Model)`** or **`vLLM / LM Studio (Custom Local)`** and start coding!

---

#### Approach 1B: Encrypted SSH Tunnel from Laptop to Remote Server *(Recommended for Cloud GPUs / Zero Firewall Opening)*

If your remote Ollama or LM Studio server is in the cloud (AWS, GCP, Azure, RunPod, Nebius VM) or you do **not** want to expose ports `11434` / `1234` on the network:

1. **On Your Laptop** (open PowerShell on Windows or Terminal on macOS/Ubuntu), run:
   ```bash
   ssh -L 11434:127.0.0.1:11434 -L 1234:127.0.0.1:1234 <username>@<remote-server-ip>
   ```
   *(Keep this terminal window open while working.)*
2. **In DCN AI Assistant on Your Laptop → DCN Settings & API**:
   - Because SSH forwards your laptop's `127.0.0.1:11434` and `127.0.0.1:1234` directly into the remote server, keep the default local endpoints:
     - **Ollama Endpoint**: `http://127.0.0.1:11434/v1/chat/completions` → click **`Detect Models`**.
     - **LM Studio / vLLM**: Click **`LM Studio (:1234)`** (`http://127.0.0.1:1234/v1/chat/completions`) → auto-detects remote LM Studio models.
   - Pick your detected model and click **`Save Settings`**.

---

### Scenario 2: DCN AI Assistant Running on a Remote Ubuntu Server (`-no-browser`) → Ollama / LM Studio Running on Your Laptop

If you run `./DCN-AI-Assistant-Pro-linux-amd64 -no-browser -port 3000` inside a **remote Ubuntu Server or Ubuntu VM** (e.g., `192.168.1.150`), while **Ollama (`:11434`)** and/or **LM Studio (`:1234`)** run on your **Windows/macOS laptop**:

1. **On Your Laptop (PowerShell / Terminal)**, combine `-L` (forward local browser to remote DCN) and `-R` (reverse-forward remote Ubuntu's `:11434` and `:1234` back to your laptop's Ollama and LM Studio):
   ```powershell
   ssh -L 3000:127.0.0.1:3000 -R 11434:127.0.0.1:11434 -R 1234:127.0.0.1:1234 <ubuntu-username>@192.168.1.150
   ```
   *(If DCN is also running natively on your laptop on port `3000`, use `-L 3001:127.0.0.1:3000` and open `http://127.0.0.1:3001`.)*
2. Open **`http://127.0.0.1:3000`** in your laptop browser.
3. Open **DCN Settings & API** inside the Ubuntu DCN session:
   - For **Ollama**: Leave **Ollama Endpoint** as `http://127.0.0.1:11434/v1/chat/completions` and click **`Detect Models`**.
   - For **LM Studio**: Click **`LM Studio (:1234)`** (`http://127.0.0.1:1234/v1/chat/completions`).
   - Click **`Save Settings`**. The remote Ubuntu DCN server now streams inference directly from your laptop's Ollama / LM Studio over the encrypted SSH tunnel with zero firewall changes required!

---

## Troubleshooting Local & Remote Ollama / LM Studio Connections

| Symptom | Cause | Solution |
| :--- | :--- | :--- |
| Badge shows **`Offline`** when clicking **`Detect Models`** on Ollama | Ollama background service is not running, or remote server is only bound to `127.0.0.1` | Local: run `ollama serve`. Remote LAN: set `OLLAMA_HOST=0.0.0.0:11434` and open port `11434/tcp` (or use `ssh -L 11434:127.0.0.1:11434`). |
| Badge shows **`Online (0)`** on Ollama | Ollama is reachable, but no models have been pulled on that server yet | Run `ollama pull qwen2.5-coder:7b` on the machine hosting Ollama, then click **`Detect Models`**. |
| Badge shows **`Offline`** on Remote LM Studio (`http://<SERVER-IP>:1234/...`) | Clicked `LM Studio (:1234)` preset button (which resets IP to `127.0.0.1`) OR **`Serve on Local Network`** is off in LM Studio | In LM Studio → **Developer (`<>`)**, turn on **`Serve on Local Network`**, enter `http://<SERVER-IP>:1234/v1/chat/completions` in DCN Settings, and click **`Detect`** (not the `:1234` localhost preset button). |
| Local/Remote model response is slow on first request | First prompt loads the model weights (`4–19 GB`) from SSD into RAM/VRAM | Wait 10–30 seconds for the first cold load (`TTFT`); subsequent prompts stream immediately while the model stays warm in memory. |

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
