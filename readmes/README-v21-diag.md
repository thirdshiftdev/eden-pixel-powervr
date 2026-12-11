# Eden PowerVR variant 21 diagnostic (NDC varying visualization + pipeline state dump)

Diagnostic only, not a fix. Smear expected unchanged in normal sampling
terms; the screenshot payload is a visualization. Shader cache clear
required.

## Ledger

- Confirmed: Battle Cats clean since v1 (regression case). Hades title
  art bottom triangle V stuck at diagonal, vertical streaks, pause
  smeared, 2 ROMs. Guest indices/UV corners sane (v18 dump). UV-as-color
  itself streaks (v16, the tester correction confirmed by pixel analysis).
- Ruled out: cache clear, docked/handheld, resolution, EDS static (v2)
  and legal (v8), border color (v3), GPU accuracy High, async GPU off,
  ASTC CPU, format mapping/unification (v4/v6/v7), Buffer Reorder,
  BCn patching, mutable-format/storage (v9), linear tiling (v10),
  anisotropy 1x/16x, bilinear, FXAA/SMAA, explicit LOD (v13),
  NoPerspective (v14), texelFetch sampler bypass (v15), dynamic vertex
  input (v17), per-triangle split (v19), whole-vector Position w=1 (v20).
- Hypothesis builds stopped. V21 splits the system instead.

## V21 change

1. V20 w-force reverted (ruled out, breaks true 3D perspective).
2. Injected extra varying at location 15 (PowerVR only, VertexB +
   Fragment): VS epilogue writes gl_Position.xy/w (NDC) plus
   vertex-index parity. FS Color2D implicit-LOD samples (no
   bias/depth/offset, non-integer) output R=NDC.x remapped, G=NDC.y
   remapped, B=vertex parity instead of sampling.
3. Pipeline state dump: `diag v21 state` log lines for the same 9
   signature draws as v18 (art icount12/base8 + clean icount6 draws):
   viewport scale/translate/swizzle/rect, depth range, scissor,
   depth test/write/func, stencil, cull enable/face, front face,
   D3D cull, polygon modes, alpha test. Art-vs-clean comparison.

## Outcomes, decided before the test

- Smooth R left-right and smooth G top-bottom gradients across BOTH
  triangles of the art quad: position output and generic varying
  interpolation work. Fault is specific to the UV attribute
  fetch/varying path (a2 offset 20 in stride-40 stream), next step
  attribute-fetch instrumentation or repacking that attribute.
- G streaking constant down columns in the bottom triangle (same
  pattern as v16 UV): interpolation itself is broken for every
  varying in this draw. Next step is rasterizer/viewport-swizzle/
  pipeline-state comparison from the v21 state lines, not attributes.
- B (parity) bands reveal which vertices the rasterizer interpolates
  between; a missing/flipped band in the bottom triangle points at
  vertex fetch/index handling for vertex 3 (bottom-right).
- Whole screen one flat color or crash: location-15 varying collides
  with a guest generic or exceeds output components; log will show
  validation/link errors, pick another location.

## Verification

BUILD SUCCESSFUL offline assembleMainlineRelWithDebInfo in 10m 39s,
52,428,897 bytes, SHA-256
ab304b0937a56eb1de6731b6b37995f829cf50520dbafd5f02089f1974582029,
package dev.eden.eden_emulator.relWithDebInfo, versionCode 34531526,
versionName 40895a4-relWithDebInfo, minSdk 33, targetSdk 36,
arm64-v8a, libyuzu-android.so 34,111,112 bytes, validation layer
bundled, apksigner verify passed. Installs over v20, settings/saves
carry. No keys/firmware/games, nothing submitted upstream.

## Test (the tester)

1. Install v21 diag over v20.
2. CLEAR Hades shader cache (required, VS/FS SPIR-V changes).
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title 15-30s, screenshot. Whole UI becomes R/G gradients
   with blue parity bands, expected. Judge the art quad right side:
   smooth green top-bottom in bottom triangle, or green streaks
   constant downward?
5. Close Eden, send eden_log.txt before another game
   (`diag v21 state` lines are the payload).
6. Battle Cats regression after, clear its shader cache too, judge
   crash/freeze only (gradients expected).
