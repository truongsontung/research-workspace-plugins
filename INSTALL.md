# Installation Guide — Research Workspace MCP (`?mode=code`)

Complete setup instructions for connecting **Claude**, **ChatGPT**, and **Gemini** to the hosted Research Workspace MCP server in **Code Mode**.

- **Code Mode Endpoint:** `https://freeforyou.win/mcp?mode=code`
- **Server Version:** `1.1.0` (source commit `e374dfe`)
- **Plugin Package Version:** `1.0.26`
- **Authentication:** OAuth 2.1 with RFC 7591 Dynamic Client Registration (DCR) and PKCE (no manual Client ID/Secret required)

## Prerequisites

1. **Need a tenant account / invite code?** Anyone who wants their own isolated tenant must **contact the operator to request an invite code** (e.g. `rc_...`) via https://freeforyou.win/mcp/contact (never share API keys, passwords, or tokens in the contact form). Without an invite code, you can still explore the public **28 `sciviz_*` tools**.
2. *(Optional)* Your **Kaggle** API credentials and/or **Modal** token(s) to unlock the full 81 tools. Without them, you still get the **28 built-in Scientific Visualizer (`sciviz_*`) tools**.

---

## 1. Claude (Claude Code & Claude Web / Desktop)

### Option A: Claude Code (Marketplace Plugin — Recommended)

```bash
claude plugin marketplace add truongsontung/research-workspace-plugins
claude plugin install research-workspace@research-workspace-plugins
```

Or inside an active Claude Code session:

```text
/plugin install research-workspace --marketplace truongsontung/research-workspace-plugins
```

On first tool call, Claude Code opens your browser to `https://freeforyou.win/oauth/authorize`. Enter your tenant invite code (and optionally add Kaggle/Modal keys in the collapsible drawer).

### Option B: Claude Web / Desktop (Custom Connector)

1. Open **Settings → Connectors** (or **Integrations → Add custom connector**).
2. Enter:
   - **Name:** `Research Workspace`
   - **Remote MCP server URL:** `https://freeforyou.win/mcp?mode=code`
3. Leave OAuth Client ID / Secret blank (DCR handles registration automatically).
4. Click **Connect**, sign in with your tenant invite code, and approve access.

### Option C: Manual `.mcp.json` (Project / CLI)

Copy [`.mcp.json`](./.mcp.json) into your project root:

```json
{
  "mcpServers": {
    "research-workspace": {
      "type": "http",
      "url": "https://freeforyou.win/mcp?mode=code"
    }
  }
}
```

---

## 2. ChatGPT Web (Plugin ZIP Upload or Custom MCP Server)

### Option A: Upload Plugin `.zip` (Recommended — uses root `plugin.json` + `mcp.json`)

1. Download this repository as a `.zip` from GitHub (**Code → Download ZIP**).
2. In ChatGPT Web, open **Plugins → Add → New Plugin**.
3. Drag and drop the `.zip` file (the root `plugin.json` and `mcp.json` declare the OpenAI Agent Plugins schema, `skills/`, `assets/logo.png`, and `https://freeforyou.win/mcp?mode=code` with OAuth DCR).
4. Click **Add plugin**, then sign in with your tenant invite code (`rc_...`) when prompted.

### Option B: Add Custom MCP Server URL Directly

1. In ChatGPT Web, open **Plugins → Add → Add custom MCP server** (or **Settings → Apps & Connectors** with Developer mode enabled).
2. Enter:
   - **Name:** `Research Workspace`
   - **MCP Server URL:** `https://freeforyou.win/mcp?mode=code`
   - **Authentication:** `OAuth` (leave Client ID / Secret empty; DCR + PKCE are supported automatically)
3. Click **Create / Connect** and enter your tenant invite code (`rc_...`) in the browser popup.
5. ChatGPT Web automatically supports:
   - Code Mode (`search` + `execute`)
   - Native **Task UI** widget (`ui://research-workspace/tasks-v7.html`)
   - Direct chat attachment upload via `research_transfer_agent_file_upload` (`_meta["openai/fileParams"]`)

---

## 3. Gemini Web (Custom MCP Server)

The hosted server supports Gemini's RFC 7591 DCR metadata (`grant_types`, `response_types`, `client_secret_expires_at: 0`) and all three Google OAuth redirect proxy hosts (`oauth-redirect.googleusercontent.com`, `oauth-redirect-sandbox.googleusercontent.com`, `oauth-redirect-test.googleusercontent.com` on `/r/` and `/a/`).

1. Open **Gemini Web → Settings → Connected Apps / Extensions → Add Custom MCP**.
2. Enter:
   - **Name:** `Research Workspace`
   - **Server URL:** `https://freeforyou.win/mcp?mode=code`
3. Choose **OAuth** (automatic DCR — no manual Client ID/Secret needed).
4. Complete the browser sign-in flow at `https://freeforyou.win/oauth/authorize` with your tenant invite code.
5. *(Recommended)* Copy [`skills/research-workspace/SKILL.md`](./skills/research-workspace/SKILL.md) into a custom Gemini Skill / Gem instructions if your client supports skill uploads, so the model follows the Code Mode workflow and Modal workspace rules automatically.

> **Important Gemini gotcha:** Gemini deduplicates custom MCP servers by **hostname**, not by full `host + path`. If you already connected `https://freeforyou.win/mcp`, remove it before adding `https://freeforyou.win/mcp?mode=code` (or use a separate subdomain if running another MCP server).

---

## 4. Link Kaggle & Modal Credentials (Unlock Full 81 Tools)

After signing in via OAuth, link your provider credentials anytime via:
- The collapsible credentials drawer on `https://freeforyou.win/oauth/authorize`, **or**
- Directly at `https://freeforyou.win/mcp/oauth/connect`.

| Access level | Tools visible via `search` | Events |
| :--- | :--- | :--- |
| Unauthenticated / no Kaggle or Modal key | **28** `sciviz_*` tools | None |
| Owner or tenant with Kaggle or Modal key | **81** tools (53 Research Workspace + 28 `sciviz_*`) | 3 job-lifecycle events |

> **Multiple Modal workspaces:** A tenant can configure multiple Modal profiles. Always specify `workspace` explicitly when listing or modifying a Modal Volume (`workspace: "auto"` chooses the profile with the highest remaining monthly budget).

---

## 5. Verify Your Setup

Run these prompts after connecting:

1. **Discover available tools:**
   > List available tools using `search(query="")`
   - Expect `sciviz_*` tools (28) if no provider keys are linked, or full Research Workspace + `sciviz_*` catalog (81) if linked.
2. **Check workspace & quota status (authenticated with keys):**
   > Call `execute` to run `return await rw.resource_overview({ provider: "both", summary: true });`
3. **Open Task UI (hosts with MCP Apps support):**
   > Open the Research Workspace Task UI (`task_ui`).

---

## 6. Troubleshooting

- **`search` returns `Unknown tool`:** Your tenant does not have Kaggle or Modal credentials linked yet. Add them at `https://freeforyou.win/mcp/oauth/connect`, then reconnect/refresh tools.
- **Gemini shows *"Already connected to this MCP server"*:** Remove any existing connector on `freeforyou.win` before adding `https://freeforyou.win/mcp?mode=code`.
- **Modal Volume not found:** Check `resource_overview` for configured Modal workspace names and pass `workspace` explicitly instead of relying on `workspace: "auto"`.
- **Need full individual-tool mode instead of Code Mode?** Replace `?mode=code` with `https://freeforyou.win/mcp` (exposes all 81 individual tool schemas directly, higher token usage).
