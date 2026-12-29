---
name: research-workspace
description: Use Research Workspace for Kaggle and Modal research workflows, datasets, notebooks, compute jobs, experiments, artifacts, file transfer, and tenant-scoped task monitoring. Agents can orchestrate advanced computations using external resources and scalable CPU/GPU.
---

# Research Workspace

Use this connected MCP service when the user asks to inspect or operate their Research Workspace.

## Source alignment
- Hosted application version: `1.1.0`.
- MCP package version: `1.0.17` (independent version number).
- Source repository: https://github.com/truongsontung/research-mcp
- Inspected VPS source commit: `06237ae438021c05df59d8ad4af723a18c907d7a` (2026-12-16 +07).
- The current Pro server registers **54 public tools** on Standard MCP: **53 Research Workspace tools** (including `task_ui` and `task_ui_refresh`) plus the unified **`sciviz_project`** tool. In Code Mode, `search`/`execute` expose **52 tools** (`task_ui` and `task_ui_refresh` stay direct passthrough tools).
- All **109 Kaggle/Modal provider operations** remain reachable through the family and individual tools. Scientific Visualizer workflows run through `sciviz_project` (Pro tier), while Free tier provides read-only `sciviz_skill_search`.
- `platform_tool` is not a public tool. Do not infer hidden/internal tool names from old instructions.
- The cross-provider model operations are three separate tools: `kaggle_model_list`, `model_registry`, and `model_evaluate`.

## Advanced compute orchestration with Modal and Kaggle

For large or complex computational workloads that exceed the current environment's available CPU, GPU, memory, runtime, or installed software, the Agent may orchestrate an end-to-end workflow on Modal or Kaggle.

- Select the platform and available CPU/GPU resources according to workload requirements, software compatibility, quotas, and cost.
- Retrieve suitable external source code, libraries, models, and datasets when needed; prepare the execution environment and dependencies.
- Run and monitor the computation, handle failures, and retrieve the outputs, logs, and relevant artifacts.
- Validate results and preserve useful provenance, such as input data, code/version, configuration, and execution details.
- Use existing Research Workspace tools when their declared capabilities fit; the Agent may also compose a broader workflow rather than forcing every step through a single integrated tool.
- Check estimated charges and obtain the user's explicit approval before starting billable Modal/GPU work or other chargeable operations. Respect Kaggle quotas and all provider limits.

Modal and Kaggle are execution resources, not restrictions on the Agent's choice of methods or external scientific software.

## Scientific Visualizer — companion skill

Scientific Visualizer is integrated into this same Research Workspace MCP endpoint. It is not a separate server and does not require another OAuth connection. For scientific computation, engineering solvers, Sculta geometry, and interactive offline visualization, follow the dedicated `scientific-visualizer` skill at `skills/scientific-visualizer/SKILL.md`.

Keep data-analysis routing distinct:
- CSV/TSV/Excel/tabular data with quick static chart images: use `dataset_visualize` (or the Kaggle remote visualization path for Kaggle-hosted files).
- Interactive scientific/mechanical pages, engineering calculations, and parametric geometry: follow the `scientific-visualizer` skill and use `sciviz_project` (Pro tier) or `sciviz_skill_search` (Free tier).

## Public family tools
Same-provider operations are grouped into these family tools:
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

### `dataset_files` — general-purpose source and data reader
- `inspect`: list files, sizes, and extensions in a workspace directory/archive, or preview a supported text file.
- `read`: read tabular formats as records and text/source files as lines. Supported source formats include HTML/HTM, CSS/SCSS/SASS/LESS, JS/MJS/CJS/JSX, TS/TSX, Vue/Svelte/Astro, XML/SVG, Python, Rust, Go, Java, C/C++, PHP, Ruby, SQL, shell, and common configuration/build files such as JSON, YAML, TOML, INI, Docker and Terraform files.
- `search`: case-insensitive text search across supported text/source files in a file or directory.
- Text reads are capped at 5 MiB per call and `max_rows` bounds returned lines/records. Large or minified files may therefore require a narrower read strategy; use `inspect` and `search` to locate relevant sections.
- This tool reads source as text; it does not execute, compile, render, or semantically parse the source code.

## Important individual tools
- `get_profile`: authenticated tenant profile.
- `resource_overview`: consolidated read-only Kaggle/Modal connectivity, Kaggle quota, Modal status/usage, and shared VPS workspace resource checks.
- `research_transfer_agent_file_upload`: direct host-chat attachment upload to Kaggle or Modal using the host's file-parameter mechanism (`_meta["openai/fileParams"] = ["files"]`).
- `research_transfer_inbox_list`: list the authenticated tenant's Research Inbox files and their Kaggle/Modal storage references.
- `research_transfer` action `create`: file transfer supports Kaggle, Modal Volume, AND the authenticated tenant's VPS workspace. For an existing file in the VPS workspace, call with `direction="download"`, `destination="vps"`, and `remote_path` set to its workdir-relative path (for example `sciviz/model.glb`). This streams the VPS file to the user's local machine; it does not require Kaggle/Modal credentials and does not upload files into VPS. VPS paths are restricted to the calling tenant's own workspace. Do not describe Research Transfer as Kaggle/Modal-only.
- `kaggle_model_list`, `model_registry`, `model_evaluate`: distinct model operations; keep them individual.
- `kaggle_search`, `kaggle_remote_execute`, `kaggle_file_upload`, `kaggle_file_delete`, `kaggle_forum_topics`, `kaggle_accelerator_verify`, `kaggle_to_modal_transfer`.
- `artifact_list`, `artifact_preview`, `artifact_read`.
- `document_read`, `document_search`, `document_summarize`, `document_extract_tables`.
- `paper_lookup` (Pro-only, read-only; no Kaggle/Modal required): search Crossref/arXiv (`action="search"`, `query`, `source="both"|"crossref"|"arxiv"`, `limit`) and deterministically verify citations (`action="verify"` with `doi`/`arxiv_id`/`title`/`author`/`year`, or `action="verify_batch"` up to 50 items — useful right after `kaggle_remote_summarize(summarize_kind="references")`).
- `experiment_create`, `experiment_log`, `experiment_compare`, `experiment_report`, `experiment_run_update`, `experiment_run_delete`, `experiment_delete`.
- `job_subscribe`, `event_history`, `event_replay`.
- `tenant_data_inventory`, `tenant_research_data_delete`, `tenant_credentials_remove`, `workspace_cleanup`.
- `task_ui`, `task_ui_refresh`.

The complete public list is in the package README and may be verified from the live `tools/list` response.

## File upload — critical routing
- For an attachment visible in the current host chat, call `research_transfer_agent_file_upload`; do not attempt to pass a `/mnt/data` or other model-sandbox path to a VPS workspace tool.
- For a public HTTPS/share URL from any client, use `research_transfer` action `fetch_url` (normalized Drive/Dropbox/GitHub links, SSRF-guarded pinned fetch, size-capped, preview with confirm_action=false first). For tiny files whose bytes are already in context, `upload_chunk` (base64, per-chunk SHA-256) also works in any client.
- Supply the attachment through the declared `files` file-parameter input, using the host-provided `{download_url, file_id, mime_type?, file_name?}` values. Never invent or transform these values.
- `confirm_action` must be true only after the user has requested the transfer. Without it, the tool is preview-only and fetches no file bytes.
- Report success only when the tool returns `ok=true`. Preserve `session_id` after interruption and use the same tool's resume/session behavior as declared.
- The transfer engine streams in chunks, enforces SSRF checks and verifies chunk/full-file SHA-256; the VPS does not need to store the complete attachment.

## Download files from the VPS workspace
- Research Transfer can export an existing file directly from the authenticated tenant's VPS workspace; Kaggle and Modal are not required for this route.
- Call `research_transfer` action `create` with `direction="download"`, `destination="vps"`, and `remote_path` equal to the path relative to that tenant's workspace root. Example: `sciviz/model.glb`.
- This route is download-only. The VPS workspace file is the source; the user's browser downloads it through the short-lived Research Transfer link. Never claim that `destination="vps"` uploads a local file into VPS.
- The server resolves and validates the path inside the authenticated tenant's workspace. Never substitute another tenant's path or invent a path; first obtain the exact path from the relevant artifact/tool result or workspace listing.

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
- Failed jobs carry a structured error summary (exception type + message) with head/tail detail on expand; counts always total all fetched jobs.
- Deleting a notebook project (notebooks category or category='all') also removes its companion kernel-metadata.json; previews list it.
- Notebook deploy returns status='saved_not_run' (run_started=false); notebook execute returns status='running'. Kaggle's raw status text may still read RUNNING for a freshly saved kernel.
- Small-file remote analysis (<= 5 MiB by default) may run locally with caching (cache_hit=true on repeats); larger files stay on Kaggle kernels. Use analyze_kinds to combine several kinds in one run.
- UI reads only the authenticated tenant's task data. Opening or refreshing is read-only; it does not create, start, cancel, or modify tasks.
- The standalone HTTP Task Dashboard is disabled/removed. Do not direct users to dashboard URLs.

## Safe operating rules
- Use only the authenticated tenant's provider connections and workspace. Never query another tenant.
- Never reveal API keys, OAuth tokens, passwords, invite codes, or secrets.
- Start broad status checks with `get_profile` and/or `resource_overview(provider="both")`.
- For same-provider grouped operations, select only an action and argument shape present in that family's current schema.
- For background operations, report the task/job ID and track it until a terminal state. Queued or Running is not complete. Retrieve logs/results where supported; do not launch duplicates.
- Event names are `platform.job.started`, `platform.job.finished`, and `platform.job.failed`. Event history is not the same as an active webhook subscription; `job_subscribe` requires a valid HMAC secret and callback verification.
- Estimate cost and obtain explicit user approval before billable Modal/GPU work or chargeable operations.
- For destructive operations, explain the target and use the server's preview/confirmation flow. `tenant_research_data_delete` can scope an allowed category to one project and binds confirmation to the preview.
- The workspace ceiling is a shared 50 GiB VPS-wide pool across all tenants and owner, not 50 GiB per tenant.
- Do not claim an operation succeeded unless the tool result confirms it.

## Typical research workflow
1. Inspect the authenticated profile and combined resource overview.
2. Search Kaggle and inspect dataset metadata before downloading.
3. For attached files, use the direct attachment-upload tool; for an existing Research Inbox item, retrieve its `dataset_ref` and use that base `owner/slug` in Kaggle Remote.
4. Inspect or validate notebook files before execution.
5. Estimate costs and obtain approval before billable compute or resource mutation.
6. Submit a bounded job using the appropriate family tool/action.
7. Track the returned task/job ID through terminal status; retrieve logs and results.
8. Record experiment parameters, metrics, data/code hashes, and artifacts where appropriate.

## Transport, authentication, and policy
- Transport: Streamable HTTP at `https://freeforyou.win/mcp`.
- OAuth authorization: https://freeforyou.win/oauth/authorize
- OAuth token: https://freeforyou.win/oauth/token
- OAuth DCR: https://freeforyou.win/oauth/register
- Privacy: https://freeforyou.win/mcp/privacy
- Terms: https://freeforyou.win/mcp/terms
- Support: https://freeforyou.win/mcp/contact

This package contains listing metadata and usage guidance only. It does not deploy the server or bundle credentials.


### MCP tool safety annotations
`sciviz_project` (and Free-tier `sciviz_skill_search`) publish explicit boolean `readOnlyHint`, `destructiveHint`, and `openWorldHint` annotations.
