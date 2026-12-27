# Underhood — Zero-Effort Project Runner, Environment Analyzer & Isolated Sandbox

Underhood is a cross-platform project analyzer, self-repairing runtime executor, and pluggable isolation sandbox built for developers, vibe-coders, and AI coding agents. It automatically detects project types (16+ layouts, including zero-manifest standalone script folders), audits local toolchains with 1-click install commands, scans for secrets and malware, and executes code across **10+ runtimes** inside your choice of **Workspace**, **Docker**, or **MicroVM** isolation.

> [!NOTE]
> **Proprietary Software Notice:** Underhood is proprietary, closed-source software. This repository hosts our issue tracker, user documentation, and release installers. Compilations and source code are kept private.

---

## Quick Start

### 1. CLI & Engine (Windows / macOS / Linux)
```bash
# Analyze and run a project or standalone script (Workspace isolation)
python3 engine/runner.py /path/to/project

# Run inside a hardened ephemeral Docker container
python3 engine/runner.py /path/to/project --sandbox=docker
# (Legacy alias also supported: UNDERHOOD_SANDBOX=1 python3 engine/runner.py /path/to/project)

# Run inside a hardware-virtualized MicroVM (auto-selects best host hypervisor)
python3 engine/runner.py /path/to/project --sandbox=microvm

# Run in air-gapped Offline Mode inside a MicroVM
UNDERHOOD_OFFLINE=1 python3 engine/runner.py /path/to/project --sandbox=microvm

# Check which Docker & MicroVM backends are available on your machine
python3 engine/runner.py --check-sandbox

# Export auto-installed sandbox dependencies to a project manifest or clean caches
python3 engine/runner.py /path/to/project --export-manifest
python3 engine/runner.py /path/to/project --clean-sandbox
```

### 2. Desktop Apps (Windows & macOS)
* **Windows (C# WinForms):** Download `UnderhoodInstaller.msi`, `UnderhoodInstaller.exe`, or `Underhood-Portable.zip` from GitHub Releases. Drag and drop any project folder or script onto the drop zone, or click the quick **Isolation Mode** pill on the main screen to switch between **Workspace**, **Docker**, and **MicroVM** (with Hyper-V WSL2 / QEMU hypervisor selection in **Settings**).
* **macOS (Native SwiftUI):** Build or install `Underhood.app`. Use the segmented **Workspace / Docker / MicroVM** toolbar picker, select a MicroVM provider (`Auto`, `Apple container`, `Lima`, `krunvm`, or `QEMU`) in Settings, drag-and-drop any project or file, and monitor live pipeline steps, dependency chips, malware/secrets badges, and 1-click install commands.

### 3. VS Code Extension
1. Install `underhood-0.4.0.vsix` via **Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`) → `...` → Install from VSIX...**.
2. Open the **Underhood** Activity Bar sidebar to pick your isolation mode (**Workspace**, **🐳 Docker**, or **⚡ MicroVM**), MicroVM hypervisor, and **Offline Mode** toggle.
3. Open any supported source file and press **`Ctrl+Shift+U`** (or click **▶ Run This File** / **▶ Run Project Folder**).
4. Inspect live step progress, Sandbox Isolation badge, Dependency Chips, Secrets/Malware alerts, Re-run, Copy Logs, Clean Sandbox, and Export Dependencies right in the Webview panel.

### 4. MCP Server (AI Coding Agents)
Connect Underhood directly to **Claude Desktop**, **Cursor**, **Windsurf**, or any Model Context Protocol client:
```bash
cd mcp-server && pip install .
python -m underhood_mcp
```
Exposed MCP tools:
* `analyze_project(directory)` — Detects project type, required SDKs, missing tools, and install commands.
* `check_sandbox_backends()` — Probes local Docker and MicroVM hypervisor readiness.
* `run_project(script_path, sandbox_mode="none"|"docker"|"microvm")` — Runs and auto-repairs the project in the chosen isolation mode and returns structured output.
* `clean_sandbox(directory)` — Purges isolated workspace sandbox folders (`.underhood_libs`, `lua_modules`, `.underhood_gems`, `.underhood_psmodules`).
* `export_manifest(directory)` — Exports auto-discovered dependencies into standard project manifests (`requirements.txt`, `package.json`, `Gemfile`, `composer.json`).

---

## Sandbox & Isolation Guide (Workspace vs. Docker vs. MicroVM)

Underhood supports three selectable isolation tiers everywhere (CLI, Windows Desktop, macOS Desktop, VS Code Extension, and MCP Server). **Docker remains fully supported** alongside the new **MicroVM** tier.

| Mode | Flag / Env Value | Isolation Boundary | Best For |
| --- | --- | --- | --- |
| **Workspace** (Default) | `none` | Project-local dependency folders (`.underhood_libs`, `node_modules`, `lua_modules`, `.underhood_gems`, `.underhood_psmodules`) | Trusted local code with fast startup |
| **Docker** | `docker` (or `UNDERHOOD_SANDBOX=1`) | Ephemeral hardened OCI container (`--cap-drop=ALL`, `--security-opt=no-new-privileges`, PIDs/memory/CPU limits, `--rm`) | Reproducible Linux runtime isolation & untrusted packages |
| **MicroVM** | `microvm` | Dedicated guest Linux kernel + hardware virtualization (KVM / Apple Virtualization.framework / Hyper-V / WHPX) | Untrusted third-party repos, AI-generated code, & high-isolation runs |

### MicroVM Hypervisor Providers by OS

Set `UNDERHOOD_MICROVM_PROVIDER=auto` (default) to automatically select the strongest installed hypervisor on your OS, or pin a specific provider:

| Platform | Provider Value | Engine / Hypervisor | Setup Command / Requirement |
| --- | --- | --- | --- |
| **Linux** | `firecracker` | AWS Firecracker (KVM) | Install `firecracker` + provide kernel/rootfs via `UNDERHOOD_FIRECRACKER_KERNEL` & `UNDERHOOD_FIRECRACKER_ROOTFS` |
| **Linux** | `kata` | Kata Containers (`docker --runtime=kata`) | Install Kata Containers runtime with Docker |
| **Linux / macOS** | `krun` / `krunvm` | libkrun / krunvm lightweight MicroVM | `brew install slp/krun/krunvm` (macOS) or distro package (Linux) |
| **macOS (Apple Silicon)** | `apple-container` | Apple `container` CLI (Virtualization.framework) | Install Apple `container` CLI (macOS 15+) |
| **macOS** | `lima` | Lima Linux MicroVM (`limactl`) | `brew install lima && limactl start` |
| **Windows 10/11** | `wsl2` | Hyper-V WSL2 Utility MicroVM (`wsl.exe`) | `wsl --install` (runs with `--no-drive-interop` / stripped Windows `PATH`) |
| **All OSes** | `qemu` | QEMU MicroVM (`qemu-system-*`, snapshot mode + virtfs) | `winget install SoftwareFreedomConservancy.QEMU` / `brew install qemu` / `apt install qemu-system-x86` |

### Environment Variables & Resource Controls

| Variable | Allowed Values / Default | Purpose |
| --- | --- | --- |
| `UNDERHOOD_SANDBOX_MODE` | `none` \| `docker` \| `microvm` (default: `none`) | Selects the active isolation tier |
| `UNDERHOOD_SANDBOX` | `1` / `true` | Legacy alias for `UNDERHOOD_SANDBOX_MODE=docker` |
| `UNDERHOOD_MICROVM_PROVIDER` | `auto` \| `firecracker` \| `kata` \| `krun` \| `krunvm` \| `wsl2` \| `lima` \| `apple-container` \| `qemu` | Selects or auto-detects the MicroVM provider |
| `UNDERHOOD_OFFLINE` | `1` / `true` (default: `0`) | Air-gapped execution (`--network=none` / QEMU `-nic none`); skips registry downloads |
| `UNDERHOOD_SANDBOX_MEMORY` | e.g. `512m`, `1g`, `2g` (default: `1g`) | Memory cap for Docker & MicroVM sandboxes (strictly sanitized) |
| `UNDERHOOD_SANDBOX_CPUS` | `0.1` – `128` (default: `2`) | vCPU cap for Docker & MicroVM sandboxes (strictly sanitized) |
| `UNDERHOOD_SANDBOX_NET` | `none` \| `bridge` | Explicit container network mode (`host` and raw flags are rejected) |
| `UNDERHOOD_VT_API_KEY` | VirusTotal API key | Enables hash-only VirusTotal pre-execution scanning |

Run `python3 engine/runner.py --check-sandbox` at any time to verify which Docker and MicroVM providers are ready on your system.

---

## Supported Runtimes & Project Layouts

### Auto-Executed & Self-Repairing Runtimes (10 Runtimes)
Python, Node.js, TypeScript (Bun), Lua, Go, Rust, .NET/C#, Ruby, PHP, and PowerShell — including zero-manifest folders containing standalone scripts (e.g., a folder with only `main.py`) and mixed-language repos when targeting an explicit file.

### Universal Environment Audit Matrix (16+ Layouts)

| Project Type | Marker File(s) Detected | Audited Tools & Runtimes |
| --- | --- | --- |
| **Python** | `requirements.txt`, `pyproject.toml`, `setup.py`, `*.py` | Python interpreter, `pip` |
| **Node.js** | `package.json`, `*.js`, `*.mjs` | Node.js, `npm` |
| **TypeScript** | `tsconfig.json`, `*.ts`, `*.tsx` | Bun / Node.js / TypeScript |
| **Go** | `go.mod`, `*.go` | Go SDK |
| **Rust** | `Cargo.toml`, `*.rs` | Cargo, `rustc`, C++ Linker |
| **.NET / C#** | `*.sln`, `*.csproj`, `*.cs` | .NET SDK, MSBuild |
| **Ruby** | `Gemfile`, `*.rb` | Ruby, Bundler |
| **PHP** | `composer.json`, `*.php` | PHP, Composer |
| **PowerShell** | `*.ps1`, `*.psm1` | PowerShell (`pwsh` / `powershell`) |
| **Lua** | `*.rockspec`, `*.lua` | Lua interpreter, LuaRocks |
| **Godot Engine** | `project.godot` | Godot Engine executable |
| **Unity** | `ProjectSettings/`, `Assets/` | Unity Hub, Unity Editor, Android SDK |
| **Android** | `AndroidManifest.xml`, Gradle files | Java JDK 11+, Android SDK, Android Studio, Gradle |
| **Flutter** | `pubspec.yaml` | Flutter SDK, Dart SDK, Java JDK, Android SDK |
| **Java Maven / Gradle** | `pom.xml`, `build.gradle*` | Java JDK 11+, Maven / Gradle |
| **C++ / CMake / Make** | `CMakeLists.txt`, `Makefile` | CMake, C++ Compiler (`cl`/`g++`/`clang++`), Ninja/Make |

---

## Security & Hardening Architecture

Underhood applies defense-in-depth across every execution path:
* **Package & CLI Flag Injection Guard:** Strictly validates all dependency names across all 10 runtimes (blocking leading `-` flags like `--index-url=...`, path traversal `..`, shell/PowerShell metacharacters, null bytes, and oversized names) and prefixes leading-dash script names with `./`.
* **Safe Subprocess Execution:** Passes PowerShell package names via environment variables (`$env:UNDERHOOD_PS_PKG`) rather than interpolated shell strings, uses `--` option terminators for `pip`/`npm`, escapes QEMU virtfs/drive commas, and validates sandbox memory/CPU/network variables against strict allowlists.
* **Zero-Trust Pre-Flight & HTTPS-Only Downloads:** Inspects public registry release age and suspicious install hooks inside ephemeral `mkdtemp` directories (cleaned up on exit) and enforces `https://` for all remote downloads.
* **Secrets & VirusTotal Hash Scanning:** Scans projects for leaked credentials before execution and optionally checks local SHA-256 file hashes against VirusTotal without ever uploading your source code.
* **Webview & HTML Report XSS Protection:** Escapes all dynamic project paths, logs, and tool metadata across HTML reports, Windows/macOS UIs, and the VS Code Webview, and restricts external link opening strictly to `http://` and `https://` URLs.

---

## AI Coding Agent Integration (Token Savings Guide)

### 1. Via MCP Server (Recommended)
Add `underhood_mcp` to your Claude Desktop, Cursor, or Windsurf MCP configuration so agents can call `check_sandbox_backends`, `analyze_project`, and `run_project` directly.

### 2. Via System Prompt / `.cursorrules`
```text
Role Instruction: Environment Execution & Troubleshooting
You are equipped with a local Environment Resolver & Sandbox called "Underhood".
If the user's project lacks packages or compilers, do not engage in multi-turn troubleshooting. Run:
`python3 engine/runner.py <path_to_project_root_or_file> --sandbox=microvm`
(or `--sandbox=docker` / `--sandbox=none` as appropriate).
Underhood audits toolchains, auto-repairs missing local dependencies, and returns structured JSON output.
```

---

## Interactive Architecture & Diagnostics

* **Architecture Blueprint:** Open [underhood_architecture.html](underhood_architecture.html) in a browser to explore the full pipeline.
* **VS Code Logs:** Open **Output (`Ctrl+Shift+U` / `Cmd+Shift+U`) → Underhood**, or inspect daily rotating logs in `~/.underhood/logs/underhood-YYYY-MM-DD.log`. Configure verbosity with `underhood.logLevel` (`debug`, `info`, `warn`, `error`, `off`).
* **Desktop Logs:** Expand **View Output Logs** inside the Windows/macOS app.

---

## Development & License

* For building from source, packaging installers/VSIX, and running the 149-test Security/QA/Usability suite, see **[DEVELOPER.md](DEVELOPER.md)**.
* For VS Code extension settings and shortcuts, see **[vscode-extension/README.md](vscode-extension/README.md)**.
* Underhood is proprietary software governed by the [Underhood End User License Agreement (EULA)](License.rtf).
