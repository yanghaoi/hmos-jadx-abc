# hmos-jadx-abc

HarmonyOS (ArkTS / ABC) decompiler & security audit tool with an MCP server — release repository for **jadx-abc** (`ohos-decompiler`).

作者：[yanghaoi](https://github.com/yanghaoi)

## Features

- **ABC bytecode decompilation** — translates ArkTS `.abc` bytecode into readable pseudo-Java, preserving imports, decorators, async structure and annotations
- **One-click package loading** — drop `.hap` / `.app` / `.har` / `.abc`; auto-extracts embedded HAP/HSP, parses `module.json` / `pack.info` / `resources.index`
- **App info & signature** — bundleName, version, vendor, debug flag, API version, MD5, sub-HAP structure; HarmonyOS signing block / certificate chain / SHA-256 fingerprint
- **Security audit** — 6 categories / 30 checks aligned with common penetration-test report templates, 6-level rating (High/Medium/Low/Tip/Safe/N/A), skippable with `.har` SDK mode
- **Offline AI export** — `jadx.bat --ai-export -d out app.hap` writes sources + text index + app facts + generated `AGENTS.md` (supports `recon` / `consolidated` modes)
- **MCP / HTTP server** — 32 static HTTP routes / 33 MCP tools, multi-instance port auto-allocation
- **Headless CLI** — batch decompile or headless MCP service for scripts / CI
- **Binary viewer** — hex + ASCII dual column, absolute offset, ASCII string search
- **Bytecode view** — instruction & IR disassembly tab

English docs: [docs/README.md](docs/README.md) · MCP bridge: [docs/MCP-README.md](docs/MCP-README.md) · Agent skill: [docs/SKILL.md](docs/SKILL.md)

## Download

Releases contain the complete ready-to-run package (`jadx-abc.zip`): Windows launcher `jadx-abc-gui.exe`, `bin/` scripts, `lib/jadx-abc-all.jar`, `mcp/` bridge + screenshots, docs and license.

1. Download `jadx-abc.zip` from [Releases](https://github.com/yanghaoi/hmos-jadx-abc/releases)
2. Extract and run `jadx-abc-gui.exe` (or `bin/jadx-gui.bat <file>`)
3. For MCP: `pip install -r mcp/requirements.txt` and point your MCP client at `mcp/harmony_mcp_server.py`

Requirements: JDK 17+ for the GUI/CLI, Python 3.10+ for the MCP bridge.

## Repository layout

```
README.md              this file
LICENSE                Apache License 2.0
docs/                  tool documentation, MCP readme, SKILL.md, screenshots
```

Binary artifacts live in GitHub Releases, not in git history.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
