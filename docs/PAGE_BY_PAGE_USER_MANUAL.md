# DCN AI Assistant — Page-by-Page User Manual (How to Use Every Screen, Tab & Modal)

This manual provides a complete, screen-by-screen operational walkthrough of **every bar, panel, tab, modal, button, dropdown, and checkbox** in **DCN AI Assistant**.

---

## 📑 Table of Contents

1. [Global Shell: Top Navigation Bar](#1-global-shell-top-navigation-bar)
2. [Left Panel 1: Workspaces & Open Files Sidebar](#2-left-panel-1-workspaces--open-files-sidebar)
3. [Left Panel 2: Workspace File Explorer](#3-left-panel-2-workspace-file-explorer)
4. [Page 1 (Tab 1): Multi-Tab Code Editor](#4-page-1-tab-1-multi-tab-code-editor)
5. [Page 2 (Tab 2): DCN Code Generator](#5-page-2-tab-2-dcn-code-generator)
6. [Page 3 (Tab 3): DCN Docs Generator](#6-page-3-tab-3-dcn-docs-generator)
7. [Page 4 (Tab 4): Language Playground & Runtime Manager](#7-page-4-tab-4-language-playground--runtime-manager)
8. [Page 5 (Tab 5): AI Diagram Studio (Mermaid)](#8-page-5-tab-5-ai-diagram-studio-mermaid)
9. [Page 6 (Tab 6): Usage & Token Analytics](#9-page-6-tab-6-usage--token-analytics)
10. [Right Panel: DCN AI Assistant Chat, Model Thinking & History](#10-right-panel-dcn-ai-assistant-chat-model-thinking--history)
11. [Modal 1: DCN Settings & API (Providers, Key Vault & Licensing)](#11-modal-1-dcn-settings--api-providers-key-vault--licensing)
12. [Modal 2: Unlock DCN Secure Key Vault (Layer 2 Passphrase)](#12-modal-2-unlock-dcn-secure-key-vault-layer-2-passphrase)
13. [Modal 3: Add Workspace Modal](#13-modal-3-add-workspace-modal)
14. [Modal 4: Branded Exit Confirmation Dialog (`Close DCN AI Assistant?`)](#14-modal-4-branded-exit-confirmation-dialog-close-dcn-ai-assistant)

---

## 1. Global Shell: Top Navigation Bar

The Top Navigation Bar remains visible at the top of the window across all pages.

### Controls & How to Use Them
| Control | Location | How to Use & Functionality |
| :--- | :--- | :--- |
| **Explorer Restore Pill** | Top-Left *(shown only when File Explorer is collapsed)* | Click **`Explorer`** to expand the File Explorer panel back into view. |
| **Active File & Folder Badges** | Top-Left | Shows the currently open file (e.g., `main.go`) and the active **Selected Working Folder** (`/` or `/subfolder`). |
| **6 Central Tab Buttons** | Top-Center | Click **`1. Code Editor`**, **`2. AI Code Gen`**, **`3. AI Docs Gen`**, **`4. Playground`**, **`5. AI Diagram`**, or **`6. Analytics`** to switch the central workspace view. Your active chat session and open editor tabs are preserved when switching tabs. |
| **Secure Key Vault Status Pill** | Top-Right | • **`AES-256`** *(Emerald badge — Layer 1 active)*: Confirms your API keys are encrypted on disk with `AES-256-GCM`. Click to open Vault settings.<br/>• **`Lock Vault`** *(Purple badge — Layer 2 unlocked)*: Click once to immediately zero your decrypted API keys from RAM before stepping away from your computer.<br/>• **`Unlock Vault`** *(Amber badge — Layer 2 locked)*: Click to open the Master Passphrase prompt and decrypt your keys in RAM. |
| **Editor Font Size (`A-` / `<scale>` / `A+`)** | Top-Right | Click **`A-`** to decrease or **`A+`** to increase the font size of code editors, line gutters, and terminal output consoles across 4 presets: **`SM` (`12px`)**, **`MD` (`13.5px`, default)**, **`LG` (`15.5px`)**, and **`XL` (`18px`)**. Navigation buttons and headers stay fixed so layout never breaks. |
| **Theme Toggle (Sun / Moon Icon)** | Top-Right | **Dark Theme is the default.** Click the **Sun** icon to switch to **Light Theme**; click the **Moon** icon to return to **Dark Theme**. Saved automatically in `localStorage`. |
| **AI Assistant Restore Pill** | Top-Right *(shown only when Chat Panel is collapsed)* | Click **`AI Assistant`** to expand the right-hand AI Chat panel. |

---

## 2. Left Panel 1: Workspaces & Open Files Sidebar

### Step-by-Step Usage
1. **Collapse / Expand Sidebar**:
   - Click the `«` button in the Sidebar header to collapse it into a narrow 48px icon strip; click `»` to expand it.
2. **Open Files Section**:
   - Lists every file currently open in the **Code Editor**.
   - An **amber dot (`•`)** indicates unsaved edits.
   - Click any filename to jump directly to that file in **1. Code Editor**; click **`×`** on a row to close that tab.
3. **Workspaces Section**:
   - Click **`+`** to open the **Add Workspace** modal and register a local project directory.
   - Click any workspace card to make it active (loads its file tree and its latest chat history).
   - Hover over the active workspace and click **`×`** to close the workspace (return to standalone mode).
   - Hover over any workspace and click the **Trash icon** to remove it from your workspace list *(your actual files on disk are never touched)*.
4. **Footer — `DCN Settings & API`**:
   - Click to open the Settings modal. Displays **`✓ Ready`** (green) when at least one provider API key is configured, or **`⚠ Set Key`** (amber) when no key is set yet.
5. **Footer — Quit / Exit Button (`Power` Icon)**:
   - Click the red-hover **Power** button at the bottom-right of the Sidebar to open the branded **`Close DCN AI Assistant?`** confirmation dialog.

---

## 3. Left Panel 2: Workspace File Explorer

### Step-by-Step Usage
1. **Select a Working Subfolder (`Selected Folder`)**:
   - Click any **folder row** in the Explorer tree:
     - The folder expands/collapses **and** highlights with an **amber badge**, setting it as your active **Selected Folder** (`activeSubDir`).
     - In the Chat Panel, the **`Selected Folder:`** dropdown updates to match (e.g., `/backend/auth`).
     - In **Pro Edition**, the Chat Panel also loads that subfolder's dedicated `.dcn-chat-*.json` chat history.
   - **Reset to Project Root (`/`)**: Click the **workspace name header** at the top of the File Explorer to reset your Selected Folder back to `/` (Project Root).
2. **Open a File**:
   - Click any **file row** in the tree:
     - If you are on **1. Code Editor**, **2. AI Code Gen**, **3. AI Docs Gen**, or **6. Analytics**, the file opens in a tab inside **1. Code Editor** and becomes the active **`Context:`** file in Chat.
     - If you are currently on **4. Playground**, the file's code loads directly into the Playground editor and locks the runtime dropdown to match the file's extension.
     - If you are currently on **5. AI Diagram** and click a `.mmd` / `.mermaid` file, it loads directly into the Diagram Studio canvas.
3. **Create a New File or Folder In-Place**:
   - Click **`+ File`** or **`+ Folder`** in the Explorer top bar (to create inside the root or active folder), **or** hover over any subfolder row and click its inline **`+ File`** / **`+ Folder`** icon.
   - Type a name (nested paths like `pkg/api/handler.go` automatically create parent folders) and press **`Enter`** (or **`Escape`** to cancel).
4. **Refresh File Tree**:
   - Click the **Refresh (`↻`)** icon in the Explorer header to rescan disk changes made by external tools or Git.

---

## 4. Page 1 (Tab 1): Multi-Tab Code Editor

### Step-by-Step Usage
1. **Manage Open File Tabs & Explorer-Tree Quick Open**:
   - Click any tab in the top tab strip to switch files; click **`×`** on a tab to close it; click **`Close All`** to close all open tabs at once.
   - Click **`New File`** in the tab strip (or **`Create New File`** in the empty state) to create a new file inline.
   - Click **`Open File (N)...`** beside `New File` in the tab strip (or **`Select File from Workspace (N)...`** beside `Create New File` in the empty state) to open any file from an **Explorer-style hierarchical folder/file tree** with live search and **`Expand All` / `Collapse All`**.
2. **Edit & Save Code**:
   - Edit code in the main editor pane (line numbers stay synchronized on the left and scale with top-bar **`A-` / `A+`**).
   - Press **`Ctrl + S`** (`Cmd + S` on macOS) or click the **`Save`** button in the toolbar. A green **`Saved`** badge confirms the file is written to disk.
3. **Markdown Modes (`Edit` / `Split` / `Preview`)**:
   - When a `.md` or `.markdown` file is active, a 3-way segmented control appears in the toolbar:
     - **`Edit`**: Full-width raw Markdown editor.
     - **`Split`**: Side-by-side live editor on the left and rendered GitHub-Flavored Markdown on the right.
     - **`Preview`**: Full-width rendered documentation view.
   - **Interactive Mermaid Blocks in Preview**: Every ```mermaid block inside a Markdown preview displays a header bar with **`Open in AI Diagram`** — click it to load that exact diagram into **5. AI Diagram Studio**.
4. **One-Click Tool Handoffs (Editor Toolbar)**:
   - **`Run in Playground`** *(shown for runnable code files)*: Sends the current file's code and path into **4. Playground** with its language automatically selected and locked.
   - **`Open in AI Diagram`** *(shown for `.mmd` / `.mermaid` files)*: Sends the diagram file into **5. AI Diagram Studio**.
   - **`AI Code Gen`** / **`AI Docs Gen`**: Jumps to Tab 2 or Tab 3 with the current file pre-selected.

---

## 5. Page 2 (Tab 2): DCN Code Generator

Use **DCN Code Generator** to synthesize complete new files, refactor existing workspace files, or (in Pro) scaffold multi-file features from a specification.

### Step-by-Step Usage
1. **Choose Generation Mode**:
   - **`Single-File Mode`** *(All Editions)*: Generates or updates one file at a time.
   - **`Multi-File Mode (Pro)`** *(Pro Edition)*: Instructs the model to generate multiple coordinated files using `=== FILE: relative/path.ext ===` delimiters.
2. **Select Target Path & Folder (Explorer Hierarchy)**:
   - Click **`Pick Folder...`** (hierarchical folder tree) or **`Modify File...`** (hierarchical file tree in Single-File Mode) beside **Target File Path** to browse your workspace folders/files.
   - Type or edit the **Target File Path** (e.g., `src/utils/validator.ts` or `infra/main.tf`).
3. **Select Programming Language (15 Languages incl. Terraform HCL)**:
   - Choose Python, Node.js/JavaScript, TypeScript, Go, Java, Rust, C, C++, Ruby, PHP, **Terraform (HCL)**, Bash, PowerShell, Batch, HTML/CSS, SQL, or **`Auto-detect from path`**.
4. **Select AI Model**:
   - Choose any configured Cloud, Local, or Remote LLM from the grouped **AI Model** dropdown.
5. **Attach Specifications, Multi-Context Files & Chat History**:
   - **`Spec / Context File:`**: Pick a primary requirements/spec file from the Explorer-style hierarchical folder/file tree dropdown (or click `✕` to detach).
   - **`+ Multi-Context Files PRO`**: Opens an **Explorer-style hierarchical folder/file checklist**—click a folder to attach all files inside it at once, toggle individual files, or use **`Select Top 25`** / **`Clear All`**.
   - **`+ Chat History`**: Opens the workspace `.dcn-chat-*.json` session drawer so you can attach saved AI Assistant design conversations as context.
   - Type additional instructions in the **Specification / Requirements** box.
6. **Generate, Track Plan Progress & Continue**:
   - Click **`Generate Code`** (click **`Stop`** anytime to halt streaming).
   - Internal model thinking (`<think>...</think>`) and markdown code fences are stripped automatically.
   - If output stops before `<end of token>` or has pending files in Multi-File Mode, click **`Continue Generating Code →`** to seamlessly resume without repeating completed files.
7. **Test or Save**:
   - Click **`Run in Playground`** to execute and verify the generated code in **4. Playground**.
   - Click **`Write to Workspace`** (or **`Write All (N) Files`** in Multi-File Mode) to write the file(s) to disk.

---

## 6. Page 3 (Tab 3): DCN Docs Generator

Use **DCN Docs Generator** to create or update project documentation from your actual source folders and files.

### Step-by-Step Usage
1. **Pick a Documentation Type**:
   - **`1. Project README`** *(All Editions)*: Comprehensive `README.md` with overview, architecture, setup, and usage.
   - **`2. Inline Code Comments`** *(All Editions)*: Returns your selected source file with docstrings and inline explanations added so you can update the file in place.
   - **`3. API Reference`** *(Pro)*: Detailed endpoint/function reference (`API.md`).
   - **`4. System Architecture`** *(Pro)*: Deep architectural specification (`ARCHITECTURE.md`).
   - **`5. Mermaid Diagram`** *(Pro)*: Standalone Mermaid architecture/flow diagram (`diagram.mmd`).
2. **Choose Save Target Folder & Path**:
   - Click **`Pick Folder...`** beside **Save Target Path** to select `/ (Workspace Root)` or any nested subfolder from an **Explorer-style hierarchical folder tree**; DCN automatically updates **Save Target Path** to `<selected-folder>/<filename>`.
3. **Select Source Context via Explorer Hierarchy**:
   - **Workspace Explorer Tree**: Click any **folder checkbox** to select all files recursively inside that folder (tri-state checkbox shows partial vs. full selection), and expand folders to uncheck individual files or subfolders as needed. Includes live **`Filter folders or files...`** search, **`Expand` / `Collapse`**, and **`Select All` / `Clear`**.
   - **Additional Notes / Custom Code**: Paste raw code or extra instructions in the lower box.
4. **Select Model, Generate & Continue**:
   - Choose an AI model and click **`Generate Docs`**.
   - Across **all 5 documentation types**, if generation pauses before `<end of token>` or you want to continue a truncated document, click **`Continue Generating`** (stale training-cutoff copyright years like `© 2023` are automatically normalized to `2026`).
5. **Preview, Diagram Handoff & Save**:
   - Toggle between **`Preview`** and **`Raw`** in the right pane header, click **`Open in AI Diagram`** on Mermaid docs, and click **`Save <path>`** (or **`Update <file> In-Place`**).

---

## 7. Page 4 (Tab 4): Language Playground & Multi-File Project Runner

Use **Language Playground** to compile, run, and debug standalone snippets or full multi-file workspace projects locally across **15 languages (including Terraform HCL)**.

### Step-by-Step Usage
1. **Choose Execution Mode (`Scratchpad` vs. `Execute Project PRO`)**:
   - **`Scratchpad` Mode *(All Editions)***:
     - Click **`Select File from Explorer...`** (Explorer-style hierarchical file tree) to load any workspace file—automatically locking the runtime dropdown to match the file's extension (click **`✕`** to detach back to free-form Scratchpad).
     - *Community (6 Free)*: **Python**, **JavaScript (Node.js)**, **HTML / CSS / JS (Live Preview)**, **Bash / Shell**, **PowerShell**, **Windows Batch**.
     - *Pro (All 15)*: Adds **Go**, **TypeScript**, **Rust**, **C**, **C++**, **Java**, **Ruby**, **PHP**, and **Terraform (HCL / IaC)**.
   - **`Execute Project PRO` Mode *(Pro Edition)***:
     - Switch to **`Execute Project PRO`** in the Playground header to run multi-file workspace applications (such as Flask/FastAPI `run.py` + SQLite DB, Go `cmd/server/main.go`, Node.js `src/index.js`, multi-file `Main.java`, `Cargo.toml`, or `main.tf`).
     - **`Project Directory:`**: Pick `/ (<Project> — All Folders)` or any subfolder from the Explorer folder-tree picker.
     - **`Main Entrypoint:`**: Pick your main execution file from the Explorer file-tree picker (entrypoints like `run.py`, `main.py`, `main.go`, `index.js` display an **`Entry`** star badge).
     - **`Sync edits before run`**: Automatically saves live edits in the left code editor to disk before launching.
     - **`Auto-install deps`**: Automatically creates/updates `.venv` + `pip install -r requirements.txt` (Python), `go mod tidy` (Go), or `npm install` (Node/TS).
     - Click **`Run Project`** to stream live `stdout`/`stderr`; if a local web server starts (e.g., `http://127.0.0.1:5000`), click **`Open Live App`** to open it in your browser, and click **`Stop Process`** anytime to cleanly terminate the entire server process tree.
2. **Choose Execution Directory (`Run in <Project> dir`)**:
   - Keep **`Run in <Project> dir`** checked when your code needs access to your workspace's `go.mod`, `node_modules`, or local CSV/JSON files.
   - Uncheck it to run in an isolated temporary directory.
3. **Pass Command-Line Arguments (`Args`) & Standard Input (`Stdin`)**:
   - Click **`Args / Stdin`** in the toolbar to expand the input drawer below the code editor:
     - **CLI Args (`argv`)**: Type flags/arguments (quotes are preserved, e.g., `--input "data file.txt" --count 5`).
     - **Standard Input (`stdin`)**: Paste multi-line lines to pipe into `stdin` (`input()`, `fmt.Scan`, `cin`, `Scanner`).
4. **Run Code & Inspect Output**:
   - Click **`Run Code`** (or press **`Ctrl + Enter`**).
   - For **HTML / CSS / JS**, the right pane renders a live interactive browser sandbox (`iframe`).
   - For all other languages, the right console displays the executed command, **Exit Code** (`Exit 0` green or non-zero red), **Execution Duration (`ms`)**, `stdout`, and `stderr`.
5. **One-Click AI Error Fix (`Resolve Error in AI Assistant`)**:
   - Whenever a script exits with a compile error or runtime traceback, click **`Resolve Error in AI Assistant`** at the top of the output console. DCN automatically sends your source code, executed command, and error trace to the AI Chat Panel for a runnable fix.
6. **Install or Upgrade Language Runtimes (`Manage / Install Runtimes`)**:
   - Click **`Manage / Install Runtimes`** in the toolbar (or **`Install <LANG>`** if the selected language is missing):
     - Inspect all 15 runtimes (including Terraform HCL), their categories, and detected versions (`✓ version` or `⚠ Not installed`).
     - Click **`Install`** on an uninstalled language, or **`Upgrade to Latest`** on an installed language.
     - Click **`Customize Cmd`** to view or edit the exact shell installation command before running.
     - **On Ubuntu / Linux**: **Python** (via Astral `uv`), **Go**, **Node.js v22 LTS**, and **Rust** install and upgrade in user space (`~/.dcn-runtimes/*` and `~/.cargo`) with **zero `sudo` password required**. System `apt-get` / `snap` packages (`gcc`, `g++`, `default-jdk`, `ruby`, `php`, `powershell`) automatically pop up Ubuntu Desktop's **`pkexec` graphical password dialog** if needed.
7. **Save Code to Workspace**:
   - Enter a relative path in the bottom/toolbar save input and click **`Save`** to write your playground script into your active workspace.

---

## 8. Page 5 (Tab 5): AI Diagram Studio (Mermaid)

Use **AI Diagram Studio** to generate, edit, preview, pop out, and publish Mermaid diagrams to SVG or PDF.

### Step-by-Step Usage
1. **Generate or Modify a Diagram with AI**:
   - *(Optional)* Click **`Select File from Explorer...`** in the top toolbar to browse nested folders in an **Explorer-style hierarchical file tree** and select a `.mmd` / `.mermaid` diagram file or source code file.
   - Type your prompt in the multi-line **AI Diagram Prompt** box (e.g., *"Create a sequence diagram for the OAuth2 token refresh flow"*).
     - Click **`Expand`** / **`Compact`** to toggle between a compact 2-row box and a large 6-row editor (`Enter` submits; `Shift + Enter` adds a newline).
   - Select an AI model and click **`Generate / Update Diagram`**.
2. **Edit in the 50/50 Split View or Maximize the Canvas**:
   - The left pane is a live Mermaid code editor (`Mermaid Syntax`); the right pane is the auto-rendering SVG canvas.
   - Click **`Minimize`** on the left code editor header to collapse the code editor and view the diagram across 100% of the center workspace; click **`Show Code Editor`** on the canvas toolbar to restore the 50/50 split.
3. **Zoom, Theme & Inspect**:
   - Use **`-`**, **`100%` (Reset)**, and **`+`** to zoom the diagram canvas.
   - Use the **Mermaid Theme** dropdown (`dark`, `default` / light, `forest`, `neutral`) to style the diagram.
   - Click **`Popup Window`** to open the diagram in a large standalone browser window synced to your active **Dark or Light UI theme** with normalized SVG `viewBox` dimensions.
4. **Export SVG, Print / Save PDF & Save `.mmd`**:
   - **`Copy Code`** / **`Copy SVG`** / **`Download SVG`**: Copy raw Mermaid text, copy raw SVG markup, or download a `.svg` file.
   - **`Hide PDF Logo/Watermark` Checkbox *(Pro Edition)***: Check this box in the toolbar when you want a completely unbranded PDF without the DCN header logo or diagonal `DCN` watermark.
   - **`Print / Save PDF`**: Opens a clean print layout containing only the diagram (and branding if not hidden) ready for **Save as PDF**.
   - **Save `.mmd` to Workspace**: Enter a filename (e.g., `docs/auth-flow.mmd`) in the save bar and click **`Save .mmd`**.
5. **Recent Diagrams Strip**:
   - When you send multiple diagrams from Chat or Docs Gen during a session, click any pill in the **Recent Diagrams** strip to switch between them.

---

## 9. Page 6 (Tab 6): Usage & Token Analytics

Use **Usage & Token Analytics** to track token consumption, latency, and streaming throughput (`tok/s`) across models and modules.

### Step-by-Step Usage
1. **Community Edition View (Free)**:
   - Displays **Today's Total Tokens**, **Today's Requests**, and a **Today's Consumption by Model** table showing which models you used today.
2. **Pro Edition View (`PRO ANALYTICS`)**:
   - **Time Range Tabs**: Switch between **`Today`**, **`Last 7 Days`**, **`Last 30 Days`**, and **`All-Time`** at the top right.
   - **6 KPI Summary Cards**:
     1. **Total Tokens** (for the selected period)
     2. **Input vs. Output Tokens** (Prompt vs. Completion split with percentage bar)
     3. **Avg Response Time** (end-to-end duration in `ms` or `s`)
     4. **Avg Time-to-First-Token (`TTFT`)** (how fast the provider starts streaming)
     5. **Avg Streaming Speed (`tok/s`)** (completion token generation throughput)
     6. **Local vs. Cloud Split** (requests & tokens processed locally via Ollama/vLLM vs. Cloud APIs)
   - **Token Consumption Trend Chart + `Group by Model` Checkbox**: Automatically updates its title to match the selected period (**`Daily Token Consumption Trend`**, **`Weekly Token Consumption Trend (7-Day Window)`**, or **`Monthly Token Consumption Trend (30-Day Window)`**). Check **`Group by Model`** to display color-coded per-model stacked bars per day instead of Input vs. Output split.
   - **Model & Module Breakdown Tables**: Compare total requests, input/output tokens, average latency, and average `tok/s` per model and per module (`chat`, `codegen`, `docsgen`, `diagram`).
   - **Period-Filtered Recent Request Telemetry Log**: Automatically filters the telemetry log rows to match **`Today`**, **`7D`**, **`30D`**, or **`All-Time`** (up to 200 recent requests).
   - **`Export CSV`**: Click to download the analytics dataset as a `.csv` file for Excel or billing analysis.
3. **Refresh & Clear**:
   - Click **`Refresh`** to reload metrics, or **`Clear`** to reset `usage_analytics.json`.

---

## 10. Right Panel: DCN AI Assistant Chat, Model Thinking & History

The right-hand **DCN AI Assistant** panel is available alongside every tab and has a minimum width of `460px` so controls never overlap.

### Step-by-Step Usage
1. **Resize or Collapse the Chat Panel**:
   - Drag the **left border handle** of the Chat Panel to resize smoothly from `460px` up to full window width.
   - Click the **`460px / 720px` width toggle icon** in the Chat header to snap between standard and wide modes.
   - Click **`»`** to collapse the Chat Panel into a slim right-edge bar.
2. **Header Row 1 — Model Selection & `Display Thinking`**:
   - **Model Dropdown**: Select any configured model under **Claude Models**, **Gemini Models**, **Nebius Models**, **OpenAI Models**, or (in Pro) **Ollama / vLLM / Custom Models**.
   - **`Display Thinking` Button**:
     - Click to toggle **`Display Thinking`** ON (purple highlight) or OFF.
     - When **ON**, reasoning models display a collapsible **`Model Thinking`** card at the top of each assistant message so you can inspect the model's internal chain of thought.
     - When **OFF**, thinking cards are hidden from the chat view.
3. **Header Row 2 — Session Controls (`+ New`, `History`, `Params`, `Clear`)**:
   - **`+ New`**: Starts a brand-new timestamped `.dcn-chat-YYYY-MM-DD_HH-mm-ss.json` session while keeping older sessions saved in `History`.
   - **`History (N)`**: Opens the **Chat History Drawer**:
     - Click any session row to load and continue that conversation.
     - *(Pro Edition)* Check the **checkbox** next to one or more older sessions to attach their conversation history as extra context for your next prompt (`N context sessions attached`).
   - **`Params`**: Opens the **LLM Parameters Drawer** to customize **System Prompt**, **Temperature**, **Max Tokens** (up to `32,768`), **Top-P**, **Presence Penalty**, and **Frequency Penalty** (click **`Reset Defaults`** anytime).
   - **Trash Icon (`Clear History`)**: Deletes all saved `.dcn-chat-*.json` history files in the current folder after confirmation.
4. **Sub-Header Row — `Selected Folder:` & Thinking Controls**:
   - **`Selected Folder:` Explorer Folder Tree**: Unlocked in **both Community and Pro Editions**. Choose `/ (<Project> Root)` or any nested subfolder from the Explorer-style folder-tree picker as the target directory for file saves (and in Pro, for subfolder-isolated chat history).
   - **`Display Thinking` & `Write Thinking to File` Checkboxes**:
     - Toggle **`Display Thinking`** to show or hide collapsible **`Model Thinking`** cards in the chat stream.
     - Check **`Write Thinking to File`** when you want file saves from Chat to prepend the model's thinking as a Markdown section (`.md`/`.txt`) or **syntax-valid code comments** (`#`, `//`, `REM`, `--`, `<!-- -->`, `/* */`) in source code files.
5. **Active File Context Pill & `+ Files PRO` Explorer Tree**:
   - Click the **`Context: <filename>`** pill to attach or detach the currently open editor file.
   - Click **`+ Files PRO`** *(Pro Edition)* to open an **Explorer-style hierarchical folder/file checklist**—click any folder checkbox to attach all files inside that folder at once, or toggle individual files (`Select Folder`, `Clear All`).
6. **Using Actions on Assistant Responses, Generation Plans & Code Blocks**:
   - **Internal Generation Plan & Smart `<end of token>` Continuation**:
     - Multi-file responses automatically display an **`Internal Generation Plan: X / Y planned files completed`** progress card.
     - If a response pauses before `<end of token>` or still has pending planned files, click **`Continue Generating →`** (duplicate file loops are automatically detected and stopped).
   - **On Every Fenced Code Block**:
     - **`Copy`**, **`Run in Playground`**, **`Preview` / `Open in AI Diagram`** *(for Mermaid)*, and **`Write to /<Selected Folder>`** (pre-filling the detected relative path such as `src/components/Header.jsx` + an Explorer **`Folder...`** tree picker).
   - **On Every Assistant Message Header (`Write to /<Selected Folder>`)**:
     - When multiple code blocks are present, clicking **`Write to /<folder>`** defaults to **`Individual Files (N)`** mode so each file is saved cleanly to its own path on disk (or switch to **`Single .md Note`** if you prefer saving the prose + code as one Markdown file).

---

## 11. Modal 1: DCN Settings & API (Providers, Key Vault & Licensing)

Open via **DCN Settings & API** in the Sidebar footer.

### Section-by-Section Usage
1. **License & Edition (`DCN-MCH-*` & Pro Activation)**:
   - Displays your current edition badge (**`COMMUNITY EDITION`** or **`PRO EDITION ACTIVE`**).
   - **Machine ID**: Click **`Copy`** next to your `DCN-MCH-XXXX-XXXX-XXXX` hardware fingerprint when requesting a 15-Day Trial or Pro license key.
   - **Activate License *(Pro Build)***: Paste your offline `DCN-PRO-...` key and click **`Activate License`** (or **`Deactivate`** to clear).
2. **DCN Secure Key Vault (`AES-256-GCM`)**:
   - Displays the active encryption layer (**Layer 1: OS Key Vault** or **Layer 2: Master Passphrase Lock**).
   - **To Enable Layer 2 Passphrase Lock**:
     1. Click **`Enable Layer 2 Master Passphrase Lock`**.
     2. Enter and confirm an 8+ character Master Passphrase and click **`Enable Passphrase Lock`**.
   - **When Layer 2 Is Enabled**:
     - Click **`Lock Vault Now`** to clear keys from RAM immediately.
     - Click **`Change Passphrase`** to rotate your Master Passphrase.
     - Click **`Switch Back to Layer 1 (OS Vault)`** (requires your current passphrase) to return to automatic OS DPAPI/Keychain unsealing.
3. **Cloud AI Provider API Keys**:
   - Enter keys for **Nebius**, **OpenAI**, **Google Gemini**, and **Anthropic Claude** (use the eye icon to toggle visibility). Configured providers display a green **`Configured`** badge.
4. **Local & Remote Self-Hosted LLMs *(Pro Edition)***:
   - Configure local or remote server endpoints, optional API keys, and one-click **`Detect Models`** discovery for **Ollama** (`:11434`), **LM Studio** (`:1234`), **vLLM** (`:8000`), and **Custom Self-Hosted** OpenAI-compatible servers.
5. **Daily Application Log Levels (`30-Day Auto-Purge`)**:
   - Displays 6 per-level checkboxes (**`TRACE`**, **`DEBUG`**, **`INFO`**, **`WARN`**, **`ERROR`**, **`FATAL`**) plus quick **`Default`** (`INFO`, `ERROR`, `FATAL`) and **`All Levels`** preset buttons, along with the resolved `Folder:` path on disk.
   - **Mandatory Always-On Levels (`Always`)**: **`INFO`** (startup, LLM start/complete summaries, Playground milestones), **`ERROR`** (upstream LLM API errors, `HTTP 5xx`, disk/runtime failures), and **`FATAL`** (unrecoverable process faults) are always checked so critical diagnostics are never lost.
   - **Optional Diagnostic Checkboxes**: Check **`TRACE`** (every HTTP in/out request, file read, `TTFT`, and streaming progress), **`DEBUG`** (resolved LLM endpoints/parameters, written file sizes, local model probes), and/or **`WARN`** (`HTTP 4xx` rejections, automatic stale-socket retries, non-zero script exits) when troubleshooting — changes apply immediately on **`Save Settings`** with no restart required.
   - **Dual Output & Live Flush**: Writes chronologically to `logs/app.log` (`>5 MB` 30-day auto-trim) AND per-severity daily files `logs/dcn-<level>-YYYY-MM-DD.log` (flushed live via OS `Sync()` so Windows Explorer reflects file sizes while the app is open, rotated at midnight, and auto-purged after **30 days**).
6. **Default Coding Model & Model Browser**:
   - Select your **Default Coding Model** from the grouped dropdown.
   - Click **`Browse All Provider Models`** to filter models by provider, compare capabilities/regions, and click **`Set as Default`** on any model card.
7. **Save Settings**:
   - Click **`Save Settings`** at the bottom right to encrypt all keys with `AES-256-GCM` and persist `settings.json`.

---

## 12. Modal 2: Unlock DCN Secure Key Vault (Layer 2 Passphrase)

Appears automatically on startup (or when clicking **`Unlock Vault`** in the top bar) whenever **Layer 2 Master Passphrase Lock** is enabled.

### How to Use
1. **Unlock API Keys in RAM**:
   - Enter your **Master Passphrase** and press **`Enter`** (or click **`Unlock Vault`**). Your 7 encrypted keys are decrypted strictly in RAM for the active session.
2. **Continue Offline Without Unlocking**:
   - Click **`Continue in Offline Editor / Playground Mode`** (or the top-right **`✕`**) to use the Code Editor and Language Playground without decrypting cloud API keys.
3. **Forgot Passphrase Recovery (`Reset Vault & Wipe Saved Keys`)**:
   - If you forget your Master Passphrase, click **`Forgot Passphrase? Reset Vault & Wipe Saved Keys`** at the bottom of the modal, then click **`Confirm Reset & Wipe Keys`**.
   - DCN permanently deletes only the 7 encrypted key strings, switches the vault back to **Layer 1 (Default OS Encryption)**, and leaves all your workspaces, source files, and chat history 100% intact.

---

## 13. Modal 3: Add Workspace Modal

Open by clicking **`+`** next to **Workspaces** in the Sidebar.

### How to Use
1. **Folder Path**:
   - Click **`Browse Folder`** to open the native OS folder dialog (Windows Explorer dialog, macOS Finder dialog, or Ubuntu `zenity`/`kdialog`), **or** type/paste any local directory path directly.
2. **Workspace Name**:
   - Automatically fills with the folder's name; optionally customize it.
3. Click **`Add Workspace`** to load the project into the Sidebar and File Explorer.

---

## 14. Modal 4: Branded Exit Confirmation Dialog (`Close DCN AI Assistant?`)

Open by clicking the **Power** button in the bottom-left Sidebar footer.

### How to Use
1. **Review Session & Unsaved File Status**:
   - If any open editor tabs have unsaved changes, an **amber warning card** lists the exact count and filenames of unsaved files.
   - An emerald security notice confirms that your workspaces, chat history, and `AES-256` encrypted settings remain safely stored on disk.
2. **Choose Action**:
   - Click **`Stay in Workspace`** (or press **`Escape`**, or click outside the dialog backdrop) to return to your work.
   - Click **`Shut Down & Exit`** (or **`Discard & Exit`** when unsaved files exist) to gracefully stop the local Go server (`POST /api/app/shutdown`), clear in-memory Vault keys, and close the application window.

---

© 2026 DigitalCloudNest ([DigitalCloudNest.com](https://www.digitalcloudnest.com/)). All rights reserved.
