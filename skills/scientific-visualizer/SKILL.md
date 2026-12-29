---
name: scientific-visualizer
description: Industrial product design, parametric CAD, precision assembly, engineering simulation, and interactive 3D visualization through sciviz_project. Guides staged form development, surface and CMF refinement, interference-free assembly mating, structural/thermal/dynamics analysis, and print-ready packaging.
---

# Scientific Visualizer — Product Design, CAD & Engineering

## Core Workspace & Capabilities
Use **`sciviz_project`** to execute CAD, assembly kinematics, engineering simulation, 3D-print preparation, and interactive Three.js preview builds inside a structured project (`src/` → `work/` → `out/` + revision `history/`). On Pro tier, read reference guides via MCP resources (`docs://research-workspace/scientific-visualizer-skill`, `docs://research-workspace/sculta-skill`, and for detailed interactive mechanical explainers `docs://research-workspace/inkworks-skill` / `docs://research-workspace/inkworks-kit`); on Free tier, use `sciviz_skill_search`.

Available modules inside `sciviz_project`:
- **`cad.sculta`**: Parametric solid and multi-part assembly modeling in Sculta-Pipe DSL (mm, Z-up), exporting `GLB`, `STEP`, `STL`, and `SVG` with chainable Gmsh OCC B-Rep macros (`occ_shell`, `occ_loft`, `occ_sweep`, `occ_thread(..., helical=)`, `occ_fillet`, `occ_chamfer`, `occ_union`/`occ_cut`/`occ_intersect`, `occ_box`/`occ_cyl`). Literal 1-to-1 `box|shell` / `cyl|shell` patterns auto-promote to OCC (`cad_auto_occ=true` default), and `.step` exports also write `<stem>_assembly_brep.step` combining pure-Sculta and exact OCC B-Rep solids without duplicates.
- **`compute.math`**: Analytical sizing and unit-consistent parameter derivation.
- **`compute.kinematics`**: Constrained assembly mates (`sculta-mate-solver`) with static mating, interference checking, dynamic joints (`hinge`, `slider`, `gear`, `belt`, `chain`), and planar linkages (`four_bar`, `slider_crank`).
- **`compute.fea`**: Linear/nonlinear structural finite element analysis via Gmsh + CalculiX.
- **`compute.verify`**: Linear-static FEA verification (`src/compute/verify.json` → `work/verify/report.json`). Runs reaction-force/moment equilibrium (`Fx..Mz` + nodal load check), 3-mesh Celik (2008) GCI convergence (`h, h/r, h/r²`), and canonical content-based SHA-256 `input_hash` (strict unknown-key rejection). Passing means numerical consistency only — it does not prove loads, BCs, or material properties match reality.
- **`compute.thermal`**: 2D steady-state heat-transfer grids.
- **`compute.dynamics`**: 1-DOF mass-spring-damper time-series response.
- **`viewer.html`**: Interactive offline Three.js 3D viewport with camera orbit, joint controls, and download package.

## Five-Step Industrial Design & Verification Loop
Structure product models under `src/cad/steps/` and complete each pass in order:

1. **Analyze & Plan (`00_params.sculta`)**
   Translate user intent and any reference image into explicit dimensions (stating assumptions when unscaled), wall thicknesses (`>= 1.6–2.0 mm` enclosure, `>= 3.0 mm` load-bearing), draft angles or FDM clearances (`0.20–0.40 mm`), shared datums, and Boolean operation order (`bevel` before `shell`, through-cutters taller than target walls).
2. **Layered Build (`01_silhouette.sculta` → `02_features.sculta` → `03_polish.sculta`)**
   Build primary sculpted form first (`loft`, `revolve`, `sweep`, `cone`, `bezier`, `nurbs`), rounding the main body with `bevel` **before** any `shell` in the same expression; then add load-path ribs, bosses, vents, fastener bores, and mating pockets (`02_features`), and finish with small `bevel`/fillet radii (`R >= 1.0 mm`) on unshelled details only (never `bevel` after `shell`), surface accents, and PBR materials (`mat()`) (`03_polish`).
3. **Automated Quality Gates (`cad.sculta`)**
   The server marks `cad.sculta` as **`failed`** (`summary.quality_gates`) if no parts export, any part is non-watertight, any single named part has `components > 1` (floating/detached geometry), two named parts duplicate the same bounding box and volume, two parts have exact B-Rep boolean overlap `V_giao > max(0.01 mm³, 1e-4 × V_small)`, or overlapping bounding boxes cannot be boolean-verified (`overlap_unknown`). Fix every failure before advancing (allow intentional overlaps per pair with `params.allow_overlap: [["a", "b"]]`; use `params.cad_allow_non_watertight`, `params.cad_allow_detached`, `params.cad_allow_duplicates`, or `params.cad_allow_overlap` only when intentionally required).
4. **Visual & Requirement Review**
   Inspect `step_delta`, `part_metrics`, and every returned PNG (`model.png` quad plus the `views_sheet.png` 6-view contact sheet) against the original requirements/reference. Check proportions, attachments, cutouts, bevels, and sections. When anything misses intent, `patch` only the affected step file in `src/cad/steps/` and re-run.
5. **Honest Handover**
   Report pass/fail status per requirement with verified metrics, open limitations, and the returned `preview_url`.

Never edit generated files in `work/`.

## Assembly Accuracy & Interference Checks
- Keep separate named solids for distinct physical or moving components; union features belonging to the same monolithic molded part into a single watertight solid.
- Declare shared pivot, bore, and pocket coordinates in `00_params.sculta`, and cut real mating clearances into parent parts before placing child parts.
- Define mating relationships and `check_interference: true` in `src/compute/mates.json`. Resolve every `brep_colliding` pair whose `overlap_volume > max(0.01 mm³, 1e-4 × V_small)` (same limit as the CAD quality gate) before finalizing.

## Engineering Simulation & Print Readiness
- **Structural FEA (`src/compute/fea_model.json`)**: For Sculta-exported geometry, use `geometry.type: "stl"` (`work/cad/<stem>.stl`) with consistent units, isotropic elastic properties, boundary constraints (`{axis, side}` or `{surface_tag}`), and loads (`force`, inward-positive `pressure` via `surface_tag`, or `gravity` with `density`). Validate mesh quality, reactions, and deformation behavior.
- **Thermal & Dynamics**: Place steady-state 2D thermal grids in `src/compute/thermal.json` and 1-DOF vibration studies in `src/compute/dynamics.json`.
- **3D Printing**: Set `params.print3d = true` when preparing printable parts to auto-pack onto a `256 × 256 × 256 mm` plate (`out/print3d_plate_*.stl`) and publish `out/print3d.html`. Split parts larger than `256 mm` into keyed modules.

## Built-in Viewer Forms (`params.viewer_style` — no custom HTML needed)
Pick the built-in viewer form via `params.viewer_style` instead of writing `src/viewer/index.html` or setting `params.custom_viewer = true`:

| `params.viewer_style` | Best for | What AI writes | Built-in output |
| --- | --- | --- | --- |
| **`"default"`** *(default)* | Engineering CAD/B-Rep, FEA, GCI verification, thermal/dynamics, assembly mates, 3D printing | `src/cad/`, `src/compute/` (+ optional `src/viewer/sim.js`) | `sciviz_default_viewer.py` + `three-r169-orbit.global.js` + `stage_recorder` |
| **`"inkworks"`** (+ `params.inkworks_layout`: `"sheet"` or `"figure"`) | Interactive 3D mechanical visualizers/explainers (cutaway/ghost housings, numbered balloons, slow-motion/step, 1 driver `state.theta`) | **Only `src/viewer/mechanism.js`** (follow `docs://research-workspace/inkworks-skill` & `inkworks-kit`; skip `scripts/new_project.py`) | Copies full Inkworks kit (`css/sheet.css`, `js/{kit,sheet,main,sculta-obj}.js`, `vendor/three/`) and renders `out/index.html` (`sheet` drafting board or `figure` card) |
| **Combined (`cad.sculta` + `"inkworks"`)** | Projects needing **both** manufacturing/engineering fidelity (watertight `STEP`/`STL`, `mates.json`, optional FEA) **and** editorial/explainer presentation | `src/cad/steps/` (+ optional `src/compute/`) **plus** `src/viewer/mechanism.js` loading exported `model.glb` | Full CAD/engineering outputs in `work/` + Inkworks `sheet`/`figure` interactive viewer in `out/index.html` |
| **`"lab2d"`** | 2D interactive physics/engineering Canvas labs (live formula + 2 synced plots + StageRecorder) | **Only `src/viewer/experiment.js`** (`EXPERIMENT`, `stepPhysics`, `getFormulaText`, `drawScene`, `drawLeftGraph`, `drawRightGraph`; see `docs://research-workspace/lab2d-template`) | Injects `experiment.js` into the built-in `chionglab_2d_lab_template.html` shell |

## Interactive Viewer Extensions (`src/viewer/sim.js` on `default_locked`)
When using `viewer_style="default"`, keep `out/index.html` on the built-in `default_locked` viewer. Do **not** create `src/viewer/index.html` or set `params.custom_viewer = true` unless a full-page layout replacement is strictly required.

- Put interactive extensions in **`src/viewer/sim.js`** (loaded after the viewer initializes and signals `sciviz:ready` / `window.__scivizReady = true`). Check `if (window.scivizAPI)` immediately as well as listening for `sciviz:ready` to avoid race conditions.
- Available `window.scivizAPI` helpers: `THREE`, `scene`, `camera`, `controls`, `root`, `parts`, `unitScale`, `fitCamera()`, `fitObject(targetOrList, opts)`, `projectData`, `mathValues`, `ui.el(tag, css, text)`, `cadToThree`, `threeToCad`, `parseGlb`, `loadGlb(url, opts)`, `getPart(n)`, `getParts(n)`, `clonePart(n, opts)`, `cloneParts(names, opts)`, `getJointNames()`, `getJoint(n)`, `getJointMeta(n)`, `setJoint(n, v)`, `getWorldPosCad(objOrName)`, `attachToPart(part, obj, offsetCad)`, `registerTool(id, obj, opts)`, `swapTool(mountPart, id, opts)`, `getActiveTool()`, `spawnObject(obj, posCad, opts)`, `removeObject(id)`, `clearObjects()`, `panelEl`, and `onTick(dt => ...)`.
- **Preserve Sculta GLB Parts (Hybrid Rule)**: Every exported Sculta part is separated and named inside the GLB (`api.parts`) so you can drive rigid assemblies directly via `getPart`/`clonePart`/`cloneParts`/`setJoint` — **do NOT hide all `api.parts` and redraw rigid CAD solids with Three.js `BoxGeometry`/`CylinderGeometry`** (triggers `sim_js_replaces_sculta_cad` warning during `build`). Insert custom Three.js `BufferGeometry`/shaders **only** for objects that genuinely deform or animate continuously (sheet metal blanks, stress heatmaps, waves, particles, overlays, labels, HUD).
- **Simulation Fidelity & Upgrade Path**: Read backend-verified math from `api.mathValues` (`out/project_data.json` populated from `compute.math` named `result.values`), and use `api.ui.el` / `document.createElement` instead of large `innerHTML` strings. Always be explicit with the user whether deformation/color fields come from fast **analytical/preview formulas** vs **exact solver results** (e.g. CalculiX FEA via `compute.fea` / nonlinear `calculix_stamping_springback.inp`), and keep the `sim.js` geometry updater swappable so exact FEA/CFD nodal outputs can replace analytical curves whenever requested.
- Sibling assets in `src/viewer/` (`.js`, `.mjs`, `.json`, `.css`, `.wasm`, `.onnx`, `.bin`, `.png`, `.jpg`, `.jpeg`, `.svg`, `.glb`) are copied beside `out/sim.js`; `src/viewer/index.html` is ignored when `custom_viewer` is false.
- **Rest-contact collision handling**: assembly contacts present at the home/rest pose are snapshotted automatically and excluded from runtime collision stops.
- **Inkworks craft on Pro (`default_locked`)**: read `docs://research-workspace/inkworks-skill` (and `docs://research-workspace/inkworks-kit` when needed) to apply high-detail mechanical explainer patterns — one driver variable (`state.theta`), physics-based phase boundaries, ghost/translucent/cutaway housings to reveal internals, consistent phase-color coding, non-overlapping numbered callout balloons, slow-motion/step controls, and 3–5 live kinematic readouts. **On Pro tier, skip `scripts/new_project.py` and do not create `src/viewer/index.html`** (unless the user explicitly requests a standalone HTML page or full custom layout); implement those patterns directly inside `src/viewer/sim.js` on the built-in `sciviz_default_viewer.py` form.

## Reference Templates (`sciviz_project`)
- List available Sciviz reference templates (or inspect a template's `TEMPLATE.md` / individual file) with `sciviz_project(action="templates", template_id="...", path="...")`.
- Scaffold a new project from a Sciviz template with `sciviz_project(action="create_from_template", template_id="robot_arm_6dof", project_id="...", name="...")`.
- On Pro tier, rely strictly on Sciviz's own guides (`docs://research-workspace/scientific-visualizer-skill`, `docs://research-workspace/sculta-skill`, `docs://research-workspace/inkworks-skill`, `docs://research-workspace/inkworks-kit`, `docs://research-workspace/lab2d-template`) and built-in templates.

## Verification & Visual Inspection
- After each CAD step run, review `step_delta` and `part_metrics` in `work/cad/summary.json` (`watertight`, `components`, `volume` change, `bbox`). Resolve every warning, detached fragment, non-watertight solid, or unintended zero-volume cut before continuing.
- CAD export includes a 768px `quad` PNG plus 6 single views in a contact sheet by default (`params.cad_png = true`; set `false` to skip). Visually inspect the rendered PNG at key milestones (`01_silhouette` and `03_polish`/`build`) to catch proportion, attachment, and edge-refinement issues.
- Treat `status: "fresh"`, `watertight: true`, and exported STEP/STL/GLB files as **geometry-export checks only** — they do not prove the design meets functional, ergonomic, attachment, or aesthetic intent.
- After `action="build"`, inspect `pipeline_status`, confirm all downstream modules are fresh, report exact verified metrics and any physical limitations honestly, and deliver the returned `preview_url`.
