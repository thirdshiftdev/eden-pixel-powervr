# Eden PowerVR variant 15

V13 explicit LOD0: no change, cache cleared.
V14 NoPerspective: smeared. Implicit derivatives and
perspective interpolation ruled out.

## Reasoning
Art FS samples interpolated UV directly, float32, smooth
perspective, no Grad/bias. Top triangle samples same
1848x1512 BC7 texture correctly, bottom triangle V stuck
at diagonal. Remaining split: filtered sampler path vs
interpolated UV value / texture content. Texel fetch
bypasses sampler, filtering, wrap, and LOD entirely, so
result isolates which side breaks.

## V15 change, one variable
Profile flag has_broken_texture_sampling, PowerVR.
Fragment Color2D implicit-LOD samples (no bias, no depth,
no offset) emit OpImageFetch: texel = clamp(UV * size),
fetch LOD 0. Nearest-texel look, aliasing expected;
repeat-wrap textures clamp instead of wrapping.
Diagnostic correctness test first, refine scope if it fixes.
V13 explicit LOD and V14 NoPerspective reverted (ruled
out, confounds / 3D warp). Prior presentation/format/EDS/
mutable-format/linear-tiling fixes and diag logging kept.

## Test (the tester)
1. Install v15 over v14.
2. CLEAR Hades shader cache. Required.
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title clean/changed/identical + screenshot, FPS.
   Aliasing/shimmer is expected from texel fetch; judge
   smear only.
5. Close Eden, send eden_log.txt before another game.
6. Battle Cats regression after, clear its shader cache.
