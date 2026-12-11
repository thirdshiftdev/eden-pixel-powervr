# Eden PowerVR variant 14

V13 explicit LOD0: no change, the tester cleared shader cache.
Implicit derivative path ruled out.

## Reasoning
FS samples interpolated UV directly, float32, smooth
perspective default, no Grad/bias. Explicit LOD bypassed
derivatives, smear identical, so interpolated UV value itself
is suspect in bottom triangle: perspective interpolation /
attribute handle path on PowerVR. Top triangle samples same
texture correctly.

## V14 change, one variable vs v13
Profile flag has_broken_perspective_interpolation, PowerVR.
Fragment Smooth inputs decorated NoPerspective in SPIR-V.
2D UI correct under NoPerspective; true 3D may warp,
correctness test first. V13 explicit LOD kept.
Prior fixes kept, diag tags v12.

## Test (the tester)
1. Install v14 over v13.
2. CLEAR Hades shader cache. Required.
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title clean/changed/identical + screenshot, FPS.
5. Close Eden, send eden_log.txt before another game.
6. Battle Cats regression after, clear its shader cache.
   Watch 3D scenes for texture warp if Hades fixes.
