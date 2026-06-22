# Customer.io MCP — pairing with this repo

The repo's `CLAUDE.md` gives Claude the **component conventions** (what blocks exist, slot names, insertion syntax, etc.). To actually **read or write Customer.io drafts** — e.g. "update the title slot in this draft broadcast" — Claude also needs a connection to your CIO workspace. That's what Customer.io's MCP server does.

This doc explains how to wire the two together.

## What is the Customer.io MCP server

Customer.io ships an official Model Context Protocol server that connects external AI tools (Claude Desktop, Claude Code, Cursor, ChatGPT, etc.) directly to your Customer.io account.

Once installed, Claude can:
- Read campaigns, broadcasts, message drafts, segments
- Update message content (e.g. set a slot inside a draft broadcast)
- Query customer data and engagement metrics
- Manage segments and people records

Official docs: [Customer.io MCP — Get started](https://docs.customer.io/ai/mcp/get-started/)

The MCP supports independent toggles for **edit access to live data** and **access to sensitive profile attributes** — both off by default. You enable them per-connection in your Customer.io account.

## Why pair the MCP with this repo

| What it does | Without the repo | With the repo |
|---|---|---|
| Read a draft broadcast | ✅ Claude can read the raw markup | ✅ Same |
| Understand the markup | ❌ Claude reasons about `body_json` / component tags from scratch — spins | ✅ CLAUDE.md tells it every block, slot, insertion syntax |
| Write a valid update | ⚠️ Output may use wrong tags or invalid slot syntax | ✅ Output matches your conventions |
| Compose a new email from scratch | ❌ Claude has no template to copy from | ✅ Six example templates in `/components/` to reference |

Short version: the MCP gives Claude the **what** (access to CIO data). The repo gives Claude the **how** (the right markup to write back). You need both.

## Install — Claude Desktop or Claude Code

Follow the official CIO docs for the exact install steps (the URL above). At a high level:

1. **Get a Customer.io API credential** with the scopes you want Claude to have. Start with read-only — edit access is a separate toggle.
2. **Find your Claude config file**:
   - **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
   - Easiest path: Claude Desktop → Settings → Developer → Edit Config
3. **Add the Customer.io MCP server** to the `mcpServers` block (config snippet below).
4. **Restart Claude Desktop completely** — right-click dock/tray icon → Quit, then reopen.
5. **Verify** — open a new Claude session, ask it to list your CIO broadcasts. If it can, the MCP is wired up.

## Sample `.mcp.json.template`

A template config for `claude_desktop_config.json`. **Do not commit your real API key** — keep it in this file locally or via a secrets manager.

```json
{
  "mcpServers": {
    "customer-io": {
      "command": "npx",
      "args": ["-y", "@customer-io/mcp-server"],
      "env": {
        "CUSTOMER_IO_API_KEY": "<your-cio-api-key>",
        "CUSTOMER_IO_WORKSPACE_ID": "<your-workspace-id>",
        "CUSTOMER_IO_REGION": "us"
      }
    }
  }
}
```

> ⚠️ **The exact package name, args, and env variable names need verification from CIO's official docs** — they're shown above as a typical MCP shape, not verbatim from CIO's documentation (which is JavaScript-rendered and not crawlable via plain HTTP). Cross-check with [Customer.io MCP — Get started](https://docs.customer.io/ai/mcp/get-started/) before committing this template to the repo with real config keys.

## Workspace setting

If you have multiple Customer.io workspaces (production / staging / different brands), set `CUSTOMER_IO_WORKSPACE_ID` in the env to lock the MCP to one. Otherwise Claude may write to the wrong workspace.

## Security toggles

Inside your Customer.io account (release-noted 2026-05-26), there are two MCP-specific toggles to be aware of:

- **Edit live data** — when off, the MCP is read-only. Start with this off; turn it on only when Claude is genuinely making edits you want it to make.
- **Access sensitive profile attributes** — when off, the MCP can't read fields marked as sensitive (e.g. payment data, PII fields). Start with this off too.

Both default to off. Pair this with using a scoped API credential — minimum read access for the first sessions, broaden only as needed.

## How to use this repo + the MCP together

In a Claude Code session inside the cloned repo:

1. Claude Code auto-reads `CLAUDE.md` on session start → it now knows your components.
2. Claude Code also reads your MCP config → it can see CIO data via the MCP tools.
3. You can ask things like:

> "Read the draft broadcast called 'Newsletter — June 2026 Office Hours'. Find the `editorial-text-block` in it and set its `title` slot to 'A note from the team'. Save the change back to the draft."

With both connected, Claude reads the broadcast via the MCP, understands the components from this repo, writes a valid update, and saves it back. With only the MCP (no repo), it would spin trying to figure out the markup shape — which is what Josh hit.

## Troubleshooting

- **Claude still doesn't see CIO data after install** → restart Claude Desktop completely (not just close the window). Verify the config file path is correct for your OS.
- **Claude can read but can't write** → check the "Edit live data" toggle inside Customer.io's MCP settings + verify your API key has write scopes.
- **Claude is editing the wrong workspace** → set `CUSTOMER_IO_WORKSPACE_ID` explicitly in the env block.
- **Claude is reasoning about `body_json` / `bodySource` instead of just doing the edit** → check that `CLAUDE.md` is being loaded. In a fresh session, ask Claude: "Did you read CLAUDE.md? List three of my custom components." If it can't, the repo context isn't loaded.

## Sources

- [Use Customer.io with AI](https://docs.customer.io/ai/cio-with-llms/) — overview
- [Customer.io MCP — Get started](https://docs.customer.io/ai/mcp/get-started/) — install + tool reference (verify the config shape here)
- [Customer.io release notes — MCP security settings](https://docs.customer.io/release-notes/#2026-05-26) — independent toggles for edit / sensitive-data access
- [Composio: Customer.io + Claude Code integration](https://composio.dev/toolkits/customerio/framework/claude-code) — alternative install path if the official MCP doesn't fit your setup
