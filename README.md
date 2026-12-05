# runthat releases

Downloads for [runthat](https://runthat.dev): C# scripts that run the same everywhere.

This repository holds release builds only. There is no source code here.

Get the latest version from [Releases](https://github.com/Principe92/runthat-releases/releases/latest) or from [runthat.dev/download](https://runthat.dev/download).

| File | What it is |
|---|---|
| `runthat-setup-<version>.exe` | Windows installer for the desktop editor, with the CLI included |
| `runthat-<version>-x86_64.AppImage` | Linux desktop editor, with the CLI included |
| `runthat-cli-<version>-win-x64.zip` | The command-line tool alone, Windows x64 |
| `runthat-cli-<version>-linux-x64.tar.gz` | The command-line tool alone, Linux x64 |
| `SHA256SUMS.txt` | SHA-256 checksums for every file above |

Check a download:

```
sha256sum -c SHA256SUMS.txt --ignore-missing        # Linux
Get-FileHash .\runthat-setup-0.1.0.exe -Algorithm SHA256   # Windows PowerShell
```

Use runthat from an AI agent. runthat has a built-in MCP server; in Claude Code:

```
claude mcp add runthat -- runthat mcp --folder .
```

Setup for Claude Desktop, VS Code, Cursor, Codex, Gemini CLI and other agents, and the runthat skill (`SKILL.md`): [runthat.dev/docs/agents](https://runthat.dev/docs/agents).

Questions: hello@runthat.dev. Security reports: security@runthat.dev.

runthat™
