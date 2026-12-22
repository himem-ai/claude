# HiMem — Claude Connector

Persistent memory for Claude. Every session automatically loads your project context.

## Setup — Claude Code / Cursor

1. Get your API key at himem.ai
2. Add to your MCP config:

{
  "mcpServers": {
    "himem": {
      "type": "http",
      "url": "https://mcp.himem.ai/mcp",
      "headers": {
        "X-Himem-Key": "hm_live_..."
      }
    }
  }
}

3. Restart the app

`"type": "http"` is required: Claude Code skips a server that has a `url` but no `type`.

This repo also includes a `.mcp.json` for Claude Code. To use it, set `HIMEM_KEY`
to your API key before starting `claude` here, then approve the server when asked.

## Setup — Claude.ai (coming soon)
Native OAuth connection is in development.
Use the browser extension in the meantime.

## How it works

Claude connects to `mcp.himem.ai/mcp` and gets access to these tools:

- `load_context` — loads your project memory at session start
- `save_context` — saves decisions and progress
- `remember` / `recall` — persistent key/value memory
- `search` — semantic search over conversation history
- `get_threads` — open and resolved threads
- `status` — connection and plan details
