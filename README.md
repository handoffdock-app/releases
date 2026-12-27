# HandoffDock for macOS

Official signed and notarized macOS releases for [HandoffDock](https://handoffdock.com/): visual multi-model AI workflows with parallel workers, targeted review loops, local folders, and MCP tools.

- **Download:** [handoffdock.com/download](https://handoffdock.com/download) or [Latest GitHub Release](https://github.com/handoffdock-app/releases/releases/latest)
- **Web version:** [handoffdock.com](https://handoffdock.com/)
- **Requirements:** macOS 13.5+ on Apple Silicon (Intel Macs are not supported yet)
- **License:** Free for personal use

## Install

1. Download `HandoffDock-<version>-arm64.dmg` from the [latest release](https://github.com/handoffdock-app/releases/releases/latest).
2. Open the DMG and drag **HandoffDock.app** into **Applications**.
3. Launch HandoffDock from Applications.

## Local-first privacy

The macOS desktop app runs a local server on `127.0.0.1` with no account, no cloud backend, and no telemetry.

**Stays on your Mac:**
- Workflows, SQLite run history, and memory in `~/Library/Application Support/HandoffDock/`
- Project folders, file versions, PDFs, and local knowledge search index
- API keys, local MCP configs, and offline runs with Ollama

**Leaves only when you run:**
- Direct requests from your Mac to the AI providers you configure (OpenRouter, Claude, Gemini, OpenAI, or none with Ollama)
- Calls to external MCP servers you explicitly connect
- Public release checks directly against this GitHub Releases repository (`HandoffDock -> Check for Updates...`)

## Verify download

Every release is signed with a Developer ID certificate and notarized by Apple. You can verify the installer checksum against the SHA-256 digest listed on the release page:

```bash
shasum -a 256 ~/Downloads/HandoffDock-<version>-arm64.dmg
