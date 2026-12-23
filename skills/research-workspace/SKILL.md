---
name: research-workspace
description: Use Research Workspace for Kaggle and Modal research workflows, datasets, notebooks, compute jobs, experiments, artifacts, file transfer, Scientific Visualizer, and tenant-scoped task monitoring.
---

# Research Workspace

Use this connected MCP service when the user asks to inspect or operate their Research Workspace.

## Source alignment
- Hosted application version: `1.1.0`.
- Plugin package version: `1.0.26` (independent package version).
- Source repository: https://github.com/truongsontung/research-mcp
- Inspected VPS source commit: `e374dfe83d3ec9a988bff08c640490626127f977` (2026-12-23 +08).
- The server registers **81 public tools**: **53 Research Workspace tools** (15 typed family tools + 38 individual tools, including `modal_workspace_sync`) and **28 integrated Scientific Visualizer (`sciviz_*`) tools**.
- **Credential-gated discovery**: unauthenticated requests and tenants without Kaggle or Modal credentials see only the **28 `sciviz_*` tools** (and no events); authenticated owners and tenants with Kaggle or Modal credentials see all **81 tools** and **3 job-lifecycle events**.
- All **109 Kaggle/Modal provider operations** remain reachable; the 15 family tools expose 81 typed actions.
- `platform_tool` is not a public tool. Do not infer hidden/internal tool names from old instructions.
- The cross-provider model operations are three separate tools: `kaggle_model_list`, `model_registry`, and `model_evaluate`.

## Code Mode workflow (`https://freeforyou.win/mcp?mode=code`)
- This plugin connects in **Code Mode**, exposing `search` and `execute` (plus `task_ui` and `task_ui_refresh` when full access is enabled).
- **Step 1 — Discover:** call `search(query="<keyword>")` (or `search(query="")` to list all tools available to this tenant).
- **Step 2 — Inspect schema:** call `search(tool_name="<exact_name>")` to read the compact parameter schema and `action` enum before writing code.
- **Step 3 — Execute:** call `execute(code="...")` with async JavaScript using `await rw.<tool_name>(args)`. Chain calls and filter large outputs inside the sandbox; `return` only the final result.
- The sandbox is isolated and permission-less (Deno 2: no network, filesystem, or env access; default 30s timeout, max 50 RPC calls per run). Confirmation gates (`confirm_action: true`) and tenant isolation are enforced server-side for every `rw.*` call.
- If `search` returns `Unknown tool`, the current tenant may not have Kaggle or Modal credentials linked yet (only `sciviz_*` tools are enabled until a key is added on `/mcp/oauth/connect`).

## Modal workspace rule & common call patterns
- **A tenant may configure 1, 2, or more Modal workspaces.** When inspecting or modifying a specific Modal Volume, **always pass `workspace` explicitly** using one of the profile names returned by `get_profile` / `resource_overview` / `profiles`. `workspace: "auto"` selects the configured profile with the **highest remaining monthly budget**, which may differ from the default profile. Always verify `workspace_used` in the response.
- CPU-only Modal jobs report `gpu_count: 0` and `requested_count: 0`.
- Common compact calls inside `execute`:
  - Compact status check: `return await rw.resource_overview({ provider: "both", summary: true });`
  - List Volumes in an explicit workspace: `return await rw.modal_volumes({ action: "list", arguments: { workspace: "<workspace_name>" } });`
  - List recent Modal or Kaggle jobs: `return await rw.modal_jobs({ action: "list", arguments: { limit: 10 } });` / `return await rw.kaggle_jobs({ action: "list", arguments: { limit: 10 } });`
  - Compact artifact list: `return await rw.artifact_list({ max_results: 20, summary: true });`

## Public family tools
Same-provider operations are grouped into these 15 family tools:
- `kaggle_competitions`
- `kaggle_datasets`
- `kaggle_jobs`
- `kaggle_kernels`
- `kaggle_remote`
- `modal_jobs`
- `modal_volumes`
- `modal_gpu`
- `modal_datasets`
- `modal_training`
- `modal_checkpoints`
- `notebook`
- `dataset_files`
- `dataset_analysis`
- `research_transfer`

Each family uses an `action` plus typed `arguments`. The live input schema declares valid actions and their typed argument branches. Read the schema before calling; never guess actions or argument shapes.

## Important individual tools
- `get_profile`: authenticated tenant profile.
- `resource_overview`: consolidated read-only Kaggle/Modal connectivity, Kaggle quota, Modal status/usage, and shared VPS workspace resource checks.
- `research_transfer_agent_file_upload`: direct host-chat attachment upload to Kaggle or Modal using the host's file-parameter mechanism (`_meta["openai/fileParams"] = ["files"]`).
- `research_transfer_inbox_list`: list the authenticated tenant's Research Inbox files and their Kaggle/Modal storage references.
- `kaggle_model_list`, `model_registry`, `model_evaluate`: distinct model operations; keep them individual.
- `kaggle_search`, `kaggle_remote_execute`, `kaggle_file_upload`, `kaggle_file_delete`, `kaggle_forum_topics`, `kaggle_accelerator_verify`, `kaggle_to_modal_transfer`, `modal_workspace_sync`.
- `artifact_list`, `artifact_preview`, `artifact_read`.
- `document_read`, `document_search`, `document_summarize`, `document_extract_tables`.
- `experiment_create`, `experiment_log`, `experiment_compare`, `experiment_report`, `experiment_run_update`, `experiment_run_delete`, `experiment_delete`.
- `job_subscribe`, `event_history`, `event_replay`.
- `tenant_data_inventory`, `tenant_research_data_delete`, `tenant_credentials_remove`, `workspace_cleanup`.
- `task_ui`, `task_ui_refresh`.
- **28 Scientific Visualizer (`sciviz_*`) tools**: available by default even before linking Kaggle or Modal credentials (`sciviz_capabilities`, `sciviz_build_html`, `sciviz_build_visualization`, `sciviz_dynamics_solve`, `sciviz_thermal_solve`, `sciviz_fea_solve`, `sciviz_fea_solve_model`, `sciviz_fea_tank_solve`, `sciviz_fea_visualize`, `sciviz_assembly_solve`, `sciviz_forward_kinematics`, `sciviz_inverse_kinematics`, `sciviz_tank_analyze`, `sciviz_math_compute`, `sciviz_validate_html`, etc.).

## File upload — critical routing
- For an attachment visible in the current host chat, call `research_transfer_agent_file_upload`; do not attempt to pass a `/mnt/data` or other model-sandbox path to a VPS workspace tool.
- Supply the attachment through the declared `files` file-parameter input, using the host-provided `{download_url, file_id, mime_type?, file_name?}` values. Never invent or transform these values.
- `confirm_action` must be true only after the user has requested the transfer. Without it, the tool is preview-only and fetches no file bytes.
- Report success only when the tool returns `ok=true`. Preserve `session_id` after interruption and use the same tool's resume/session behavior as declared.
- The transfer engine streams in chunks, enforces SSRF checks and verifies chunk/full-file SHA-256; the VPS does not need to store the complete attachment.

## Kaggle Research Inbox and dataset references
- Default Kaggle Research Inbox behavior is **one private Kaggle Dataset per uploaded file** (`research-file-<tenant>-<random>`), not one shared Dataset.
- Use `research_transfer_inbox_list(destination="kaggle")` to read the current file listing from Kaggle. Archive files may appear as extracted files; use `uploaded_as` to see the original uploaded filename.
- For `kaggle_remote` dataset actions, pass `dataset_ref` as `owner/dataset-slug` (no `/version` suffix). The live server validates the base slug format. Use the separately returned `versioned_ref` or action-specific version input only when required by that action's schema.
- New per-file datasets have their original relative path, without `inbox/`; legacy shared-dataset files may still be listed with `legacy=true` under `inbox/`.
- Modal Inbox files remain under `inbox/` within the tenant's Modal Volume.

## Task UI — native MCP App
- Call `task_ui` when the user asks to open the Research Workspace Task UI.
- Current resource URI: `ui://research-workspace/tasks-v7.html`; old resource aliases support cached clients.
- The widget bundles the official MCP Apps SDK and performs `ui/initialize` and `ui/notifications/initialized`.
- MCP App mounting uses initialize-first flow; `server/discover` is intentionally rejected because that fallback can prevent widget mounting.
- Active tasks appear first; history is collapsible. Refresh every 5 seconds while tasks are active, every 15 seconds while idle, and pause polling for hidden views.
- `task_ui_refresh` is an app-only data operation and intentionally does not remount the widget.
- Status values such as `Succeeded` are normalized for the totals, and available failure details are shown for failed Kaggle/Modal tasks.
- UI reads only the authenticated tenant's task data. Opening or refreshing is read-only; it does not create, start, cancel, or modify tasks.
- The standalone HTTP Task Dashboard is disabled/removed. Do not direct users to dashboard URLs.

## Safe operating rules
- Use only the authenticated tenant's provider connections and workspace. Never query another tenant.
- Never reveal API keys, OAuth tokens, passwords, invite codes, or secrets.
- Start broad status checks with `get_profile` and/or `resource_overview(provider="both", summary=true)`.
- For same-provider grouped operations, select only an action and argument shape present in that family's current schema.
- For background operations, report the task/job ID and track it until a terminal state. Queued or Running is not complete. Retrieve logs/results where supported; do not launch duplicates.
- Event names are `platform.job.started`, `platform.job.finished`, and `platform.job.failed`. Event history is not the same as an active webhook subscription; `job_subscribe` requires a valid HMAC secret and callback verification.
- Estimate cost and obtain explicit user approval before billable Modal/GPU work or chargeable operations.
- For destructive operations, explain the target and use the server's preview/confirmation flow. `tenant_research_data_delete` can scope an allowed category to one project and binds confirmation to the preview.
- The workspace ceiling is a shared 50 GiB VPS-wide pool across all tenants and owner, not 50 GiB per tenant.
- Do not claim an operation succeeded unless the tool result confirms it.

## Transport, authentication, and policy
- Transport (Code Mode default for this plugin): Streamable HTTP at `https://freeforyou.win/mcp?mode=code`.
- Standard individual-tool endpoint (optional): `https://freeforyou.win/mcp`.
- OAuth 2.1 with RFC 7591 Dynamic Client Registration (DCR) and PKCE:
  - Authorization: `https://freeforyou.win/oauth/authorize`
  - Token: `https://freeforyou.win/oauth/token`
  - Registration (DCR): `https://freeforyou.win/oauth/register` (returns `grant_types`, `response_types`, and `client_secret_expires_at: 0` when confidential)
  - Credential management: `https://freeforyou.win/mcp/oauth/connect`
- Supported OAuth redirect hosts include Claude, ChatGPT, and Gemini (`oauth-redirect.googleusercontent.com`, `oauth-redirect-sandbox.googleusercontent.com`, `oauth-redirect-test.googleusercontent.com` on `/r/` and `/a/` paths).
- Privacy: https://freeforyou.win/mcp/privacy
- Terms: https://freeforyou.win/mcp/terms
- Support: https://freeforyou.win/mcp/contact

This package contains listing metadata, installation guides, and usage guidance only. It does not deploy the server or bundle credentials.
