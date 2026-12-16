# Research Workspace — Claude Code Marketplace

This repository contains only the **plugin declaration** for Research
Workspace (marketplace catalog, plugin manifest, MCP server configuration,
usage skill, and logo). It does not contain the MCP server implementation.
The plugin connects Claude Code to the hosted Research Workspace MCP server
at `https://freeforyou.win/mcp` — nothing runs locally beyond the skill
instructions, and every tool call executes on the hosted service under the
signed-in tenant's own Kaggle/Modal credentials.

Research Workspace lets your AI assistant run real research workloads end to end: discover and profile Kaggle datasets, build and execute notebooks on Kaggle GPUs/TPUs, launch Modal GPU jobs with persistent Volumes, track experiments, and move large files directly between your machine, Kaggle, and Modal — all through one hosted MCP server with OAuth 2.1 tenant isolation. Every operation is exposed as a typed tool with honest destructive/read-only annotations and confirmation gates for anything billable or irreversible. Credentials stay in a per-tenant encrypted vault, tenants are strictly isolated, and an interactive Task UI widget tracks active jobs first (auto-refreshing) with collapsible history — in ChatGPT, Claude, and Claude Code alike.

## Install

```bash
claude plugin marketplace add truongsontung/research-workspace-plugins
claude plugin install research-workspace@research-workspace-plugins
```

Or from inside a Claude Code session:

```text
/plugin install research-workspace --marketplace truongsontung/research-workspace-plugins
```

## Authenticate

The hosted server uses OAuth 2.1. On first use, Claude Code opens the
server's sign-in page in your browser — enter the tenant invite code issued
by the operator to link your account. Dynamic client registration and public
PKCE clients are supported; no client ID/secret needs to be configured
manually. Each signed-in user sees only their own tenant's data.

## What you get

- 53 hosted MCP tools (grouped into family tools per provider resource,
  plus individual tools) for Kaggle datasets/notebooks/TPU, Modal GPU
  jobs/volumes, experiment tracking, chunked file transfer, and workspace
  administration.
- The `research-workspace` skill with operating rules (cost approval,
  confirmation gates, task lifecycle tracking).
- In hosts with MCP Apps support, the interactive Task UI widget for
  monitoring active and historical tasks.

## Links

- Hosted MCP endpoint: https://freeforyou.win/mcp
- Support: https://freeforyou.win/mcp/contact
- Privacy: https://freeforyou.win/mcp/privacy
- Terms: https://freeforyou.win/mcp/terms
- Security model: https://github.com/truongsontung/research-mcp/blob/main/SECURITY.md
