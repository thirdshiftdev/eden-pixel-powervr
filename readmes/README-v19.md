# Eden PowerVR variant 19 (per-triangle draw split)

Fix unproven until the tester tests. Shader cache clear required per test
protocol, though v19 changes draw recording, not shaders.

## V18 vertex dump analysis (guest data is sane)

Art draw, every dumped frame identical shape:
- icount=12 ifirst=12 base_index=8, indices
  [0 1 2 | 1 3 2 | 4 5 6 | 5 7 6], prim restart off.
- Quad 1 (fullscreen background, vertices 8-11):
  pos a0=(0,1080,-623.54,0) (1920,1080,-623.54,0)
         (0,1080,623.54,0)  (1920,1080,623.54,0)
  uv (0.000541,0.478175) (0.693182,0.478175)
     (0.000541,0.954365) (0.693182,0.954365)
  a3=(960,1080,-1) constant, color alpha ramps 0x01..0xff (fade-in).
- Quad 2 (small strip, vertices 12-15): x 105..462-471,
  z 458.99..573.31, uv u 0.000541..0.129-0.133,
  v 0.955688..0.999339. Also sane.
- Positions are an XZ plane (y=1080 constant, z is screen-vertical
  before the VS matrix), rectangle corners exact, UVs exact texture
  sub-rectangle. No duplicated/wrong values, index order standard.
- The icount6 draws are NOT clean-texture evidence: base0 unit quad
  and base4 quad color=0x00000000 (transparent/invisible). Only the
  art draw is visible textured evidence.
- Stream/index addresses rotate per frame (triple buffering), values
  stable. Guest data, base_index, and buffer contents exonerated.

## Reading

Screenshot FPS 59.9, smear identical. V constant down columns in
triangle (1,3,2) = interpolation as if vertex 3 (bottom-right,
v=0.954365) weight were zero, V taken from diagonal edge 1-2 only.
Sampler/texelFetch/explicit-LOD/NoPerspective/dynamic-vertex-input
all ruled out earlier. Remaining: PowerVR primitive grouping /
parameter-buffer interpolation for multi-triangle draws.

## V19 change, one variable vs v18

vk_rasterizer.cpp Draw(): on PowerVR, indexed Triangles draws with
instance_count=1 and num_vertices>3 divisible by 3 are recorded as
one vkCmdDrawIndexed(3) per triangle, same pipeline/state/order,
first_index advancing by 3. Attribute-handle split draws unchanged.
Log line once: `PowerVR diag v19: per-triangle draw split active`.
Prior presentation/format-unification/EDS-feature/mutable-format/
linear-tiling fixes and v12/v18 diagnostic logging kept.

Risk: many more draw calls in 3D scenes, FPS may drop. Correctness
test first; if it fixes Hades, scope the split down afterwards.

## Verification

BUILD SUCCESSFUL offline assembleMainlineRelWithDebInfo in 5m,
52,426,109 bytes, SHA-256
cfeb6aed203d695f0999fa4cad5e956f65d80882f10f2a55792d9476cbbf53a9,
arm64-v8a, libyuzu-android.so 34,108,760 bytes, validation layer
bundled, apksigner verify passed. Installs over v18, settings/saves
carry. No keys/firmware/games, nothing submitted upstream.

## Test (the tester)

1. Install v19 over v18.
2. CLEAR Hades shader cache.
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title clean/changed/identical + screenshot/FPS.
5. Close Eden, send eden_log.txt before another game
   (check `diag v19` line present).
6. Battle Cats regression after, clear its shader cache too,
   note FPS (draw split may cost performance).
