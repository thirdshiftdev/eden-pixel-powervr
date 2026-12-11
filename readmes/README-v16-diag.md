# Eden PowerVR variant 16 diagnostic (UV as color)

V15 texelFetch: error still, cache cleared. Sampler, filter,
wrap, and LOD were bypassed entirely and the bottom triangle
still smeared, so the sampler path is not the cause. Remaining:
UV varying value itself, vertex attribute/index data, texture
content/upload, or framebuffer. Top triangle renders correctly
from the same texture (BC7 hash stable in v15 log).

## V16 change, one variable vs v15
Diagnostic only, not a fix. Fragment Color2D implicit-LOD
samples (no bias, no depth, no offset, non-integer) no longer
sample at all: they output UV as color, R=clamp(U), G=clamp(V),
B=0.25, A=1, in emit_spirv_image.cpp under the existing
has_broken_texture_sampling PowerVR profile flag. V15 texelFetch
replaced (it was the confound to remove). Prior presentation /
format-unification / EDS-feature / mutable-format /
linear-tiling fixes and diagnostic logging kept.

Whole UI will look like rainbow gradients. That is expected.
Judge only the Hades art quad on the right of the title screen.

## How to read the screenshot
- Smooth red gradient left-to-right AND smooth green gradient
  top-to-bottom across BOTH triangles of the art quad:
  UV varying is correct. Fault is texture content/upload or
  framebuffer path. Next: dump uploaded texture / framebuffer.
- Green constant down vertical streaks in bottom triangle
  (green varies only left-to-right, stuck at diagonal value):
  V itself is stuck in interpolation or vertex data. Next:
  dump vertex buffer values / index order for the art draw,
  attribute handle path.
- Red also streaked or gradient breaks at diagonal in both
  channels: broader varying/attribute corruption.

## Test (the tester)
1. Install v16 diag over v15.
2. CLEAR Hades shader cache. Required, cached SPIR-V still
   has texelFetch.
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title screenshot. Describe art quad gradient:
   smooth both triangles, or green streaks bottom triangle.
5. Close Eden, send eden_log.txt before another game.
6. Battle Cats regression after, clear its shader cache too.
   It will also show UV gradients, judge crash/freeze only.
