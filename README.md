# Research Workspace — Claude Code Marketplace

This repository contains only the **plugin declaration** for Research
Workspace (marketplace catalog, plugin manifest, MCP server configuration,
usage skill, and logo). It does not contain the MCP server implementation.
The plugin connects Claude Code to the hosted Research Workspace MCP server
at `https://freeforyou.win/mcp?mode=code` (**Code Mode**) — nothing runs locally
beyond the skill instructions, and every tool call executes on the hosted
service under the signed-in tenant's own credentials.

Code Mode keeps static tool context tiny by exposing only `search` and `execute`
(plus `task_ui` and `task_ui_refresh` when full access is enabled) instead of
loading all 81 tool schemas into every conversation turn. Multi-step calls and
filtering execute inside an isolated, permission-less Deno 2 sandbox on the
server (`await rw.<tool>(args)`), returning only the final result.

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

- **Code Mode (`?mode=code`)**: `search` + `execute` (`~3.5k` chars instead of
  `~94k–126k` chars of full tool schemas), plus native `task_ui` and
  `task_ui_refresh` for authenticated accounts with Kaggle or Modal credentials.
- **Credential-gated discovery**:
  - Unauthenticated or tenant without Kaggle/Modal credentials → **28 built-in
    Scientific Visualizer tools (`sciviz_*`)** only.
  - Authenticated owner or tenant with Kaggle or Modal credentials → **all 81
    tools** (53 Research Workspace + 28 `sciviz_*`) and **3 job-lifecycle events**.
- Optional Kaggle/Modal API tokens can be added or updated anytime inside the
  collapsible drawer on the OAuth sign-in page (`/oauth/authorize` or
  `/mcp/oauth/connect`).
- The `research-workspace` skill with Code Mode routing, cost approval,
  confirmation gates, and task lifecycle tracking.
- In hosts with MCP Apps support, the interactive Task UI widget (`tasks-v7.html`)
  for monitoring active and historical tasks.

## Links

- Hosted MCP endpoint (Code Mode, used by this plugin): https://freeforyou.win/mcp?mode=code
- Standard individual-tool endpoint (81 tools, per-tool permissions): https://freeforyou.win/mcp
- Support: https://freeforyou.win/mcp/contact
- Privacy: https://freeforyou.win/mcp/privacy
- Terms: https://freeforyou.win/mcp/terms
- Security model: https://github.com/truongsontung/research-mcp/blob/main/SECURITY.md
