# Eden PowerVR variant 11 diagnostic

Diagnostic only, no new fix. Rendering matches v10 (linear tiling kept, sampler
behavior unchanged: an earlier sampler-forcing build was reverted before this
build so the trace does not change what it measures). V10 log confirmed
tiling=linear x10, smear identical, so tiling ruled out.

## New trace logging (bounded)

- `PowerVR diag v11 draw:` first 400 draws: indexed, topology, vertex/index
  counts and firsts, index format, base_index, viewport scale/translate,
  every enabled vertex attribute (buffer, offset, size enum, type enum,
  constant, bgra), every enabled vertex stream (stride, guest address,
  frequency).
- `PowerVR diag v11 bc7bind:` first 200 descriptor binds of large
  (>=1024 wide) BC7_UNORM/BC7_SRGB textures: format, size, guest address,
  view id, sampler id, descriptor type/count/index. Bind lines appear inside
  the draw that binds them, so draw -> bc7bind correlation is by order.
- Prior diag retagged v11: image/view/sampler/framebuffer, bcn tiling lines.

What this answers: which draw(s) sample the 2048 BC7 art, its topology and
vertex count (quad = 4-6 verts?), UV attribute format/offset/stride, index
format, viewport. That distinguishes interpolation/UV-format problems from
texture-content problems before any further fix.

## Shader dump (already in Eden, no build needed)

Settings exist: `dump_guest_shaders` (Debugging > Graphics) dumps guest
shader programs by hash; `gpu_log_shader_dumps` dumps compiled SPIR-V (.spv)
by unique hash, independent of GPU log level. If the UI exposes them, enable
both before launching Hades, then send the dump folder listing/files for the
fragment shader bound in the BC7 draw. Shader hash also appears in pipeline
cache logs when shaders compile (clear shader cache first to force compile).

## Texture content hash (next diagnostic if needed)

Not in this build. Feasible: hash CPU-decoded BC7 RGBA8 buffer at upload in
texture cache and log per large BC7 image; compare across runs/ROMs to prove
decoded content is stable/correct before sampling. Add only if draw trace
points at content rather than UV/interpolation.

## RenderDoc Android feasibility

Feasible but heavier: RenderDoc Vulkan capture on Android requires the app
package to be debuggable and a host PC running RenderDoc with adb access to
the phone (remote context; replay happens on device). This RelWithDebInfo
APK is debug-signed; debuggable flag not set in manifest, would need a
debuggable build variant. Capture would give exact draw, pipeline state,
bound texture contents, and vertex data for the smeared quad in one frame.
Worth it if draw trace + shader dump do not isolate it; needs the tester's PC +
USB/adb session, not phone-only.

## Install

Install `eden-powervr-test-40895a4-v11-diag.apk` over v10. Same package
`dev.eden.eden_emulator.relWithDebInfo`, settings/saves carry over.
BCn Texture Patching OFF, Disable Buffer Reorder OFF.

## Test

1. Graphics debugging ON. Clear shader cache if shader dump enabled.
2. Hades title only, 15-30 seconds, screenshot (smear expected unchanged).
3. Close Eden completely, send eden_log.txt before launching another game.
   Check: `PowerVR diag v11 draw:` and `bc7bind:` lines present.
4. Battle Cats short regression after sending Hades log.

No Nintendo keys, firmware, or games included. Nothing submitted upstream.
