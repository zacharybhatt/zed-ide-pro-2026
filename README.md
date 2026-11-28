<h1 align="center">Zed IDE Pro 2026 - AI Collaborative Code Editor for Windows 10/11</h1>

<p align="center"><i>Zed IDE Pro 2026 is a GPU-accelerated code editor with AI-assisted completion, multi-language project support, and real-time shared workspaces. This page covers requirements, configuration paths, CLI flags, shortcuts, and fixes for administrators and power users deploying it on Windows 10/11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0a7ea4?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Zed IDE Pro 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zacharybhatt.github.io/zed-ide-pro-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Zed IDE Pro 2026 installs as a native Windows application with a bundled CLI helper (`zed.exe`) and a system tray component for background collaboration sessions. The notes below are written for IT staff and senior developers who need to configure it deterministically rather than click through first-run wizards.

### What It Does

The editor runs a GPU-rendered text buffer and language servers in separate processes, accepts AI completion requests over HTTPS, and synchronizes shared workspaces through a relay connection. Offline editing works; AI and collaboration features require network access to the configured endpoints.

### Who It Is For

Teams standardizing on a single editor across Windows 10/11 workstations, developers working in polyglot repositories who want fast tree-sitter parsing, and administrators who need to lock down update channels, telemetry, and AI endpoints via policy.

### What Ships in the Build

The MSI installs the editor binary, the `zed` CLI, a language server supervisor, the default settings schema, and a per-user data directory created on first launch. Extensions and AI model packs are downloaded on demand unless pre-seeded through the offline bundle.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 22H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 2 cores, SSE4.2 | 4+ cores, AVX2 |
| RAM | 4 GB | 16 GB |
| GPU / display | DirectX 11, 1280x720 | DirectX 12, 1920x1080, 2 GB VRAM |
| Storage | 500 MB free | 2 GB free (SSD) for LSP indexes and model cache |
| Network | Optional (offline editing) | Bidirectional HTTPS to AI and collab endpoints |

## Key Features

* **AI Inline Completions** , inserts multi-line suggestions from the configured model provider with tab-to-accept and partial-accept keys.
* **Real-Time Shared Workspaces** , streams buffer edits and cursor positions to invited peers through a collab session host.
* **tree-sitter Parsing** , builds incremental syntax trees for 40+ languages without spawning external processes.
* **Language Server Supervisor** , launches, restarts, and health-checks LSP servers per project root.
* **Command Palette** , exposes every editor action and setting by fuzzy name via `Ctrl+Shift+P`.
* **Integrated Terminal** , hosts PowerShell, cmd, or WSL sessions in split panes with profile selection.
* **Multi-Cursor and Column Select** , edits repetitive structures across files with `Alt+Click` and box selection.
* **Policy-Aware Settings** , reads machine-wide overrides from `%PROGRAMDATA%` so admins can enforce endpoints and update channels.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Zed\settings.json` | Per-user editor, AI, and collaboration settings |
| `%APPDATA%\Zed\keymap.json` | User keymap overrides merged over defaults |
| `%LOCALAPPDATA%\Zed\logs\` | Rotating daily logs (`zed.log`, `lsp.log`, `collab.log`) |
| `%LOCALAPPDATA%\Zed\cache\languages\` | tree-sitter grammars and LSP index caches |
| `%PROGRAMDATA%\Zed\policy.json` | Machine-wide overrides enforced above user settings |
| `%USERPROFILE%\.zed\extensions\` | Installed extensions and downloaded model packs |

| Setting | Default | Notes |
|---------|---------|-------|
| `telemetry.enabled` | `false` | Set `true` only with signed-off data policy; policy can lock it |
| `update.channel` | `stable` | Values: `stable`, `beta`, `nightly`; `policy.json` can pin |
| `ai.provider.endpoint` | vendor relay | Point at an internal proxy for enterprise egress control |
| `autostart.tray` | `true` | Disable to prevent tray helper launch at logon |
| `log.level` | `info` | Raise to `debug` for support cases; increases log volume |
| `collab.relay` | vendor relay | Override for self-hosted relay deployments |
| `lsp.maxRestarts` | `3` | Per-server restart budget before the supervisor marks it failed |

## Backend Comparison

| Backend | Startup latency | Indexing memory | AI completion | Best for |
|---------|-----------------|-----------------|---------------|----------|
| tree-sitter + native LSP | ~120 ms | ~180 MB per 10k files | Supported | Default daily editing, polyglot repos |
| tree-sitter only (LSP off) | ~90 ms | ~110 MB per 10k files | Supported | Low-memory laptops, quick edits |
| External LSP over WSL | ~400 ms | ~260 MB per 10k files | Supported | Linux toolchain parity, cross-platform teams |
| Remote collab peer host | ~200 ms (joined side) | ~150 MB local | Disabled on guest | Pairing sessions, onboarding, code review |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Command palette | `Ctrl+Shift+P` |
| Quick open file | `Ctrl+P` |
| Toggle integrated terminal | `Ctrl+`` |
| Accept inline AI completion | `Tab` |
| Accept next word of completion | `Ctrl+Right` |
| Dismiss AI completion | `Esc` |
| Start shared workspace session | `Ctrl+Shift+S` |
| Toggle multi-cursor at selection | `Ctrl+Shift+L` |
| Find in project | `Ctrl+Shift+F` |
| Reload window (post-config change) | `Ctrl+Shift+F5` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--open` | path | Open a file or folder in a new or existing window |
| `--wait` | none | Block the shell until the editor window closes (useful for `git commit`) |
| `--user-data-dir` | path | Override `%APPDATA%\Zed` for isolated profiles |
| `--log-level` | `info`/`debug`/`trace` | Set log verbosity for this invocation only |
| `--disable-ai` | none | Start with AI completion and chat disabled |
| `--no-collab` | none | Disable the collaboration relay client |
| `--policy-dir` | path | Load machine policy from a custom directory |
| `--version` | none | Print the build string and exit |

```bash
zed --open . --log-level debug --user-data-dir "%TEMP%\zed-profile" --wait
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | File or path not found |
| 2 | Invalid flag or argument |
| 3 | Policy file failed to parse |
| 4 | User data directory locked by another instance |

## Troubleshooting

### Editor launches but AI completions never appear

Completions require a signed-in account or a configured internal endpoint. Verify egress first.
1. Open the Command Palette and run `Zed: Show AI Status`.
2. Confirm `ai.provider.endpoint` in `settings.json` matches your approved proxy URL.
3. Check `%LOCALAPPDATA%\Zed\logs\ai.log` for TLS or 407 proxy errors.
4. If behind an authenticated proxy, set `HTTPS_PROXY` in the user environment and restart.
5. Re-run `Zed: Show AI Status`; a healthy state lists model names and token budgets.

### Shared workspace peers see stale buffers

Collab sessions fall back to cached state when the relay connection drops, so guests can appear frozen.
1. Check the status bar relay indicator; a red dot means the session left the relay.
2. Verify `collab.relay` in `settings.json` matches the host your team uses.
3. On the host, run `Zed: Restart Collaboration Session` from the palette.
4. Ask guests to leave and rejoin the room; stale guest buffers do not auto-resync.
5. Inspect `%LOCALAPPDATA%\Zed\logs\collab.log` for `relay_disconnect` entries with timestamps.

### `zed --wait` returns immediately from PowerShell

PowerShell subprocess handling detaches the helper process, so `--wait` cannot block.
1. Use `Start-Process -Wait zed.exe -ArgumentList '--open','.', '--wait'`.
2. Or invoke from cmd.exe where `--wait` behaves synchronously.
3. If scripting git hooks, prefer the full path to `zed.exe` over the shim.
4. Confirm exit code 0 before running follow-on steps.

### High memory after opening a large monorepo

Language servers and tree-sitter grammars multiply per project root. Indexing memory scales with file count.
1. Set `lsp.maxRestarts` to `1` and disable servers you do not need in project settings.
2. Use `--disable-ai` during bulk index rebuilds to free memory for LSP.
3. Delete `%LOCALAPPDATA%\Zed\cache\languages\` and let indexes rebuild once.
4. Split the repo into multiple workspaces so one process does not hold every grammar.

## FAQ

### Does Zed IDE Pro 2026 support remote development over SSH?

Yes, the editor can attach to a remote Linux host and run language servers there while the UI stays local. Configure the host under `remote.hosts` in settings; the relay and AI features remain client side unless proxied.

### Can administrators pin the update channel across the fleet?

Yes. Write `update.channel` into `%PROGRAMDATA%\Zed\policy.json`; policy overrides user settings and cannot be edited from the UI. Locking to `stable` prevents beta prompts while still permitting security patches.

### What happens to shared workspaces when the host disconnects?

The session pauses and guests see the last synced buffer, but edits made after disconnect are not automatically merged. The host can resume on reconnect; guests should rejoin after a long drop to pick up the host's authoritative state.

## Notes

Zed IDE Pro 2026 and related marks are the property of their respective owners. Microsoft, Windows, and PowerShell are trademarks of Microsoft Corporation. Settings, paths, and behavior described here reflect the shipping 2026 build and may change with policy or version.