# Eden PowerVR test APK v4 (40895a4)

Install over v1/v2/v3. Same package `dev.eden.eden_emulator.relWithDebInfo`,
settings/saves carry over. No Nintendo keys, firmware, or games included.

## What changed
- v4 = v1 baseline (FIFO present, RGBA swapchain + matching view, no
  mutable-format, EDS capped at EDS1, no VertexInputDynamicState) PLUS one
  new variable: on PowerVR only, unsupported `A8B8G8R8_*_PACK32` formats
  (UNORM/SNORM/UINT/SINT/SRGB) fall back to the equivalent `R8G8B8A8_*`
  format in `Device::GetSupportedFormat`.
- Custom border color is restored: v3 disabling it changed nothing in Hades.
  All-EDS-off (v2) also changed nothing, so EDS stays capped at EDS1.
- Why this variable: the tester's real Hades log (v3, 539 lines) shows repeated
  `Format=51 with usage=49283 and type=1 has no defined alternatives`
  errors during title/gameplay, plus formats 44/52/55/56 in the initial
  enumeration. Usage 49283 = sampled + storage + color attachment +
  transfer src/dst. Format 51 is `VK_FORMAT_A8B8G8R8_UNORM_PACK32`, the
  main Switch RGBA8 surface format. Previously Eden logged the error and
  used the unsupported format anyway. `A8B8G8R8_*_PACK32` and `R8G8B8A8_*`
  have identical texel layout and component semantics, so the fallback is
  a spelling change, not a color conversion. Format 44
  (`B8G8R8A8_UNORM`) is deliberately NOT remapped: an R8G8B8A8 substitute
  would swap red/blue channels.
- Log lines to look for: `PowerVR quirk v4: emulating format=51 with
  alternative format=37 ...` and `PowerVR swapchain v4: ...`.
- The same log ended in a `host_memory.cpp` assert
  (`virtual_offset + length <= virtual_size`) after exit began; that may
  be a shutdown-path assert separate from the smear/freeze. Note whether
  freezes still happen in v4 and whether they happen during play or exit.
- Settings in that log: Docked, resolution 1x, vsync FIFO, scaling
  NearestNeighbor, AA none, async GPU emulation on, async presentation
  on, async shaders off, GPU accuracy Low, ASTC GPU, recompression
  Uncompressed, anisotropy Default, VRAM Conservative.

## Test checklist
Same settings first, change nothing else:
1. Hades title screen: art clean, changed, or identical smear? Screenshot.
2. Hades 10+ min: freezes (during play or only on exit?), FPS, heat.
3. Battle Cats Unite regression round: live picture still correct?
4. Second smeared ROM, same scene.
5. Send the new `eden_log.txt` from
   `Android/data/dev.eden.eden_emulator.relWithDebInfo/files/` either way,
   so the `PowerVR quirk v4: emulating format=` lines can be checked.
6. Only if v4 still smears, separate settings tests, one at a time:
   GPU accuracy High (log shows Low), then async GPU emulation off.
   Do not combine these with the v4 first test or the variable is lost.

Next candidates if v4 fails: format 44 handling with proper R/B swizzle,
ASTC decode path (CPU vs GPU), anisotropic/mip sampler, conditional
rendering, framebuffer tiling. Log decides.
