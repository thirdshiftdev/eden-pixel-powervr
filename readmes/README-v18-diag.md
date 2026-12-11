# Eden PowerVR variant 18 (vertex/index dump diagnostic)

Diagnostic only, not a fix. Smear expected unchanged.

## Why
- V16 UV-as-color smeared: V constant down columns, UV varying itself
  broken, not texture/sampler.
- V17 forced VK_EXT_vertex_input_dynamic_state on PowerVR, cache
  cleared, Hades not fixed. Dynamic vertex input ruled out.
- V17 log per title frame, 3 draws, same stride-40 stream:
  icount6/ifirst0/base0, icount6/ifirst6/base4 (clean UI quads),
  icount12/ifirst12/base8 (BC7 1848x1512 art, 2 quads, vertices
  8-15; bc7bind fires during this draw's Configure).
- Unknown: are guest index/vertex values sane, and does the art draw
  differ from the clean quads in data, or only in interpolation?

## V18 change
- vk_rasterizer.cpp PrepareDraw: once the art signature
  (Triangles, stride40, a2 offset20, icount12, base8) first appears,
  dump the next 9 matching draws (3 full title frames) from guest
  memory via ReadBlockUnsafe:
  - `PowerVR diag v18 vtxdump`: icount/ifirst/base_index/ifmt,
    index-buffer address, stream address/stride, primitive-restart
    enable/index, actual index values.
  - `PowerVR diag v18 vertex`: vertices base..base+7, raw 40 bytes
    parsed as a0 pos xyzw f32, a1 color u32, a2 uv f32x2, a3 xyz f32.
- V17 dynamic-vertex-input forcing reverted (vulkan_device.cpp,
  vk_pipeline_cache.cpp back to setting-gated static baseline).
- Prior presentation/format-unification/EDS-feature/mutable-format/
  linear-tiling fixes and v12 diagnostic logging kept. Normal
  sampling, no UV-as-color.

## Reading the dump
- Sane quad: 4 distinct corners, UVs at texture corners/edges,
  indices like 0,1,2,2,1,3 pattern per quad, pos forming rectangle.
- If art vertices/indices sane and same shape as clean quads:
  guest data exonerated, fault is host interpolation/vertex fetch
  for this draw shape (base_vertex 8 / second quad / large quad).
- If UV/pos values already wrong, duplicated, or index order odd:
  fault is upstream (buffer upload/cache, base_index handling).

## Test (the tester)
1. Install v18 diag over v17.
2. CLEAR Hades shader cache. Required (vertex-input mode changed).
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title 15-30s, screenshot (smear expected, judge only
   clean/changed/identical).
5. Close Eden, send eden_log.txt before another game. The
   `diag v18 vtxdump` / `diag v18 vertex` lines are the payload.
6. Battle Cats regression after, clear its shader cache too.
