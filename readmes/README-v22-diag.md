# Eden PowerVR variant 22 diagnostic (positive-height viewport only)

Diagnostic only, not a fix. Image will render upside down where the
Y flip applied. Judge gradients only. Shader cache clear required
(same SPIR-V as v21, but clear anyway for a clean ledger entry).

## V21 result (screenshots 424/425, pixel analysis)

- Top-left triangle interpolates correctly: R rises left-right,
  G falls top-bottom independently.
- Bottom-right triangle: R == G almost exactly and constant down
  columns (x=1250: R 163-164, G 162-164 over y350-850; x=1550:
  R=G=210 constant; x=1200: 155/156; x=1600: 217/218). Interpolated
  value is a function of position along the diagonal only, as if
  the bottom-right vertex weight is zero.
- Yellow vertical streak and magenta right edge persist.
- Conclusion per pre-decided outcomes: generic varying interpolation
  is broken in this draw, not UV attribute fetch. Next step is
  rasterizer/viewport/pipeline state, not attributes.
- V21 `diag v21 state` log lines not yet received; still needed.

## Ledger

- Confirmed: Battle Cats clean since v1 (regression case). Hades
  bottom-triangle V stuck, guest data sane (v18), UV-as-color
  streaks (v16), NDC-as-color streaks with R==G (v21).
- Ruled out: cache, docked, resolution, EDS static/legal, border
  color, GPU accuracy, async GPU, ASTC CPU, format mapping/
  unification, Buffer Reorder, BCn, mutable-format, linear tiling,
  anisotropy, bilinear, FXAA/SMAA, explicit LOD (v13),
  NoPerspective (v14), texelFetch (v15), dynamic vertex input
  (v17), triangle split (v19), whole-vector w=1 (v20),
  UV-attribute-specific fault (v21).

## Why negative-height viewport is the suspect

- PowerVR lacks VK_NV_viewport_swizzle (device log: "Device doesn't
  support extension VK_NV_viewport_swizzle"), so the NV swizzle
  pipeline state is dropped in vk_graphics_pipeline.cpp.
- Fallback in vk_rasterizer.cpp GetViewportState: NegativeY swizzle
  or lower-left window origin is emulated as a negative-height
  VkViewport (y += height; height = -height).
- Negative-height viewport flips winding and is a known fragile
  driver path; broken barycentric interpolation in one triangle
  fits a driver mishandling it.
- Cull/front-face: front face flips only on window_origin.flip_y
  (fixed_pipeline_state.cpp), depth/stencil state is orthogonal to
  varying interpolation. State log will confirm actual values.

## V22 change, one variable vs v21

- GetViewportState: on PowerVR, skip both Y-flip negations
  (lower-left and NegativeY swizzle). Viewport height always
  positive, no compensation, so affected draws render upside down.
- NDC-as-color visualization kept identical to v21.
- `diag v21 state` log line extended with window_origin_mode,
  flip_y, swizzle_y.

## Outcomes, decided before the test

- Gradients smooth both triangles (image upside down): negative-
  height viewport interpolation is the culprit. Proper fix next:
  positive height + flip gl_Position.y in VS epilogue (and front
  face), scoped to PowerVR Y-negate draws.
- Same R==G constant columns: negative height exonerated; next is
  pipeline state comparison from the state log (depth, cull,
  front face, provoking vertex) and RenderDoc capture.
- Nothing renders / fully flipped culling: cull state interacts;
  log + screenshot still decide, do not retry blind.

## Verification

BUILD SUCCESSFUL offline assembleMainlineRelWithDebInfo in 4m 58s,
52,429,541 bytes, SHA-256
49ec91c71175be589468a458a9b28aeb0ebb6151be75860ec20fb12a982558e4,
package dev.eden.eden_emulator.relWithDebInfo, versionCode
34531692, versionName 40895a4-relWithDebInfo, apksigner verify
passed. Installs over v21. No keys/firmware/games, nothing
upstream.

## Test (the tester)

1. Install v22 diag over v21.
2. CLEAR Hades shader cache.
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF, anisotropy
   Default, AA None, Nearest Neighbor.
4. Hades title 15-30s, screenshot. Upside down expected. Judge:
   smooth R/G gradients both triangles, or same constant columns?
5. Close Eden, send eden_log.txt before another game
   (`diag v21 state` lines now include window_origin_mode/flip_y/
   swizzle_y). Also send the v21 log if still available.
6. Battle Cats regression after, clear its shader cache, judge
   crash/freeze and whether it flips.
