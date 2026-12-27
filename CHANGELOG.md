# Changelog

All notable changes to **Underhood** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.4.0] — 2026-12-27

### Added
- **Pluggable 3-Tier Sandbox & Hardware MicroVM Isolation (`engine/sandbox.py`):**
  - Unified isolation modes across CLI, Windows Desktop, macOS Desktop, VS Code Extension, and MCP Server: `none` (Workspace), `docker` (Hardened OCI Container), and `microvm` (Hardware-Virtualized MicroVM with dedicated guest Linux kernel).
  - Auto-detection and provider support for **Firecracker (KVM)**, **Kata Containers**, **libkrun / `krunvm`**, **Apple `container` CLI (Virtualization.framework)**, **Lima**, **Hyper-V WSL2 (`--no-drive-interop`)**, and **QEMU** (snapshot + virtfs).
  - Air-gapped **Offline Mode** (`UNDERHOOD_OFFLINE=1`) enforcing `--network=none` / QEMU `-nic none` and local-cache-only resolution.
  - Live backend readiness probe (`--check-sandbox` CLI flag and `check_sandbox_backends` MCP tool).
- **Architectural Obsidian UI/UX Redesign & Accessibility Polish:**
  - **Web Portal (`docs/index.html`, `docs/styles.css`):** Replaced Tailwind Play CDN, continuous WebGL shader, and purple-on-dark accents with crisp Vanilla CSS (`#080b10` / `#0e131b`, emerald `#34d399`, sky `#38bdf8`), skip-to-content link, responsive mobile navigation drawer, Interactive Sandbox & Isolation Simulator, and keyboard-accessible screenshot lightbox.
  - **VS Code Extension (`vscode-extension/src/panel.ts`):** Activity Bar 3-tier isolation radio picker (`role="radio"` / `aria-checked`), MicroVM hypervisor selector, Offline Mode toggle, live output log filter (`#logs-filter`), collapsible AI Hardware Advisor, sandbox isolation badges, and theme-native styling with zero purple fallbacks.
  - **HTML Audit Reports (`engine/runner.py`):** Modern Flexbox/Grid layout with 4px semantic status borders, live `#report-filter` table search, Copy Logs button, clean path wrapping, and print stylesheet.
  - **Desktop Apps (`src-csharp/`, `src-macos/`):** Quick Isolation Mode selector, MicroVM provider configuration, stop button, and Obsidian Emerald WiX installer branding (`build_wix_assets.ps1`).
- **Expanded Verification Suite (`tests/test_sandbox_microvm.py`, `tests/test_security_qa_usability.py`):**
  - Expanded from 64 to **149 passing tests** covering MicroVM/Docker execution plans, injection & XSS hardening, 11-project QA matrix, live MCP tool checks, live Node VM execution of compiled VS Code webviews, installer packaging parity, and cross-manifest version parity.

### Security
- **Package & CLI Flag Injection Guard (`is_safe_package_name`):** Blocks leading-dash flags (`--index-url=...`, `-e`), path traversal (`..`), shell/PowerShell metacharacters, null bytes, and oversized names across all 10 runtimes; prefixes leading-dash scripts with `./`.
- **Hardened Subprocess & Sandbox Execution:** Passes PowerShell package names via environment variables (`$env:UNDERHOOD_PS_PKG`), enforces `--` option terminators for `pip`/`npm`, escapes QEMU virtfs/drive commas, enforces HTTPS-only downloads, and validates `UNDERHOOD_SANDBOX_MEMORY`, `UNDERHOOD_SANDBOX_CPUS`, and `UNDERHOOD_SANDBOX_NET` against strict allowlists.
- **Webview & HTML Report XSS Protection:** Escapes all dynamic paths, logs, VirusTotal results, and dependency metadata; restricts external link opening strictly to `http://` and `https://`.

### Fixed
- **Windows Self-Extracting EXE Installer (`iexpress_installer.sed`, `install.bat`, `build_all.ps1`):** Replaced hardcoded developer paths with dynamic workspace-root substitution in `build_all.ps1`, bundled `sandbox.py` in both `iexpress_installer.sed` and `install.bat`, updated Windows Uninstall `DisplayVersion` to `0.4.0`, and added a hard build assertion verifying `dist\UnderhoodInstaller.exe` exists.
- **MCP Server SDK Compatibility (`mcp-server/underhood_mcp/__main__.py`):** Added dual compatibility for both `mcp` 1.x decorator APIs and `mcp` 2.x (`on_list_tools` / `on_call_tool` constructor callbacks), fixing startup crashes on `mcp>=2.0`.
- **Clean VSIX Packaging:** Added `repository` metadata to `package.json` and bundled `vscode-extension/LICENSE.txt` to eliminate `vsce` packaging warnings.
- **CI & Docs Accuracy:** Pinned macOS CI runner to `macos-15`, pruned GitHub Actions artifact retention, fixed CLI flag docs (`--export-manifest`, `--clean-sandbox`), aligned MCP tool parameter docs, fixed macOS bundle output path (`src-macos/dist/Underhood.app`), and synchronized `v0.4.0` across all manifests and pages.

---

## [0.3.0] — 2026-10-20

### Added
- **Multi-Runtime Self-Repairing Engine (10 Runtimes):** Python, Node.js, TypeScript (Bun), Go, Rust, .NET/C#, Ruby, PHP, PowerShell, and Lua with runtime stderr interception and automatic local dependency installation.
- **Anti-Dependency Confusion & Canonical Alias Map:** `is_local_module` workspace guardian and 40+ canonical import-to-package mappings (`PIL` → `Pillow`, `cv2` → `opencv-python`, `yaml` → `pyyaml`, etc.).
- **4-Layer Workspace Sandbox Hygiene:** Isolated `.underhood_libs`, `lua_modules`, `.underhood_gems`, and `.underhood_psmodules` with 1-click `--clean-sandbox`.
- **Reproducible Lockfile & Manifest Exporter:** `.underhood/underhood.lock.json` tracking and `--export-manifest` export to `requirements.txt`, `package.json`, `Gemfile`, and `composer.json`.
- **MCP Server & VS Code Extension v0.3.0:** Exposed `analyze_project`, `run_project`, `clean_sandbox`, and `export_manifest` for AI coding agents; added Windows/macOS native clients and 64 pytest tests.

---

## [0.2.0] — 2026-06-16

### Added
- **Pre-Execution Secrets & Credential Scanner:** Regex-based leak detection with redaction across source files and HTML scan reports.
- **Optional Security Settings:** Configurable VirusTotal hash scanning, Windows Defender integration, and scan toggles across desktop and VS Code clients.
- **Windows Installers & Portable Packaging:** WiX MSI installer, IExpress self-extracting EXE, and Portable ZIP pipeline.
