# Eden PowerVR variant 17 (dynamic vertex input)

V16 UV-as-color DID smear (the tester correction, confirmed by pixel
analysis). UV varying is NOT correct:
- Orange bar x1449-1506, y180-918: constant color (251,161,64)
  = UV (0.984, 0.631) stuck down the whole bar.
- Columns x1140-1640: green (V) constant down each column
  (>60-93% modal), V varies only with x, decreasing 114->41.
  V is a function of x / diagonal edge value, not y.
- Far right x1740-1840: magenta/red vertical streaks, modal
  color constant down columns.
So V interpolation / vertex-input path is broken, not texture
content. Sampler/texelFetch/LOD/NoPerspective already ruled out.

## V17 change, one variable vs v16
Force VK_EXT_vertex_input_dynamic_state on PowerVR:
- vulkan_device.cpp: do not remove the extension on PowerVR
  (v1 disabled it; Android setting also defaults off, so every
  build so far used static pipeline vertex input).
- vk_pipeline_cache.cpp: has_dynamic_vertex_input true on
  PowerVR when extension supported, ignoring the off setting.
- Normal texture sampling restored (v16 UV-as-color removed).
Prior presentation/format-unification/EDS-feature/
mutable-format/linear-tiling fixes and diagnostic logging kept.

If dynamic vertex input is itself broken on PowerVR, expect
validation errors or worse corruption; log will show it.

## Test (the tester)
1. Install v17 over v16.
2. CLEAR Hades shader cache. Required.
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title clean/changed/identical + screenshot/FPS.
5. Close Eden, send eden_log.txt before another game.
6. Battle Cats regression after, clear its shader cache too.
