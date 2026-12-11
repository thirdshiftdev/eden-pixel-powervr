# Eden PowerVR variant 13

Evidence-based fix attempt, unproven until Hades test.
Prior fixes kept. Diagnostic tags still say v12 (no retag).

## Shader dump findings (24 files, 12 pairs)

- Art pipeline identified by attribute/location match:
  VS 2e562176 (in_attr0-3, out_attr0 color, out_attr1 UV) ->
  FS 8f8feff9 (in_attr0 color, in_attr1 UV, fs_tex0 binding1).
  Matches trace draw: stride 40, a2 R32G32 Float UV.
- FS 8f8feff9: coord = in_attr1.xy directly, single
  OpImageSampleImplicitLod, NO image operands (no bias, no LOD
  clamp, no Grad). Color = in_attr0 * tex, alpha-test demote.
- All 12 SPIR-V: float32 only (no fp16/RelaxedPrecision),
  no OpDPdx/DPdy/Fwidth, no ExplicitLod, no textureGrad,
  no subgroup quad ops, no Flat/NoPerspective/Centroid/Sample
  interpolation decorations (smooth perspective default),
  no SampleRateShading. Caps: ImageQuery, ImageGatherExtended,
  SampledBuffer, float-controls; some FS DemoteToHelperInvocation.
- So derivative computation is implicit in the texture unit
  from interpolated UV. Levels=1, sampler max_lod=0, aniso=1,
  yet bottom triangle V stuck at diagonal: PowerVR implicit-LOD
  derivative path is the remaining suspect. Sampler mipmap/LOD
  forcing was built in v11 then reverted, never tested.

## V13 change, one variable

Profile flag has_broken_implicit_lod_derivatives, set when
device.IsPowerVR(). SPIR-V EmitImageSampleImplicitLod in
fragment stage with no bias now emits
OpImageSampleExplicitLod with Lod=0.0, bypassing hardware
derivative computation. Bias samples keep implicit path
(Bias+Lod operands invalid together). Mipmapped textures will
sample base level on PowerVR: visual tradeoff, correctness test.

## Test (the tester)

1. Install v13 over v12.
2. CLEAR Hades shader cache (long-press game > clear shader
   cache). Required: cached SPIR-V still has ImplicitLod.
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
   Dump Guest/SPIR-V can stay ON to verify new dump shows
   ExplicitLod; GPU Log Level back Off after.
4. Hades title screenshot clean/changed/identical, FPS,
   10+ min freeze timing/heat if clean.
5. Close Eden, send eden_log.txt before another game.
6. Battle Cats regression after sending Hades log, clear its
   shader cache too. Watch for mip shimmer elsewhere.
