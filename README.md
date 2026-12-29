# Research Workspace — Multi-Platform MCP Plugin (`?mode=code`)

Plugin declaration, skill guidance, and installation guides for connecting **Claude**, **ChatGPT**, and **Gemini** to the hosted **Research Workspace** MCP server at `https://freeforyou.win/mcp?mode=code` (**Code Mode**).

This repository does **not** contain the MCP server implementation — see [`truongsontung/research-mcp`](https://github.com/truongsontung/research-mcp) for the server source code (`v1.1.0`, commit `e374dfe`).

## Quick Links

- **Code Mode Endpoint (default):** `https://freeforyou.win/mcp?mode=code`
- **Full Individual-Tool Endpoint (optional):** `https://freeforyou.win/mcp`
- **Full Installation Guide (Claude, ChatGPT, Gemini):** [`INSTALL.md`](./INSTALL.md)
- **Skill Instructions:** [`skills/research-workspace/SKILL.md`](./skills/research-workspace/SKILL.md)
- **Credentials & OAuth Portal:** https://freeforyou.win/mcp/oauth/connect
- **Support / Privacy / Terms:** [Contact](https://freeforyou.win/mcp/contact) · [Privacy](https://freeforyou.win/mcp/privacy) · [Terms](https://freeforyou.win/mcp/terms)

## Request a Tenant Invite Code

To get your own isolated **Research Workspace tenant** (required to sign in via OAuth 2.1, connect Kaggle/Modal API keys, and unlock all **81 tools**), **contact the operator to request an invite code (`rc_...`)**:

- **Contact page:** https://freeforyou.win/mcp/contact

*(Without an invite code, you can still use the **28 built-in Scientific Visualizer `sciviz_*` tools**. Never submit passwords, API keys, or tokens in the contact form.)*

## Quick Start

| Platform | Endpoint | Setup |
| :--- | :--- | :--- |
| **Claude Code** | `https://freeforyou.win/mcp?mode=code` | `claude plugin marketplace add truongsontung/research-workspace-plugins && claude plugin install research-workspace@research-workspace-plugins` |
| **Claude Web / Desktop** | `https://freeforyou.win/mcp?mode=code` | Settings → Connectors → Add custom MCP URL (OAuth DCR) |
| **ChatGPT Web** | `https://freeforyou.win/mcp?mode=code` | Plugins → Add → Upload repo `.zip` (`plugin.json` + `mcp.json`) **or** Add custom MCP server URL |
| **Gemini Web** | `https://freeforyou.win/mcp?mode=code` | Settings → Connected Apps → Add Custom MCP URL (RFC 7591 DCR) |

See **[`INSTALL.md`](./INSTALL.md)** for step-by-step instructions, credential linking, verification, and troubleshooting (including Gemini's hostname deduplication rule).

## Why Code Mode (`?mode=code`)?

Instead of loading all 81 tool schemas into every conversation turn, Code Mode exposes only **`search`** and **`execute`** (plus native **`task_ui`** and **`task_ui_refresh`** when full access is enabled):

1. `search(query="<keyword>")` — discover available tools for your tenant.
2. `search(tool_name="<exact_name>")` — inspect the compact schema on demand.
3. `execute(code="...")` — run async JavaScript inside an isolated, permission-less Deno 2 sandbox (`await rw.<tool>(args)`), returning only the final filtered result.

## What You Get

- **Credential-gated discovery:**
  - Unauthenticated or no Kaggle/Modal key → **28 Scientific Visualizer (`sciviz_*`) tools** only.
  - Authenticated Pro tenant (with or without Kaggle/Modal key) → **54 tools on Standard MCP** (53 Research Workspace + unified `sciviz_project`; 52 indexed in Code Mode + 2 passthrough UI tools) and **3 job-lifecycle events**.
- **OAuth 2.1 + RFC 7591 DCR + PKCE:** Compatible out of the box with Claude, ChatGPT, and Gemini (including Google's `oauth-redirect*.googleusercontent.com` `/r/` and `/a/` proxies).
- **Modal multi-workspace clarity:** Explicit `workspace` parameter guidance and `gpu_count: 0` reporting for CPU-only Modal jobs.
- **Native Task UI widget:** `ui://research-workspace/tasks-v7.html` for live monitoring of active and historical jobs in hosts with MCP Apps support.

## Repository Layout

```text
.
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── .mcp.json
├── mcp.json
├── plugin.json
├── INSTALL.md
├── README.md
├── assets/
│   └── logo.png
└── skills/
    └── research-workspace/
        └── SKILL.md
```

## Security

- Credentials stay in a per-tenant encrypted vault; tenants are strictly isolated.
- Deno 2 sandbox has no network, filesystem, or environment access.
- Billable and destructive operations enforce server-side confirmation gates (`confirm_action: true`).
- Security model: https://github.com/truongsontung/research-mcp/blob/main/SECURITY.md
