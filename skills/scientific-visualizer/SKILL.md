---
name: scientific-visualizer
description: Industrial product design, parametric CAD, precision assembly, engineering simulation, and interactive 3D visualization through sciviz_project. Guides staged form development, surface and CMF refinement, interference-free assembly mating, structural/thermal/dynamics analysis, and print-ready packaging.
---

# Scientific Visualizer — Product Design, CAD & Engineering

## Core Workspace & Capabilities
Use **`sciviz_project`** to execute CAD, assembly kinematics, engineering simulation, 3D-print preparation, and interactive Three.js preview builds inside a structured project (`src/` → `work/` → `out/` + revision `history/`). On Pro tier, read reference guides via MCP resources (`docs://research-workspace/scientific-visualizer-skill` and `docs://research-workspace/sculta-skill`); on Free tier, use `sciviz_skill_search`.

Available modules inside `sciviz_project`:
- **`cad.sculta`**: Parametric solid and multi-part assembly modeling in Sculta-Pipe DSL (mm, Z-up), exporting `GLB`, `STEP`, `STL`, and `SVG` with optional OCC macros (`occ_shell`, `occ_loft`, `occ_sweep`, `occ_thread`).
- **`compute.math`**: Analytical sizing and unit-consistent parameter derivation.
- **`compute.kinematics`**: Constrained assembly mates (`sculta-mate-solver`) with static mating, interference checking, dynamic joints (`hinge`, `slider`, `gear`, `belt`, `chain`), and planar linkages (`four_bar`, `slider_crank`).
- **`compute.fea`**: Linear/nonlinear structural finite element analysis via Gmsh + CalculiX.
- **`compute.thermal`**: 2D steady-state heat-transfer grids.
- **`compute.dynamics`**: 1-DOF mass-spring-damper time-series response.
- **`viewer.html`**: Interactive offline Three.js 3D viewport with camera orbit, joint controls, and download package.

## Five-Step Industrial Design & Verification Loop
Structure product models under `src/cad/steps/` and complete each pass in order:

1. **Analyze & Plan (`00_params.sculta`)**
   Translate user intent and any reference image into explicit dimensions (stating assumptions when unscaled), wall thicknesses (`>= 1.6–2.0 mm` enclosure, `>= 3.0 mm` load-bearing), draft angles or FDM clearances (`0.20–0.40 mm`), shared datums, and Boolean operation order (`bevel` before `shell`, through-cutters taller than target walls).
2. **Layered Build (`01_silhouette.sculta` → `02_features.sculta` → `03_polish.sculta`)**
   Build primary sculpted form first (`loft`, `revolve`, `sweep`, `cone`, `bezier`, `nurbs`), then add shells, load-path ribs, bosses, vents, fastener bores, and mating pockets (`02_features`), and finish with edge `bevel`/fillet radii (`R >= 1.0 mm`), surface accents, and PBR materials (`mat()`) (`03_polish`).
3. **Automated Quality Gates (`cad.sculta`)**
   The server marks `cad.sculta` as **`failed`** (`summary.quality_gates`) if no parts export, any part is non-watertight, any single named part has `components > 1` (floating/detached geometry), or two named parts duplicate the same bounding box and volume. Fix every failure before advancing (use `params.cad_allow_non_watertight`, `params.cad_allow_detached`, or `params.cad_allow_duplicates` only when intentionally required).
4. **Visual & Requirement Review**
   Inspect `step_delta`, `part_metrics`, and the default 512×512 `quad` PNG against the original requirements/reference. Check proportions, attachments, cutouts, bevels, and sections. When anything misses intent, `patch` only the affected step file in `src/cad/steps/` and re-run.
5. **Honest Handover**
   Report pass/fail status per requirement with verified metrics, open limitations, and the returned `preview_url`.

Never edit generated files in `work/`.

## Assembly Accuracy & Interference Checks
- Keep separate named solids for distinct physical or moving components; union features belonging to the same monolithic molded part into a single watertight solid.
- Declare shared pivot, bore, and pocket coordinates in `00_params.sculta`, and cut real mating clearances into parent parts before placing child parts.
- Define mating relationships and `check_interference: true` in `src/compute/mates.json`. Resolve every `brep_colliding` pair with `overlap_volume > 1.0 mm^3` before finalizing.

## Engineering Simulation & Print Readiness
- **Structural FEA (`src/compute/fea_model.json`)**: For Sculta-exported geometry, use `geometry.type: "stl"` (`work/cad/<stem>.stl`) with consistent units, isotropic elastic properties, boundary constraints (`{axis, side}` or `{surface_tag}`), and loads (`force`, inward-positive `pressure` via `surface_tag`, or `gravity` with `density`). Validate mesh quality, reactions, and deformation behavior.
- **Thermal & Dynamics**: Place steady-state 2D thermal grids in `src/compute/thermal.json` and 1-DOF vibration studies in `src/compute/dynamics.json`.
- **3D Printing**: Set `params.print3d = true` when preparing printable parts to auto-pack onto a `256 × 256 × 256 mm` plate (`out/print3d_plate_*.stl`) and publish `out/print3d.html`. Split parts larger than `256 mm` into keyed modules.

## Verification & Visual Inspection
- After each CAD step run, review `step_delta` and `part_metrics` in `work/cad/summary.json` (`watertight`, `components`, `volume` change, `bbox`). Resolve every warning, detached fragment, non-watertight solid, or unintended zero-volume cut before continuing.
- CAD export includes a single 512×512 `quad` (4-view) PNG preview by default (`params.cad_png = true`; set `false` to skip). Visually inspect the rendered PNG at key milestones (`01_silhouette` and `03_polish`/`build`) to catch proportion, attachment, and edge-refinement issues.
- Treat `status: "fresh"`, `watertight: true`, and exported STEP/STL/GLB files as **geometry-export checks only** — they do not prove the design meets functional, ergonomic, attachment, or aesthetic intent.
- After `action="build"`, inspect `pipeline_status`, confirm all downstream modules are fresh, report exact verified metrics and any physical limitations honestly, and deliver the returned `preview_url`.
