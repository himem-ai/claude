# HiMem for Claude

HiMem is an MCP memory server. It gives your AI tools to save and load memory for your projects, so context carries over from one chat to the next.

Server URL:

```
https://mcp.himem.ai/mcp
```

You also need your HiMem key, which starts with `hm_` and comes in your welcome email. Get one at [himem.ai](https://himem.ai).

## Status

| Client | Status |
|---|---|
| Claude | Working |
| Cursor | Being retested on the current server |

## Connect Claude

1. In Claude, open **Customize**, then **Connectors**.
2. Choose **Add custom connector**, name it HiMem, and enter `https://mcp.himem.ai/mcp`, including `/mcp`.
3. Click **Connect**. A HiMem page opens. Paste your key and choose **Allow**.
4. In a new chat, ask: "Check my HiMem status." Claude should answer with your plan.

On Claude Team and Enterprise, an owner adds the connector for the organization first. Each person then connects with their own key.

### Claude Code

Add this to your MCP config, then restart Claude Code:

```json
{
  "mcpServers": {
    "himem": {
      "type": "http",
      "url": "https://mcp.himem.ai/mcp",
      "headers": {
        "X-Himem-Key": "${HIMEM_KEY}"
      }
    }
  }
}
```

`"type": "http"` is required: Claude Code skips a server that has a `url` but no `type`.

This repo includes that config as `.mcp.json`. Set `HIMEM_KEY` to your key before you start `claude` in this folder, then approve the server when asked. Don't paste the key into a file you commit.

## Connect Cursor

Cursor worked with our earlier server, and we're retesting it on the current one. Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "himem": {
      "url": "https://mcp.himem.ai/mcp"
    }
  }
}
```

Cursor should open the HiMem sign-in page. If it doesn't, send your key as a header instead, with `HIMEM_KEY` set in your environment:

```json
{
  "mcpServers": {
    "himem": {
      "url": "https://mcp.himem.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${env:HIMEM_KEY}"
      }
    }
  }
}
```

## Other clients

| Setting | Value |
|---|---|
| URL | `https://mcp.himem.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with PKCE. Clients register themselves, so there's no client ID to enter. |
| Or a header | `Authorization: Bearer hm_live_...` or `X-Himem-Key: hm_live_...` |

## How saving works

HiMem doesn't record in the background. Being connected gives your AI the memory tools, and something is saved only when the AI uses one of them.

HiMem asks the AI to load context at the start and save important decisions, but the AI decides when. To make it dependable, say so directly:

- At the start: "Load my HiMem context for project shop."
- During: "Remember in HiMem that we deploy on Fridays."
- At the end: "Save this session to HiMem, project shop."

You can also add this to your instructions in Claude:

```
Use HiMem for memory. My project is "shop".
At the start of a chat, call load_context with that project.
When we make a decision, save it with remember.
Before we finish, call save_session with that project.
```

## Tools

| Tool | What it does |
|---|---|
| `load_context` | Loads the project summary and recent messages. |
| `save_context` | Saves a summary of the project. |
| `save_session` | Saves messages to the project history and updates its threads. |
| `remember` | Saves one fact under a name. |
| `recall` | Gets a fact back by name. |
| `list_memories` | Lists the names saved in a project. |
| `forget` | Deletes a saved item by name. |
| `search` | Searches saved sessions by meaning. |
| `get_threads` | Lists open and resolved threads. |
| `resolve_thread` | Marks a thread as resolved. |
| `status` | Shows your plan and connection. |

Each project has its own memory. Name the project when you ask your AI to load or save. If you don't, HiMem uses one called `default`.

## Links

- [Docs](https://himem.ai/docs)
- [Pricing and keys](https://himem.ai)
- [App](https://app.himem.ai), to read what your AI has saved
