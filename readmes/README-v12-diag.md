# Eden PowerVR variant 12 diagnostic

Diagnostic only, no new fix. Rendering matches v11/v10, smear expected unchanged.
Prior fixes kept: FIFO/RGBA swapchain, no mutable-format swapchain,
EDS1 cap with feature re-enabled, A8B8G8R8 alternatives + format
unification, converted BCn mutable-format skip, linear tiling converted BCn.

## V11 trace findings (eden_log__14__0_yyrs.txt)

- 400 draws, 200 bc7bind, all bc7bind 1848x1512 view_id=15 sampler_id=1.
  2048x2048 image created later, after bind cap exhausted.
- Draws repeat groups icount 6 / 6 / 12, topology=4 Triangles,
  indexed, ifmt=1 UnsignedShort, viewport scale 640x-360 trans 640x360
  (1280x720).
- Attributes stride 40: a0 off0 R32G32B32A32 Float position,
  a1 off16 R8G8B8A8 UNorm color, a2 off20 R32G32 Float UV,
  a3 off28 R32G32B32 Float. UV format clean float32, 4 attributes,
  vertex-input limit not relevant.
- No unique art draw, whole UI batch same format. No specific fix
  supported. Aniso 1x/16x, bilinear, FXAA, SMAA ruled out.

## V12 new logging

- `PowerVR diag v12 bc7hash:` FNV-1a64 hash of CPU-decoded RGBA8
  upload rows for large BC7, size, gpu_addr, copies, bytes.
  Proves decoded content stable across runs before sampling.
- Prior diag retagged v12.

## Shader dump steps (the tester)

1. Install v12 diag over v11.
2. Settings > Debugging > Graphics: enable Dump Guest Shaders and
   GPU Log Shader Dumps if UI exposes them. Graphics debugging ON.
   BCn Patching OFF, Buffer Reorder OFF, anisotropy Default,
   AA None, window filter Nearest Neighbor.
3. Clear shader cache for Hades (long-press game > clear shader cache,
   or Settings > Graphics > clear cache) to force compile + dump.
4. Launch Hades title 15-30s, screenshot, close Eden completely.
5. Send eden_log.txt before another game. Check bc7hash lines.
6. Send shader dump folder listing/files: Android/data/
   dev.eden.eden_emulator.relWithDebInfo/files/dump/ (guest shaders)
   and gpu shader dump files if present. Do not send keys folder.
7. Battle Cats short regression after sending Hades log.

No Nintendo keys, firmware, or games included. Nothing submitted upstream.
