# Underhood — Developer & Testing Guide

This document contains development, building, testing, and packaging workflows for Underhood across Python, C# (Windows), SwiftUI (macOS), VS Code Extension (TypeScript/Webpack), and MCP Server.

---

## Repository Structure

```text
Underhood/
├── engine/                       # Core Python engine
│   ├── analyzer.py               # Universal project detection (16+ layouts), tool audit, Zero-Trust pre-flight
│   ├── runner.py                 # Self-repairing multi-runtime executor, secrets/malware scanner, HTML reports
│   └── sandbox.py                # Pluggable Docker & MicroVM isolation engine (Firecracker/Kata/krun/WSL2/Lima/Apple/QEMU)
├── mcp-server/                   # Model Context Protocol server exposing analyze_project, run_project, check_sandbox_backends
├── src-csharp/                   # Windows native desktop app (C# WinForms)
├── src-macos/                    # macOS native desktop app (Swift / SwiftUI)
├── vscode-extension/             # VS Code Extension (TypeScript + Webpack + Webview Panel/Sidebar)
├── docs/                         # Marketing / documentation preview site & screenshots
└── tests/                        # Unit, integration, MicroVM sandbox, security, QA & usability test suites (149 tests)
```

---

## Prerequisites

* **All platforms:** Python 3.10+ (`pytest`, `mcp`), Node.js 18+ (`npm`)
* **Windows packaging:** Visual Studio 2022 (`csc.exe` / MSBuild), PyInstaller, WiX Toolset
* **macOS packaging:** Xcode / Command Line Tools (`swiftc`), PyInstaller

---

## 1. Running the Full Verification Suite

### Python Engine, Sandbox, Security, QA & Usability Tests (149 tests)
```bash
# Run the complete pytest suite (unit, integration, Docker/MicroVM sandbox, security, QA, MCP & VS Code live VM checks)
python3 -m pytest tests/ -v

# Run the quick zero-trust analyzer sanity test
python3 tests/test_analyzer_quick.py
```

Individual suites:
* `tests/integration_test.py` — End-to-end self-repair & security smoke tests
* `tests/test_runner_unit.py` — Multi-runtime dependency extraction, lockfiles, VirusTotal, LLM connectors
* `tests/test_sandbox_microvm.py` — Docker & MicroVM provider probes, hardened execution plans, CLI `--check-sandbox`
* `tests/test_security_qa_usability.py` — Injection/XSS/URI hardening, 11-project QA matrix, CLI edge cases, live MCP tools, live Node VM execution of compiled VS Code Webview scripts, and release/version parity checks

### VS Code Extension Compile, Bundle & VSIX Verification
```bash
cd vscode-extension
npm install
npm run compile   # Strict TypeScript check -> out/*.js
npm run build     # Production Webpack bundle -> out/extension.js
npx @vscode/vsce ls --no-dependencies  # Verify VSIX manifest
npm run package   # Build underhood-0.4.0.vsix
```

*(Run `npm run compile` before `npm run build` so both individual compiled modules and the Webpack production bundle are up to date.)*

---

## 2. Building Desktop Apps & Installers

### Windows Desktop App & Installers
```powershell
powershell -ExecutionPolicy Bypass -File .\build_all.ps1
```
Outputs under `dist/`:
* `dist\Underhood-Portable.zip`
* `dist\UnderhoodInstaller.msi`
* `dist\UnderhoodInstaller.exe`

*(PyInstaller bundles `engine/analyzer.py`, `engine/runner.py`, and `engine/sandbox.py` via `runner.spec`.)*

### macOS Native SwiftUI App
```bash
cd src-macos
chmod +x build_macos.sh
./build_macos.sh
```
Outputs `src-macos/dist/Underhood.app` with bundled `engine/sandbox.py`, `engine/runner.py`, and `engine/analyzer.py`.

---

## 3. Running the MCP Server Locally

```bash
cd mcp-server
pip install -e .
python3 -m underhood_mcp
```

Verify sandbox detection from the CLI:
```bash
python3 engine/runner.py --check-sandbox
```
