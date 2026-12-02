# MAGNUS Setup Builder — Codex handoff

## Mission
Build an independent, unofficial, public web configurator for Secretlab MAGNUS Pro desks. Prioritize physical accuracy, ease of use and a complete official accessory catalog. Preserve apt_planner as a separate prototype; create a new repository/workspace for production. Do not deploy changes to the apartment planner.

## Scope
Secretlab desks and every official compatible accessory, including regional, legacy, size, finish and licensed-design variants where relevant. Generic monitors are the only non-Secretlab equipment in initial scope. No third-party PCs, laptops, docks, speakers or peripherals; PC/laptop mounts themselves remain in scope. Verify current desk range (Compact, Pro, XL, XXL) rather than assuming availability.

## UX
Preset-first: choose desk/finish/height, then monitor layout, compatible mounts, accessories, fine-tune, inspect, save/share. Presets: single, dual, landscape + portrait, triple, stacked, quad, ultrawide, super-ultrawide, ultrawide + portrait. Common 24/27/32-inch sizes and 34/38/40/45/49/57-inch wide displays. Custom diagonal, aspect ratio, curvature, actual housing dimensions, bezel, VESA offset/pattern, weight and depth are optional advanced controls. Defaults are estimates, never imply exact compatibility from diagonal alone. Show compatibility warnings and explain unknowns. Allow camera orbit, zoom, pan, front/rear/top/tray views, drag placement, measurements and temporary hide/isolate without changing saved setup. Mobile and desktop.

## Research gate (M0)
Audit official product pages, technical sheets, assembly manuals and regional catalogs. Seed list (not verified exhaustive): single/dual/heavy-duty arms, vertical monitor stand, laptop mount, desk riser, premium PC mount, magnetic headphone hanger, casters, cable anchors/sheaths/straps/bundles, Ethernet extender, power strip/surge protector, MAGRGB variants, ErgoArch light, MAGPAD mats and magnetic bumpers. Discover missing products and distinguish bundles from individual components. Verify exact dimensions, tolerances, mounting interfaces, weight limits, compatibility, colors and variants. Record source URL, document revision/page, units, evidence and confidence per field. Never silently infer exact dimensions; mark unknown or estimated. Starting reference: https://assets.secretlab.co/assets/secretlab-magnus-pro-compact-pro-proxl-tech-spec-en.pdf ; riser manual https://assets.secretlab.co/assets/english_secretlab_magnus_desk_riser_assembly_20231023.pdf . Prior conversation claims are leads, not verified data.
Search existing 3D assets (official website, SketchUp 3D Warehouse, Sketchfab, GrabCAD, CGTrader, Printables/MakerWorld). Candidate: https://embed-3dwarehouse-classic.sketchup.com/model/620ccfaf-105f-46fb-aee6-3023e890447a/SecretLab-Magnus-Pro-Table . Inspect geometry and dimensions, provenance, license and redistribution permission before reuse. Do not redistribute unlicensed assets or imply Secretlab affiliation. If exact CAD unavailable, use original parametric models and explicitly flag estimates.

## Mechanical model
Independent modular meshes in mm-based canonical coordinates, with rigid transforms, attachment points, pivots, collision volumes, cable ports and permitted degrees of freedom. Desk height adjustment with telescoping legs, moving desktop and attached accessories. Riser mounting per manual, not guessed overhang. Monitor arms preserve link lengths, actual joint limits, VESA orientation, mount footprint and reach; support desk/riser mounting, lateral folding, wall clearance, arm-arm and screen collisions. Never stretch rigid geometry or silently fall back to invalid poses. Distinguish measured, inferred and unknown constraints. Optional wall distance. Curved monitors must model curvature and housing correctly. 
Cable tray: animate hinged cover around verified pivot; inspect interior with dedicated camera; accurate tray volume, power sockets and integrated leg power path; place compatible cable accessories and power strip; route monitor cables through arm channels to tray with slack, bend radii and moving endpoints. Check cover sweep against wall, riser, mounts and cables; report blocked opening. Temporary visibility controls are not removals.

## Persistence
Versioned configuration schema from M1. Browser-local autosave, multiple named setups, rename, duplicate, delete, load, JSON import/export, shareable URL encoding; no backend/login initially. Save desk variant, finish, height, accessory SKUs and transforms, monitor parameters, joint angles, lighting, camera, wall clearance. Validate imports, migrate schema, preserve stable IDs; sharing must reconstruct the same setup. Add comparison later.

## Suggested architecture
React + TypeScript + Vite, Three.js/React Three Fiber, Zustand, typed catalog JSON, GLB/glTF, Blender/Python asset pipeline, Vitest, Playwright, Netlify. Keep catalog, geometry, constraints, persistence, UI and rendering separate. No embedded base64 megafile or runtime HTML string patching. Establish deterministic units and coordinate conventions. Use accessible responsive UI, lazy assets, performance budgets. 
Prototype: https://github.com/nneeranjun/apt_planner ; base-models.html contains embedded GLBs, index.html patches base HTML, furniture.js.txt contains procedural accessories and positioning. Audit for reusable geometry only; previous visual regressions include crossed arms, floating cables, incorrect offsets, camera load errors, riser placement and fallback poses. Existing meshes are approximations, not verified CAD. Do not copy apartment geometry or personal data into public app.

## Milestones
M0 research deliverables: source-backed SKU/dimension/compatibility registry, asset/license audit, gap list and implementation plan. Stop for review before asserting exactness or starting broad modeling.
M1 modular desks, interactive tray, height, camera, persistence and tests.
M2 monitor presets, generic geometry and rigid mount articulation.
M3 complete accessory catalog and variants.
M4 collision, cover sweep, cable routing, compatibility.
M5 share/compare and polish.
M6 mobile performance, accessibility, release and license review.

## Acceptance
Test all desk sizes, riser on/off, landscape/portrait, stacked, 49/57-inch presets, tray open/closed, wall clearance, light bar, height changes and repeated toggles. Verify dimensions and attachment positions numerically; test save/load round trips and invalid imports; browser screenshots from front/rear/top/tray on desktop and mobile. No claims of visual verification without actually rendering and inspecting. Report blockers and unknown dimensions. Use small reviewed commits and preview deployments; do not push to the apartment planner's production branch for implementation.
