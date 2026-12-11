# Eden PowerVR variant 20 (force gl_Position w=1, whole-vector rewrite)

Fix unproven until the tester tests. Shader cache clear required.

## V19 result

Per-triangle draw split: not it. Split reverted in v20 (perf/confound).

## VS transform / w analysis (shader dump 2e562176)

- in_attr0..3 at locations 0..3, out_attr0/out_attr1 at locations 0/1,
  cbuf c2 (vs_cbuf_block_0f) descriptor set 0 binding 0.
- Prologue stores gl_Position = (0,0,0,1), out_attr0/out_attr1 default.
- Body stores gl_Position component-wise only: z = in_attr0.w (=0 in the
  art draw), x and y computed through the cbuf matrix/FMA chain with a
  reciprocal. w is NEVER stored by the shader body; it relies on the
  prologue default 1.0.
- out_attr1 (UV) is a direct pass-through of in_attr2.x/y, also stored
  component-wise. No fp16, no derivatives in VS.
- So in SPIR-V semantics w is already 1.0. The remaining w hypothesis is
  a driver bug with partial/component-wise writes to the Position
  builtin: x/y/z written via OpAccessChain+OpStore, w only from the
  prologue whole-vector store. If PowerVR's compiler/parameter buffer
  loses or garbles w, perspective interpolation denominator is wrong,
  matching V-as-function-of-x in the bottom triangle.

## V20 change, one variable vs v19 (plus split revert)

New profile flag has_broken_spirv_position_output_w, set on PowerVR in
vk_pipeline_cache.cpp. In EmitEpilogue (VertexB), load gl_Position,
OpCompositeInsert 1.0 into w, OpStore the whole vector back. This both
forces w=1 explicitly and converts the final Position write to a single
whole-vector store.

Diagnostic scope warning: forcing w=1 breaks true 3D perspective
(w != 1) on PowerVR. Correctness test for Hades first; if it fixes the
smear, scope it down (e.g. whole-vector rewrite preserving w, or only
when guest w is unwritten) before keeping.

Prior presentation/format-unification/EDS-feature/mutable-format/
linear-tiling fixes and v12/v18 diagnostic logging kept.

## Verification

BUILD SUCCESSFUL offline assembleMainlineRelWithDebInfo in 7m 38s,
52,425,253 bytes, SHA-256
5e35c490b03ffcf6447f8bd3ec60c92321f43969b5e45f20c582e1fcff0b85b2,
package dev.eden.eden_emulator.relWithDebInfo, versionCode 34526844,
versionName 40895a4-relWithDebInfo, minSdk 33, targetSdk 36,
arm64-v8a, libyuzu-android.so 34,108,504 bytes, validation layer
bundled, apksigner verify passed. Installs over v19, settings/saves
carry. No keys/firmware/games, nothing submitted upstream.

## Test (the tester)

1. Install v20 over v19.
2. CLEAR Hades shader cache (required, VS SPIR-V changes).
3. Graphics debugging ON, BCn OFF, Buffer Reorder OFF,
   anisotropy Default, AA None, Nearest Neighbor.
4. Hades title clean/changed/identical + screenshot/FPS.
5. Close Eden, send eden_log.txt before another game.
6. Battle Cats regression after, clear its shader cache too.
   Note any 3D perspective warp (expected risk of forced w=1).
