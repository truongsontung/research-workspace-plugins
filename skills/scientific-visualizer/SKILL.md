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

## Staged Industrial Design Workflow
Structure product models under `src/cad/steps/` so each design layer is authored, verified, and refined independently before advancing:

1. **Parameters & Interfaces (`00_params.sculta`)**
   Define overall envelope, wall thicknesses (`>= 1.6–2.0 mm` enclosure, `>= 3.0 mm` load-bearing), draft angles, mating clearances (`0.20–0.40 mm` FDM), shaft/bore dimensions, and shared datum coordinates.
2. **Primary Form & Proportions (`01_silhouette.sculta`)**
   Establish sculptural, manufacturable massing using `loft`, `revolve`, `sweep`, `cone`, `bezier`, or `nurbs`. Shape taper, curvature, and stance cleanly so the silhouette reads balanced from front, side, top, and isometric views before adding fine features.
3. **Functional Structure & Detailing (`02_features.sculta`)**
   Add shells, internal structural ribs on load paths, mounting bosses, gussets, ventilation slots, fastener counterbores, grip textures, parting grooves, and boolean mating pockets for child parts or hardware. Verify every cutting or joining pass through `step_delta` (`delta_volume`, `components`, `watertight`, `bbox`).
4. **Surface Finish & CMF (`03_polish.sculta`)**
   Refine exposed edges with deliberate `bevel`/fillet radii (`R >= 1.0 mm` where appropriate), clean transitions between primary and secondary surfaces, subtle accent lines, and cohesive PBR materials (`mat(name, color=(r,g,b), metallic=, roughness=)`).

To adjust a detail (such as corner rounding, rib depth, or hole alignment), `patch` only the affected file in `src/cad/steps/` and re-run `cad.sculta`. Never edit generated files in `work/`.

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
