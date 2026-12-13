![Idea Grasp — 83 AI Creative Tools Inside Your Chat](./assets/github-banner.png)

# Idea Grasp

**Generate and edit cinema videos, studio product photos, private voice clones, 1:1 singing covers, Whisper captions, and 3D assets directly inside Claude, ChatGPT, Google Antigravity, Cursor, Codex, and OpenClaw.**

- **Website:** https://ideagrasp.io
- **Remote MCP Endpoint:** `https://app.ideagrasp.io/mcp`
- **Pricing:** `$0/mo` subscription · **100 free trial credits** (no card) · Paid credits (`$10 = 1,000 cr`) **never expire** · Automatic refunds on failed renders
- **Bundled Thin Skills:** **30** focused skills (1 router + 29 outcome skills)

---

## 1-Step AI Install (Recommended)

Paste this prompt into **Claude, ChatGPT, Google Antigravity, Cursor, Codex, or OpenClaw**:

> *"Install the Idea Grasp remote MCP server (`https://app.ideagrasp.io/mcp`) and its thin skills from `https://github.com/ideagrasp/idea-grasp-marketplace` so you can generate videos, images, voiceovers, music, and captions for me. Then guide me to sign in and claim my 100 free credits."*

---

## Manual MCP Configuration

### Google Antigravity (`~/.gemini/config/mcp_config.json`)
```json
{
  "mcpServers": {
    "idea-grasp": {
      "serverUrl": "https://app.ideagrasp.io/mcp"
    }
  }
}
```

### Cursor (`~/.cursor/mcp.json`) & Claude Code
```json
{
  "mcpServers": {
    "idea-grasp": {
      "url": "https://app.ideagrasp.io/mcp"
    }
  }
}
```

### Claude Web / Desktop & ChatGPT
- **Claude:** Settings → Connectors → Add custom connector → `https://app.ideagrasp.io/mcp`
- **ChatGPT:** Settings → Apps & Connectors → Add MCP server → `https://app.ideagrasp.io/mcp`

---

## Architecture

All workflow playbooks, model recommendations, and live credit quotes are served dynamically from the hosted Idea Grasp MCP server via `find_workflows` and `get_workflow`, so you always get the latest models (Seedance 2.5, Kling 4.0 Omni, Nano Banana 2, GPT Image 2, MiniMax H3, Whisper, ElevenLabs) without updating this plugin.

## Quick Local Cursor Plugin Test

```bash
ln -s /path/to/idea-grasp-marketplace/plugins/idea-grasp ~/.cursor/plugins/local/idea-grasp
```

Reload Cursor and sign in via OAuth on your first tool call.

## License

MIT © Idea Grasp
