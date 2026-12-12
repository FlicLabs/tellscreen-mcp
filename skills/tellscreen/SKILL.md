---
name: tellscreen
description: >-
  Zero-auth Streamable HTTP MCP server for Tellscreen (tellscreen v1.0.0, 4 live tools): convert remote video links or local .mp4/.mov/.webm screen recordings into numbered change lists with spoken words, on-screen locations, verification checks, and timestamped screenshots—or open a browser recording link for a user to show a bug or UI review.
license: MIT
compatibility: Streamable HTTP MCP client (https://tellscreen.com/mcp)
metadata:
  author: FlicLabs / Tellscreen
  version: "1.0.0"
  homepage: https://tellscreen.com
  repository: https://github.com/FlicLabs/tellscreen-mcp
---

# Tellscreen MCP Server (`tellscreen` v1.0.0)

Use this skill whenever the user needs capabilities provided by **Tellscreen** via its live Streamable HTTP Model Context Protocol (MCP) server.

## 1. Connect the Remote MCP Server

- **Streamable HTTP Endpoint:** `https://tellscreen.com/mcp`
- **Website / Docs:** https://tellscreen.com
- **Official MCP Registry ID:** `io.github.FlicLabs/tellscreen`

Authentication: **Zero-auth** (no API key or account required).

```bash
claude mcp add --transport http tellscreen https://tellscreen.com/mcp
```

## 2. Live MCP Tools (4 Verified Tools)

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `convert_video_link` | `url`*, `title` | Use when the user gives you a link to a video (a screen recording, product walkthrough, bug repro or design review: an .mp4/.mov/.webm URL, or a public Google Drive or Dropbox… |
| `convert_local_video` | `path`* | Use when the user gives you a video FILE on their computer (a screen recording .mov/.mp4/.webm, a Loom or QuickTime download) that you cannot watch. This server cannot read local… |
| `record_screen` | *(none)* | Use when the user wants to show you something instead of typing it ("let me show you", "watch this", a bug they can reproduce, a design or product review). Returns a recording… |
| `get_change_list` | `job`, `video_url` | Collect the result of record_screen or convert_video_link by job id. Waits up to 50 seconds; call it again while it says it is still working. Also accepts a tellscreen.com/v/… |

## 3. Recommended Workflows

1. Open a Tellscreen recording link so I can show you a UI bug on my screen and turn it into a change list.
2. Convert this screen recording video URL into a numbered change list with screenshots of each moment.
3. Generate a one-time Tellscreen upload link for my local QuickTime walkthrough video and poll its change list.

## 4. Guardrails

- Call the live MCP tools directly rather than guessing or fabricating responses.
- Verify required parameters against the live tool schema before invoking state-changing tools.
- For full endpoint details and privacy/security terms, consult https://tellscreen.com/llms.txt and https://tellscreen.com/privacy.
