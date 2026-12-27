# Underhood v0.4.0 — Hardware MicroVM Isolation & Architectural Obsidian Redesign

**Release Date:** December 27, 2026  
**Status:** Stable Release  
**Version:** `v0.4.0`  

---

## Executive Overview

Underhood `v0.4.0` introduces **Hardware-Virtualized MicroVM Isolation** alongside hardened Docker containers, delivers a full **Architectural Obsidian UI/UX Redesign** across the VS Code extension, HTML audit reports, and web portal, hardens all 10 runtime executors against CLI flag injection and XSS threats, fixes Windows self-extracting `.exe` installer packaging, and adds dual `mcp` 1.x / 2.x SDK compatibility.

---

## New in v0.4.0 — Screenshots

### VS Code Extension (`underhood-0.4.0.vsix`) — MicroVM Switcher, Live Pipeline & Log Filter
![Underhood v0.4.0 VS Code Extension — Activity Bar MicroVM Switcher and Obsidian Output Panel](https://raw.githubusercontent.com/aomerow1-del/underhood-releases/main/vscode_preview.png)

### Architectural Obsidian Web Portal & Interactive Sandbox Simulator
| Obsidian Web Portal (`v0.4.0`) | Interactive Sandbox & Isolation Simulator |
| :---: | :---: |
| ![Underhood v0.4.0 Web Portal Hero](https://raw.githubusercontent.com/aomerow1-del/underhood-releases/main/screenshots/v0.4.0-portal-hero.png) | ![Underhood v0.4.0 Interactive Sandbox Simulator](https://raw.githubusercontent.com/aomerow1-del/underhood-releases/main/screenshots/v0.4.0-sandbox-simulator.png) |

### Generated HTML Pre-Flight & Sandbox Audit Report & Mobile Responsive View
| Generated HTML Audit Report | Mobile Responsive Drawer (`390px`) |
| :---: | :---: |
| ![Underhood v0.4.0 Generated HTML Audit Report](https://raw.githubusercontent.com/aomerow1-del/underhood-releases/main/screenshots/v0.4.0-html-audit-report.png) | ![Underhood v0.4.0 Mobile Responsive Navigation](https://raw.githubusercontent.com/aomerow1-del/underhood-releases/main/screenshots/v0.4.0-mobile-responsive.png) |

---

## Changelog (`v0.3.0` → `v0.4.0`)

### Added
- **Pluggable 3-Tier Sandbox & Hardware MicroVM Isolation (`engine/sandbox.py`):**
  - Unified isolation modes across CLI, Windows Desktop, macOS Desktop, VS Code Extension, and MCP Server: `none` (Workspace), `docker` (Hardened OCI Container), and `microvm` (Hardware-Virtualized MicroVM with dedicated guest Linux kernel).
  - Auto-detection and provider support for **Firecracker (KVM)**, **Kata Containers**, **libkrun / `krunvm`**, **Apple `container` CLI (Virtualization.framework)**, **Lima**, **Hyper-V WSL2 (`--no-drive-interop`)**, and **QEMU** (snapshot + virtfs).
  - Air-gapped **Offline Mode** (`UNDERHOOD_OFFLINE=1`) enforcing `--network=none` / QEMU `-nic none` and local-cache-only resolution.
  - Live backend readiness probe (`--check-sandbox` CLI flag and `check_sandbox_backends` MCP tool).
- **Architectural Obsidian UI/UX Redesign & Accessibility Polish:**
  - **Web Portal (`docs/index.html`, `docs/styles.css`):** Replaced Tailwind Play CDN, continuous WebGL shader, and purple-on-dark accents with crisp architectural Vanilla CSS (`#080b10` / `#0e131b`, emerald `#34d399`, sky `#38bdf8`), skip-to-content link, responsive mobile drawer, Interactive Sandbox & Isolation Simulator, and keyboard-accessible screenshot lightbox.
  - **VS Code Extension (`vscode-extension/src/panel.ts`):** Activity Bar 3-tier isolation radio picker (`role="radio"` / `aria-checked`), MicroVM hypervisor selector, Offline Mode toggle, live output log filter (`#logs-filter`), collapsible AI Hardware Advisor, sandbox isolation badges, and theme-native styling with zero purple fallbacks.
  - **HTML Audit Reports (`engine/runner.py`):** Modern Flexbox/Grid layout with 4px semantic status borders, live `#report-filter` table search, Copy Logs button, clean multi-line path wrapping, and print stylesheet.
  - **Desktop Apps (`src-csharp/`, `src-macos/`):** Quick Isolation Mode selector, MicroVM provider configuration, stop button, and Obsidian Emerald WiX installer branding (`build_wix_assets.ps1`).
- **Expanded Verification Suite:** Expanded from 64 to **149 passing pytest tests** covering MicroVM/Docker execution plans, injection & XSS hardening, 11-project QA matrix, live MCP tools, live Node VM execution of compiled VS Code webviews, installer packaging parity, and cross-manifest version parity.

### Security
- **Package & CLI Flag Injection Guard (`is_safe_package_name`):** Blocks leading-dash flags (`--index-url=...`, `-e`), path traversal (`..`), shell/PowerShell metacharacters, null bytes, and oversized names across all 10 runtimes; prefixes leading-dash scripts with `./`.
- **Hardened Subprocess & Sandbox Execution:** Passes PowerShell package names via environment variables (`$env:UNDERHOOD_PS_PKG`), enforces `--` option terminators for `pip`/`npm`, escapes QEMU virtfs/drive commas, enforces HTTPS-only downloads, and validates `UNDERHOOD_SANDBOX_MEMORY`, `UNDERHOOD_SANDBOX_CPUS`, and `UNDERHOOD_SANDBOX_NET` against strict allowlists.
- **Webview & HTML Report XSS Protection:** Escapes all dynamic paths, logs, VirusTotal results, and dependency metadata; restricts external link opening strictly to `http://` and `https://`.

### Fixed
- **Windows Self-Extracting EXE Installer (`iexpress_installer.sed`, `install.bat`, `build_all.ps1`):** Replaced hardcoded developer paths with dynamic workspace-root substitution and CRLF ASCII rendering in `build_all.ps1`, switched to synchronous `Start-Process -Wait` for GUI-subsystem `iexpress.exe`, bundled `sandbox.py` in both `iexpress_installer.sed` and `install.bat`, updated Windows Uninstall `DisplayVersion` to `0.4.0`, and enforced hard build verification for `dist\UnderhoodInstaller.exe`.
- **MCP Server SDK Compatibility (`mcp-server/underhood_mcp/__main__.py`):** Added dual compatibility for both `mcp` 1.x decorator APIs and `mcp` 2.x (`on_list_tools` / `on_call_tool` constructor callbacks), fixing startup crashes on `mcp>=2.0`.
- **Clean VSIX Packaging:** Added `repository` metadata to `package.json` and bundled `vscode-extension/LICENSE.txt` to eliminate `vsce` packaging warnings.
- **CI & Docs Accuracy:** Pinned macOS CI runner to `macos-15`, pruned GitHub Actions artifact retention, fixed CLI flag docs (`--export-manifest`, `--clean-sandbox`), aligned MCP tool parameter docs, fixed macOS bundle output path (`src-macos/dist/Underhood.app`), and synchronized `v0.4.0` across all manifests and pages.

---

## Distribution Artifacts

| Artifact | Platform | Description |
|---|---|---|
| `UnderhoodInstaller.msi` | Windows 10/11 (64-bit) | Native WiX MSI Installer (per-user, no admin required) |
| `UnderhoodInstaller.exe` | Windows 10/11 (64-bit) | Self-extracting IExpress EXE Installer (includes `sandbox.py`) |
| `Underhood-Portable.zip` | Windows 10/11 (64-bit) | Portable Desktop App + Sidecar + Engine + VSIX |
| `Underhood-macOS.zip` | macOS 13+ (Apple Silicon / Intel) | Native SwiftUI `Underhood.app` Bundle |
| `underhood-0.4.0.vsix` | VS Code / Cursor / Windsurf | Obfuscated Extension VSIX (`v0.4.0`, 0 `vsce` warnings) |
| `SHA256SUMS.txt` | All | SHA-256 verification checksums for all release artifacts |
