# Changelog

All notable changes to `FlicLabs/tellscreen-mcp` are documented in this file.

## [1.1.0] - 2026-12-18

Start recordings and get change lists free. Import external videos by link with Pro.

- `get_pricing` provides Pro terms and key setup.
- `convert_video_link` requires a scoped import key, approval and a request ID.
- `convert_local_video` accepts no arguments. Keep local paths out of chat and MCP.

## [1.0.0] - 2026-12-12

### Added
- Official MCP Registry `server.json` (`2025-12-11` schema) with `io.github.FlicLabs/tellscreen`, `<=100`-char description, PNG/SVG icons, and Streamable HTTP remote `https://tellscreen.com/mcp`.
- Multi-client plugin manifests for Claude Code (`.claude-plugin/`), Cursor (`.cursor-plugin/`), OpenAI Codex (`.codex-plugin/`), and Open Agent Plugins 1.0.0 (`plugin.json`, `mcp.json`, `.mcp.json`).
- `glama.json` ownership manifest, `skills/tellscreen/SKILL.md` documenting all 4 live verified tools, `assets/icon.png` + `assets/icon.svg`, and `SECURITY.md`.
- GitHub Actions CI (`validate.yml`) and Official MCP Registry OIDC publishing workflow (`publish-mcp-registry.yml`).
