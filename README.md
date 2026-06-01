# HiMem — Claude Connector

Persistent memory for Claude. Every session automatically loads your project context.

## Setup

1. Get your API key at [himem.ai](https://himem.ai)
2. Open Claude → Settings → Integrations → Add integration
3. Enter:
   - **Name:** HiMem
   - **MCP Server URL:** `https://mcp.himem.ai`
4. Save

That's it. Every new Claude session now has your memory.

## How it works

Claude connects to `mcp.himem.ai` and gets access to these tools:

- `load_context` — loads your project memory at session start
- `save_context` — saves decisions and progress
- `remember` / `recall` — persistent key/value memory
- `search` — semantic search over conversation history
- `get_threads` — open and resolved threads
- `status` — connection and plan details

## No API key needed in Claude

The connector authenticates automatically via the server.
Your `hm_live_...` key is only needed in the extension and PWA.
