# PocketShip Plugin & MCP Connector

Official agent plugin, skill, and [Model Context Protocol (MCP)](https://modelcontextprotocol.io) manifest for **[PocketShip](https://pocketship.build)** — Ad Hoc iOS test build distribution for AI coding agents.

> **Note:** `@pocketship/mcp` must run on the Mac that has Xcode and your PocketShip login.

Build and sign locally on your Mac with your own Apple Developer account, then install on your registered iPhone from anywhere — skipping the TestFlight wait during development.

## Prerequisites

1. macOS with Xcode and Node.js 20+
2. Your own Apple Developer account (`$99/yr`) with your iPhones registered to it
3. Install the CLI and sign in once on your Mac:

```bash
npm install -g pocketship
pocketship login --token ps_live_...
cd /path/to/YourIOSApp
pocketship init
```

Get your personal API token at [pocketship.build](https://pocketship.build) under **Settings → API tokens**.

## Connect Your AI Agent

A stdio MCP server always runs on the same machine as the client that launches it, so build and ship tools (`ship_ios_preview`, `list_ios_projects`) require an agent running on your Mac with Xcode, your local iOS repos, your signing setup, and `~/.pocketship/config.json`.

### Agents running on your Mac

Claude Code, OpenAI Codex, OpenBot, Antigravity, Claude Desktop, Cursor, and any other local stdio MCP client running on your Mac:

#### Claude Code

```bash
claude mcp add -s user pocketship -- npx -y @pocketship/mcp
```

Or install this plugin bundle directly once approved in the official Claude Plugin Directory:

```bash
claude plugin install pocketship
```

#### OpenAI Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.pocketship]
command = "npx"
args = ["-y", "@pocketship/mcp"]
```

#### OpenBot, Antigravity, Claude Desktop, Cursor & any local stdio MCP client

```json
{
  "mcpServers": {
    "pocketship": {
      "command": "npx",
      "args": ["-y", "@pocketship/mcp"]
    }
  }
}
```

### Cloud agents (Grok Bot, Muse, and similar)

Pasting the stdio JSON config into a cloud-hosted agent **will not work for builds**. Cloud agents launch stdio MCP servers on their own Linux VM in the cloud, where Xcode, your local iOS repos, your signing setup, and `~/.pocketship/config.json` aren't available — so `ship_ios_preview` and `list_ios_projects` will fail. At best, API-only tools (`get_latest_builds`, `get_iphone_feedback`, `reply_to_feedback`) can work if you also log in on that VM.

What works today for cloud agents:

- **Run the CLI on your Mac via remote computer access:** if the cloud agent has remote terminal or computer access to your Mac, have it run `pocketship push` directly on your Mac.
- **Delegate to a local coding agent on your Mac:** have the cloud agent delegate building and shipping to a local coding agent (for example, Claude Code) running on your Mac that already has `@pocketship/mcp` installed.

## MCP Tools Included

| Tool | What it does |
| --- | --- |
| `ship_ios_preview` | Compiles your local Xcode working tree on your Mac, signs an Ad Hoc test build with your Apple Developer account, uploads the `.ipa`, pushes a notification to your registered iPhone, and returns the install link (or structured Swift/Xcode compiler errors if the build fails). |
| `list_ios_projects` | Discovers `.pocketship.json` and Xcode projects on your Mac. |
| `get_latest_builds` | Lists recent builds and install links across your registered apps. |
| `get_iphone_feedback` | Reads bug notes and attached screenshots sent from your iPhone. |
| `reply_to_feedback` | Posts an agent reply and status update back onto your iPhone build card. |

## Links

- Website: [https://pocketship.build](https://pocketship.build)
- Quickstart & MCP Docs: [https://pocketship.build/docs](https://pocketship.build/docs)
- npm CLI: [pocketship](https://www.npmjs.com/package/pocketship)
- npm MCP Server: [@pocketship/mcp](https://www.npmjs.com/package/@pocketship/mcp)
- Support: `support@pocketship.build`

## License

MIT
