# End-to-End Real-World Workflow Recipes

Practical, step-by-step recipes showing how to combine **DCN AI Assistant's** 6 tabs, Model Thinking controls, Language Playground, and Dual-Layer Key Vault to get real engineering work done quickly.

---

## Recipe 1: Generate a CLI Tool, Test with Dynamic Arguments, Fix Errors & Save

**Goal**: Build a Python or Go CLI script that accepts command-line flags, verify it with real inputs without hardcoding, fix any runtime bug, and save it to your project.

1. Open the **2. AI Code Gen** tab.
2. Select **Single-File Mode**, set **Target File Path** to `scripts/log_analyzer.py` (or use **`Pick Folder...`** to pick `scripts/`), choose **`Python`** in the **Language Selector**, and pick your preferred model (e.g., `Claude Sonnet 5.5` or `Gemini 4 Hydrogen`).
3. Enter the instruction (or click **`Load Spec File...`** to load requirements from a workspace doc):
   > *"Write a Python CLI script using argparse that accepts `--level` (INFO/WARN/ERROR) and reads log lines from stdin, printing matching lines and a summary count."*
4. Click **Generate Code** — DCN automatically strips internal model thinking so only pure Python code streams into the editor.
5. Click **Test in Playground** — the code opens in **4. Playground** with Python automatically selected.
6. Click **`Args / Stdin`** in the Playground toolbar:
   - In **CLI Args (`argv`)**, enter: `--level ERROR`
   - In **Standard Input (`stdin`)**, paste sample log lines:
     ```text
     2026-11-29 INFO Server started
     2026-11-29 ERROR Database connection refused
     2026-11-29 WARN High memory usage
     2026-11-29 ERROR Timeout waiting for upstream
     ```
7. Press `Ctrl+Enter` (**Run Code**) and verify the filtered output in the right console.
8. If an error occurs, click **`Resolve Error in AI Assistant`** — the assistant analyzes the traceback and outputs the fixed code with a **Run in Playground** button to re-test.
9. Once passing, click **Save to Workspace** to write `scripts/log_analyzer.py` into your project.

---

## Recipe 2: Inspect Model Thinking & Write Code with Syntax-Commented Reasoning to a Selected Subfolder

**Goal**: Ask a reasoning model (`DeepSeek V4 Pro`, `Claude Opus 5.5`, or `Gemini 4 Hydrogen`) to design an algorithm in Chat, inspect its chain of thought, and save both the code and the model's reasoning directly into a selected subfolder so the file still runs without syntax errors.

1. In the **DCN AI Assistant** panel header, ensure **`Display Thinking`** is toggled **ON**.
2. In the Chat sub-header, choose your target subfolder in **`Selected Folder:`** (for example, `/algorithms`) and check **`Write Thinking to File`**.
3. Prompt the assistant:
   > *"Write a Python script implementing Dijkstra's shortest path algorithm with a runnable `__main__` example."*
4. Expand the collapsible **`Model Thinking`** card above the answer to review the model's complexity and edge-case reasoning.
5. On the generated Python code block (or on the message bubble footer), click **`Write to /algorithms`** and confirm the filename (e.g., `algorithms/dijkstra.py`).
6. Open `algorithms/dijkstra.py` in the **1. Code Editor** — notice how DCN automatically wrapped the entire **Model Thinking Process** in valid `# ...` Python comments at the top of the file, followed by the executable code!
7. Click **`Run in Playground`** in the Editor toolbar — because `dijkstra.py` has a `.py` extension, Playground automatically locks the runtime selector to **Python** (`🔒 Locked to file extension`) and runs it cleanly.

---

## Recipe 3: Run on Ubuntu & Install/Upgrade Python, Go, Node.js, and Rust Without `sudo`

**Goal**: Run DCN AI Assistant on Ubuntu Desktop or an Ubuntu Server and install or upgrade to the latest upstream **Python**, **Go**, **Node.js**, and **Rust** toolchains directly from the UI without root or `sudo` passwords.

1. Launch `DCN-AI-Assistant-linux-amd64` (or `DCN-AI-Assistant-Pro-linux-amd64`) on Ubuntu:
   ```bash
   chmod +x DCN-AI-Assistant-linux-amd64
   ./DCN-AI-Assistant-linux-amd64
   ```
2. Open the **4. Playground** tab and click **`Manage / Install Runtimes`**.
3. Click **Install** or **Upgrade to Latest** next to **Python**, **Go**, **JavaScript (Node.js)**, and **Rust**:
   - **Python**: Uses Astral `uv` to install the latest standalone upstream CPython (e.g. Python 3.13+) into `~/.dcn-runtimes/python/bin` — **zero `sudo` required** and **zero risk to Ubuntu's system `/usr/bin/python3`**.
   - **Go**: Downloads the latest official Go release into `~/.dcn-runtimes/go/bin` (**no `sudo`**).
   - **Node.js**: Downloads the latest Node.js v22 LTS into `~/.dcn-runtimes/node/bin` (**no `sudo`**).
   - **Rust**: Installs via `rustup` into `~/.cargo/bin` (**no `sudo`**).
4. Need a system compiler like **C (`gcc`)**, **C++ (`g++`)**, or **Java (`default-jdk`)** on Ubuntu Desktop? Click **Install** — DCN automatically invokes `pkexec` to show Ubuntu's native **Graphical Password Dialog**.
5. Once the status badge turns green (`✓`), close the modal and run your code immediately — no IDE restart needed.

---

## Recipe 4: Generate Documentation & Export a Watermark-Free Architecture PDF

**Goal**: Produce an up-to-date `README.md`, `docs/ARCHITECTURE.md`, and a clean client-ready PDF architecture diagram.

1. Select your project in the **Sidebar** and switch to **3. AI Docs Gen**.
2. Choose **Documentation Type**: `1. Project README` (or `4. System Architecture` in Pro).
3. Use **`Pick Folder...`** above `Save Target Path` if you want to place the output inside a specific folder (e.g., `docs/`), select the source files to analyze, and click **Generate Documentation**.
4. Review the output in **Preview** mode and click **Save**.
5. Switch to **5. AI Diagram** (or open your generated `docs/ARCHITECTURE.md` or any `.mmd` diagram file in **1. Code Editor → Split/Preview** and click **`Open in AI Diagram`**).
6. Use **`Minimize`** on the Mermaid code editor to view the diagram full-width, or click **`Popup Window`** to inspect it in a theme-synced standalone window.
7. Ready to share as a PDF?
   - *(Pro Edition)* Check **`Hide PDF Logo/Watermark`** in the toolbar for a 100% unbranded page.
   - Click **`Print / Save PDF`** and select **Save as PDF** in the print dialog.

---

## Recipe 5: Scaffold a Multi-File Feature in One Pass *(Pro Edition)*

**Goal**: Generate an entire multi-file feature (e.g., handler + service + unit test) and write all files to your workspace in one click.

1. Open **2. AI Code Gen** and switch to **`Multi-File Mode (Pro)`** (or ask for multiple files in **AI Assistant Chat**).
2. Click **`Pick Folder...`** to set your base folder (e.g., `internal/ratelimit`) and choose **`Go`** in the Language Selector.
3. Prompt:
   > *"Create a token-bucket rate limiter package in Go with `limiter.go`, HTTP middleware in `middleware.go`, and unit tests in `limiter_test.go`."*
4. Click **Generate Code**. As streaming finishes, preview each generated file using the file selector tabs.
5. Click **`Write All 3 Files to Workspace`** — all files and parent directories are created on disk in a single batch.

---

## Recipe 6: Multi-Module Monorepo with Subfolder-Scoped Chat History *(Pro Edition)*

**Goal**: Maintain separate AI chat histories for `backend/` and `frontend/` in a monorepo while referencing prior design sessions on demand.

1. In the **File Explorer**, click the **`backend`** folder (or select `/backend` in the Chat panel's **`Selected Folder:`** dropdown).
2. Discuss your backend API design with the AI Assistant — the session is automatically compressed and encrypted to `backend/.dcn-chat-YYYY-MM-DD_HH-mm-ss.dcnchat`.
3. Click **`+ New`** in the Chat header to start a fresh session for writing tests.
4. Click **`History (2)`**, tick the **checkbox** next to your earlier design session, and ask:
   > *"Write table-driven unit tests matching the API schema we designed in the attached session."*
5. Switch to the **`frontend`** folder in Explorer — the Chat panel automatically loads `frontend/`'s own isolated chat history.

---

## Recipe 7: Connect Local Air-Gapped Ollama / vLLM & Audit `tok/s` Throughput *(Pro Edition)*

**Goal**: Run 100% offline coding inference against a local **Ollama** or **vLLM** server and benchmark model latency (`TTFT`) and token speed (`tok/s`).

1. Start Ollama locally (e.g., `ollama pull qwen2.5-coder:14b`).
2. In DCN AI Assistant, open **DCN Settings & API → Local & Self-Hosted LLMs (Pro)**.
3. Confirm **Ollama Endpoint** is `http://127.0.0.1:11434/v1/chat/completions`, add `qwen2.5-coder:14b` to **Ollama Models**, and click **Save Settings**.
4. Select **`qwen2.5-coder:14b`** under **Ollama (Local) Models** in the Chat Panel and send a coding prompt.
5. Inspect the live telemetry pill on the response footer (`Prompt + Completion tok • TTFT • tok/s`), then open **6. Analytics** to compare **Local vs. Cloud** token share, 7-day/30-day trends, and export a CSV report.

---

## Recipe 8: Lock Down API Keys with Layer 2 Master Passphrase Vault

**Goal**: Protect your saved Cloud LLM keys with a memory-only Master Passphrase when working on a shared or travel laptop.

1. Open **DCN Settings & API → DCN Secure Key Vault (AES-256-GCM)**.
2. Click **`Enable Layer 2 Master Passphrase Lock`**, enter an 8+ character passphrase twice, and confirm.
3. Open `%APPDATA%\DCN-AI-Assistant\settings.json` in any text editor to verify that every API key and license key is stored only as `dcn-enc:v1:...` ciphertext.
4. Stepping away from your laptop? Click **`Lock Vault`** in the top navigation bar — DCN immediately zeroes the decryption key from RAM so no LLM calls can be made until you click **`Unlock Vault`** and enter your passphrase.

---

## Recipe 9: Run a Multi-File Web / API Project (`run.py`, `main.go`, `index.js`, `Main.java`) in Playground *(Pro Edition)*

**Goal**: Execute a full multi-file application (such as a Flask + SQLite e-commerce app, Go HTTP service, Express server, or multi-class Java app) directly from your workspace with automatic dependency installation and live web-server launch.

1. Open your workspace in the Sidebar and switch to **4. Playground**.
2. Click **`Execute Project PRO`** in the Playground header.
3. In the purple project strip:
   - Use **`Project Directory:`** (Explorer folder tree) to scope to `/` or a specific subfolder (e.g., `/python` or `/backend`).
   - Use **`Main Entrypoint:`** (Explorer file tree) to select your entrypoint file (such as `run.py`, `main.py`, `cmd/server/main.go`, `src/index.js`, or `Main.java` — primary entrypoints are marked with an **`Entry`** badge).
4. Leave **`Sync edits before run`** and **`Auto-install deps`** checked:
   - For Python projects with `requirements.txt`, DCN automatically creates/reuses `.venv` and installs missing packages without polluting global Python.
   - For Go (`go.mod`) or Node.js (`package.json`), DCN runs `go mod tidy` or `npm install` automatically.
5. Click **`Run Project`**. Watch live streaming `stdout`/`stderr` in the right console:
   - When a web framework prints its listening address (e.g., `http://127.0.0.1:5000`), a green **`Open Live App`** button appears automatically in the console header — click it to interact with your running web app!
6. When finished testing, click **`Stop Process`** — DCN cleanly terminates the server and all child worker processes so the port is freed immediately.

---

## Recipe 10: Generate & Validate Multi-File Terraform (`HCL`) Infrastructure with Chat History Context

**Goal**: Turn an architecture chat session into validated Terraform (`.tf`) infrastructure files using Explorer multi-context selection and Playground validation.

1. Discuss your cloud architecture in **DCN AI Assistant** (e.g., VPC, subnets, IAM roles, and managed database), then switch to **2. AI Code Gen**.
2. Choose **`Terraform (HCL)`** in the **Language** dropdown and click **`Pick Folder...`** to target `infra/terraform/`.
3. Click **`+ Chat History`** and check the architecture chat session you just had (and optionally click **`+ Multi-Context Files PRO`** to select existing folder/config files via the Explorer tree).
4. Click **`Generate Code`**, review the generated `.tf` configuration(s), and click **`Write to Workspace`**.
5. Click **`Run in Playground`** (or switch to **4. Playground → Execute Project PRO** on `infra/terraform/main.tf`) to run `terraform init -backend=false`, `terraform validate`, and `terraform fmt` locally and verify zero HCL syntax or schema errors!

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
