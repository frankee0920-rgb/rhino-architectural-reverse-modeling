# First-run Rhino MCP Setup

The skill provides modeling instructions. It does not bundle Rhino, a license, or an MCP server. Start by identifying where the agent session runs and whether it can read the intended Rhino document. Reuse any working setup.

## 1. Check without editing

Discover the Rhino tools in the current session without assuming their prefix. Call a read-only document summary tool such as `get_document_summary` or a verified equivalent. Confirm the name or available path and the document units. If the tool reaches the wrong document or there are several Rhino instances, resolve which one to use before editing. A listed tool, configuration entry or open port does not prove a working connection. Reuse an unchanged and verified setup; check again after reconnecting or switching documents.

| Result | Next action |
|---|---|
| The intended document is readable | Continue without changing configuration. |
| A tool is present but the read fails | Verify Rhino is open, the bridge is running, and the port and instance match. Diagnose before reinstalling. |
| A local entry, plug-in or launcher is missing | Propose only the smallest required change. Explain what to install, its source, the settings to change, and whether a restart is needed. Wait for user approval before making changes; give manual steps if the host cannot perform them. |
| A cloud-only session cannot reach desktop Rhino | Do not install blindly in the cloud or use cloud localhost as if it were the user's computer. Switch to a session on the Rhino machine or use an existing remote connection authorized by the user or administrator. |

## 2. Local installation examples

These examples use [jingcheng-chen/rhinomcp](https://github.com/jingcheng-chen/rhinomcp), which matches the tool examples in this skill. Do not replace another implementation that already works. Commands and capabilities differ across implementations. For this one, upstream documents Rhino 8.20 or newer on Windows or macOS and .NET 8. Check upstream compatibility and existing entries before making changes; do not automatically update a working environment.

1. On the machine running Rhino, find `rhinomcp` in Rhino's Package Manager and install it. Save open work before restarting Rhino. Open the intended document and run `mcpstart` in Rhino. Use `mcpstatus` to check the document, port and connected clients. If the plug-in does not load, check the Rhino version, runtime and plug-in status using the upstream guidance.
2. Check whether `uvx` already runs on that machine. If it does not, follow the [uv installation documentation](https://docs.astral.sh/uv/getting-started/installation/) after approval. Do not automatically execute remote installer scripts or default to administrator privileges.
3. Add only the missing MCP entry in the **local** agent host. Check an existing entry with the same name rather than overwriting it. The examples use loopback; if Rhino reports a different port, set `RHINO_MCP_PORT` to the verified port.

| Local host | Example |
|---|---|
| Codex | `codex mcp add rhino --env RHINO_MCP_HOST=127.0.0.1 -- uvx rhinomcp` |
| Claude Code | `claude mcp add --transport stdio --env RHINO_MCP_HOST=127.0.0.1 rhino -- uvx rhinomcp` |
| Cursor or a compatible JSON-based host | Merge the `rhino` entry below into the existing `mcpServers` object. Do not replace the full configuration. |

```json
{
  "mcpServers": {
    "rhino": {
      "command": "uvx",
      "args": ["rhinomcp"],
      "env": { "RHINO_MCP_HOST": "127.0.0.1" }
    }
  }
}
```

4. Refresh the tools or restart the agent session as required, then repeat the read-only check. If it still fails, report whether the blocker is the agent tool, Rhino plug-in, bridge or intended document. Continue input analysis and planning if useful, but do not claim to have created or saved a model. Do not silently switch applications, expose a port or create a tunnel.

For the first acceptance run with a new user, work in a disposable file and verify that a named solid can be saved, reopened and edited as a native `.3dm`. A successful read confirms connectivity only, not delivery.
