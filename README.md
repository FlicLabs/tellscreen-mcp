# Tellscreen — Screen Recordings to Actionable AI Change Lists MCP

[![FlicLabs/tellscreen-mcp MCP server](https://glama.ai/mcp/servers/FlicLabs/tellscreen-mcp/badges/score.svg)](https://glama.ai/mcp/servers/FlicLabs/tellscreen-mcp) [![skills.sh](https://img.shields.io/badge/skills.sh-tellscreen--mcp-111827)](https://skills.sh/fliclabs/tellscreen-mcp) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.FlicLabs%2Ftellscreen-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=tellscreen) [![Validate Manifests & Skills](https://github.com/FlicLabs/tellscreen-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/tellscreen-mcp/actions/workflows/validate.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Zero-auth Streamable HTTP MCP server for Tellscreen (tellscreen v1.0.0, 4 live tools): convert remote video links or local .mp4/.mov/.webm screen recordings into numbered change lists with spoken words, on-screen locations, verification checks, and timestamped screenshots—or open a browser recording link for a user to show a bug or UI review.

- **Remote MCP Endpoint:** `https://tellscreen.com/mcp`
- **Live Server Info:** `tellscreen` `v1.0.0` (4 verified live tools)
- **Official MCP Registry:** `io.github.FlicLabs/tellscreen`
- **Website & Documentation:** [https://tellscreen.com](https://tellscreen.com)
- **Privacy & Security:** [https://tellscreen.com/privacy](https://tellscreen.com/privacy) · [SECURITY.md](./SECURITY.md)

---

## Install as a Plugin or Agent Skill

### Claude Code Plugin Marketplace (MCP Server + Skill)
```text
/plugin install tellscreen --marketplace FlicLabs/tellscreen-mcp
```
Or add the marketplace first:
```text
/plugin marketplace add FlicLabs/tellscreen-mcp
/plugin install tellscreen@tellscreen
```

### Universal Agent Skills CLI (`npx skills`)
Works across Claude Code, Codex, Cursor, Windsurf, OpenClaw, OpenCode, Antigravity, and other Agent Skills clients:
```bash
npx skills add FlicLabs/tellscreen-mcp
```

### Validated Multi-Client Manifests Included
- **Official MCP Registry & Glama:** `server.json` (`io.github.FlicLabs/tellscreen`) + `glama.json`
- **Claude Code:** `.claude-plugin/marketplace.json` + `.claude-plugin/plugin.json` + `.mcp.json`
- **OpenAI Codex:** `.codex-plugin/plugin.json` + `.mcp.json`
- **Cursor:** `.cursor-plugin/marketplace.json` + `.cursor-plugin/plugin.json` + `mcp.json`
- **Open Agent Plugins 1.0.0:** `plugin.json` + `mcp.json` + `skills/tellscreen/SKILL.md`

---

## Connect the Remote MCP Server (All Clients)

> **Zero-Auth:** No API key or account signup is required to connect and call tools.

### Claude Code
```bash
claude mcp add --transport http tellscreen https://tellscreen.com/mcp
```

### Claude Desktop
1. Open **Settings → Connectors → Add custom connector** and enter `https://tellscreen.com/mcp`.
2. Or add via `mcp-remote` in `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "tellscreen": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tellscreen.com/mcp"]
    }
  }
}
```

### OpenAI Codex
```bash
codex mcp add tellscreen --url https://tellscreen.com/mcp
```
Or add to `~/.codex/config.toml`:
```toml
[mcp_servers.tellscreen]
url = "https://tellscreen.com/mcp"
```

### Cursor
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20Tellscreen%20MCP-111827)](https://cursor.com/en/install-mcp?name=tellscreen&config=eyJ1cmwiOiAiaHR0cHM6Ly90ZWxsc2NyZWVuLmNvbS9tY3AifQ%3D%3D)

Or add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "tellscreen": {
      "url": "https://tellscreen.com/mcp"
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "tellscreen": {
      "serverUrl": "https://tellscreen.com/mcp"
    }
  }
}
```

### Cline
Add to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "tellscreen": {
      "type": "streamableHttp",
      "url": "https://tellscreen.com/mcp",
      "disabled": false
    }
  }
}
```

### Roo Code
Add to `.roo/mcp.json` or `mcp_settings.json`:
```json
{
  "mcpServers": {
    "tellscreen": {
      "type": "streamable-http",
      "url": "https://tellscreen.com/mcp"
    }
  }
}
```

### OpenCode
Add to `opencode.json`:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "tellscreen": {
      "type": "remote",
      "url": "https://tellscreen.com/mcp",
      "enabled": true
    }
  }
}
```

### OpenClaw
Add to `~/.openclaw/openclaw.json`:
```json
{
  "mcp": {
    "servers": {
      "tellscreen": {
        "url": "https://tellscreen.com/mcp",
        "transport": "streamable-http"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20Tellscreen%20MCP-007ACC)](https://vscode.dev/redirect/mcp/install?name=tellscreen&config=%7B%22name%22%3A%20%22tellscreen%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//tellscreen.com/mcp%22%7D)

Or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "tellscreen": {
      "type": "http",
      "url": "https://tellscreen.com/mcp"
    }
  }
}
```

### Zed
Add to Zed `settings.json`:
```json
{
  "context_servers": {
    "tellscreen": {
      "url": "https://tellscreen.com/mcp"
    }
  }
}
```

### Antigravity
Add to `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "tellscreen": {
      "url": "https://tellscreen.com/mcp"
    }
  }
}
```


---

## Verified Live MCP Tools (4 Tools)

Documented directly from live `POST https://tellscreen.com/mcp` JSON-RPC `tools/list` (`tellscreen` v1.0.0):

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `convert_video_link` | `url`*, `title` | Use when the user gives you a link to a video (a screen recording, product walkthrough, bug repro or design review: an .mp4/.mov/.webm URL, or a public Google Drive or Dropbox link) and… |
| `convert_local_video` | `path`* | Use when the user gives you a video FILE on their computer (a screen recording .mov/.mp4/.webm, a Loom or QuickTime download) that you cannot watch. This server cannot read local files, so… |
| `record_screen` | *(none)* | Use when the user wants to show you something instead of typing it ("let me show you", "watch this", a bug they can reproduce, a design or product review). Returns a recording link for the… |
| `get_change_list` | `job`, `video_url` | Collect the result of record_screen or convert_video_link by job id. Waits up to 50 seconds; call it again while it says it is still working. Also accepts a tellscreen.com/v/ link to fetch… |

---

## Machine Discovery Endpoints

| Standard | Live URL |
| --- | --- |
| Streamable HTTP MCP Endpoint | [`https://tellscreen.com/mcp`](https://tellscreen.com/mcp) |
| MCP Discovery Manifest | [`https://tellscreen.com/.well-known/mcp.json`](https://tellscreen.com/.well-known/mcp.json) |
| MCP Server Card | [`https://tellscreen.com/.well-known/mcp/server-card.json`](https://tellscreen.com/.well-known/mcp/server-card.json) |
| LLM Documentation | [`https://tellscreen.com/llms.txt`](https://tellscreen.com/llms.txt) |

---

## Security, Privacy & License

- **Security:** See [SECURITY.md](./SECURITY.md) for responsible disclosure and architecture details.
- **Privacy:** [https://tellscreen.com/privacy](https://tellscreen.com/privacy)
- **Changelog:** See [CHANGELOG.md](./CHANGELOG.md)
- **License:** [MIT](./LICENSE)
